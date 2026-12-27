![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.8 是一次修复更新，修了文件管理、插件升级、保存提示等 13 处问题（其中 6 处是 12 月 27 日补上的，见下面）。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复节点在线、只是节点上某一步操作卡住时，文件管理提示成「节点可能断网了」
- fix: 修复节点连上了但文件管理一直打不开时，页面一直等、没有提示
- fix: 修复登录刚好过期的一瞬间，文件管理的操作可能落到另一台节点上
- fix: 修复用 PostgreSQL 时连接正好在保存那一刻断开，被说成「保存失败」
- fix: 修复插件上一次升级没成功时再上传一个包，会把还能用的旧版本删掉
- fix: 修复插件升级时数据库暂时连不上，被当成新版本有问题而退回旧版本
- fix: 修复插件装上后没有启动成功，页面仍提示「已安装」

**12 月 27 日补充**：这一天重新发布了 0.1.8，版本号没变，多了下面 6 处修复。在这之前装的 0.1.8 不带这 6 处，下个版本会一起带上。

- fix: 修复操作记录写不进去时，仍然显示、导出节点保存的 SSH 密码
- fix: 修复用 PostgreSQL 时连接正好在保存那一刻断开，存设置、改节点、删节点不会自己再存一遍
- fix: 修复下载「保护副本」没有记进操作记录
- fix: 修复下载不存在的备份也会记成「下载过」并发出通知
- fix: 修复很多节点同时离线又恢复、对方限速时，同一台节点的「恢复」通知可能比「离线」先到
- fix: 修复主题包里的文件名带控制字符时没有被拒绝

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
