# Agent Note: 安卓构建警告与系统窗口边界

Status: implemented

本篇的 SecureStore 同步提交和 UseKtx 例外已由[安卓配置异步写盘](../simplification/2026-12-12-android-async-settings.md)替代，下文保留原决定的约束与理由。其他警告修复、备份排除和窗口边界仍适用。

## Problem

安卓 0.2.0 首轮交付有 74 项 lint 警告，另外有系统栏颜色 API 弃用和原生死代码告警。用户要求修复警告。报告暴露的行为问题包括 Manifest 固定方向、未绑定 Android 12 数据迁移规则，以及嵌套权重重复测量；单纯关闭检查无法消除这些问题。

## Decision

AGP 9.5.3、Kotlin Gradle 插件 2.5.0、Core KTX 1.19.1、AppCompat 1.8.0、Material 1.14.0、Lifecycle 2.11.1 和 DrawerLayout 1.2.0 取自稳定版，依赖全部通过版本目录声明。AGP 9.5.3 默认带入的 Kotlin Gradle 插件 2.2.10 调用 Gradle 已弃用的 `Configuration.setVisible()`；升级 Kotlin 插件后保留 AGP 稳定版，不屏蔽 Gradle 弃用检查。布局文案及版本格式放入字符串资源；删除没有引用的模板图标、背景和颜色，保留应用实际使用的 VNT 图标。状态文字最小为 11sp。

主页的左右分区与工具栏/表单、远控画面与全屏侧栏使用相对位置约束，避免嵌套权重的重复测量。系统栏采用 WindowCompat.enableEdgeToEdge，并由根窗口的 WindowInsets 分发统一设置工作区与抽屉边距；非全屏避开系统栏、刘海与输入法，全屏仅避开刘海与输入法。画面显示和输入继续共用 RemoteCanvas 视口，不在多个层级重复扣除安全区域。

Manifest 不声明固定方向。小屏单窗口继续按页面请求主页竖屏、远控横屏；最小宽度至少 600dp 的设备及多窗口使用系统方向。Android 16 的大屏方向策略不再与应用 Manifest 冲突。

应用配置依赖 Android Keystore，不具备跨设备密钥迁移流程。旧版 fullBackupContent 与 Android 12 起的 cloud-backup / device-transfer 均显式排除应用存储域，并保留 allowBackup=false。SecureStore 保留同步 commit 及其布尔结果检查，写入失败仍向调用方报告错误。该方法单独标注不适用的 UseKtx 建议并注明原因；没有关闭项目级检查或建立 lint baseline。

原生桌面音频的 PCM 转换、重采样和 Player 只在 Windows、macOS 或单元测试中编译。安卓保留自身的 Opus、抖动缓冲和 AudioTrack 适配。VNT 客户端从不构造的旧 FastReg 请求分支只参与线格式回归，生产响应解码保持可用。修复已包含在 Rust 核心 Beta 6 中，构建来源见[安卓与桌面同步预发布](../process/2026-12-13-android-prerelease.md)。

lint 将警告视为错误，CI 每次打包运行 lintDebug。JDK 25 的签名检查通过 java --enable-native-access=ALL-UNNAMED 显式开启 Conscrypt 所需的原生访问，不再依赖 SDK 启动脚本的默认 JVM 权限。

## Alternatives considered

- 为每种警告加入忽略项能迅速恢复绿色报告，但会留下旧 API、无效备份配置和重复测量，本次修复实际源代码与配置。
- 将 SecureStore 改成 KTX edit(commit = true) 可缩短保存代码，但该扩展返回 Unit，无法保留提交失败检查；采用显式 Editor 和检查 commit 返回值。
- 完全跟随系统方向能简化手机与平板的分支，但会改变既有手机远控交互；只让大屏和多窗口使用系统方向，手机继续保留已验证的页面方向。

## 关联笔记审计

检索安卓活跃笔记，只有[安卓 0.2.0 适配](../feature/2026-12-12-android-0.2.0.md)部分重叠；它持有协议、编码选择与 Surface 代次，本篇持有警告修复及窗口/存储边界。共享 Rust 媒体笔记继续持有桌面音频生命周期，不更改桌面后端路线。

## Testing

最终 Debug 和 Release 的 lint 均为 No issues found（0 errors、0 warnings）。Gradle 弃用调用栈确认问题来自 Kotlin Gradle 插件 2.2.10；切换为 2.5.0 后，Gradle 9.9.4 开启 `--warning-mode fail` 可完成双 ABI Debug、Release、23 项 Kotlin 单测与仪器测试 APK 构建，没有 Gradle 弃用警告。双 ABI Debug 和 Release APK 均通过版本、JNI、MediaCodec 链接和 16 KB 对齐检查；47 项模拟器仪器测试中 43 项通过、4 项因未提供网络夹具而按 assumption 跳过。使用静音桌面夹具的键盘与 0.2.0 视频播放测试通过；控制器缩放回归在媒体解码器事件断言处仍有失败，未作为通过项目统计。Rust 安卓核心 8 项、音频 11 项通过，2 项实际音频设备测试按原有 ignore 跳过；VNT FastReg 线格式回归 1 项通过。两个原生补丁在干净标签上应用后与当前源文件一致，重复执行不改写源码。

Android 36 / 16 KB 页大小、宿主 GPU 模拟器普通仪器测试为 43 项通过、4 项缺少 fixtureHost 跳过；把本次模拟器 density 改为 200 后，大屏方向与工作区 3 项测试通过，测试后恢复 density。全屏键盘测试截图显示按键与侧栏分区正确。H.264 软件编码三传输联调通过（16.244 秒）；默认硬件编码的完整缩放、全屏、Surface 与前后台回归复跑通过（22.323 秒）。两种 ABI 的签名、六个 JNI 导出、MediaCodec 链接和 ELF/APK 16 KB 对齐检查通过，JDK 签名检查同样无警告。

失败记录保持可查：首轮普通套件中两项因系统 SystemUI ANR 对话框占据焦点而失败，重启模拟器后针对性 10 项及完整套件均通过。第一次默认硬件编码联调在混合模式缩放期间记录到一次解码器重建，主机同一时段调节视频预算；原测试不变复跑通过，但不能据此宣称长时间网络压力和真实设备性能已验收。

结果位于未跟踪的 build/tools/warnings：gradle-final.log、lint-gate.log、instrumentation-final.log、instrumentation-tablet.log、desktop020-final.log、controller-retry.log、apk-verification-final.log；失败对照为 instrumentation-first.log、controller-final.log 和相应 logcat。更新后的交付包位于 build/delivery/0.2.0，上一轮 APK 与校验和保留在 build/delivery/0.2.0-before-warning-fix。

## Consequences

警告对应的冗余代码和过时配置被移除，构建输入更集中。窗口边界从 DrawerLayout 隐式处理转为应用显式处理，需要同时回归普通页面、全屏、输入法和大屏。依赖升级可能改变控件的默认行为，既有仪器测试必须重新运行。数据仍保存在原设备，不提供跨设备自动迁移；将来若提供可导出的密钥和配置格式，必须一起重新评估备份规则。
