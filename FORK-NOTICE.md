# Fork notice / 汉化分支补充声明

本文件是 **Starling 0.9.3 简体中文汉化分支（测试版，`starling-beta-0.9.3-zh-cn.22-beta.8`）** 的补充声明，与上游 `LICENSE`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`、`LICENSES/` 一起适用。上游声明原文保留不变；本文件只补充本分支的身份、许可、第三方组件与源码获取方式。**非法律意见。**

## 1. 身份（Starling Additional Terms 1.0 §3e；Sunrise Additional Terms 1.0 §3e）

- 本分支是 **非官方** 的简体中文本地化分支，**基于 Starling**（<https://github.com/starling-client/starling>）；Starling 基于 **Sunrise**（<https://github.com/sunrise-org/sunrise>）。与 Sunrise、Starling、Horizon、Mojang、Microsoft 均无隶属关系，未获其授权或背书。
- 名称含 "Starling"，因此在下载页/站点 title 与 header、应用启动器/关于或 Credits 画面均紧邻标注 **“非官方”**；并明确“基于 Starling”、链接 Starling，同时保留 Sunrise 链接。
- 本分支不使用 Starling 或 Sunrise 的 **logo/图标** 作为自己的标识：app 图标、启动器 header/HUD、站点 logo/favicon 使用本 fork 原创的“中”标识（不使用 Starling 的鸟形图标、H 标或 Sunrise 的太阳标）。
- 不使用 Starling/Sunrise 官方的登录、更新、遥测或签名服务；更新走自有站点、发布用自有密钥（见 §5）。

## 2. 许可与许可主体（PolyForm Shield 1.0.0 + Starling Additional Terms 1.0 / Sunrise Additional Terms 1.0）

- **上游双许可**（按当前上游 Starling 的结构；`NOTICE.md` 为完整说明）：
  - **Starling 自有代码**：`LICENSE` = PolyForm Shield 1.0.0 + **Starling Additional Terms 1.0**（`Required Notice: Copyright The Starling contributors`；`Licensor Line of Business: Starling`；原文未改）；
  - **Sunrise 代码**：`LICENSES/Sunrise-PolyForm-Shield.txt` = PolyForm Shield 1.0.0 + **Sunrise Additional Terms 1.0**（`Required Notice: Copyright The Sunrise contributors`；`Licensor Line of Business: Sunrise`；原文未改）；
  - **Horizon 早期代码**：MIT（`LICENSES/MIT-Horizon.txt`）；第三方/导入代码：各自许可（`THIRD_PARTY_NOTICES.md`、`LICENSES/IMPORTS`、本文件 §4）。
- **上游许可主体**：`Each contributor is the licensor of their own contribution`。Starling 贡献者是其 Starling 贡献的许可人；Sunrise 贡献者是其 Sunrise 贡献的许可人；不是由“项目/公司”作为全体代码的许可人。
- **本 fork 的许可主体**：本 fork 的原创改动（简体中文本地化、`i18n_zh`/中文资源、LittleSkin、Compile v2 修复、beta 通道、陶瓦 HTTP 集成与界面、构建/文档等）© 2026 **wenrongxx and the Starling Chinese localization contributors**；由我们（各贡献者）作为自身贡献的许可人，按 Shield + Starling Additional Terms 1.0（Starling 部分）/ Sunrise Additional Terms 1.0（Sunrise 部分）提供；无 CLA；不主张上游代码版权；**不声称 Sunrise/Starling 官方授权或背书**。详见 `NOTICE.md`。
- **Required Notices（分发须随附，见 `NOTICE.md`）**：Starling contributors、Sunrise contributors、本 fork 贡献者三行；APK 与源码均随附 `LICENSE`、`LICENSES/Sunrise-PolyForm-Shield.txt`、`LICENSING.md`、`THIRD_PARTY_NOTICES.md`、`NOTICE.md`、`FORK-NOTICE.md`（或对应 URL）。
- **同条款下游**（Shield §4 / 附加条款 §4）：接收者从本分支获得的代码与我们的改动，同样按 Shield + 适用附加条款获得授权；不能改用其它许可（MIT/第三方部分除外）。本分支是免费、公开源码、同条款的 fork。

## 3. 本分支的改动（相对上游 Starling 0.9.3）

- 简体中文界面/语言资源、`crates/sunrise-client/src/i18n_zh.rs` 运行时映射、`crates/starling-platform/assets/lang/{zh_cn,en_us}.json`；
- LittleSkin / Yggdrasil 登录与皮肤；测试版通道（`--beta`、`BETA=true`、自有 `beta.json`/更新地址）；公共 GitHub 镜像与商店索引适配；Compile v2 UI/错误中文化与修复；Linux 构建说明与固定 `UPSTREAM_GAME_BUILD=e8f7d152…`（见 `packaging/android/build_apk.py`、`README.md`）；
- 上述本 fork 原创改动 © 2026 wenrongxx and the Starling Chinese localization contributors，由本 fork 贡献者作为自身贡献的许可人按 Shield + 适用附加条款提供（见 §2 与 `NOTICE.md`）；上游原有文件（`LICENSE`、`LICENSING.md`、`LICENSES/`、`THIRD_PARTY_NOTICES.md`）的许可以上游原文为准，本分支未改其许可；不主张上游代码版权。

## 4. 第三方组件（本分支实际分发内容的补充说明）

上游 `THIRD_PARTY_NOTICES.md` 未覆盖或与实际分发不一致的部分，以本文件为准；上游其它第三方声明（Rust crates、libadrenotools、Horizon 等）仍按 `THIRD_PARTY_NOTICES.md`。

| 组件 | 位置 | 许可 | 来源 / 对应源码 |
|---|---|---|---|
| 陶瓦联机 Terracotta（**未修改**，独立进程） | `packaging/android/prebuilt/arm64-v8a/libterracotta_daemon.so`、APK `lib/arm64-v8a/libterracotta_daemon.so` | **AGPL-3.0-or-later**（`LICENSES/AGPL-3.0-or-later.txt`） | 官方 Terracotta v0.4.2 `terracotta-0.4.2-linux-arm64` 发行包（未修改；SHA-256 `1CC03ED2CCAAB8A7B64E8EB375CCFB8C1D4CD28F4C1A242FE3B492522F9F4AAD`）；源码 <https://github.com/burningtnt/Terracotta> tag `v0.4.2`；见下 |
| OpenJDK 25（Android arm64，**随 APK 分发**） | `packaging/android/prebuilt/jre25-android-arm64.tar.xz`、APK `assets/jre25-android-arm64.tar.xz` | GPLv2 + Classpath Exception（`packaging/android/licenses/jre25/`；tar 内 `legal/` 亦含全文） | AngelAuraMC `download_jre25`，OpenJDK 25.0.5；源码 <https://github.com/openjdk/jdk>，构建/补丁 <https://github.com/AngelAuraMC/angelauramc-openjdk-build>（未修改，原样分发） |
| Noto Sans SC / Geist（合并字体 `zh.ttf`、诊断字体） | `packaging/lowbudget/pack/assets/minecraft/font/zh.ttf`、`crates/sunrise-theme/fonts/Geist*.ttf`、APK `assets/lowbudget.zip`、`assets/diagnostic-fonts/` | SIL OFL 1.1（`LICENSES/OFL-NotoSansSC.txt`、`LICENSES/OFL-Geist.txt`；并随 `lowbudget.zip` / `assets/licenses/` 分发） | Adobe/Google Noto Sans SC；The Geist Project Authors；见 OFL 文件 |
| Bricolage Grotesque / Pixelify Sans | `crates/sunrise-theme/fonts/` | SIL OFL 1.1（`crates/sunrise-theme/fonts/OFL-*.txt`） | 上游 `THIRD_PARTY_NOTICES.md` |
| Starling 模组商店 / 编译服务 | `crates/sunrise-client/src/starling_store.rs`、`crates/sunrise-client-gameplay/src/game/starling/native_builds.rs` | 服务（非代码许可） | Starling 上游服务 `starling-client/mod-builds`、`starling-compile.starling-client.workers.dev`（**不是 Sunrise 服务**）；可自建，见 `SELF-HOSTING.md` |
| Minecraft 游戏资源 | 不随本项目分发（APK 无游戏 jar/assets；`lowbudget.zip` 仅含本项目/上游自制皮肤、字体与语言键；语言文本版权归 Mojang/原译者） | Minecraft EULA/使用准则，独立于本许可 | 首次启动由应用从 Mojang 官方地址下载；未知会 Mojang/Microsoft |

### 陶瓦联机（Terracotta）未修改独立程序与 AGPL 例外（AGPL-3.0-or-later）

> **目前状态（beta.8）：陶瓦联机不可用。** 默认公共节点 `public.easytier.top`、`public2.easytier.cn` 无 DNS，`etnode.zkitefly.eu.org` 在测试网络下也连不上，房客无法加入；界面/文档已标明“目前不可用”，请使用 **「与好友一起玩」（Play with Friends）**。陶瓦程序与 AGPL 例外说明保留如下（源码/许可仍随包）；待上游节点恢复或提供公共节点配置后再启用。

- **做法**：本分支不再加载/修改 JNI 的 `libterracotta.so`，也不再复制或修改 `TerracottaAndroidAPI.java`。APK 内 `lib/arm64-v8a/libterracotta_daemon.so` 是 **官方未修改**的 Terracotta v0.4.2 Linux arm64 独立程序（官方 release 资产 `terracotta-0.4.2-linux-arm64-pkg.tar.gz` 内的 `terracotta-0.4.2-linux-arm64`，静态 musl，10,029,568 字节，SHA-256 `1CC03ED2CCAAB8A7B64E8EB375CCFB8C1D4CD28F4C1A242FE3B492522F9F4AAD`）；仅把文件名改为 `libterracotta_daemon.so` 供 Android 解包，**二进制内容未修改**。
- **不链接、独立进程**：应用不静态/动态链接陶瓦，也不加载其 JNI 库；需要联机时把该程序作为**独立子进程**启动（`--hmcl <portfile>` 集成模式），应用只经 `127.0.0.1` 的 HTTP API（`/meta`、`/state`、`/state/scanning`、`/state/guesting`、`/state/ide`）与其通信；联机页显示 `Terracotta © burningtnt · AGPL-3.0` 署名，关于/致谢页与 `assets/licenses/` 随附 AGPL 全文、本声明与源码链接。
- **依赖的例外**：Terracotta 的许可为 AGPL-3.0-or-later 并附例外：① 打包**未修改的二进制**且**不静态/动态链接**；或 ② 经**进程间通信接口**与**未修改的陶瓦程序**交互，并在界面明显处标识版权。本分支的用法同时满足 ①（未修改二进制、不链接）与 ②（HTTP IPC + 未修改程序 + 界面署名）。例外原文见 Terracotta README / PR #68（其措辞沿用 Authlib-Injector 的例外，**非法律意见**；正式发布前建议咨询律师确认其解释）。
- **官方程序本身的能力**：Terracotta 0.4.2 的房间使用 `--no-tun` + EasyTier 端口转发（`Argument::NoTun`/`PortForward`），不需要 VpnService/TUN。房主先在存档内“对局域网开放”，应用调用 `/state/scanning` 生成房间号；房客输入房间号后调用 `/state/guesting`，陶瓦建立本地端口转发（房客连 `127.0.0.1:<port>`），连接后 `guest-ok` 并由陶瓦 FakeServer 在本地广播 LAN 条目。
- **Android 10+ W^X 与 targetSdk 28**：未修改的陶瓦程序会把内嵌的 EasyTier 释放到 TMPDIR 再执行。Android 10+ 对 targetSdk ≥29 的应用禁止执行 app 数据目录里的文件；本机实测 targetSdk 35 时 `avc: denied { execute_no_trans }`（易梯无法启动，daemon 退出），targetSdk 28 时 `avc: granted`（`untrusted_app_27`），房主/房客链路正常。因此本 APK 的 `TARGET_SDK` 设为 **28**（见 `packaging/android/build_apk.py`），这是为保留“官方未修改程序 + 独立进程 + HTTP”方案的有意取舍；**仅适合侧载/自用，不适合 Google Play（Play 要求较新 targetSdk）**，Android 未来版本可能收紧。若不接受此取舍：改用上游 Play with Friends，或向陶瓦作者申请书面例外/Android 专用 daemon（链接 EasyTier、无需外部 exec）。minSdk 仍为 26。
- **对应源码**：本分支未修改 Terracotta，故没有需要按 AGPL 提供的修改源码；对应源码即上游 `burningtnt/Terracotta` **v0.4.2**（<https://github.com/burningtnt/Terracotta/tree/v0.4.2>），官方 release 资产 `terracotta-0.4.2-linux-arm64-pkg.tar.gz`（SHA-256 `845285FF264AC5FBC16DB1A1605AD190E7FA64196516068CC309DE5A1D2BF66D`）。AGPL 全文见 `LICENSES/AGPL-3.0-or-later.txt`。
- **App 自身代码**：本分支的 Rust HTTP 客户端/UI 与其它自有改动仍按 **PolyForm Shield 1.0.0 + Sunrise Additional Terms 1.0** 提供；陶瓦二进制按 AGPL 独立适用，不因打包在同一 APK 而把 App 整体置于 AGPL（依据上述例外）。0.9.0 归档线（整线 AGPL + 修改版陶瓦 JNI）与本分支无关，见 §6。

### OpenJDK 25（GPLv2 + Classpath Exception，随 APK 分发）
- APK 与源码包都带 `jre25-android-arm64.tar.xz`（AngelAuraMC `download_jre25` 的 OpenJDK 25.0.5 Android arm64 构建，未修改）；tar 内 `legal/` 含各模块许可证/Notice，`packaging/android/licenses/jre25/` 另附 GPLv2、Classpath Exception、Additional License Info、NOTICE。
- 对应源码：OpenJDK <https://github.com/openjdk/jdk>（25.0.5）；构建脚本与补丁：<https://github.com/AngelAuraMC/angelauramc-openjdk-build>。按 GPLv2 源码提供要求，源码可从上述地址获取；本分支未修改 JRE，原样再分发。

### 字体（SIL OFL 1.1）
- `zh.ttf` 为 Noto Sans SC 与 Geist 字重合并的字体（源码包与 APK 的 `lowbudget.zip` 内）；`OFL-NotoSansSC.txt`、`OFL-Geist.txt` 随源码包、APK `assets/licenses/` 与 `lowbudget.zip` 内 `assets/minecraft/font/` 分发。
- Geist 诊断字体 `assets/diagnostic-fonts/Geist-*.ttf` 附带 `OFL-Geist.txt`；`crates/sunrise-theme/fonts/OFL-*.txt` 见源码。

## 5. 更新、遥测、登录、签名（不使用 Starling/Sunrise 官方服务）

- 更新：本分支读取自己的站点 `https://starling.wenrongxx.top/version.json` / `beta.json`（`crates/sunrise-client/src/ha_launcher/update.rs`），不使用 Starling/Sunrise 官方更新服务。
- 遥测：Android 入口把 `SUNRISE_TELEMETRY_URL` 设为 `off`（`crates/sunrise-client/src/android.rs`）；`sunrise-heartbeat` 仅在官方桌面可执行文件注册，Android 分支不使用；不向 Starling/Sunrise 遥测服务器发送数据。
- 登录：Microsoft OAuth 设备码 / LittleSkin / 离线账户；不使用 Starling/Sunrise 登录服务。
- 签名：本分支 APK 使用自己的发布密钥签名（不是 Sunrise/Starling 官方签名），包名 `io.github.juanluci.horizonn.beta`（测试版）；不冒充官方包。
- 模组商店/编译服务：见 §4；它们是 Starling 上游公开服务（非登录/更新/遥测/签名服务），可自建（`SELF-HOSTING.md`）。

## 6. 与 0.9.0 正式版的关系

- 0.9.0 正式版（`wenrongxx/starling-zh-cn`）基于上游 Starling **v0.9.0（MIT）**，仓库/构建仍按 **AGPL-3.0-or-later** 发布；0.9.0 与 0.9.3 的许可不同，**互不并入**：0.9.0 仓库不包含本 0.9.3 代码；本 0.9.3 分支也不采用 AGPL 作为整体许可（Terracotta 等第三方的 AGPL 义务独立适用）。
- 0.9.3 beta 的公开仓库为 `wenrongxx/starling-zh-cn-beta`；每个 Release 附 APK、SHA-256、源码 zip 与本声明/许可。

## 7. 停止维护/归档

若本分支停止维护：不再发布新构建；已发布版本继续保留其许可/源码；不会把已获得的代码改成闭源/收费/广告产品；已分发副本的接收者权利不受影响。停止后不再使用 Sunrise 服务。

---

*最后更新：2026-12-28；对应构建 `0.9.3-zh-cn.22-beta.8`（build 65）。如有许可/归属问题请通过 beta 仓库 issue 联系。*
