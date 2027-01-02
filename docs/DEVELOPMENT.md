# 开发与发布

本文面向开发者和发布维护者。安装和使用说明见 [README](../README.md)。除注明在 Rust 工程执行的命令外，以下命令均在 Android 项目根目录执行。

## 项目结构与原生库来源

Android 端使用 Kotlin/XML 界面、Java JNI/音频适配，以及 Rust 网络与会话核心。

Rust 核心位于独立仓库 `vnt-dev/vnt-remote`。安卓 0.4.2（versionCode 7）的 GitHub Actions 默认检出同名标签 `v0.4.2` 到 `rust-core/`，再通过 `-Pvnt.rustDir` 交给 Gradle。联调尚未发布的核心时，通过 `rust_ref` 指定包含虚拟屏和键盘映射的提交。Gradle 调用 cargo-ndk，从 `crates/vnt-android`（Cargo 包 `vnt-android`）及其依赖编译 `libvnt_remote_android.so`，分别生成 `arm64-v8a` 和 `x86_64` 库并打入 APK。源码仓库和版本可通过下文的 Actions 参数覆盖。`build-info.txt` 记录两个仓库的提交 SHA 和所选核心版本。

0.4.2 使用共享 Rust 核心的协议版本 5、输入顺序和媒体恢复。直连与 VNT 都使用 QUIC，网络纠错由核心自动协商。JNI 根据 `serverNodeId` 识别 VNT 节点。旧设备的 `transport` 与画质设置中的 `fec` 自动忽略，再次保存时移除。JNI 请求显式发送 `encoderMode`（`auto` / `hardware` / `software`）、`chromaSampling=420`、`hdr=false` 和绝对坐标鼠标模式。旧配置没有 `encoderMode` 时取 `auto`；显式编码模式由核心校验被控端握手确认。Android 尚未验证 HDR/4:4:4 解码与呈现，所以不声明这些能力。适配边界与取舍见 [适配笔记](../.agents/notes/implemented/feature/2026-12-12-android-0.2.0.md)。

## 构建


安装当前稳定版 Rust、Android SDK 37、NDK 28.2.13676358、JDK 25。此工程使用 AGP 9.5.3 内置的 Kotlin 支持，并在 `build.gradle.kts` 中指定 Kotlin Gradle 插件 2.5.0，以避免默认插件的 Gradle 弃用 API。

```sh
rustup target add aarch64-linux-android x86_64-linux-android wasm32-unknown-unknown
cargo install cargo-ndk --version 4.1.2 --locked
android --sdk="$ANDROID_HOME" sdk install platforms/android-37.0
android --sdk="$ANDROID_HOME" sdk install ndk/28.2.13676358
```

在未纳入版本控制的 `local.properties` 中设置两个工程的位置：

```properties
sdk.dir=/absolute/path/to/Android/sdk
vnt.rustDir=/absolute/path/to/vnt-remote
```

也可通过 `-Pvnt.rustDir=/path/to/vnt-remote` 和 `ANDROID_HOME` 构建。未配置 Rust 路径时，默认寻找同级 `../vnt-remote`。Cargo 从 `CARGO_HOME/bin` 或默认的 `~/.cargo/bin` 查找，Windows 使用 `cargo.exe` 与系统 PATH 分隔符；Windows 执行 `gradlew.bat`。

