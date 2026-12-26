![Nodelux](https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/.github/images/hero.webp)

> v0.1.7 是一次修复更新，修了文件管理、插件升级、Windows 卸载等 10 处问题。
> 升级方法：在面板服务器上执行 `nlx update`。探针还是 0.3.8，不用升级。
> 从 0.1.2 或更早的版本升级，请先看 [v0.1.3 的更新说明](https://github.com/Aoliao-aoliao/nodelux/releases/tag/v0.1.3)。

- fix: 修复节点断网时，文件管理要等十几分钟才提示连不上
- fix: 修复 Windows 上换管理员卸载探针后，原来账号目录里的程序和配置还留着
- fix: 修复插件升级到一半重启面板或停用后，新版本启动不了却退不回旧版本
- fix: 修复双栈监控目标只去掉 IPv4 或 IPv6 一行时，另一行也被去掉
- fix: 修复改过探测间隔后，改之前那段曲线散成点
- fix: 修复人机验证没加载出来时，要刷新页面才能重试
- fix: 修复用 PostgreSQL 时数据读到一半连接断开，页面把读到的一半当成全部
- fix: 修复验证身份时管理员资料没读出来，却提示「未开启 2FA」
- fix: 修复「其他挂载」里没有类别的硬盘显示 undefined
- fix: 修复查询 IP 信息失败时，提示里「失败」说了两遍

每一条的说明：[更新说明](https://docs.cccw.xyz/changelog)

在线演示：https://demo.cccw.xyz

### 安装
```bash
curl -fsSL --retry 5 https://raw.githubusercontent.com/Aoliao-aoliao/nodelux/main/install.sh | bash
```
