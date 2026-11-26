---
title: "把一台老服务器配成 agent server：从密钥登录到镜像加速的完整步骤"
date: 2026-11-26
category: 编程
excerpt: "一台 4 核 8G 的老服务器，先看清它适合干什么，再按密钥登录、扩磁盘、装运行时、测速换镜像、安全加固的顺序配好，每一步都带验证方法。"
minutes: "约 7 分钟"
---

今天把一台远程服务器从零配成了 agent server。这台机器配置不新：4 核老 Xeon、8GB 内存、没有 GPU、50G 磁盘，系统是 Ubuntu 24.04。配之前先想清楚它适合干什么，配的时候每一步都验证，顺序对了就不返工。把完整步骤记下来，照着做就能复现。

## 一、先看清机器，再决定它干什么

拿到一台服务器，先别急着装东西，先看四件事：CPU 和内存、磁盘分了多少、系统里已经有什么、出网速度怎么样。

```bash
lscpu | head -20        # CPU
free -h                 # 内存
df -h /                 # 根分区实际可用空间
lsb_release -a          # 系统版本
```

我这台看完的结论是：

- **适合跑"调云端 API 的 agent"**：agent 服务本身是 I/O 密集型，活儿主要是发请求、等模型返回，老 CPU 完全够用；实测调云端模型 API 的延迟只有 0.17 秒，很快。
- **不适合本地推理重活**：没有 GPU，YOLO、OCR 这类本地推理只会更慢，不要往这台机器上放。
- **磁盘有个坑**：50G 磁盘只分了 23.5G 给根分区，剩下约 23G 还空在卷组里没用——这一步不处理，后面装 Docker 镜像迟早爆盘。

> 服务器配置的第一步不是安装，是判断：这台机器适合跑什么、不适合跑什么，先定下来，后面的每一步才有依据。

## 二、SSH 密钥登录：先通密钥，再谈安全

公网服务器的第一件事是把登录方式换成密钥。原理只有一句：**公钥放服务器、私钥留本机**。

服务器端，把你的公钥追加到 `~/.ssh/authorized_keys`，并把权限收紧：

```bash
mkdir -p ~/.ssh
echo '<你的公钥>' >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

本机端（Windows PowerShell）生成一对密钥，再把公钥传上去：

```powershell
ssh-keygen -t ed25519
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p <SSH端口> <用户名>@<服务器IP> "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**这里有个坑我踩了**：PowerShell 的 `type` 管道会给公钥行首加上 BOM 标记、行尾带上 Windows 的 CRLF 换行，服务器解析不了这一行，就当这把钥匙不存在，登录时退回让你输密码。排查方法是在服务器上看一眼：

```bash
cat -A ~/.ssh/authorized_keys   # 行首有异常字符、行尾有 ^M，就是被弄坏了
```

修法是把那一行删掉重加，换行用 LF。修好之后验证：在服务器上看登录日志，确认出现的是密钥登录记录，而不是密码登录。

日常用 Xshell 的话，配置在「用户身份验证」里：方法选 Public Key，点中这一行后点「设置」，导入的是**私钥文件**（没有 `.pub` 后缀那个，别选错成公钥）。

最后在本机 `~/.ssh/config` 里给服务器起个别名，以后一条命令直达：

```
Host agent-server
    HostName <服务器IP>
    Port <SSH端口>
    User <用户名>
```

之后 `ssh agent-server` 就能免密登录。

## 三、扩磁盘：把没分出去的空间拿回来

根分区是 LVM 逻辑卷的话，扩容就两条命令（需要 sudo）：

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h /    # 验证：应该从 23G 变成约 47G
```

先 `df -h` 看清卷名再动手，卷名写错命令会直接报错，不会误伤。扩完立刻用 `df -h /` 验证数字变了，再继续下一步。

## 四、时区和运行时：一次装齐，逐个验证

时区先改成本地时区，不然日志时间对不上、定时任务也容易错位：

```bash
sudo timedatectl set-timezone Asia/Shanghai
timedatectl    # 验证时区已生效
```

运行时按 agent server 的需要装三样：Node.js（跑 dsh、MCP 这类工具）、Docker（托管服务）、Miniconda（Python 项目统一走 conda 环境管理）。装完逐个验证版本号，不要只看"安装成功"：

```bash
node -v && npm -v
docker --version && docker compose version
conda --version
docker run --rm hello-world    # 真的拉一次镜像跑起来，才算 Docker 通了
```

我这台装完是 Node v22、Docker 29 + Compose v5、Miniconda（conda 26）。版本号对上、`hello-world` 能跑，这一步才算过。

## 五、测速再换镜像：慢的才换，不盲目全换

国内服务器装包慢是常态，但换镜像之前先测速，知道哪条线慢，再对症换：

- PyPI 直连：477 B/s，基本没法用 → **必须换**
- Ubuntu 官方源：143 KB/s，偏慢 → **换**
- npm：2.2 MB/s，正常 → **不动**
- 云端模型 API：0.17 秒 → **不动**

换的都是清华镜像：pip、conda、apt 三处（apt 改之前先把原配置备份一份）；Docker Hub 直连超时，配了国内镜像加速，`hello-world` 拉取成功就是验证。换完拿一个真包实测：`pip install httpx` 5.8 秒装完，速度问题解决。

> 换镜像的原则是先测速、后动手：直连够快的源不要动，动之前先备份原配置，换完用真实安装验证。

## 六、安全加固：顺序比动作重要

公网机器的安全加固，顺序错了会把自己锁在门外。我的顺序是：

1. **先确认密钥能登录**（第二步已经验证过日志里是密钥登录）。
2. **再关密码登录**：改 SSH 配置禁用密码认证，重启 SSH 后立刻验证两件事——密钥登录正常、密码登录被直接拒绝。公网 SSH 最常见的攻击就是密码爆破，关掉之后这条路彻底堵死，进来只能靠私钥。
3. **装 fail2ban**：防 SSH 爆破，失败次数多了自动封 IP。
4. **开防火墙（ufw）**：只放行 SSH 端口和业务真正需要的端口，其余全关。

还有两个提醒：

- **私钥备份一份到别处**。密码登录关了之后，私钥就是唯一的钥匙，本机硬盘坏了、密钥丢了，就只能走服务商控制台进去了。
- **免密 sudo 是个取舍，不是默认推荐**。我为了让 AI 助手能直接管理这台机器，给自己的账号开了免密 sudo（`/etc/sudoers.d/` 下单独一个文件，权限 440，用 `sudo -n true && echo OK` 验证）。但要清楚代价：公网机器上，这个账号一旦被攻破就是 root。只在你明确需要自动化管理、且登录面已经收干净（密钥登录 + fail2ban + 防火墙）时才考虑。

## 七、配完的状态清单

全部做完之后，这台机器的状态是：

- SSH 密钥登录（本机和 AI 助手都能免密进），密码登录已关
- 磁盘 47G（剩 36G），时区 Asia/Shanghai
- Node 22、Docker + Compose、Miniconda 就绪，国内镜像配齐
- fail2ban + 防火墙开着

还没部署任何服务——环境先待命。下一步往上放什么（ESP32 agent 服务正好需要一个有公网 IP 的宿主机，这台就合适），想好了再部署，服务用 Docker Compose 或 systemd 托管、开机自启。

---

**收尾一句话：配服务器的顺序是先判断、再登录、再扩容装环境、再测速换镜像、最后才安全加固——每一步都验证过再走下一步，机器配完就是能直接干活的状态。**
