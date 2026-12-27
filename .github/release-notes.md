![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.10 换了 Telegram 通知的样子，服务器列表能看到 IPv6，还修了误报离线等 7 处问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- feat: Telegram 通知列出节点的配置、IP 和流量限额，并带上打开面板的按钮
- feat: 服务器列表显示 IPv6 地址
- feat: 校准过流量再改「统计方向」时，提醒旧数不会重算
- fix: 修复先添加、过几分钟才装探针的节点误报「离线」又「恢复在线」
- fix: 修复编辑服务器一保存，自动识别的 IPv6 和系统类型就丢了
- fix: 修复手填的 IPv6 被换成探针上报的地址
- fix: 修复没设分享封面时，把网址发到 Telegram 没有卡片
- fix: 修复发到群里的「发现新服务器」「主机地址已自动更新」露出节点 IP
- fix: 修复被人控制的节点能在上报的 IP、主机名里夹带别的文字
- fix: 修复节点来回换地址时通知刷屏，掉线提醒被挤到后面

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
