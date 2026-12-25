![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.6 主要是安全修复，建议所有用户升级。
> 升级方法：在面板服务器上执行 `nlx update`，再到后台把探针升级到 0.3.8。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- feat: 被动模式的面板和探针先互相确认身份，之后的数据全部加密（探针 0.3.8 起）
- feat: 前台页脚默认显示作者，可以在后台关掉
- fix: 修复访客反复刷新能把网络质量页拖到打不开
- fix: 重装命令和 SSH 安装不再使用节点自己报的面板地址
- fix: 给某一台节点生成的安装命令，用一次就作废
- fix: 节点地址变了，保存的 SSH 密码不会发给认不出的机器
- fix: 收紧 Windows 系统级安装时程序目录的权限
- fix: 修复远程 MCP 还没批准的登记会被别人挤掉
- fix: 演示模式不再显示完整的分享码
- fix: 救援脚本碰到指向别处的数据库链接时停下，备份改放在安装目录
- fix: 修复前台页脚出现两个 Nodelux
- build: Docker 镜像更新系统组件，去掉用不到的 npm

升级后会看到的变化：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
