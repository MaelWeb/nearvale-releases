# Nearvale

[English](README.md) · 简体中文

**人一走，Mac 自动锁屏。**

Nearvale 是一款 macOS 菜单栏应用：Apple Watch 走远时自动锁定 Mac，回来时点亮屏幕。手表上不用装任何东西，不需要账号，没有任何统计。

![Nearvale 示意动图：手表走远、Mac 锁屏、回来后屏幕点亮](https://nearvale.app/assets/demo-zh.gif)

*工作方式的示意图，不是屏幕录制。*

## 下载

- **[下载最新版](https://github.com/MaelWeb/nearvale-releases/releases/latest/download/Nearvale.dmg)** —— 已签名并通过 Apple 公证的通用 DMG，支持 Apple Silicon 与 Intel，需要 macOS 14 及以上。
- 应用内免费试用 14 天，不用绑卡；之后可选年度订阅或终身买断，当前价格见 [nearvale.app](https://nearvale.app/zh/index.html#pricing)。
- [所有版本与 SHA-256 校验和](https://github.com/MaelWeb/nearvale-releases/releases)

## 功能

- **走开就锁，回来就亮。** 使用 Apple Watch 本来就在发的蓝牙信号。
- **按你的工位校准。** 十秒校准向导，按你的房间、Mac 和手表生成阈值。
- **从误锁中学习。** 标记一次误锁，阈值会自动放宽。
- **不碍事。** 信任场所（按网络或地图上的位置）、通话或演示期间暂缓锁定、手表偶尔掉线时可用 iPhone 等辅助设备兜底。
- **本机判断远近。** 蓝牙信号在 Mac 上处理。Nearvale 不收集使用统计，也不上报崩溃日志。

## 登录密码与联网

默认由 macOS 负责解锁，无需向 Nearvale 提供 Mac 登录密码。只有你主动开启「托管密码自动输入（高风险）」并保存密码后，Nearvale 才会将密码存入本机钥匙串，用于模拟键入，不会同步或上传。

14 天应用内试用可离线使用。手动检查更新会访问 GitHub，打开地图选点会从 Apple 地图加载底图，激活、校验和停用许可证时会联系 Dodo Payments。

## 了解更多

- [Apple Watch 离开时自动锁定 Mac：系统自带方法与更省心的做法](https://nearvale.app/zh/lock-mac-with-apple-watch.html)
- [Nearvale、ProximityLock、Unlock 对比](https://nearvale.app/zh/compare.html)
- [帮助手册](https://nearvale.app/zh/help.html) · [隐私政策](https://nearvale.app/zh/privacy.html) · [退款政策](https://nearvale.app/zh/refund.html)

## 反馈与支持

- **遇到问题？** [提交 Issue](https://github.com/MaelWeb/nearvale-releases/issues)，并附上「设置 → 诊断」导出的日志（已脱敏）。
- **许可证与退款问题：** 请发邮件到 support@nearvale.app，不要在公开的 Issue 里贴许可证密钥。

本仓库只放发布包、网站与问题反馈，源代码不公开。使用 Nearvale 受[许可协议](https://nearvale.app/zh/terms.html)约束。Apple、Mac 与 Apple Watch 是 Apple Inc. 的商标，Nearvale 与 Apple 无关联。
