<p align="center"><img src=".github/logo.png" width="80" alt="Nodelux"></p>

<h1 align="center">Nodelux · 服务器监控与运维面板</h1>

<p align="center">
实时监控服务器状态、网络质量与续费周期，异常及时告警。<br>
自部署，一条命令安装，全部功能免费，节点数不限，MIT 协议开源。
</p>

<p align="center">
<a href="https://www.cccw.xyz">官网</a> ·
<a href="https://docs.cccw.xyz">文档</a> ·
<a href="https://demo.cccw.xyz">在线演示</a> ·
<a href="https://www.cccw.xyz/features">全部功能</a>
</p>

<p align="center">作者：<a href="https://github.com/Aoliao-aoliao">草丛</a></p>

<p align="center"><a href="https://demo.cccw.xyz"><img src=".github/images/hero.webp" alt="Nodelux 首页，桌面和手机"></a></p>

## 安装

```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```

不用 Docker 时：

```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install-native.sh | bash
```

安装后进入后台即可接入节点，步骤见[快速开始](https://docs.cccw.xyz/quick-start)。日常用 `nlx` 命令管理：`nlx status`、`nlx logs`、`nlx update`、`nlx login`。

## 界面

| 网络质量 | 节点详情 |
|---|---|
| ![三网线路质量](.github/images/nq.webp) | ![单台节点详情](.github/images/node.webp) |
| **值守大屏** | **夜间与日间** |
| ![Orbit 三维地球大屏](.github/images/orbit.webp) | ![夜间与日间配色](.github/images/theme.webp) |

想直接上手看看，打开[在线演示](https://demo.cccw.xyz)，里面都是模拟数据。

## 功能

| 功能 | 说明 |
|---|---|
| 节点监控 | CPU、内存、磁盘、带宽实时刷新；卡片与列表视图，按地区、分组、标签筛选 |
| 值守大屏 | Orbit 三维地球大屏，正常、异常、离线一目了然，异常按严重程度实时排序 |
| 告警通知 | 资源、流量、TCPing、HTTP、MTR 路由变化与续费事件规则；Telegram、邮件、Webhook；短抖动抑制、静默时段、投递记录 |
| 网络质量 | 持续 TCPing 电信、联通、移动等目标，按小时记录延迟、丢包与抖动，晚高峰单独统计 |
| MTR 路由 | 定时逐跳检测，记录每一跳的延迟与归属网络，线路或运营商变化时告警 |
| IP 信息与流媒体解锁 | 出口 IP 的归属地、运营商，是不是机房或代理 IP；定时检测常见流媒体与 AI 平台可用性 |
| 资产与续费 | 价格、计费周期与到期日，本期费用与未来续费预计，到期前提醒 |
| 运维工具 | WebSSH、SFTP、SSH 脚本、节点自动发现与接入审核、探针批量升级；远程 MCP 可接入 AI 客户端 |
| 访问控制 | 公开、口令、私有三种访客模式；管理员两步验证与通行密钥；操作审计 |
| 插件与主题 | 官方插件（域名解析 DDNS、运行周报）；日间、夜间与跟随系统，自定义主题、Logo 与 CSS |

探针常驻内存约 20 MB、单核 CPU 约 0.2%；面板内存约 20–60 MB（2–200 台节点，不含系统）。数据保存在自己的服务器上，支持 SQLite 与 PostgreSQL。

## 探针安全

探针装在你的服务器上，所以 Nodelux 按一条原则设计：**面板只能关，不能开**。就算面板被攻破，没在面板里存过 SSH 登录的服务器，也不会被直接拿走控制权（有一种例外，见表格下面）。

| 面板被攻破后，攻击者想… | 结果 |
|---|---|
| 在你的服务器上运行命令 | 做不到：运行脚本默认关，要登录服务器执行 `sudo nlxa exec on` 才能打开 |
| 推一个带后门的「新版本」探针 | 做不到：探针升级前验官方签名，验不过就拒绝 |
| 把探针退回有漏洞的旧版本 | 做不到：探针拒绝降级 |
| 让探针在服务器上开端口 | 做不到：被动模式只能在节点上 `sudo nlxa mode passive <端口>` 切换 |
| 用 SSH 登录你的服务器 | 只有你在面板里保存过它的 SSH 密码或私钥时才可能；不保存就没有 |

**例外**：HTTP 监控可以向节点本机和内网的网址发请求。如果节点上有不设密码的管理接口（例如开了 2375 端口的 Docker），面板被攻破后，攻击者可能借它控制服务器。请给这类接口设密码，或者关掉。

详见文档[探针安全说明](https://docs.cccw.xyz/agent-allow-exec)。

### 官方签名

每个探针安装包都附带官方签名（同名 `.sig` 文件，Ed25519）。

官方公钥：

```
oaA7treK1forEroBngsB/JSAN3VY36Jcb0aL1qE7Qhc=
```

自己验证一个安装包（需要 OpenSSL 3，文件名按系统和架构换）：

```bash
F=nodelux-agent-linux-amd64   # $F 和 $F.sig 都在 Releases 的 nodelux-agents-版本号.tar.gz 里，也可以从你的面板下载
printf '%s\n' '-----BEGIN PUBLIC KEY-----' 'MCowBQYDK2VwAyEAoaA7treK1forEroBngsB/JSAN3VY36Jcb0aL1qE7Qhc=' '-----END PUBLIC KEY-----' > nodelux.pub
printf 'nodelux-agent-sig-v1\n%s\n%s' "$F" "$(sha256sum $F | cut -d' ' -f1)" > msg
base64 -d $F.sig > sig.bin
openssl pkeyutl -verify -pubin -inkey nodelux.pub -rawin -in msg -sigfile sig.bin
```

输出 `Signature Verified Successfully` 就是官方发布、没被改过的安装包。

## 从源码编译

需要 Go 1.26+（会自动使用 go.mod 里指定的带安全补丁的版本）、Node.js 20+；`make` 在 Linux / macOS 上执行（Windows 用 WSL 或直接 `docker build`）。

```bash
# 前端（前台、后台、Orbit 大屏），输出到 web/dist/_nlx/next/
cd frontend && npm ci && npm run build && cd ..

# 面板 + 各平台探针，输出到 bin/
make panel agents

# 或者直接打 Docker 镜像
docker build -t nodelux .
```

自己编的探针没有官方签名，官方面板推送升级时会拒绝它；自用不受影响。

| 目录 | 内容 |
|---|---|
| `cmd/panel`、`internal/panel` | 面板（Go） |
| `cmd/agent`、`internal/agent` | 探针（Go） |
| `frontend/` | 网页前端（React + Vite + Tailwind） |
| `web/` | 打包进面板的网页文件和模板 |
| `deploy/` | Docker Compose 示例 |

## 关于本仓库

- [Releases](https://github.com/Aoliao-aoliao/nodelux/releases) 发布 Nodelux 安装包（面板 + 各平台探针）。
- Docker 镜像：`ghcr.io/aoliao-aoliao/nodelux`（amd64、arm64）。
- 使用问题和建议请在 Issues 里反馈，也欢迎提交 Pull Request。
- 协议：[MIT](LICENSE)，© 2026 草丛（[Aoliao-aoliao](https://github.com/Aoliao-aoliao)）。

## English

Nodelux is a self-hosted server monitoring panel for people running many VPS and edge nodes. It covers real-time resource metrics, network quality (TCPing latency, jitter and packet loss to China Telecom, Unicom and Mobile), scheduled MTR route tracing with route-change alerts, IP ownership lookup and streaming unlock checks, Telegram / email / webhook alerts, WebSSH with SFTP, renewal tracking, plugins and themes. All features are free with no node limit, and the source code is released under the MIT license. Install with `curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash`. Website: https://www.cccw.xyz · Docs: https://docs.cccw.xyz
