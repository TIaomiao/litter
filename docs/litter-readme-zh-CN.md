# Litter 中文介绍

这是一份面向中文开发者的非官方中文介绍，帮助快速了解 Litter 的定位、仓库结构、开发入口和贡献方式。项目细节仍在快速变化；如果本文和英文文档不一致，请以英文 [README.md](../README.md)、[CONTRIBUTING.md](../CONTRIBUTING.md)、[docs/DEVELOPMENT.md](DEVELOPMENT.md)、[AGENTS.md](../AGENTS.md) 和 [LICENSE](../LICENSE) 为准。

## 这个项目是什么

Litter 是 [Codex](https://github.com/openai/codex) 的 iOS + Android 原生客户端。它可以连接本地或远程 Codex server，管理 sessions，并让你在手机上运行 agentic coding workflows。

从当前仓库说明看，Litter 的重点是移动端原生体验，而不是把网页简单套进应用里。iOS 和 Android 共享同一个 Rust core，并通过 UniFFI 生成 Swift / Kotlin bindings。

## 适合谁

这个项目可能适合：

- 想在手机上查看或管理 Codex 会话的人。
- 已经有本地或远程 Codex server，并希望通过移动端连接它的开发者。
- 想研究移动端 AI coding agent 客户端架构的人。
- 对 Swift、Kotlin、Rust、UniFFI 跨平台架构感兴趣的人。
- 想了解 iOS / Android 如何共享一套 Rust 业务逻辑，同时保持平台 UI 原生化的人。

## 它不是什么

为了避免误解，Litter 不是：

- 普通的网页壳或 WebView 包装。
- OpenAI 官方产品；请以项目 README 和上游 Codex 文档为准。
- 零配置的“保姆式”工具。构建和调试需要 Xcode、Rust、Android 工具链等开发环境。
- 保证适合完全没有开发环境经验的新手的入门项目。

如果你不确定某个能力是否已经稳定支持，请以英文 README 和当前代码为准。

## 快速开始

英文 README 给出的快速构建入口如下：

```bash
make ios-device-fast        # 快速 iOS 真机构建
make ios-sim-fast           # 快速 iOS 模拟器构建
make android-emulator-fast  # 快速 Android 模拟器构建
```

这些 target 适合本地开发时快速迭代。完整依赖、环境准备、更多构建命令、TestFlight / App Store 发布、SSH 连接方式等，请阅读 [docs/DEVELOPMENT.md](DEVELOPMENT.md)。

常见 Make targets：

| Target | 作用 |
| --- | --- |
| `make ios-device-fast` | 快速 iOS 真机构建，使用 raw staticlib。 |
| `make ios-sim-fast` | 快速 iOS 模拟器构建。 |
| `make ios` | 完整 iOS package lane，包括 device、sim 和 xcframework。 |
| `make android-emulator-fast` | 快速 Android 模拟器构建。 |
| `make android` | 完整 Android 构建流程。 |
| `make rust-check` | 对共享 Rust crates 运行 host `cargo check`。 |
| `make rust-test` | 对共享 Rust crates 运行 host `cargo test`。 |
| `make bindings` | 重新生成 UniFFI Swift + Kotlin bindings。 |
| `make xcgen` | 从 `apps/ios/project.yml` 重新生成 Xcode project。 |
| `make watch-register` | 为新配对的 Apple Watch 注册开发者 portal，重复运行是幂等的。 |
| `make clean` | 删除构建产物。 |

如果你是第一次 checkout，请先看 [docs/DEVELOPMENT.md](DEVELOPMENT.md) 的 prerequisites。文档中特别提醒：iOS 构建需要完整 Xcode.app，Rust 应通过 rustup 安装，且 Android 构建需要 Java、Android SDK 和相关 build tools。

## 仓库结构

当前 README 中列出的主要目录如下：

```text
apps/ios/                  iOS app，Litter scheme；project.yml 是 Xcode project 的源头
apps/android/              Android app，使用 Compose UI 和 Gradle build
shared/rust-bridge/
  codex-mobile-client/     共享 Rust client crate + UniFFI surface，供 iOS 和 Android 使用
  codex-ios-audio/         iOS-only audio / AEC crate
shared/third_party/codex/  上游 Codex submodule
patches/codex/             构建时应用到上游 Codex 的本地 patch set
tools/scripts/             跨平台辅助脚本
```

结合 AGENTS.md，可以这样理解：

- `apps/ios/`：iOS 应用代码。SwiftUI screens 主要在 `apps/ios/Sources/Litter/Views/`，app state / session 相关模型在 `Models/`，Swift 到 Rust 的桥接文件在 `Bridge/`。
- `apps/android/`：Android 应用代码。Compose UI 和 screens 在 `app/src/main/java/com/litter/android/ui/`，状态、server / session manager、SSH、websocket transport 等在 `state/`。
- `apps/android/core/bridge/`：Android UniFFI bootstrap 和 Rust bindings 相关桥接层。
- `shared/rust-bridge/codex-mobile-client/`：iOS 和 Android 共用的 Rust client library，是新的移动端 runtime 逻辑主要所在位置。
- `shared/rust-bridge/codex-bridge/`：legacy C-FFI support；根据 AGENTS.md，不建议在新的移动端 runtime 功能中使用。
- `shared/third_party/codex/`：上游 Codex submodule。
- `patches/codex/`：本仓库维护的 Codex patch set。
- `tools/scripts/`：构建、发布、反馈抓取等辅助脚本。

## 架构简述

Litter 的核心思路是：iOS 和 Android 共享 Rust core，平台层尽量保持 thin。

- `shared/rust-bridge/codex-mobile-client/` 是共享 Rust 移动端 client crate。
- Rust 通过 UniFFI 暴露 Swift / Kotlin bindings。
- iOS 和 Android 的平台代码主要负责 UI、权限、通知、平台 API、音频 / session API 等。
- session state、thread state、streaming、hydration、discovery、auth / account、SSH、reducer / store 等共享逻辑优先放在 Rust 中。
- 如果某个状态、事件类型或 payload 形状同时影响两端，通常应在 Rust 中建模为 UniFFI-safe 的 enum / record，而不是在 Swift / Kotlin 中解析字符串。

如果你想理解架构细节，建议优先阅读 `shared/rust-bridge/codex-mobile-client/`，再看 iOS / Android 的薄桥接层。

## 贡献建议

根据 README 和 CONTRIBUTING.md，Litter 目前处于活跃开发阶段，内部 API 和方向可能经常变化。提交 PR 前建议注意：

- 先阅读 [CONTRIBUTING.md](../CONTRIBUTING.md)。
- 小而具体的 PR 更容易被接受。
- 一个 PR 尽量只解决一个明确问题。
- 避免大范围重构、样式化改动、无关重命名或格式化。
- 如果是非简单改动，先开 issue 讨论。
- 不要把依赖升级和功能 / bug fix 混在同一个 PR。
- 功能改动要尽量贴合现有架构，尤其注意 iOS 和 Android 的 parity。
- 如果改动涉及共享状态、session、streaming、hydration、discovery、auth 等逻辑，优先考虑是否应放在 Rust shared layer，而不是分别写在 Swift / Kotlin 中。

如果你只是想做第一次贡献，文档补充、错别字修正、非常小的 bug fix，通常比大功能或重构更适合作为起点。

## 许可

Litter 使用 GNU General Public License version 3，并在 GPLv3 section 7 下增加了针对 Apple App Store 和 Google Play 分发渠道的额外许可说明。

这只是中文概述，不构成法律建议。完整、准确的许可证内容请以 [LICENSE](../LICENSE) 文件为准。

## 给中文开发者的阅读路线

如果你是第一次阅读这个仓库，可以按下面顺序了解：

1. [README.md](../README.md)：先了解项目定位、快速开始、仓库结构和主要 Make targets。
2. [docs/DEVELOPMENT.md](DEVELOPMENT.md)：了解本地开发环境、构建命令、SSH 连接和发布流程。
3. [CONTRIBUTING.md](../CONTRIBUTING.md)：了解项目当前接受什么类型的贡献。
4. [AGENTS.md](../AGENTS.md)：了解仓库结构、架构边界、实现位置和开发约定。
5. `apps/ios/` 或 `apps/android/`：根据你熟悉的平台阅读原生 UI 和桥接代码。
6. `shared/rust-bridge/codex-mobile-client/`：理解共享 Rust runtime、store、reducer、RPC、discovery、SSH 等核心逻辑。

如果本文没有覆盖某个细节，或者你发现本文和英文文档不一致，请以英文 README 和对应源码为准。
