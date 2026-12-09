+++
title = "使用 VHS 录制终端按键并生成 4K 演示视频"
date = "2026-12-09T00:00:00+08:00"
categories = ["折腾"]
tags = ["vhs", "ffmpeg", "tui", "demo"]
+++

使用 [VHS](https://github.com/charmbracelet/vhs) 录制终端（CLI/TUI）演示视频时，不要直接用默认的小画布和内置编码器输出 `.webm`。要获得高清晰度且可复用的演示视频，推荐拆成三步：**用 `vhs record` 录制并整理 `.tape` 按键剧本 → 让 VHS 导出 4K 无损 PNG 帧序列 → 用 `ffmpeg` 手动压制 MP4**。

## 为什么默认 VHS 录出来容易模糊

VHS 并不截取物理屏幕，而是在后台用 `ttyd` + 无头 Chromium 渲染固定像素的虚拟画布（`1x` DPI），再交给 `ffmpeg` 合成。清晰度与电脑显示器是否是 2K/4K 无关，模糊通常由三点导致：

1. **虚拟画布与字号过小**：如 `1200×700` 配 `FontSize 14` 时，中文字形与 TUI 细线框在光栅化阶段就已发虚，在高分屏放大播放时更明显。
2. **内置编码参数硬编码**：VHS 内部写死了 `ffmpeg` 压制参数，无法在 `.tape` 中调 `-crf` 或 `-tune`，深色背景上的彩色小字叠加 `yuv420p` 压缩后边缘容易糊成一团。
3. **帧率偏低**：`Framerate 20` 在快速滚动列表时容易出现跳帧感，建议设为 `30` 或 `60`。

## 1. 环境准备

macOS 直接通过 Homebrew 安装（会附带 `ttyd` 和 `ffmpeg`）：

```sh
brew install vhs
```

Linux 按发行版安装 `vhs`、`ttyd`、`ffmpeg` 与无头 Chromium。确认系统已安装同时覆盖中英文与图标的等宽字体（如 `Maple Mono NF CN`），并用 `fc-list` 查看准确的字体家族名，避免回放时触发字体回退：

```sh
fc-list : family | grep -iE "maple|jetbrains|noto" | sort -u
```

## 2. 交互式录制 `.tape` 按键剧本

`.tape` 是纯文本按键剧本，不包含分辨率信息。执行 `vhs record` 启动子 shell 录制实时操作：

```sh
vhs record -s zsh > demo_raw.tape
```

1. 进入子 shell 后正常启动并操作目标程序，演示完毕后退出程序。
2. 回到 shell 提示符后输入 `exit` 回车，按键和停顿时间即写入 `demo_raw.tape`。

> 尽量在 macOS 自带的 **Terminal.app** 等标准终端中执行 `vhs record`。在 Kitty、Ghostty、WezTerm 等启用了 Kitty 键盘协议的终端中录制时，终端能力应答和增强按键会被误录成 `Escape` + `Type "[?0u"` 或 `Type "[27u"`，物理方向键也可能被拆成 `Escape` + `Type "[A"` / `"[B"`。

## 3. 整理 `.tape` 并配置 4K 画布

### 画布尺寸与字号配比

**`Width`、`Height`、`FontSize` 必须成比例同步放大**。只增大画布而不放大字号，终端行列数会成倍增加，界面文字反而变小；同步放大可保持原有 TUI 行列布局不变，同时让每个字符获得更高的像素密度。

| 档位 | `Width × Height` | `Padding` | 参考 `FontSize` | 说明（约 1 分钟 TUI 视频） |
| :--- | :--- | :--- | :--- | :--- |
| 准 2.5K | `2400 × 1400` | `0` 或 `40` | `28` | GitHub README 默认栏宽约 830px，非全屏下与 4K 肉眼无差；约 `2~3 MB` |
| 标准 4K | `3840 × 2160` | `40`（配合 `ffmpeg` 补边）或 `0` | `44` | 全屏、4K 显示器与视频平台点对点锐利；约 `4~6 MB`，临时 PNG 约 `1~2 GB` |

VHS 默认带 `Padding 60`，导出原始 PNG 帧时截图尺寸为 `(Width - 2×Padding) × (Height - 2×Padding)`，不会自动补回四周留白。要得到分毫不差的 `3840×2160`，有两种写法：

- **保留四周留白**：在 `.tape` 设 `Set Padding 40`，合成时用 `ffmpeg` 的 `pad` 滤镜按主题底色补齐到 `3840×2160`。
- **满幅无留白**：在 `.tape` 设 `Set Padding 0`，`ffmpeg` 中去掉 `pad` 滤镜。

### 4K `.tape` 模板头

将 `demo_raw.tape` 复制为 `assets/demo.tape`，在文件顶部添加：

```tape
Output assets/frames/

Set Padding 40
Set FontSize 44
Set Width 3840
Set Height 2160
Set Framerate 30
Set FontFamily "Maple Mono NF CN"
Set Theme "Catppuccin Mocha"
Set Shell zsh
```

### 按键剧本整理清单

按以下要点清理原始录制内容，确保后台无头回放稳定、不串页：

1. **隐藏准备与收尾**：用 `Hide` / `Show` 包裹清屏或环境准备命令，删掉末尾退出 shell 的 `Type "exit"` 及录制时的误敲退格。
2. **清理控制序列残留**：删掉 `Escape` + `Type "[?0u"`；将 `Escape` + `Type "[27u"` 简化为 `Escape`；将拆开的 `Escape` + `Type "[A"` / `"[B"` 改为 `Up` / `Down` 或 `k` / `j`（VHS 逐字符输入 `[B` 时字符间有延迟，TUI 不会将其识别为方向键）。
3. **用绝对跳转键替代相对切换**：若应用支持数字键（如 `1`~`7`）直达 Tab，优先写 `Type "2"`、`Type "3"` 而非连按 `Tab`，避免某一步异常引发后续页面全部错位。
4. **为异步操作留足 `Sleep`**：订阅更新、测速、服务启停、弹窗切换后留出充裕的 `Sleep`（通常 `3s`~`10s`），防止后续按键提前落在旧界面或触发任务繁忙错误。若操作包含模糊搜索，确保搜索词在回放环境下必然有匹配项，否则部分搜索弹窗按 `Enter` 不会关闭并会吞掉后续输入。
5. **处理 `sudo` 与敏感信息**：VHS 每次运行都在全新 `ttyd` PTY 中执行，macOS 默认开启 `tty_tickets`，外部终端提前执行 `sudo -v` 对 VHS 无效；同一 VHS 会话内首次输入密码后凭证会缓存（默认约 5 分钟）。**提交 Git 前务必清除 `.tape` 中的明文密码**，并复查画面中是否暴露私有域名或地址。

整理完成后先做语法校验：

```sh
vhs validate assets/demo.tape
```

## 4. 导出无损 PNG 帧并压制 4K MP4

### 导出 PNG 帧序列

每次重新渲染前**必须先删除旧的帧目录**，否则 VHS 移动临时目录时会失败或混入旧帧：

```sh
rm -rf assets/frames
vhs assets/demo.tape
```

运行结束后，`assets/frames/` 下会生成成对的无损截图：`frame-text-00001.png`（文字层）和 `frame-cursor-00001.png`（光标层）。

### 用 `ffmpeg` 合成 4K MP4

```sh
ffmpeg -y \
  -framerate 30 -i assets/frames/frame-text-%05d.png \
  -framerate 30 -i assets/frames/frame-cursor-%05d.png \
  -filter_complex "[0:v][1:v]overlay=0:0,pad=3840:2160:40:40:#1e1e2e,format=yuv420p" \
  -c:v libx264 -crf 15 -preset veryslow -tune stillimage \
  -movflags +faststart \
  assets/demo.mp4
```

关键参数说明：

- `-framerate 30`：必须放在 `-i` 之前，且与 `.tape` 中的 `Set Framerate` 保持一致。
- `pad=3840:2160:40:40:#1e1e2e`：补齐四周 40px 边距到精准 4K；`#1e1e2e` 是 `Catppuccin Mocha` 的背景色，换主题时同步替换为对应底色。若 `.tape` 使用 `Set Padding 0`，直接删去该段滤镜。
- `format=yuv420p`：Safari、iOS 及多数浏览器硬件解码 MP4 必需的像素格式；不要改为 `yuv444p`，否则部分平台会黑屏。
- `-crf 15 -preset veryslow -tune stillimage`：针对 TUI 大面积静态纯色块优化，接近无损且体积小；若文件超过 GitHub 免费附件 10 MB 上限，可将 `-crf` 调大至 `17`~`18`。
- `-movflags +faststart`：将索引元数据移至文件头部，网页播放无需等待完整下载即可起播。
- **截断末尾多余时长**：若仅需裁掉视频最后几秒，无需重跑 VHS，直接在 `ffmpeg` 输出文件名之前加上 `-t <秒数>`（如 `-t 65`）重新压制即可。
- **输出 WebM**：将最后三行编码参数替换为 `-c:v libvpx-vp9 -b:v 0 -crf 15 -row-mt 1 assets/demo.webm`。

检查 `assets/demo.mp4` 无误后，删除临时帧文件，避免误提交进 Git（仓库中只保留 `.tape`，不要提交 `.mp4`）：

```sh
rm -rf assets/frames
```

## 5. 嵌入 GitHub README 的注意事项

GitHub Markdown 不支持渲染仓库内相对路径的 `.mp4` 视频，需要借助 GitHub 附件存储生成 `https://github.com/user-attachments/assets/<UUID>` 链接：

1. **用独占一行的裸链接，不要写 `<video>` 标签**：上下各留一个空行，GitHub 会自动渲染为原生播放器；显式写 `<video src="...">` 时，已登录 GitHub 的用户可能因 CSP 限制看到播放器卡在 `0:00`。
   ```markdown

   https://github.com/user-attachments/assets/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx

   ```
2. **必须在网页端提交一次以绑定公开权限**：仅把视频拖进输入框拿到链接而不点击提交，附件处于未关联草稿状态，自己登录能看但未登录访客可能报 `404`。在网页端编辑分支 README（如 `dev`）点一次 `Commit changes`，或在公开 Issue/PR 中点一次 `Comment`，附件就会永久绑定到该公开仓库。
3. **与分支和历史无关**：公开权限绑定后，合并 `dev` 到 `main`、删除 `dev` 分支，或用 `amend` / `rebase` / `squash` 改写掉网页提交，链接均保持永久有效（仅删除仓库或将仓库改为 Private 会导致外部不可访问）。中英文 README 可直接共用同一个链接。
4. **最终验证**：用浏览器无痕窗口（未登录状态）打开 README 页面，能正常播放即确认公开生效。
