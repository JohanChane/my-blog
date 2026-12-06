+++
title = "禁用 SSH 密码认证并启用密钥认证"
date = "2025-02-01T00:00:00+08:00"
categories = ["折腾"]
tags = ["ssh"]
+++

> 全程**保持一个已登录服务器的终端窗口不要关闭**，直到最后新开终端验证新端口与密钥登录完全正常，防止配置失误锁死服务器。

以下示例统一使用：本地私钥 `~/.ssh/vps_key`、登录用户 `johan`、服务器 IP `1.2.3.4`、新端口 `2222`。

## 1. 本地生成密钥并上传公钥

生成密钥对：

```sh
ssh-keygen -t ed25519 -f ~/.ssh/vps_key
```

使用密码将公钥上传到服务器（默认 22 端口）：

```sh
ssh-copy-id -i ~/.ssh/vps_key.pub -p 22 johan@1.2.3.4
```

若本地没有 `ssh-copy-id`，可手动写入：

```sh
cat ~/.ssh/vps_key.pub | ssh -p 22 johan@1.2.3.4 \
  "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

先测试密钥能否正常登录，登录成功后**留着这个会话继续下面的操作**：

```sh
ssh -i ~/.ssh/vps_key -p 22 johan@1.2.3.4
```

## 2. 先放行新端口

在修改 SSH 端口前，先放行防火墙，否则重启服务后会直接失联：

1.  **云厂商控制台**：在安全组 / 防火墙规则中放行 `TCP 2222`。
2.  **服务器本机防火墙**（若启用了 `ufw`）：

```sh
sudo ufw allow 2222/tcp
```

## 3. 修改 sshd 配置

现代发行版（Ubuntu / Debian / Arch / Rocky 等）普遍通过 `Include /etc/ssh/sshd_config.d/*.conf` 加载子配置，且 OpenSSH 采用**首次匹配生效**原则（例如云镜像自带的 `50-cloud-init.conf` 会覆盖主文件后面的同名项）。

新建高优先级配置文件 `/etc/ssh/sshd_config.d/00-hardening.conf`（若系统无该目录，则直接修改 `/etc/ssh/sshd_config`）：

```ssh
Port 2222

PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no

# 确认普通用户已具备 sudo 权限且密钥登录正常后再设为 no；
# 若仍需 root 通过密钥登录，改为 prohibit-password
PermitRootLogin no
```

重启前必须校验语法，并确认最终生效值没有被其他文件覆盖：

```sh
sudo sshd -t
sudo sshd -T | grep -E '^(port|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin) '
```

## 4. 重载 SSH 服务

已建立的当前 SSH 会话不会断开：

```sh
# Arch / RHEL / Rocky 等
sudo systemctl restart sshd

# Debian / Ubuntu（服务名为 ssh）
sudo systemctl restart ssh
```

> Ubuntu 22.10+（含 24.04）默认启用 systemd `ssh.socket` 接管端口监听，修改 `Port` 后还需执行：
>
> ```sh
> sudo systemctl daemon-reload
> sudo systemctl restart ssh.socket
> ```
>
> 可用 `sudo ss -tlnp | grep 2222` 确认新端口已处于监听状态。

## 5. 本地配置与新终端验证

编辑本地 `~/.ssh/config`：

```ssh
Host my-vps
    HostName 1.2.3.4
    Port 2222
    User johan
    IdentityFile ~/.ssh/vps_key
```

**不要关闭原终端**，新开一个本地终端做双向验证：

```sh
# 1. 验证密钥在新端口可正常登录
ssh my-vps

# 2. 验证密码登录确实已被拒绝（预期直接报错 Permission denied (publickey)，不弹密码提示）
ssh -o PubkeyAuthentication=no my-vps
```

两项都符合预期后，即可关闭原终端，并按需在防火墙和云安全组中移除旧的 `22` 端口放行规则。

## 6. 锁死后的恢复方法

若因端口未放行或配置有误无法连接，通过云厂商控制台的 **VNC / 网页救援终端**（如 AWS EC2 Serial Console、阿里云 VNC）登录服务器，修正配置或防火墙规则后重启 `sshd` 即可。