```sh
git -C ../vnt-remote describe --tags --exact-match HEAD  # 本版应为 v0.4.2
./gradlew :app:assembleDebug :app:testDebugUnitTest :app:assembleDebugAndroidTest :app:lintDebug
python3 scripts/check-native.py app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

Gradle 自动运行 cargo-ndk，生成两种 ABI。Debug 的 Rust 代码也使用 opt-level=2；Release 使用 Rust workspace 的 LTO/单代码生成单元配置。不同变体的 Cargo 缓存与 JNI 输出相互独立，Rust 源码和 Cargo.lock 参与增量检查。APK 和 ELF 均检查 16 KB 对齐；构建时拒绝未解析的 native 符号。

依赖版本集中在 `gradle/libs.versions.toml`。lint 将警告视为错误，CI 同样运行 `:app:lintDebug`，不使用项目级忽略或 baseline。`SecureStore.save` 使用 KTX `edit {}` 默认的 `apply()`，立即更新进程内配置并异步写盘，不再需要 `UseKtx` 例外；返回不表示持久化完成，也不提供后台写盘失败通知。加密与密钥访问异常仍向调用方传播，取舍见[安卓配置异步写盘](../.agents/notes/implemented/simplification/2026-12-12-android-async-settings.md)。JDK 25 签名校验使用 `java --enable-native-access=ALL-UNNAMED -jar "$ANDROID_HOME/build-tools/36.0.0/lib/apksigner.jar" verify --verbose app.apk`，显式启用签名库所需的原生访问。

上述 SDK 安装命令使用当前 command-line tools 的 Android CLI。旧版 `sdkmanager` 可使用分号包名；新版兼容入口不再按旧方式处理该参数，CI 使用 `android sdk install` 的斜线包名。

正式发布使用 `:app:assembleRelease`，并按发行流程提供签名；不要将 Debug 签名用于生产。

## GitHub Actions 打包

推送 `v*` 标签会触发 `.github/workflows/build-apks.yml` 构建正式签名的 Release。工作流校验两个 APK 的 `versionName` 与标签一致后，自动创建对应的 GitHub Release，上传两个 APK、`SHA256SUMS` 和 `build-info.txt`，并生成发布说明。带预发布后缀的标签使用 GitHub 的 Pre-release 标记且不设置为 Latest。重跑同一标签时更新已有 Release 的同名附件。发布使用工作流自带的 `GITHUB_TOKEN`，构建任务已声明 `contents: write` 权限，无需额外发布 Token。普通分支推送不会触发打包。同步发布的顺序和验证见[安卓与桌面同步预发布](../.agents/notes/implemented/process/2026-12-13-android-prerelease.md)。

也可在 **Actions → Build Android APKs → Run workflow** 手动选择 `debug` / `release`。手动构建只有在选择 `v*` 标签且构建类型为 `release` 时才发布 GitHub Release；其余情况仅上传 Artifacts。所有构建的产物均可在该次运行的 **Artifacts** 下载，保留 30 天。

每次仅输出 `arm64-v8a`、`x86_64` 两个独立 APK，以及 SHA-256 校验和、Android/Rust 提交信息。当前仅支持这两种 64 位架构。工作流运行 `testDebugUnitTest`（当前 AGP 默认仅为 Debug 创建单元测试任务），并检查每个 APK 的签名、实际 ABI、JNI 导出和 16 KB 对齐。标签不会自动修改应用版本。发布前需在 `app/build.gradle.kts` 递增 `versionCode`、更新 `versionName`，并使用与 `versionName` 一致的标签，例如 `v0.4.2-rc.1` 或 `v0.4.2`。设置页通过当前仓库的 GitHub Releases latest API 检查正式版，以语义版本比较标签与实际安装的 `versionName`，不按发布时间判断升级。预发布不会推送给正式版用户。保留现有 APK 附件命名，以便按设备 ABI 选择下载。下载通过外部浏览器完成，安装仍由用户确认。

在仓库 **Settings → Secrets and variables → Actions** 配置下列参数。

| 类型 | 名称 | 内容 |
| --- | --- | --- |
| Secret | `ANDROID_KEYSTORE_BASE64` | 正式签名 `.jks` / `.keystore` 文件的 Base64（整个文件） |
| Secret | `ANDROID_KEYSTORE_PASSWORD` | 密钥库密码 |
| Secret | `ANDROID_KEY_ALIAS` | 签名密钥别名 |
| Secret | `ANDROID_KEY_PASSWORD` | 签名密钥密码 |
| Secret（可选） | `VNT_RUST_TOKEN` | Rust 仓库私有时必填：具有该仓库 Contents 只读权限的 fine-grained PAT；组织需批准时先完成批准 |
| Variable（可选） | `VNT_RUST_REPOSITORY` | Rust 源码仓库，默认 `vnt-dev/vnt-remote` |
| Variable（可选） | `VNT_RUST_REF` | Rust 分支、标签或提交 SHA，默认 `v0.4.2`。覆盖时需重新验证与安卓 0.4.2 的兼容性，正式发布可固定完整提交 SHA |

Debug 不需要四个签名 Secret。Release 缺少任意一个签名参数会立即失败。私有 Rust 仓库不能只依赖本仓库自动生成的 `GITHUB_TOKEN`；公开 Rust 仓库无需配置 Token。手动运行的 `rust_ref` 可以覆盖 `VNT_RUST_REF`。

已有正式签名证书请继续使用，以保证用户可以覆盖安装。尚无证书时，在本地交互式生成并妥善备份（命令会询问密码）：

```sh
keytool -genkeypair -v -keystore vnt-release.jks -alias vnt-remote \
  -keyalg RSA -keysize 3072 -validity 10000
