![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.8 是一次修复更新，修了文件管理、插件升级、保存提示等 7 处问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复节点在线、只是节点上某一步操作卡住时，文件管理提示成「节点可能断网了」
- fix: 修复节点连上了但文件管理一直打不开时，页面一直等、没有提示
- fix: 修复登录刚好过期的一瞬间，文件管理的操作可能落到另一台节点上
- fix: 修复用 PostgreSQL 时连接正好在保存那一刻断开，被说成「保存失败」
- fix: 修复插件上一次升级没成功时再上传一个包，会把还能用的旧版本删掉
- fix: 修复插件升级时数据库暂时连不上，被当成新版本有问题而退回旧版本
- fix: 修复插件装上后没有启动成功，页面仍提示「已安装」

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
