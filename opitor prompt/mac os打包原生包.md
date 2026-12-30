请用 feature/call-livekit 最新代码构建 Opitor Mac Catalyst 原生包。

工作树：
/private/tmp/opitor-raster.ExN1/livekit

要求：
1. 先读仓库协作规约，核对分支、HEAD、远端最新提交、未提交改动和全部 worktree；安全同步 origin/feature/call-livekit，保留所有本地修改。
2. 构建 mobile/ 的 React Native Mac Catalyst 原生应用。不要打 desktop/ 的 Electron 包，不要用 iPad 兼容运行包代替。
3. 连接 https://staging.opitor.com，内置 Release JS，不依赖 Metro；不得误连生产或 localhost。
4. 复用现有私有构建目录：
   /private/tmp/opitor-native-catalyst-staging-9b482e12
   复用匹配的依赖、Pods 和 DerivedData，避免从零下载。
5. 构建源码必须来自最终提交。不能只改 source-commit 文件或只同步几个业务文件就宣称是最新版本；核对完整构建输入，并单独记录 Catalyst 构建补丁及 staging 配置。
6. 保留已验证的修复：
   - Mac Catalyst 客服列表不挂载 UIRefreshControl，手机仍支持下拉刷新。
   - 客服工作区使用真实聊天历史和配置进度。
   - 客服聊天与模拟试聊切换保留会话，不重复重建控制器。
   - 消息先显示，房间信息和配置进度不阻塞历史呈现。
   - 保留请求超时、错误重试和账号／组织隔离。
7. 不覆盖已有登录数据，不混入其他人的未提交修改，不修改用户权限，不部署 staging 或生产。
8. 先核对现有合法签名能力。Developer ID Application 与 Apple Distribution 不可混用；没有正式签名／公证能力时如实说明，不把 codesign 完整性通过说成 Gatekeeper 通过。
9. 使用独立、明确命名的版本和构建号，把新 DMG 放到 Downloads 的独立目录，不覆盖旧包。
10. 交付前实际核对：
    - Mac Catalyst、arm64 架构及所有嵌入依赖的最低系统要求；
    - 内置 JS、staging 地址、源码提交和包内版本；
    - codesign 完整性、Gatekeeper 结果、hdiutil verify；
    - 挂载 DMG，比对包内 App 与受测 App；
    - 原生启动、进入 AI 客服、试聊切回客服、返回消息。
    无法完成的检查明确列出，不能宣称已验证。

验证按改动范围执行，不跑无关全套测试。
如需修构建问题，仅做必要修改；未经要求不推送、不部署。

最后简短交付：
- DMG 可点击路径；
- 源码 SHA、分支、App 版本／构建号；
- SHA-256；
- 服务地址、架构、最低 macOS 要求；
- 签名／公证状态；
- 实际验证结果及未验证项；
- 遗留未提交改动。

已验证基线提交：
a7550c91703275cc6d2d60c244c40b396f4f407c
请以远端最新代码为准，保留该基线的修复。