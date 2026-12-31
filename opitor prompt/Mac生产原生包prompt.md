请从远端 origin/main 构建 Opitor macOS 生产原生包，目标是官网站外分发的 Mac Catalyst DMG。完成打包、签名、公证和可执行的验收后再交付。此次授权包括将本次构建产物提交给 Apple 公证。代码推送、官网上传、更新清单发布、staging 或生产部署均需另行授权。

1. 确认发布源码
先读 AGENTS.md、docs/COLLABORATION.md 的「开始与交付」和目标 SHA 下的 mobile/macos/release/BUILDING.md。核对分支、HEAD、所有 worktree、暂存与未提交改动。fetch 后查询远端 main，固定完整 SHA，从该提交完整导出到独立生产构建目录，核对构建输入。保留原工作树、暂存区和本地修改。

拿本次发布要包含的功能和修复清单对照 main。尤其是通话和 AI 客服修复，不能因为 feature/call-livekit 已打过 staging 包就假定 main 已包含。若必发功能缺失，列出对应提交或改动，保留生产候选结果供复核。不要临时把 feature 分支代码拼进生产包。

2. 准备生产构建
优先复用目标 SHA 中 mobile/macos/release/ 的 prepare-release.py、build-native.sh、release.py。先检查脚本里写死的旧版本、构建号、文件名及校验条件，只在隔离副本中做必要调整并记录补丁。由正式发行记录确定新版本和构建号。复用和锁文件、Xcode、目标平台及架构匹配的依赖、Pods 和构建缓存。

构建 mobile/ 的 React Native Mac Catalyst Release arm64 应用。内置 Release JS，运行不依赖 Metro。核对实际生效的 API、实时连接和通话服务指向 https://app.opitor.com。沿用正式版 Bundle ID、钥匙串命名空间、OAuth 回调和已获授权的 entitlements。避免改动已安装 App、登录数据和用户系统权限。

3. 正式签名与公证
核对发布团队的 Developer ID Application 签名身份、对应私钥和公证凭据。按仓库生产流程签署嵌入组件及 App，启用需要的 Hardened Runtime 和安全时间戳，完成 App 和最终 DMG 的公证与票据装订。只记录状态、结果和收据位置，不输出凭据。签名或公证条件不足时继续完成可做的候选构建和检查，把产物清楚标为内部候选，并列出正式发布还缺什么。

4. 验收并交付
核对包内完整 SHA、分支、版本、构建号、正式 Bundle ID、内置 JS 和服务地址。检查主程序与各嵌入二进制的实际架构、平台及最低系统要求。分别验证 codesign 完整性、Gatekeeper、公证票据和 hdiutil verify。只读挂载最终 DMG，比对包内 App 与受测 App，计算并复核最终 SHA-256。

启动本次产物，核对实际运行路径。使用获授权的测试会话，验证登录或会话恢复及本次发布涉及的关键路径，例如消息、AI 客服和通话。核对生产后端是否具备客户端所需接口。缺少授权会话或测试条件时列出未验证项，并说明是代码检查、自动化测试还是真实操作。只跑与发布范围相符的测试。

把 DMG 和 SHA256SUMS 放在 Downloads 下独立的 Opitor-Production-<版本>-<构建号>-arm64 目录。交付时附可点的 DMG 路径、完整源码 SHA、远端核对时间、版本和构建号、SHA-256、服务地址、最低 macOS、签名和公证状态、实际验证结果、未验证项，以及补丁和日志位置。注明原工作树的遗留改动。完成后把产物留在本地待发布。