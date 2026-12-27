# Starling 简体中文汉化 · 0.9.3 测试通道

> **非官方**简体中文本地化分支，基于 [Sunrise](https://github.com/sunrise-org/sunrise) 与 [Starling](https://github.com/starling-client/starling)（Sunrise 的 Android 移植）。
> 与 Sunrise、Starling、Mojang、Microsoft 均无隶属关系。**0.9.0 正式版**在 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)，按 AGPL-3.0-or-later 发布，**已停止维护（2026-12-28，最后构建 r38）**；**0.9.3 测试版（本仓库）继续测试维护**，按上游条款 **PolyForm Shield 1.0.0 + Sunrise Additional Terms 1.0** 发布；**两者分开、互不并入**。

## 当前测试版：v0.9.3-zh-cn.22-beta.7

- 版本：`0.9.3-zh-cn.22-beta.7`（build 64）；包名 `io.github.juanluci.horizonn.beta`，数据目录 `StarlingBeta`；Android 8.0+，arm64-v8a；**targetSdk 28**（见下）。
- 发布资产（见 Releases）：
  - `starling-beta-0.9.3-zh-cn.22-beta.7.apk`（Linux 构建、发布签名；含内置许可/声明 `assets/licenses/`；SHA-256 `0bc42b60…`）
  - `starling-beta-0.9.3-zh-cn.22-beta.7-src.zip`（**完整对应源码**，18,727 文件；含 `LICENSE`、`LICENSING.md`、`LICENSES/`、`THIRD_PARTY_NOTICES.md`、`FORK-NOTICE.md`、`packaging/android/licenses/jre25/`、字体 OFL、官方未修改陶瓦程序）
  - `SHA256SUMS.txt`
- 旧测试版 `v0.9.3-zh-cn.22-beta.6`（陶瓦为 JNI+修改版 API 的 Shield/AGPL 组合）已转为 **Draft/停止分发**；`v0.9.3-zh-cn.22-beta.1` 亦为 Draft；请使用 **beta.7**。旧的 `0.9.0` 测试版只作为历史记录，0.9.0 正式版请到主仓库（已停止维护，最后构建 r38，源码/AGPL 声明见其 Release）。
- **beta.7 重点**：陶瓦联机改为**官方未修改 Linux arm64 独立程序**（独立进程 + 本机 HTTP API + 界面署名，AGPL 例外①②；无 JNI/修改版 API/VpnService，App 回到纯 Shield 代码）；**targetSdk 28** 是为让未修改 daemon 在 Android 10+ W^X 下运行（实测 28 允许、35 被拒）；**仅适合侧载/自用，不适合 Google Play**，Android 未来版本可能收紧；不接受时改用 Play with Friends 或向陶瓦作者申请例外。
- **已知限制**：房客依赖公共节点（`public.easytier.top`/`public2.easytier.cn` 当前无 DNS，etnode 在 IPv4-only 模拟器上失败；真机/自建节点待验证）；**默认公共节点当前无法解析/连接，房客加入目前不可用**（需等上游恢复或自建节点；本版无节点配置 UI）；**游戏内 HUD 联机入口已验证**（MCPE 下左上角 H → Starling 控制中心 → 联机；真实 LAN 创建房间成功）；Mods 页与 Armor HUD 加载已验证（“当前：…beta.7，含原生模组：armorhud”）；Compile 重跑、LittleSkin 与真实客户端加入/语音仍未完整回归。详见 Release 说明与 `_work` 验证记录（源码包 `README.md`）。
- **0.9.3 测试通道继续维护/测试**（尚未停止）；后续若停止会在本仓库与站点说明。

## 许可与合规（摘要；以原文为准，非法律意见）

- **代码许可**：PolyForm Shield License 1.0.0 + Sunrise Additional Terms 1.0，见 [LICENSE](LICENSE)、[LICENSING.md](LICENSING.md)、[LICENSES/](LICENSES/)；`Required Notice: Copyright The Sunrise contributors (https://github.com/sunrise-org/sunrise)` 原样保留。Horizon/ari 早期代码为 MIT（`LICENSES/MIT-Horizon.txt`）。
- **本分支补充声明**：[FORK-NOTICE.md](FORK-NOTICE.md)（身份、改动、第三方、更新/遥测/登录/签名）。
- **第三方**：
  - 陶瓦联机 Terracotta：**AGPL-3.0-or-later**（官方 v0.4.2 `terracotta-0.4.2-linux-arm64` **未修改**，仅改名 `libterracotta_daemon.so`、独立进程、经本机 HTTP 通信、界面署名；依据 AGPL 例外①②；无修改源码，对应源码见上游 `v0.4.2` 与 `FORK-NOTICE.md`；AGPL 全文 `LICENSES/AGPL-3.0-or-later.txt`）；
  - OpenJDK 25：GPLv2 + Classpath Exception（**随 APK 分发**；`packaging/android/licenses/jre25/` 与 APK `assets/licenses/jre25/`；源码链接见 `FORK-NOTICE.md`）；
  - Noto Sans SC / Geist 字体：SIL OFL 1.1（`LICENSES/OFL-*.txt`、`lowbudget.zip` 与 `assets/licenses/`）。
- **源码开放**：每个公开构建在发布当天附完整对应源码（上表源码 zip），免费、无需注册；源码包保留上游许可与声明原文。
- **身份**：非官方；明确基于 Sunrise 并链接（首页/README/应用内版本行与 Credits）；不使用 Sunrise logo/图标；不使用 Sunrise 官方登录/更新/遥测/签名服务（更新走自有 `starling.wenrongxx.top`；Android 入口 `SUNRISE_TELEMETRY_URL=off`；自有发布签名；Microsoft/LittleSkin 登录）。
- **免费**：无广告、无付费解锁、无付费层级；无捐赠强制（无捐赠入口）。
- **模组商店/编译服务**：使用 Starling 上游服务 `starling-client/mod-builds` 与 `starling-compile.starling-client.workers.dev`（**不是 Sunrise 服务**）；可自建，见源码包 `SELF-HOSTING.md`。
- **Minecraft**：不随包分发游戏 jar/assets；需自备正版 Minecraft: Java Edition 26.3；语言文本/贴图权利归 Mojang/原译者。

## 源码与构建

- 完整源码：本仓库 Releases 的 `starling-beta-0.9.3-zh-cn.22-beta.7-src.zip`（或同 tag 的源码资产）；源码包内 `README.md` 有构建说明。
- **发布构建必须用 Linux（Ubuntu 24.04 / WSL2）**：Rust 1.99.1 + rust-src、cargo-ndk 3.5.4、NDK 28.2.13676358、JDK 25、build-tools 35.0.0/platform 36；`build_apk.py` 固定 `UPSTREAM_GAME_BUILD=e8f7d1528fd3384287110e52b62f770e0bae0df6`（商店/模组库匹配），`assets/licenses/` 自动随包。
- macOS 构建的 APK 无法加载商店原版库（Rust std/alloc/mod_vocab 符号哈希不同）；仅 Linux 构建可加载商店 Compile v2 模组。
- 目录搜索 `own_index` 走镜像仍可能较慢；商店已有库的模组可 Compile→重启→加载；商店无库的模组仍需构建服务（当前网络下可能不可用）。

## 反馈

请在本仓库 issue 反馈；请勿在 issue 中粘贴账号/密钥/个人路径。旧正式版 0.9.0 的问题请到 [wenrongxx/starling-zh-cn](https://github.com/wenrongxx/starling-zh-cn)。
