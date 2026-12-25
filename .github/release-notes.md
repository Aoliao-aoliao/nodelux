![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.5 是一次小更新，安装和更新更稳，并修复编辑监控时的一个问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.7，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复编辑一组监控没存上时，留下空分组或多余的请求头
- fix: 修复 GitHub 限制查询次数时，面板查不到新版本
- fix: 安装命令碰到网络临时出错时自动再试，脚本只下载到一半时不会执行
- fix: 直装版安装系统软件包失败时自动再试一次
- feat: 流媒体方案关着时，编辑页写明新加的节点也不会自动检测

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
