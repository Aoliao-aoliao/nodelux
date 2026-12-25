![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.4 是一次小更新，主要修复后台「在线状态」的显示问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.7，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复后台「在线状态」的时间和色块对不上
- fix: 修复手机上「在线状态」打开时停在最早的记录、时间写得太少、提示只露一半
- fix: 安装、更新碰到 GitHub 临时出错时自动再试
- build: 精简下载页，全部探针和签名合成一个压缩包 `nodelux-agents-0.1.4.tar.gz`；安装和更新用不到它，想自己验证签名时才需要

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
