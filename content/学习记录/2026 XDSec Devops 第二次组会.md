---
created: 2026-11-25
---
上次课林林已经讲了[域名解析、服务器和基本的前后端知识](https://www.xiaozonglin.cn/blog/devops-group-meeting-one/)了，这些模糊来说都是应用层的东西，这次我们讲讲其基础——Linux运维的基本知识（~~内容和林林的在 MoeCTF 2026 写的运维入门指北有很大重合~~）。

咱们本次组会要实现的任务就是：自己租一台服务器，配置用户和开发环境，最后尝试跑 frps 这个端口映射服务。

参考：[Linux 101](https://101.lug.ustc.edu.cn/)

## 购买与配置服务器

首先我们需要有一台服务器，我们可以使用阿里云的[学生计划（云工开物优惠）](https://university.aliyun.com/)，在获取完 300 元优惠卷之后去[购买页面](https://university.aliyun.com/buycenter/?spm=5176.28623341)买下一台 2 核 2 G 的机器的一年即可，我看只有这个机子是在一年 300 元以内，其出网按使用流量计费，不过剩余的代金卷在轻量使用的情况下足够一年消耗了。

![alt text](attachments/image.png)

如果上次组会已经购买过服务器的话，可以直接使用。以下以我的服务器为例，系统为 Ubuntu 24.04，同样你也可以选择其他发行版。

进入[服务器管理后台](https://ecs.console.aliyun.com/server) 后，我们点击重置密码，为 root 用户选择一个你喜欢的密码，然后我们记住公网 IP 即可使用 ssh 登录了。

![alt text](attachments/image-1.png)

第一次连接一个服务器的时候会打印该服务器的指纹信息，并询问你是否要继续连接，这是为了防止中间人攻击，我们输入 `yes` 即可。

然后我们输入自己的密码，注意密码不会显示在屏幕上，输入完毕后按回车即可。

## 用户配置

进入系统后，我们首先需要配置一个普通用户，因为 root 用户权限太高，所以一般不推荐使用 root 用户登录，而是使用普通用户登录，然后通过 sudo 来执行需要 root 权限的命令。这也是“最小权限原则”的一种体现。

我们使用 `adduser` 命令（Debian 系发行版特有命令）来添加一个新用户，这里我添加了一个名为 `zero6six` 的用户，然后输入两次密码，密码不会显示在屏幕上，输入完毕后按回车即可。

![alt text](attachments/image-2.png)

然后我们使用 `visudo` 命令来用 vim 查看 sudo 配置文件，确定拥有 sudo 权限的用户组名。

![alt text](attachments/image-3.png)

可以看见本台机子上的有 admin 和 sudo 两个组，这两个组的权限是完全等价的，然后现在我们更惯用 sudo 组，因为从组名就可以看出其权限。

使用 `usermod -aG sudo zero6six` 命令将用户添加到 sudo 组中。

然后我们就可以用 `exit` 退出 ssh，并使用 `ssh zero6six@公网IP` 来登录到服务器了。

此后我们就可以使用 `sudo` 来执行需要 root 权限的命令了，这时我们输的密码是当前用户的密码，而不是 root 用户的密码，需要注意。

如果不想输密码，可以用 visudo 在 `/etc/sudoers` 这个配置文件中添加如下配置，但是这样相当于跳过了 sudo 对于密码的验证，此时权限等同于 sudo 用户，因此严禁在生产环境中这么做：

```text
# 允许 username 用户：免密以任意用户/任意组身份执行任意命令
username ALL=(ALL) NOPASSWD: ALL

# 允许 sudo 用户组：免密以任意用户/任意组身份执行任意命令
%sudo   ALL=(ALL:ALL) NOPASSWD: ALL
```

另外，推荐使用 `visudo` 命令而非直接编辑这个文件，因为直接编辑这个文件可能会出现语法错误，把自己锁在外面，而 `visudo` 命令会自动检查语法错误。

## SSH 密钥登录

在实际环境中，使用密钥进行 SSH 远程登录是比使用密码登录更为推荐的方式（这并不影响你登录之后 sudo 仍需使用密码，除非进行前述免密配置），因为密码登录容易被暴力破解，而密钥登录则没有这个问题。

首先我们需要生成一对密钥，在你的电脑本地使用 `ssh-keygen` 命令（这个命令由 OpenSSH 提供，Win11 自带，如果你使用的是过于老旧的 Windows 或精简版可能需要安装）。

这个命令接收的主要参数有：
- `-f`：指定生成的密钥文件路径
- `-t`：指定生成的密钥类型，推荐显式指定，不同版本默认值不同，可选 `rsa`、`dsa`、`ecdsa`、`ed25519` 等。
    - 注意：推荐使用 `ed25519` 作为参数，因为这种基于椭圆曲线密码学相较于 rsa 在同等密钥长度下的安全性更好。
- `-C`：指定密钥的注释

在一路回车的情况下，它会在 `~/.ssh` 目录下生成一对密钥，私钥文件名为 `id_ed25519`，公钥文件名为 `id_25519.pub`。

![alt text](attachments/image-4.png)

而我的这个例子中，它在 workdir 目录生成了名为 test 的一组密钥，且 `passpharse` 为空（这个字段打密码也不显示，我这里没填，后述）。

由于密码学中我们一般使用公钥加密，私钥解密，因此我们需要将公钥上传到服务器上。

我们可以使用 `ssh-copy-id -i <公钥文件> 用户名@主机` 命令将公钥上传到服务器上，但也可以手动操作，比如我的环境中就没有这个命令。

手动操作时，我们要将公钥的内容追加进 `~/.ssh/authorized_keys` 文件中，如果这个文件不存在，则创建一个。

为什么是这个目录呢？原因是登录显然是在用户级别进行的，而密钥-用户显然是多对一的关系，即说一个用户可以有多个密钥，而一个密钥只能属于一个用户，因此我们需要在用户级别进行配置。

我们需要执行如下命令

```bash
# 如果 ~/.ssh 目录不存在，先创建
mkdir -p ~/.ssh
chmod 700 ~/.ssh # 所有者可读可写可执行，其他人无权限

# 将公钥（id_rsa.pub 的内容）追加到 authorized_keys

# 若在连接 ssh 前使用了 scp id_25519.pub username@公网IP:~/id_25519.pub 命令上传文件
cat id_25519.pub >> ~/.ssh/authorized_keys
# 或者使用 echo 加重定向追加
echo "ssh-ed25519 AAAAC3Nza..." >> ~/.ssh/authorized_keys


# 设置正确权限（非常重要，否则 SSH 会拒绝使用）
chmod 600 ~/.ssh/authorized_keys       # 所有者可读可写，其他人无权限



# 当上述命令不是以你要登录的用户执行时
sudo chown -R username:username /home/username/.ssh      # 将所有者设置为 username，这里需要替换为你要登录的用户
```

这样我们就完成了服务器上密钥的配置，然后我们进行本地密钥的配置。

当我们使用默认的私钥名，例如 `id_ed25519` 时，我们在 ssh 登录时会自动尝试使用密钥登录，但在不使用时（例如需要区分哪个密钥是哪个服务器的）时，我们需要修改 `~/.ssh/config` 文件。

这个文件默认是不存在的，我们需要手动创建，然后示例配置如下：

```text
Host vps
    HostName 47.103.83.153
    User zero6six
    Port 22
    IdentityFile ~/.ssh/test # 我手动移动了私钥文件，因此这里需要修改
    # IdentitiesOnly yes     # 限制只使用 IdentityFile 指定的私钥，而不尝试其他默认私钥，可不加这一行
    # 但推荐加上，因为某些服务器会限制你尝试的次数

Host vps2
    HostName 47.76.54.108
    User zero6six
    Port 29079
    # 不加 IdentityFile 这个参数的话也会使用默认的私钥文件，如果还不行就会提示你输入密码
```

这样我们就可以使用 `ssh vps` 来登录到服务器了，而 `vps2` 则是另一个示例。

如无配置错误，此时已经能直接连上且不需要密码了。如果还需要密码，则可能是以下三种情况：
1. 服务器/本地配置错误，检查 `~/.ssh/config` 和 `~/.ssh/authorized_keys` 文件
2. 生成密钥时使用了 `passpharse`，这时我们登录时需要输入其作为密码
    - 提示：`Enter passpharse for key 'C:\Users\用户名/.ssh/xxx'`
    - 解决：使用 `ssh-keygen -p` 命令来修改 `passpharse`，如果忘记了 `passpharse`，则只能重新生成密钥对
    - 注意：`passpharse` 和用户密码是两个不同的东西，前者是密钥的密码，后者是用户的密码，可以相同也可以不同。
3. 服务器的 `sshd` 配置文件 `/etc/ssh/sshd_config` 中禁用了密钥登录，这时我们需要修改这个文件，并重启 `sshd` 服务。

即使能成功连上，我们也应该看下 `/etc/ssh/sshd_config`，了解它的一些信息。

主要注意以下配置：

```text
# 监听地址相关设置，缺省值为 0.0.0.0，即监听所有地址，端口 22
#Port 22
#AddressFamily any 
#ListenAddress 0.0.0.0
#ListenAddress ::


# 允许 root 用户登录，新版缺省值为 prohibit-password
# 本机默认为 yes，我们最好改为 no 或 prohibit-password，后者的意思是 root 用户仅能以密钥方式登录
PermitRootLogin yes

# 允许密码登录，缺省值为 yes，我们最好改为 no
PasswordAuthentication yes

# 允许密钥登录，缺省值为 yes，我们可以不加这一行
#PubkeyAuthentication yes
```

改完之后我们可以用以下命令检查配置是否错误，同时查看 ssh 配置文件实际使用的这几个值：

```bash
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|pubkeyauthentication"
```

但这个输出只是当前配置文件计算出的最终生效的配置，但还未被应用。

我们需要重启 sshd 服务才能使配置生效：

```bash
sudo systemctl status ssh # 看下运行情况
sudo systemctl restart ssh
```

注意：Debian 系中 sshd 进程对应的服务名叫 ssh，而其他发行版可能叫 sshd，根据实际情况确认。

![alt text](attachments/image-5.png)

可以看到这样密码登录就进不去了，但密钥登录还是可以的。

## 开发环境配置

首先鉴于中国大陆的网络环境，我在这里推荐一个换源工具，名为 [chsrc](https://chsrc.run/)。

使用 `curl https://chsrc.run/posix | sudo bash` 命令即可安装，其会自动安装到用户的 PATH 下，并设置为可执行。

你可以通过 `echo $PATH` 来查看 PATH 这个环境变量，即目前有哪些目录是系统在执行命令时会搜索的

```bash
which chsrc # 查看一个命令的路径
/usr/local/bin/chsrc # /usr/local 存放系统管理员手动安装、非系统包管理器管理的软件，并且通常对所有用户可用，可以看出这个安装脚本的实现是比较优雅的

chsrc h # 查看帮助
chsrc l # 查看可换源对象
chsrc g ubuntu # 查看 ubuntu 当前源
# 我的显示已经是阿里云了，基本不用动速度就很快
```

### python

```bash
$ python --version
Command 'python' not found, did you mean:
  command 'python3' from deb python3
  command 'python' from deb python-is-python3
$ python3 --version
Python 3.12.3

$ sudo apt update
# 更新一下软件包索引
$ sudo apt install python-is-python3
# 使 python 命令默认指向 python3
# 安装软件包一般要 sudo
```

我们执行以上命令，可以看到有 Python。但是我们并不推荐使用系统自带的 Python 和 pip 进行管理，为什么呢？

这是因为系统自带的 Python 和 pip 是给自带的软件包等系统工具用的，而我们的开发环境给的是用户自己用的，如果修改前者，可能导致系统工具无法正常使用。

因此我们推荐使用 `uv` 来管理 Python 环境，我们以使用 uv 安装 python 3.14 并创建一个用户的、自动激活的全局虚拟环境为例，其使用方法如下：

```bash
$ curl -LsSf https://astral.sh/uv/install.sh | sh # 使用官方脚本进行安装
downloading uv 0.13.10 x86_64-unknown-linux-gnu
installing to /home/zero6six/.local/bin
  uv
  uvx
everything installed!

To add $HOME/.local/bin to your PATH, either restart your shell or run:

    source $HOME/.local/bin/env (sh, bash, zsh)
    source $HOME/.local/bin/env.fish (fish)

# 我们查看 .bashrc，发现已经自动设置好了环境变量（最后有一句 `. "$HOME/.local/bin/env"`）
source .bashrc # 使设置生效
uv python list
chsrc g uv # 显示未找到配置
chsrc s uv # 直接测速并设置

uv python install 3.14

uv venv --python 3.14 ~/.uv-global-venv # 创建一个全局虚拟环境
uv pip install --python ~/.uv-global-venv/bin/python pip setuptools wheel # 给这个虚拟环境里的 python 安装 pip 和 setuptools

echo "export VIRTUAL_ENV_DISABLE_PROMPT=dummy" >> .bashrc      # 阻止自动激活后显示 (venv) 的提示
echo 'source "$HOME/.uv-global-venv/bin/activate"' >> .bashrc  # 添加自动激活的脚本

source .bashrc # 使设置生效
```

![alt text](attachments/image-6.png)

可以看到这样之后我们就可以像 windows 一样使用 python 了，并且使用 `pip` 安装的包会自动安装到虚拟环境中，不会影响系统包。

不过实际生产环境中，更推荐项目级 uv venv / uv run，全局自动激活容易让所有 shell 都进同一个 venv，隔离性较差。

## 终端复用

我们在使用 Linux 的时候会遇到这样的问题：怎么让一个程序在后台运行，甚至在退出 SSH 连接之后还能运行？

### Linux 原生方法：作业控制与 nohup

#### 1. 作业（job）是什么

在终端里敲下的每一条命令，shell 都会把它登记成一个"作业"，并给它一个编号：`%1`、`%2`……这个编号只属于当前这个 shell，退出 shell 失效。

同一个终端上，同一时刻只有一个作业是前台的，其余的在后台。

后台的 job 的输出流和错误流都是终端，输入流也是终端，但是它如果试图从终端读取数据，内核会向后台进程发送 SIGTTIN​ 信号。（该信号的默认行为是暂停进程）

因此如果后台进程需要从终端读取数据，必须先把它调到前台，或者重定向输入流。

然后对于任务有如下常见操作：

```bash
cmd &        # 放到后台启动，立刻拿回提示符
jobs         # 看当前 shell 有哪些作业（jobs -l 带 PID）
fg %1        # 把 1 号作业拉回前台
bg %1        # 让被暂停的作业在后台继续跑
kill %1      # 按作业号结束它（注意别写成 kill 1，那是 PID 1）
```

按 `Ctrl+Z` 会把前台作业暂停，之后靠 `fg` / `bg` 唤醒

这也是为什么有时候新手会想在编辑器里按 `Ctrl+Z` 撤销，结果一按编辑器没了，还弹了条提示。这时候 `fg` 把编辑器移回前台即可。

#### 2. 为什么一断开 SSH，进程就死了

因为断开时有一串信号的默认动作就是终止进程，被打中的进程就死了：
- 终端挂断时，内核给登录 shell 发 `SIGHUP`；
- shell 收到 / 退出时，再给自己的所有作业转发 `SIGHUP`。

而 `SIGHUP` 的默认动作是终止。除此之外，程序原来的输入输出还连着那个已经消失的终端，再去读写只会拿到 `EIO` 错误。

所以想让程序活下来只有两条路：让它收不到这个信号，或者让它的终端不是连着 SSH 的那个。后者是 `screen` / `tmux` 等终端复用器的思路，前者就是 `nohup`。

#### 3. 为什么 `nohup cmd &` 就能一直在后台跑

`nohup` 全称 "no hang up"，除了忽略 `SIGHUP`，它还顺手帮你收拾了输出。如果一个命令默认的输入/输出/错误流是终端，那么它会：
- 输入流连接至 `/dev/null`
- 输出流追加至 `nohup.out`（当前目录不可写时退到 `~`）。
- 错误流追加至输出流。

所以组合的效果是：进程不占终端（`&`）+ 不怕挂断信号（`nohup`）。

#### 4. 怎么手动重定向

每个进程一启动就自带三个文件描述符：`0` 标准输入、`1` 标准输出、`2` 标准错误。重定向就是 shell 在启动程序前把这些 fd 改指向别处：

```bash
cmd > out.log              # stdout 覆盖写入文件（>> 是追加）
cmd 2> err.log             # stderr 单独进文件
cmd > out.log 2>&1         # stdout 和 stderr 都进同一个文件（最常用）
cmd > /dev/null 2>&1       # 全都丢掉
cmd < input.txt            # stdin 从文件读
```

### 较老的方法：screen

screen 是一个终端复用器，它允许用户在一个终端上开启多个会话，每个会话都有自己的命令行环境，用户可以在不同的会话之间切换，所以叫“终端复用”器。

screen 在我的 vps 上默认安装，如果没有安装，可以使用 `sudo apt install screen` 进行安装。

screen 的使用方法如下：

```bash
screen -list       # 查看当前所有 screen 会话
screen -S 会话名   # 新建一个 screen 会话，并命名为会话名
screen -r 会话名   # 恢复一个 screen 会话
```

在新会话中，按 `Ctrl+A` 然后按 `D` 可以断开会话，原有会话中的程序继续运行。

![alt text](attachments/recording3.gif)

演示用的极简 python 秒表：

```python
from time import time, sleep
s = time()
while 1:
    print(f"\r{time() - s:.2f}s", end='', flush=1)
    sleep(.01)
```

### 现代的方法：tmux

tmux 是一个更强大的终端复用器，它支持更多的功能，例如窗口分割、会话共享等。

tmux 在我的 vps 上也默认安装了，如果没有安装，可以使用 `sudo apt install tmux` 进行安装。

B 站上有一个关于 tmux 的视频可以参考：[链接](https://www.bilibili.com/video/BV1Pnche9EwY)，类似的视频还有很多。

省流：
- `tmux`：新建一个 tmux 会话
- `tmux ls`：查看所有 tmux 会话
- `tmux a -t 会话名`：恢复一个 tmux 会话
- `tmux kill-session -t 会话名`：杀死一个 tmux 会话

- `Ctrl+b d`：断开当前 tmux 会话

- `Ctrl+b %`：左右分割窗口
- `Ctrl+b "`：上下分割窗口
- `Ctrl+b 方向键`：切换窗口
- `Ctrl+b c`：新建 window，在左下角显示
- `Ctrl+b 0`：切换到第 0 个 window

在 `~/.tmux.conf` 中可以配置 tmux 的行为，例如：

```text
set -g mouse on # 开启鼠标支持，允许鼠标点击切换焦点及改变窗口大小
```

![alt text](attachments/image-7.png)

## 持久化服务

对应 Linux 101 的服务这一节：[链接](https://101.lug.ustc.edu.cn/Ch04/#service)

目前绝大多数 Linux 发行版的 init 方案都是 systemd，其管理系统服务的命令是 systemctl。

systemd 的服务分为两种：
- 用户服务，跟这个用户的登录会话绑定，生命周期一般是登录会话的持续时间。配置文件为：`~/.config/systemd/user/xxx.service`
- 系统服务。配置文件为：`/etc/systemd/system/xxx.service`，root 所有者，默认 644 权限即可。
    - 这个服务文件的所有者是 root 并不影响其以用户身份执行特定命令

以跑 frps 端口映射服务为例（配置下面另述），先 `sudo vim /etc/systemd/system/frp.service`：

```bash
[Unit]
Description=frp server        # 服务的简要描述
After=network-online.target   # 服务启动的依赖，网络在线之后启动
Wants=network-online.target

[Service]
Type=simple  # 简单服务，复杂的另说，一般用不到
User=frp     # 服务以哪个用户身份运行
Group=frp    # 服务的用户组
WorkingDirectory=/opt/frp     # 服务的工作目录
ExecStart=/opt/frp/frps -c /opt/frp/frps.toml  # 启动命令
Restart=on-failure            # 服务崩溃时重启
RestartSec=5s                 # 重启间隔
#StandardOutput=journal       # 这三个都可以不写，缺省值就是由 journal 统一管理日志
#StandardError=journal        
#StandardInput=null
#LimitNOFILE=65536            # 最多可以打开多少个文件描述符（网络套接字也算文件描述符），缺省值为 1024

[Install]
WantedBy=multi-user.target    # 依赖目标，这里指进入多用户模式后再启动该服务
```

去掉注释的版本：

```bash
[Unit]
Description=frp server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=frp
Group=frp
WorkingDirectory=/opt/frp
ExecStart=/opt/frp/frps -c /opt/frp/frps.toml
Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target
```

下面就以这个为例做一份示范，按照这份服务文件，我们先创建服务的工作目录并上传 frp，其中 frp 可由 [链接](https://github.com/fatedier/frp/releases/tag/v0.72.0) 获取：

```bash
scp -i ~/.ssh/test frp_0.72.0_linux_amd64.tar.gz zero6six@47.103.83.153:/tmp # 上传 frp

ssh vps
sudo mv /tmp/frp_0.72.0_linux_amd64.tar.gz /opt
cd /opt
sudo tar -zxvf frp_0.72.0_linux_amd64.tar.gz
sudo mv /opt/frp_0.72.0_linux_amd64 /opt/frp

sudo vim /opt/frp/frps.toml
```

```toml
# frps.toml —— 跑在有公网 IP 的服务器上

# frpc 来连的这个端口（frp 的控制/数据通道）
bindPort = 7000

# 鉴权：两端必须完全一致，否则日志里会一直刷 token 校验失败
auth.method = "token"
auth.token = "REPLACE_WITH_A_LONG_RANDOM_STRING"

# 只允许客户端申请这些端口，避免它随手占用服务器上别的服务
# 不写 allowPorts 相当于允许所有
allowPorts = [
  { single = 25565 },            # 例：Minecraft Java 版默认端口
  { start = 25566, end = 25570 } # 留给其他服务/第二个世界的余量
]

# 可选：web管理面板
# 通过阿里云的安全组进行管理，实际生产环境需要注意，不太推荐用 0.0.0.0 监听所有
webServer.addr = "0.0.0.0" 
webServer.port = 7500
webServer.user = "admin"
webServer.password = "REPLACE_WITH_A_STRONG_PASSWORD"

# 这部分不写就全部输出到默认输出，systemd 情况下默认 journal管
# 日志写到文件并按天保留
# log.to = "/var/log/frps.log"
# log.level = "info"
# log.maxDays = 7
```

然后是权限：

```bash
# 1. 创建无登录权限的系统用户
sudo useradd --system --no-create-home --shell /usr/sbin/nologin -U frp

# 2. 目录归属与权限
sudo chown -R root:root /opt/frp
sudo chmod 755 /opt/frp
# 这样只有 root 能写，其他用户可读/执行（进入目录）

# 3. 二进制文件权限
sudo chmod 755 /opt/frp/frps /opt/frp/frpc
# 所有人可执行，但只有 root 可改

# 4. 配置文件权限（关键！包含 token）
sudo chown frp:frp /opt/frp/frps.toml /opt/frp/frpc.toml
sudo chmod 600 /opt/frp/frps.toml /opt/frp/frpc.toml
# 仅 frp 用户可读写，其他用户无任何权限
```

最后启动进行验证

```bash
sudo systemctl daemon-reload
sudo systemctl enable frp     # 开机启动
sudo systemctl start  frp     # 启动服务

sudo systemctl status frp     # 看情况
sudo journalctl -u frp -f     # 看日志
sudo ss -lntp | grep 7000     # 看端口占用
```

![alt text](attachments/image-8.png)

然后我们就可以去阿里云调安全组，允许外部访问了：

![alt text](attachments/image-9.png)

然后这里提供一个用 vps 实现 Minecraft 端口映射的 frpc.toml，你可以选用这个进行实际测试：

```toml
# frpc.toml —— 跑在开 Minecraft 服务端的那台机器上

serverAddr = "47.103.83.153"   # 换成你的云服务器公网 IP
serverPort = 7000

auth.method = "token"
auth.token = "REPLACE_WITH_A_LONG_RANDOM_STRING"  # 与 frps 一致

[[proxies]]
name = "minecraft-java"
type = "tcp"
localIP = "127.0.0.1"
localPort = 25565    # Minecraft 服务端实际监听的端口（server.properties 里的 server-port）
remotePort = 25565   # 玩家在公网连的端口：公网IP:25565

# 想再转发一个 UDP 服务（比如基岩版 19132）就再加一段：
# [[proxies]]
# name = "minecraft-bedrock"
# type = "udp"
# localIP = "127.0.0.1"
# localPort = 19132
# remotePort = 19132
```

## 组会后任务

1. 通过 `systemd` 在自己的服务器上跑通 frps 服务。
2. 类似 python 开发环境搭建中的方法，使用 `nvm` 安装 `nodejs/npm`，并进一步安装 `pi-agent`。

## 补充知识

### Linux 文件权限

Linux 文件权限分为三类：读（r）、写（w）和执行（x），分别对应数字 4、2 和 1。

读，写很好理解，执行则需要区分两种情况：直接执行（`./test.sh`, `./program`, `./test.py`）和间接执行（`bash ./test.sh`, `python ./test.py`）。
- 前者对于脚本文件，会通过第一行 shebang（`#!/bin/bash`, `#!/usr/bin/env python3`）来调用解释器执行，但前提是脚本文件本身具有可执行权限。
- 后者则是直接调用解释器执行，只要求解释器文件（`/bin/bash`, `python`）本身需要具有可执行权限，脚本文件具有可读权限即可。

目录也被 Linux 算作文件，但是其权限语义很不一样：
- 目录的读权限表示可以查看目录下的文件名
- 写权限表示可以创建、删除、重命名目录下的文件
- 执行权限表示可以进入目录。

具体的可以看 [Linux101 上的这一节](https://101.lug.ustc.edu.cn/Ch05/#file-permission)。

然后权限可以表示为三个八进制数，每个八进制数表示一个用户组的权限，从左到右依次表示文件所有者、所属组和其他用户的权限。

例如：
- 权限 `644` 表示文件所有者有读和写权限（`0x110`），所属组和其他用户只有读权限（`0x100`）。
- 权限 `755` 表示文件所有者有读、写和执行权限（`7=0x111`），所属组和其他用户只有读和执行权限（`0x011`）。
- 默认创建的文件权限为 `644`，目录权限为 `755`。

文件权限可以通过 `chmod` 命令进行修改，例如：

```bash
chmod 755 filename
# 将文件 `filename` 的权限设置为 `755`。
chmod u+x filename
# 将文件 `filename` 的所有者权限设置为可执行。

chmod +x filename
# 很常见，一般外部传入的可执行文件下载之后我们执行这个给予权限
# 将文件 `filename` 的所有者、所属组和其他用户的权限设置为可执行。
```

然后关于目录权限，我们有一个可能会遇到的常见的，新手看来很诡异的问题：

```bash
cd xxx
# 没有权限！
sudo cd xxx
# sudo: cd: command not found
# sudo: "cd" is a shell built-in command, it cannot be run directly.
```

怎么提权了还进不去？其实这是由于 `cd` 是一个 shell 内置命令，而不是一个外部命令，因此 `sudo` 无法对其生效。

解决方法有两种，前面一种是最佳实践：
1. `ls -l` 检查权限，如果明确自己应该获取该目录权限，使用 `sudo chmod` 赋予适合的权限，更特殊的情况可能需要 `chown` 更改所有者甚至更改所属组。
2. 使用 `sudo -i` 切换到 root 用户，然后使用 `cd xxx` 进入目录。


### vim 的使用

vim 是一个文本编辑器，它有三种模式：命令模式、插入模式和可视模式。

在命令模式下，我们可以使用以下命令：
- `i`：进入插入模式，此时可以输入文本
- `:wq`：保存并退出
- `:q!`：强制退出，不保存修改
- `:q`：退出
- `:w`：保存

在插入模式下，我们可以使用以下命令：
- `ESC`：退出插入模式，回到命令模式

在可视模式下，我们可以使用以下命令：
- `v`：进入可视模式，此时可以选中文本
- `y`：复制选中的文本
- `p`：粘贴选中的文本
- `d`：删除选中的文本

### su/sudo 的使用

sudo 是一个命令，它允许用户以其他用户/用户组的身份执行命令，默认情况下，这个用户是 root 用户。

sudo 的使用方法如下：

```bash
sudo command
```

你可以用过以下命令查看你能使用的 sudo 命令：

```bash
sudo -l
```

你还可以使用以下命令以指定用户的身份启动默认的 shell，不加用户名时默认以 root 用户启动 shell：

```bash
sudo -i -u 用户名
```

su 是一个命令，它允许用户切换到其他用户，其较为底层，由 PAM（可插拔认证模块）提供，一般情况下不建议使用。

su 的使用方法如下：

```bash
su - 用户名
```