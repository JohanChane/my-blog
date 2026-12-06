+++
title = "配置 GitHub 多账号 (Git 与 gh)"
date = "2026-12-06T00:00:00+08:00"
categories = ["折腾"]
tags = ["github", "git", "ssh", "gh"]
+++

同一台机器使用多个 GitHub 账号（如个人账号 `personal` 与工作账号 `work`）时，推荐拆成两层管理：

-   **Git 操作**（`clone` / `push` / `commit`）：按父目录划分仓库，通过 `~/.gitconfig` 的 `includeIf` + `core.sshCommand` 自动切换 SSH 私钥与提交邮箱，仓库保持标准 `git@github.com:owner/repo.git` 地址。
-   **GitHub CLI（`gh`）**：在同一个 `github.com` 下登录多个账号，用 `gh auth switch` 切换活跃账号。

## Git 多账号：分父目录 + includeIf + core.sshCommand

### 1. 生成各自的 SSH 密钥并上传公钥

GitHub 不允许将同一把 SSH 公钥绑定到多个个人账号，需分别生成并上传到对应账号的 `Settings -> SSH and GPG keys`：

```sh
ssh-keygen -t ed25519 -C "personal@example.com" -f ~/.ssh/github_personal
ssh-keygen -t ed25519 -C "work@example.com" -f ~/.ssh/github_work
```

### 2. 配置 `~/.ssh/config`

`~/.ssh/config` 只负责连接参数，不指定 `IdentityFile`，私钥由 Git 按目录传入（若 22 端口被屏蔽可改走 `ssh.github.com` 的 443 端口）：

```ssh
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

### 3. 按父目录拆分 Git 配置

假设仓库按目录存放在：

-   `~/Workspace/Personal/`：个人项目
-   `~/Workspace/Work/`：工作项目

创建 `~/.gitconfig-personal`：

```ini
[user]
    name = Personal Name
    email = personal@example.com
[core]
    sshCommand = ssh -i ~/.ssh/github_personal -o IdentitiesOnly=yes
```

创建 `~/.gitconfig-work`：

```ini
[user]
    name = Work Name
    email = work@example.com
[core]
    sshCommand = ssh -i ~/.ssh/github_work -o IdentitiesOnly=yes
```

编辑 `~/.gitconfig`，用 `includeIf` 按目录加载：

```ini
# 默认身份（不在匹配目录时兜底）
[user]
    name = Work Name
    email = work@example.com
[core]
    sshCommand = ssh -i ~/.ssh/github_work -o IdentitiesOnly=yes

# 按目录匹配（后匹配项覆盖前匹配项）
[includeIf "gitdir:~/Workspace/Work/"]
    path = ~/.gitconfig-work
[includeIf "gitdir:~/Workspace/Personal/"]
    path = ~/.gitconfig-personal
```

注意事项：

-   `gitdir:` 路径**末尾必须带 `/`**，否则不会递归匹配子目录。
-   `sshCommand` 必须带 `-o IdentitiesOnly=yes`，防止 `ssh-agent` 中已加载的其他密钥抢先认证导致权限报错。
-   如果某个大目录下嵌套了另一账号的子目录（如 `~/Workspace/Work/personal-dotfiles/`），将该子目录的 `includeIf` 放在后面即可覆盖外层规则。

### 4. 验证与日常使用

进入对应目录下的任意 Git 仓库，确认实际生效的提交邮箱与 SSH 命令来源：

```sh
git config --show-origin --get-regexp '^(user\.|core\.sshcommand)'
```

日常克隆无需改写域名，直接使用标准地址：

```sh
git clone git@github.com:owner/repo.git
```

## GitHub CLI (`gh`) 多账号

`gh`（v2.40.0+）原生支持同域名多账号。注意**不要**把自定义 SSH Host 别名传给 `gh auth login -h`，因为 `gh` 走 HTTPS API，会把非 `github.com` 的域名当成自建 GitHub Enterprise Server。

### 1. 登录多个账号

直接重复执行登录命令，按提示分别完成两个账号认证（新登录不会覆盖旧账号）：

```sh
gh auth login -h github.com
```

> 说明：`gh` 的 HTTPS Git 凭证助手（`gh auth git-credential`）只返回当前全局激活账号的 Token。既然上面已按目录配好 SSH 自动选密钥，仓库远程地址保持 SSH（`git@github.com:...`）即可避免 `git push` 时还要手动切换 `gh` 账号。

### 2. 查看与切换活跃账号

```sh
# 查看所有已登录账号及当前激活状态 (Active account: true)
gh auth status

# 在两个账号间直接切换（超过两个账号时弹出交互列表）
gh auth switch

# 切换到指定用户名
gh auth switch -u <username>
```

### 3. 不切换全局状态单次调用

临时使用非激活账号执行某条 `gh` 命令（例如在脚本中或让 AI 操作特定账号的 PR）时，可直接读取该账号的 Token：

```sh
GH_TOKEN=$(gh auth token -u <username>) gh pr view
```

## 参考

-   [管理多个帐户 - GitHub Docs](https://docs.github.com/zh/account-and-profile/how-tos/account-management/managing-multiple-accounts)
-   [git-config Conditional Includes](https://git-scm.com/docs/git-config#_conditional_includes)
