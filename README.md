# Starling 简体中文汉化 · 0.9.3 测试通道

> **非官方**简体中文本地化分支，**基于 [Starling](https://github.com/starling-client/starling)**（Starling 基于 [Sunrise](https://github.com/sunrise-org/sunrise)）。
> 与 Sunrise、Starling、Horizon、Mojang、Microsoft 均无隶属关系，未获其授权或背书。**0.9.0 正式版**在 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)，基于上游 v0.9.0（MIT）、自有层按 AGPL-3.0-or-later，**已停止维护（2026-12-28，最后构建 r38）**；**0.9.3 测试版（本仓库）继续测试维护**，按当前上游 Starling 的双许可结构（**Starling Additional Terms 1.0** + **Sunrise Additional Terms 1.0**）与本 fork 贡献者署名发布；**两者分开、互不并入**。

## 当前测试版：v0.9.3-zh-cn.22-beta.9

- 版本：`0.9.3-zh-cn.22-beta.9`（build 66，versionCode 23）；包名 `io.github.juanluci.horizonn.beta`，数据目录 `StarlingBeta`；Android 8.0+，arm64-v8a；**targetSdk 35**。
- 发布资产（见 Releases）：
  - `starling-beta-0.9.3-zh-cn.22-beta.9.apk`（Linux 构建、发布签名；含内置许可/声明 `assets/licenses/`；APK 内无陶瓦/AGPL）
  - `starling-beta-0.9.3-zh-cn.22-beta.9-src.zip`（**完整对应源码**；含 `LICENSE`、`LICENSES/Sunrise-PolyForm-Shield.txt`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`、`NOTICE.md`、`FORK-NOTICE.md`、`LICENSES/`、`packaging/android/licenses/jre25/`、字体 OFL；**不含陶瓦程序/AGPL**；陶瓦归档不在源码包内）
  - `SHA256SUMS.txt`
- 旧测试版 **`v0.9.3-zh-cn.22-beta.8` 已转为 Draft/停止分发**（含旧陶瓦实现，已归档本地）；`beta.7`、`beta.6`、`beta.1` 亦为 Draft；请使用 **beta.9**。旧 `0.9.0` 测试版只作历史记录，0.9.0 正式版请到主仓库（已停止维护，最后构建 r38）。
- **beta.9 重点**：
  - **移除陶瓦联机（Terracotta）**：陶瓦相关 Rust/Android/UI/HUD/启动器入口/Credits/`libterracotta_daemon.so`/AGPL 许可/文档全部移除；APK 不再含 daemon/AGPL，不再需要 VPN/NoTun/targetSdk 28 取舍。陶瓦代码/旧 JNI/VPN 试验/本地测试包/文档已**归档本机**（`_work/archive_terracotta/`，不随包分发、不发布）。
  - **请使用「与好友一起玩」（Play with Friends）**：上游自带的好友联机功能保留（`sunrise.friends.*`，游戏内多人/好友）。
  - **targetSdk 回到 35**（不再为未修改陶瓦 daemon 降 28）；`versionCode=23`、`build=66`、`TARGET_SDK=35`。
  - 保留 beta.8 的许可/身份修正：双许可 + 三行 Required Notices + 本 fork 贡献者版权；**based on Starling** + 链接；名称旁“非官方”；原创“中”图标/标识；不使用 Starling/Sunrise 官方登录/更新/遥测/签名服务；模组商店/编译仍用 Starling 上游公开服务（可自建）。
  - 更新通道：beta.8（build 65）→ beta.9（build 66）会提示；beta.9 为最新时不提示；本地测试包 build 更高时也不提示。
- **已知限制**：**未**在 beta.9 重跑 Play with Friends 实际流程、游戏内 HUD/Mods/ArmorHUD、Compile、LittleSkin；**未**做真机/公共节点（陶瓦已移除）；详见 Release 说明与源码包 `README.md`。
- **0.9.3 测试通道继续维护/测试**（尚未停止）；后续若停止会在本仓库与站点说明。

## 许可与合规（摘要；以原文为准，非法律意见）

- **上游许可主体**：`Each contributor is the licensor of their own contribution`。
  - Starling 自有代码：**PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0**，见 [LICENSE](LICENSE)；`Required Notice: Copyright The Starling contributors (https://github.com/starling-client/starling)` 原样保留。
  - Sunrise 代码：**PolyForm Shield License 1.0.0 + Sunrise Additional Terms 1.0**，见 [LICENSES/Sunrise-PolyForm-Shield.txt](LICENSES/Sunrise-PolyForm-Shield.txt)；`Required Notice: Copyright The Sunrise contributors (https://github.com/sunrise-org/sunrise)` 原样保留。
  - Horizon/ari 早期代码为 MIT（`LICENSES/MIT-Horizon.txt`）；第三方/导入代码见 `THIRD_PARTY_NOTICES.md`、`LICENSES/IMPORTS` 与 `FORK-NOTICE.md`。
- **本 fork 的许可主体**：本分支原创改动 © 2026 **wenrongxx and the Starling Chinese localization contributors**；`Required Notice: Copyright wenrongxx and the Starling Chinese localization contributors (https://github.com/wenrongxx/starling-zh-cn-beta)`；由本 fork 贡献者作为自身贡献的许可人按 Shield + 适用附加条款提供；无 CLA；不主张上游代码版权；不声称 Sunrise/Starling 官方授权或背书。完整说明见 [NOTICE.md](NOTICE.md)。
- **本分支补充声明**：[FORK-NOTICE.md](FORK-NOTICE.md)（身份、许可主体、改动、第三方、更新/遥测/登录/签名、陶瓦移除/归档说明）。
- **随包第三方**：OpenJDK 25（GPLv2 + Classpath Exception，**随 APK 分发**；`packaging/android/licenses/jre25/` 与 APK `assets/licenses/jre25/`；源码链接见 `FORK-NOTICE.md`）；Noto Sans SC / Geist 字体（SIL OFL 1.1）。**陶瓦联机 Terracotta 已移除，不再随包分发**（归档本地；AGPL 全文/代码不随包）。
- **源码开放**：每个公开构建在发布当天附完整对应源码（上表源码 zip），免费、无需注册；源码包保留上游许可与声明原文。
- **身份**：非官方；明确 **基于 Starling** 并链接 `https://github.com/starling-client/starling`（同时注明 Starling 基于 Sunrise 并链接）；名称旁标“非官方”；**不使用 Starling/Sunrise 的 logo/图标**（使用本 fork 原创“中”标识）；不使用 Starling/Sunrise 官方登录/更新/遥测/签名服务（更新走自有 `starling.wenrongxx.top`；Android 入口 `SUNRISE_TELEMETRY_URL=off`；自有发布签名；Microsoft/LittleSkin 登录）。
- **免费**：无广告、无付费解锁、无付费层级；无捐赠强制（无捐赠入口）。
- **模组商店/编译服务**：使用 Starling 上游公开服务 `starling-client/mod-builds` 与 `starling-compile.starling-client.workers.dev`（非登录/更新/遥测/签名服务）；可自建，见源码包 `SELF-HOSTING.md`。
- **Minecraft**：不随包分发游戏 jar/assets；需自备正版 Minecraft: Java Edition 26.3；语言文本/贴图权利归 Mojang/原译者。

## 源码与构建

- 完整源码：本仓库 Releases 的 `starling-beta-0.9.3-zh-cn.22-beta.9-src.zip`（或同 tag 的源码资产）；源码包内 `README.md` 有构建说明。
- **发布构建必须用 Linux（Ubuntu 24.04 / WSL2）**：Rust 1.99.1 + rust-src、cargo-ndk 3.5.4、NDK 28.2.13676358、JDK 25、build-tools 35.0.0/platform 36；`build_apk.py` 固定 `UPSTREAM_GAME_BUILD=e8f7d1528fd3384287110e52b62f770e0bae0df6`（商店/模组库匹配），`assets/licenses/` 自动随包（含 `NOTICE.md`、`LICENSES/Sunrise-PolyForm-Shield.txt`）。
- macOS 构建的 APK 无法加载商店原版库（Rust std/alloc/mod_vocab 符号哈希不同）；仅 Linux 构建可加载商店 Compile v2 模组。

## 发布注意（更新提示，务必看）

- **每个 beta Release 正文必须包含 `<!-- build: NN -->`**（beta.9 = `<!-- build: 66 -->`，beta.10 = 67，依此类推）。这是应用内 `update.rs::BUILD`，**不是** beta 序号，也**不是** `version.json build + 序号`。站点 `version.yml` 会优先读它；0.9.3+ 缺标记时会跳过 `beta.json`。
- 站点 workflow 每 6 小时（或手动 `gh workflow run version.yml -R wenrongxx/starling-site --ref main`）从 Release 生成 `beta.json`/`version.json`；GitHub Pages CDN 最多缓存 10 分钟。
- beta APK 同时放 **R2 国内主源**（`https://dl.starling.wenrongxx.top/<apk_name>`）与 GitHub Release；`beta.json` 的 `apk_url`/`apk_urls[0]` 指向 R2，GitHub 为备源（workflow 会检查 R2 是否 200，存在才放首位）。R2 桶只保留最新正式版（built + update）+ 最新测试版 APK；对象名带版本，避免 CDN 缓存旧包。
- 验证：旧 build（如 beta.8=65）应出现 Play 页横幅 + 标题画面“有新版本”并可下载/拉起安装器；当前 build（beta.9=66）不提示；本地测试 build 更高时不提示。

## 反馈

请在本仓库 issue 反馈；请勿在 issue 中粘贴账号/密钥/个人路径。旧正式版 0.9.0 的问题请到 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)。
