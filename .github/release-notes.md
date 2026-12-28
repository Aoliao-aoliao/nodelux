![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.11 重新排了账单报告，能直接看到一年花多少钱，还修了断电时离线提醒偏晚等 10 处问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- feat: 账单报告加上每月平均和一年花费，按付款方式分开合计
- feat: 账单报告写明哪些节点没填到期时间
- fix: 修复续费日历只数 360 天，漏掉最后几天到期的年付节点
- fix: 修复按天数付费的节点，一年的花费少算 1.4% 左右
- fix: 修复首页「资产预览」的月均漏掉没填到期时间的节点
- fix: 修复自动续期记成失败以后，改了设置也不重新判断
- fix: 修复节点断电、断网时，离线提醒晚 90 秒左右
- fix: 修复手填的 IPv6 在网络断一下以后被换掉，通知里也没有用它
- fix: 修复节点详情里同一块硬盘的占用百分比不一样
- fix: 修复 DDNS 插件的通知发到群里露出节点 IP
- fix: 修复被人控制的节点能用假硬盘名刷屏，挡住别的通知
- fix: 修复手机上后台页面标题被挤掉

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