# macOS：复制 Base64 到剪贴板，粘贴为 ANDROID_KEYSTORE_BASE64
base64 -i vnt-release.jks | tr -d '\n' | pbcopy
# Linux：输出 Base64，自行复制
base64 -w 0 vnt-release.jks
```

上例 `ANDROID_KEY_ALIAS` 为 `vnt-remote`，两个密码按生成时的实际值填写。密钥文件、密码和 Base64 内容均不要提交到 Git。CI 的签名信息通过环境变量注入，且禁用 Gradle configuration cache。需要在本地生成同样的两个独立 APK 时，使用 `./gradlew -Pvnt.splitApks=true :app:assembleDebug`；不传该参数仍只生成原有通用 APK。

## 回归与合成链路测试

默认启动入口为 `SharedMobileActivity`，加载 Rust 仓库 `vnt-mobile-ui` 构建的同一套离线 Dioxus 工作区；Android 只承接原生 Surface、触摸、系统输入、音频和 Keystore 存储。设备、网络、画质和映射编辑策略由 `vnt-mobile::workspace` 校验。`MainActivity` 仍用于既有原生工作区的兼容回归，不再作为启动入口。共享界面回归使用 `SharedMobileInstrumentedTest`，同时核对安装包的启动入口、配置保存和重建恢复；历史回归仍按各测试类的实际覆盖范围解释。

共享模块与验收边界见 Rust 仓库的 `.agents/notes/implemented/architecture/2026-12-30-shared-mobile.md`。连续重连的原生堆与线程上限仍为 64 MiB、8 个线程；界面切换不代表先前超限已修复。


在 Rust 工程运行：

```sh
cargo test -p vnt-proto -p vnt-net -p vnt-link -p vnt-client -p vnt-android --lib
cargo test -p vnt-net --test overlay --test video_repair
cargo test -p vnt-host --lib
cargo test -p vnt-remote --lib
cargo run -p vnt-remote --example android_fixture
```

合成服务只发布生成画面，当前默认关闭音频，不读取真实桌面、注入输入或写系统剪贴板；监听 39875，测试密码为 `android-test`，十分钟后退出。不要将此测试服务暴露到公网。

在 Android 工程运行：

```sh
./gradlew :app:connectedDebugAndroidTest
# 确认上述合成服务输出 listening 后，模拟器通过 10.0.2.2 访问宿主机：
adb shell am instrument -w -e fixtureHost 10.0.2.2 \
  -e class com.rustvnt.remote.Desktop020InstrumentedTest \
  com.rustvnt.remote.test/androidx.test.runner.AndroidJUnitRunner
# 完整交互回归，并加入十次重连与 native 内存/线程回落检查：
adb shell am instrument -w -e fixtureHost 10.0.2.2 -e reconnects 10 \
  -e class com.rustvnt.remote.ControllerInstrumentedTest#syntheticHostStreamsAcrossSavedProfilesAndSurfaceRecreation \
  com.rustvnt.remote.test/androidx.test.runner.AndroidJUnitRunner
```

仪器测试覆盖 Keystore、JNI 参数校验/旧句柄、连接取消、Activity 重建。`Desktop020InstrumentedTest` 使用新设备和三类旧设备配置（TCP、混合、QUIC），断言直连实际使用 QUIC。测试请求 H.264 软件编码、640×360/15fps、SDR 4:2:0，验证实际解码输出、运行时编码器统计，以及后台/前台和 Surface 重建后的同一会话恢复。较低负载用于功能兼容验证，不能替代性能验收。

0.4.2 只使用硬件视频解码器。`Desktop020InstrumentedTest` 在旧配置中传入 `hardwareDecode=false`，检查实际解码器仍在 `CodecProbe` 返回的硬件列表中，同时核对被控端使用软件编码。没有匹配的硬件解码器时，连接界面显示原因。模拟器视频回归需要支持所选格式的 MediaCodec 和能及时呈现 Surface 的图形后端。可用 `-gpu host` 运行功能测试，持续交付率在真机测量。

不提供 `fixtureHost` 时，依赖服务的测试会通过 assumption 跳过。音频回归使用合成服务的 `--audio` 参数，在默认静音服务退出后启动。用例逐一加载 TCP、混合、QUIC 三类配置，检查非静音 PCM 和至少 100 毫秒的 AudioTrack 播放进度。

```sh
# 在 Rust 工程运行
cargo run -p vnt-remote --example android_fixture -- --audio
# 在另一个终端运行
adb shell am instrument -w -e fixtureHost 10.0.2.2 \
  -e class com.rustvnt.remote.RemoteAudioInstrumentedTest \
  com.rustvnt.remote.test/androidx.test.runner.AndroidJUnitRunner
```

## 性能复测

在能力支持 1080p60 硬解的真机上使用 Release，记录手机型号、系统版本、解码器、电脑编码器、传输方式和网络条件。预热后采样至少 60 秒，记录显示输出 FPS、队列等待与解码耗时、RTT、码率、CPU、温升和 `adb shell dumpsys meminfo com.rustvnt.remote`；重复十次连接/断开检查内存和线程能否回落。

界面的 FPS 是提交到 Surface 的解码输出数量；解码耗时从输入提交计至输出取出，队列等待从网络帧交付计至输入提交。它们不等于物理屏幕呈现延迟或完整远控端到端延迟。请用 Perfetto / 录屏时间标记另测完整链路。

模拟器结果仅用于功能验证。真机 1080p60、HEVC/AV1、真实键鼠/IME、Windows 锁屏/UAC、多屏热插拔和真实 VNT 订阅/中继仍应在对应设备与服务环境验收。
