![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.9 是一次修复更新，修了通知先后、插件自动恢复、文件管理等 8 处问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复免打扰、静默结束后补发的通知，可能排在同一台节点的新通知后面
- fix: 修复限速排队满一小时后，积压的通知不管限速一起发出去
- fix: 修复补发的通知还没发完时重启面板，剩下的会被丢掉
- fix: 修复同一秒产生的两条通知，重启面板后重发时先后可能反过来
- fix: 修复一次积压超过 500 条通知时，后面的发不出去、顺序不对
- fix: 修复数据库断开几分钟以后，插件不会自己重新启动
- fix: 修复节点的硬盘卡住时，文件管理要等很久才提示
- fix: 修复数据库读不到时，插件页把「开发者模式」显示成关着

12 月 27 日之前装的 0.1.8 没有当天补上的 6 处修复，更新到这一版就都有了。

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
