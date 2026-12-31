请从 origin/main 构建 Opitor iOS 正式版，交付可用 Transporter 上传到现有 App Store Connect 应用的 IPA。本次只在本地归档、导出和验证。完成后由我在 Transporter 里上传。上传、分配 TestFlight 测试组、送审和公开发布是各自独立的操作，按我当次明确授权执行。

1. 确认源码与版本
先读 AGENTS.md、docs/COLLABORATION.md 的「开始与交付」，以及 docs/product/mobile-native-20261208/15-交接给lijin.md 的正式打包章节。核对所有 worktree、分支、HEAD、暂存和未提交改动。fetch 后查询远端 main，固定完整 SHA，在独立构建目录从该提交准备完整输入。保护原工作树和登录数据。对照本次要发布的功能，确认改动已进入这个 SHA。

版本号和构建号以本次发布计划、App Store Connect 已用记录为准。优先用已授权的只读方式查，查不到时以我提供的最后已用构建号为准。按目标提交现行的版本来源同步 iOS 主 App、分享扩展及实际生效的 Expo/JS 元数据。核对归档和 IPA 的实际值。沿用现有 App Store Connect 条目和分发方式。

2. 配置并归档
用 mobile/ 的 React Native iPhone/iPad 真机生产工程。在 mobile/ios 使用 Opitor.xcworkspace、Opitor scheme、Release 和 generic/platform=iOS 归档成 .xcarchive，同时保存 dSYM 和 JS sourcemap。按锁文件复用匹配的 Node 依赖、Pods 和 DerivedData。保留源码 SHA、环境配置和必要构建补丁的记录。

核对 OPITOR_BUILD=production、OPITOR_PREFLIGHT=0、实际服务地址 https://app.opitor.com，使用已有的正式 Firebase iOS 配置。主 App Bundle ID 为 com.capsolar.adjutant，分享扩展为 com.capsolar.adjutant.share，团队为 L3D74G3ZF2。以现有正式配置核对 OAuth 回调、App Group、钥匙串及推送权限。内置 Release JS，运行不依赖 Metro。凭据只从已授权的私有位置读取，日志不输出值。

3. 导出本地 App Store IPA
先核对 Xcode/SDK 是否满足 Apple 当前上传要求，并核对团队访问权限、分发签名和主 App/扩展的 provisioning。沿用仓库已验证的自动签名方式。优先用 xcodebuild -exportArchive，ExportOptions 采用 method=app-store-connect、destination=export、signingStyle=automatic、teamID=L3D74G3ZF2、manageAppVersionAndBuildNumber=false。正式发布候选使用 testFlightInternalTestingOnly=false，以便同一构建后续可用于送审。改为仅供内部测试时，按本次指令单独设置。缺少登录、钥匙串授权或签名条件时，继续完成可做的检查，并指出需要我处理的具体一步。

4. 验证实际导出的 IPA
运行仓库的 iOS 定向产物守卫，例如 node mobile/tooling/check-store-bundles.cjs --ios <xcarchive> --ios-map <sourcemap>。再解包最终 IPA，检查主 App 和分享扩展的版本、Bundle ID、Team、签名与描述文件、实际架构和最低 iOS 要求。核对内置 JS、正式服务地址、正式推送配置、主 App 的 production APNs 和分发包禁用调试权限。核对归档、dSYM、sourcemap 与最终 IPA 的对应关系。测试仅覆盖本次变更和必要冒烟，有授权设备时验证启动及本次发布涉及的关键路径。列出没做的真机检查，包括适用时的覆盖升级保留登录、推送和分享扩展。App Store 分发 IPA 的真机安装通过 TestFlight 等对应渠道验收。

5. 交付
在 Downloads 的独立 Opitor-iOS-Production-<版本>-<构建号> 目录交付 IPA 和 SHA256SUMS，保留归档、符号、sourcemap、构建及验证日志。回复首行给 IPA 的可点击绝对路径，然后列出完整源码 SHA、版本/构建号、Bundle ID、服务地址、最低 iOS、签名验证、SHA-256、实测与未验证项、归档和日志路径、遗留修改。默认交付状态为「本地已导出，待 Transporter 上传」。若另获上传授权，分别报告 Transporter 交付结果及 App Store Connect 处理状态。