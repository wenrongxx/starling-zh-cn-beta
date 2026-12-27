# Starling 简体中文汉化 · 0.9.3 测试通道

> **非官方**简体中文本地化分支，**基于 [Starling](https://github.com/starling-client/starling)**（Starling 基于 [Sunrise](https://github.com/sunrise-org/sunrise)）。
> 与 Sunrise、Starling、Horizon、Mojang、Microsoft 均无隶属关系，未获其授权或背书。**0.9.0 正式版**在 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)，基于上游 v0.9.0（MIT）、自有层按 AGPL-3.0-or-later，**已停止维护（2026-12-28，最后构建 r38）**；**0.9.3 测试版（本仓库）继续测试维护**，按当前上游 Starling 的双许可结构（**Starling Additional Terms 1.0** + **Sunrise Additional Terms 1.0**）与本 fork 贡献者署名发布；**两者分开、互不并入**。

## 当前测试版：v0.9.3-zh-cn.22-beta.8

- 版本：`0.9.3-zh-cn.22-beta.8`（build 65）；包名 `io.github.juanluci.horizonn.beta`，数据目录 `StarlingBeta`；Android 8.0+，arm64-v8a；**targetSdk 28**（见下）。
- 发布资产（见 Releases）：
  - `starling-beta-0.9.3-zh-cn.22-beta.8.apk`（Linux 构建、发布签名；含内置许可/声明 `assets/licenses/`）
  - `starling-beta-0.9.3-zh-cn.22-beta.8-src.zip`（**完整对应源码**；含 `LICENSE`、`LICENSES/Sunrise-PolyForm-Shield.txt`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`、`NOTICE.md`、`FORK-NOTICE.md`、`LICENSES/`、`packaging/android/licenses/jre25/`、字体 OFL、官方未修改陶瓦程序）
  - `SHA256SUMS.txt`
- 旧测试版 **`v0.9.3-zh-cn.22-beta.7` 已转为 Draft/停止分发**（许可主体/身份未按当前上游双许可与 Starling 身份条款修正、沿用 Starling 图标）；`beta.6`、`beta.1` 亦为 Draft；请使用 **beta.8**。旧 `0.9.0` 测试版只作历史记录，0.9.0 正式版请到主仓库（已停止维护，最后构建 r38）。
- **beta.8 重点（许可主体与身份修正 + 陶瓦状态）**：
  - **许可主体修正**：改用当前上游 Starling 的双许可结构——`LICENSE` = **PolyForm Shield 1.0.0 + Starling Additional Terms 1.0**（`Required Notice: Copyright The Starling contributors`；Licensor Line of Business: Starling；原文未改）；`LICENSES/Sunrise-PolyForm-Shield.txt` = **Sunrise Additional Terms 1.0**（`Required Notice: Copyright The Sunrise contributors`；原文未改）；Horizon 早期代码 MIT。**本 fork 的原创改动**（汉化、LittleSkin、Compile 修复、beta 通道、陶瓦 HTTP 集成/界面、构建/文档等）© 2026 **wenrongxx and the Starling Chinese localization contributors**，由本 fork 贡献者作为自身贡献的许可人按适用条款提供；新增 `NOTICE.md` 列明三行 Required Notices 与许可主体（另见 `LICENSES/AGPL-3.0-or-later.txt` 等）。
  - **身份/品牌修正**：明确 **based on Starling** 并链接 `starling-client/starling`（同时保留 Starling 基于 Sunrise 的链接）；名称旁紧邻“非官方”（站点 title/header/下载区、应用启动器/关于与 Credits）；**app 图标、启动器 header/HUD、站点 logo/favicon 换成本 fork 原创“中”标识**（不再使用 Starling 的鸟形 app 图标 / H 标 / Sunrise 太阳标）；不使用 Starling/Sunrise 官方登录/更新/遥测/签名服务；模组商店/编译仍用 Starling 上游公开服务（可自建）。
  - **陶瓦联机目前不可用**：默认公共节点 `public.easytier.top`、`public2.easytier.cn` 当前无 DNS，`etnode.zkitefly.eu.org` 在测试网络也连不上，房客无法加入（实测连不上）。beta.8 已把应用/站点/文档明确标为 **“陶瓦联机（目前不可用）”**，并暂时禁用开房/加入（`TC_UNAVAILABLE`）；请使用 **「与好友一起玩」（Play with Friends）**。陶瓦程序与 AGPL 例外说明仍随包保留；待上游节点恢复/提供公共节点配置后再启用。
  - 其余 beta.7 已验证项保留：陶瓦改为官方未修改 Linux arm64 独立程序（独立进程 + 本机 HTTP API + 界面署名，AGPL 例外①②；无 JNI/修改版 API/VpnService）；**targetSdk 28** 使未修改 daemon 可在 Android 10+ W^X 下运行（实测 28 允许、35 被拒）；**仅适合侧载/自用，不适合 Google Play**，Android 未来版本可能收紧；不接受时改用 Play with Friends 或向陶瓦作者申请例外。
- **已知限制**：陶瓦联机房客依赖公共节点，当前全部不可用（本版无节点配置 UI；已标停用）；游戏启动/进世界、启动器与 HUD 联机入口（历史版验证）、Mods 页与 Armor HUD 加载已验证（beta.7 验证，beta.8 换图标/许可后复验启动/版本/图标/停用提示）；Compile 重跑、LittleSkin 与真实客户端加入/语音仍未完整回归。详见 Release 说明与源码包 `README.md`。
- **0.9.3 测试通道继续维护/测试**（尚未停止）；后续若停止会在本仓库与站点说明。

## 许可与合规（摘要；以原文为准，非法律意见）

- **上游许可主体**：`Each contributor is the licensor of their own contribution`。
  - Starling 自有代码：**PolyForm Shield License 1.0.0 + Starling Additional Terms 1.0**，见 [LICENSE](LICENSE)；`Required Notice: Copyright The Starling contributors (https://github.com/starling-client/starling)` 原样保留。
  - Sunrise 代码：**PolyForm Shield License 1.0.0 + Sunrise Additional Terms 1.0**，见 [LICENSES/Sunrise-PolyForm-Shield.txt](LICENSES/Sunrise-PolyForm-Shield.txt)；`Required Notice: Copyright The Sunrise contributors (https://github.com/sunrise-org/sunrise)` 原样保留。
  - Horizon/ari 早期代码为 MIT（`LICENSES/MIT-Horizon.txt`）；第三方/导入代码见 `THIRD_PARTY_NOTICES.md`、`LICENSES/IMPORTS` 与 `FORK-NOTICE.md`。
- **本 fork 的许可主体**：本分支原创改动 © 2026 **wenrongxx and the Starling Chinese localization contributors**；`Required Notice: Copyright wenrongxx and the Starling Chinese localization contributors (https://github.com/wenrongxx/starling-zh-cn-beta)`；由本 fork 贡献者作为自身贡献的许可人按 Shield + 适用附加条款提供；无 CLA；不主张上游代码版权；不声称 Sunrise/Starling 官方授权或背书。完整说明见 [NOTICE.md](NOTICE.md)。
- **本分支补充声明**：[FORK-NOTICE.md](FORK-NOTICE.md)（身份、许可主体、改动、第三方、更新/遥测/登录/签名、陶瓦当前不可用）。
- **第三方**：
  - 陶瓦联机 Terracotta：**AGPL-3.0-or-later**（官方 v0.4.2 `terracotta-0.4.2-linux-arm64` **未修改**，仅改名 `libterracotta_daemon.so`、独立进程、经本机 HTTP 通信、界面署名；依据 AGPL 例外①②；无修改源码，对应源码见上游 `v0.4.2` 与 `FORK-NOTICE.md`；AGPL 全文 `LICENSES/AGPL-3.0-or-later.txt`）；**目前不可用**；
  - OpenJDK 25：GPLv2 + Classpath Exception（**随 APK 分发**；`packaging/android/licenses/jre25/` 与 APK `assets/licenses/jre25/`；源码链接见 `FORK-NOTICE.md`）；
  - Noto Sans SC / Geist 字体：SIL OFL 1.1（`LICENSES/OFL-*.txt`、`lowbudget.zip` 与 `assets/licenses/`）。
- **源码开放**：每个公开构建在发布当天附完整对应源码（上表源码 zip），免费、无需注册；源码包保留上游许可与声明原文。
- **身份**：非官方；明确 **基于 Starling** 并链接 `https://github.com/starling-client/starling`，同时注明 Starling 基于 Sunrise 并链接；名称旁标“非官方”；**不使用 Starling/Sunrise 的 logo/图标**（使用本 fork 原创“中”标识）；不使用 Starling/Sunrise 官方登录/更新/遥测/签名服务（更新走自有 `starling.wenrongxx.top`；Android 入口 `SUNRISE_TELEMETRY_URL=off`；自有发布签名；Microsoft/LittleSkin 登录）。
- **免费**：无广告、无付费解锁、无付费层级；无捐赠强制（无捐赠入口）。
- **模组商店/编译服务**：使用 Starling 上游公开服务 `starling-client/mod-builds` 与 `starling-compile.starling-client.workers.dev`（非登录/更新/遥测/签名服务）；可自建，见源码包 `SELF-HOSTING.md`。
- **Minecraft**：不随包分发游戏 jar/assets；需自备正版 Minecraft: Java Edition 26.3；语言文本/贴图权利归 Mojang/原译者。

## 源码与构建

- 完整源码：本仓库 Releases 的 `starling-beta-0.9.3-zh-cn.22-beta.8-src.zip`（或同 tag 的源码资产）；源码包内 `README.md` 有构建说明。
- **发布构建必须用 Linux（Ubuntu 24.04 / WSL2）**：Rust 1.99.1 + rust-src、cargo-ndk 3.5.4、NDK 28.2.13676358、JDK 25、build-tools 35.0.0/platform 36；`build_apk.py` 固定 `UPSTREAM_GAME_BUILD=e8f7d1528fd3384287110e52b62f770e0bae0df6`（商店/模组库匹配），`assets/licenses/` 自动随包（含 `NOTICE.md`、`LICENSES/Sunrise-PolyForm-Shield.txt`）。
- macOS 构建的 APK 无法加载商店原版库（Rust std/alloc/mod_vocab 符号哈希不同）；仅 Linux 构建可加载商店 Compile v2 模组。
- 目录搜索 `own_index` 走镜像仍可能较慢；商店已有库的模组可 Compile→重启→加载；商店无库的模组仍需构建服务（当前网络下可能不可用）。

## 发布注意（更新提示，务必看）

- **每个 beta Release 正文必须包含 `<!-- build: NN -->`**（beta.8 = `<!-- build: 65 -->`，beta.9 = 66，依此类推）。这是应用内 `update.rs::BUILD`，**不是** beta 序号（beta.8 ≠ 8），也**不是** `version.json build + 序号`（21+8=29 是错的）。站点 `version.yml` 会优先读它；0.9.3+ 的 Release 缺这个标记时 workflow 会跳过 `beta.json`（避免再写错 build）。
- 站点 workflow 每 6 小时（或手动 `gh workflow run version.yml -R wenrongxx/starling-site --ref main`）从 Release 生成 `beta.json`/`version.json`；GitHub Pages CDN 最多缓存 10 分钟。
- beta APK 目前只在 GitHub Release；`dl.starling.wenrongxx.top` 镜像没有 beta 包（workflow 会检查，只有 200 才放首位；否则用 GitHub URL）。
- 验证清单：旧 build（如 beta.7=64）应出现 Play 页横幅 + 标题画面“有新版本”并可下载/拉起安装器；当前 build（beta.8=65）不提示；本地/自测 build 高于线上（如 beta.9-local=66）不提示（正常）。
- 2026-12-28 实际故障：beta.8 Release 正文缺 `<!-- build: 65 -->` → workflow 写成 build 29 → beta.6/7/8 全部不提示。已修：Release 加标记、workflow 加护栏、beta.json 修正为 65；详见 `_work/update_prompt_audit.md`。

## 反馈

请在本仓库 issue 反馈；请勿在 issue 中粘贴账号/密钥/个人路径。旧正式版 0.9.0 的问题请到 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)。
