# Notices / 许可主体与 Required Notices

本仓库是 **Starling 的简体中文汉化分支（非官方；基于 Starling，Starling 基于 Sunrise）**。本文件说明本次分发的**许可主体（谁许可什么）**与必须随附的 `Required Notice` 行；与 `LICENSE`、`LICENSING.md`、`LICENSES/`、`THIRD_PARTY_NOTICES.md`、`FORK-NOTICE.md` 一起适用。**非法律意见。**

## 1. 上游许可主体（Each contributor is the licensor of their own contribution）

- **Starling 自有代码**：© The Starling contributors（<https://github.com/starling-client/starling>）；由 Starling 各贡献者作为自身贡献的许可人，按 **PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0** 提供（`LICENSE`）。Required Notice、Licensor Line of Business 见 `LICENSE` 顶部。上游：Starling（<https://github.com/starling-client/starling>）。
- **Sunrise 代码**（Starling 基于 Sunrise 的同步/内核部分）：© The Sunrise contributors（<https://github.com/sunrise-org/sunrise>）；由 Sunrise 各贡献者作为自身贡献的许可人，按 **PolyForm Shield License 1.0.0 + Sunrise Additional Terms 1.0** 提供（`LICENSES/Sunrise-PolyForm-Shield.txt`）。上游：Sunrise（<https://github.com/sunrise-org/sunrise>）。
- **Horizon 早期（许可切换前）代码**：MIT（`LICENSES/MIT-Horizon.txt`）；Horizon 作者 Ludovic Marie 与贡献者。
- **第三方/导入代码**：各自许可（`LICENSES/IMPORTS`、`THIRD_PARTY_NOTICES.md`、`FORK-NOTICE.md`）；例如陶瓦联机 Terracotta 为 AGPL-3.0-or-later（未修改官方独立程序）、OpenJDK 25 为 GPLv2+CE（随包）、字体为 SIL OFL 1.1。

## 2. 本 fork 的许可主体（本分支原创改动）

本 fork 的**原创改动**（简体中文本地化、`i18n_zh`/中文语言资源、LittleSkin 登录与皮肤、Compile v2 修复与中文化、测试版更新通道、公共镜像适配、陶瓦 HTTP 集成与界面、构建/发布/文档等）：

- **Copyright (c) 2026 wenrongxx and the Starling Chinese localization contributors.**
- **Required Notice: Copyright wenrongxx and the Starling Chinese localization contributors (https://github.com/wenrongxx/starling-zh-cn-beta)**
- 由本 fork 各贡献者作为**自身贡献的许可人**，按 **PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0**（Starling 部分）和/或 **Sunrise Additional Terms 1.0**（Sunrise 部分）提供；无 CLA；贡献者保留各自版权；不主张上游 Starling/Sunrise/Horizon 代码的版权；本 fork 是**非官方**分支，未获 Sunrise、Starling、Horizon、Mojang 或 Microsoft 的授权或背书。
- 上游原有代码/文件的许可**不因本 fork 而改变**；本 fork 的改动按同条款向下游提供（Shield §4 / 附加条款 §4）；接收者从本分支获得这些改动时，同样按 Shield + 适用附加条款获得许可。

## 3. 分发时必须随附的 Required Notices

```text
Required Notice: Copyright The Starling contributors (https://github.com/starling-client/starling)
Required Notice: Copyright The Sunrise contributors (https://github.com/sunrise-org/sunrise)
Required Notice: Copyright wenrongxx and the Starling Chinese localization contributors (https://github.com/wenrongxx/starling-zh-cn-beta)
```

以上三行分别对应：上游 Starling 代码、上游 Sunrise 代码、本 fork 的原创改动。分发本分支的 APK/源码/构建时须让接收者拿到这些行与 `LICENSE`、`LICENSING.md`、`LICENSES/`、`THIRD_PARTY_NOTICES.md`、`FORK-NOTICE.md`（或它们对应的 URL）。

## 4. 身份（Starling Additional Terms 1.0 §3e / Sunrise Additional Terms 1.0 §3e）

- 本分支**基于 Starling**（<https://github.com/starling-client/starling>）；Starling 基于 **Sunrise**（<https://github.com/sunrise-org/sunrise>）。
- 名称含 “Starling”，因此在下载页/商店页、站点 title/header、应用启动器/关于或 Credits 画面均紧邻标注 **“非官方”**。
- 不使用 Starling 或 Sunrise 的 **logo/图标** 作为本分支自己的标识；本分支使用原创的“中”标识与原创 app 图标（不使用 Starling 的鸟形图标、H 标或 Sunrise 的太阳标）。
- 不使用 Starling/Sunrise 官方的登录、更新、遥测或签名服务；更新走 `https://starling.wenrongxx.top`，发布用自有密钥；模组商店/编译使用 Starling 上游公开服务（非登录/更新/遥测/签名服务，可自建）。
- 免费、公开完整源码（每个发布当天起）、同条款下游、无广告/付费墙（除允许的捐赠外没有收费）；0.9.0 归档线（AGPL）与本 0.9.3 分支分开、互不并入。

## 5. 适用文件

- `LICENSE` ← 上游当前 Starling `LICENSE`（Starling Additional Terms 1.0 + Shield；**未改原文**）。
- `LICENSES/Sunrise-PolyForm-Shield.txt` ← 上游当前 Sunrise 许可（Sunrise Additional Terms 1.0 + Shield；**未改原文**）。
- `LICENSING.md` ← 上游当前 Starling 的 Licensing FAQ（说明 Sunrise 代码在 `LICENSES/Sunrise-PolyForm-Shield.txt`；Horizon MIT；贡献者无 CLA）。
- `THIRD_PARTY_NOTICES.md`、`LICENSES/MIT-Horizon.txt`、`LICENSES/IMPORTS` ← 上游当前版本/对应版本；第三方与导入代码见各自许可；本 fork 新增的陶瓦/JRE/字体等见 `FORK-NOTICE.md`。
- `FORK-NOTICE.md` ← 本分支的身份、许可主体、改动、第三方与源码说明；`README.md` ← 构建/源码/审计说明。

*最后更新：2026-12-28；对应构建 `0.9.3-zh-cn.22-beta.8`（build 65）。*
