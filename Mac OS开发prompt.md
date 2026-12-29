请在 /private/tmp/opitor-raster.ExN1/livekit 的 feature/call-livekit 分支继续开发。

目标：使用 Mac Catalyst 原生开发包预览移动端修改，连接本地 Metro，实现 React Native 页面热加载。

固定环境：
- Web：http://localhost:5174
- 后端：http://127.0.0.1:8788
- Mac 原生 App：Mac Catalyst arm64
- 本地 Metro：端口 5193
- 服务地址：staging 或我指定的本地服务
- 不切 main，不改生产，不自动换端口

请先：
1. 核对当前分支、HEAD、远端最新提交和未提交修改。
2. 复用现有 mobile/node_modules、Pods 和合法登录配置。
3. 检查是否已有 Mac Catalyst 开发构建目录；有就增量编译，没有就创建独立私有构建目录。
4. 保持登录钥匙串与正式包隔离，不清理我的现有登录数据。

启动方式：
1. 在 mobile/ 启动 Metro：
   OPITOR_BUILD=development npx expo start --dev-client --localhost
2. 使用 Mac Catalyst Debug/Development 构建连接 Metro 5193。
3. 启动原生 App 后确认能进入登录页和 AI 客服页面。
4. 修改 React Native 的 TS/JS 后验证 Fast Refresh。
5. 如果修改 Swift、Objective-C、原生模块、权限、Podfile 或 Xcode 配置，只做增量原生重编译。

本轮只处理我明确指定的功能，不要顺手改其他页面。完成后告诉我：
- Metro 是否启动；
- 原生 App 是否连接成功；
- 哪些修改支持热加载；
- 哪些修改需要重新编译；
- 当前构建目录、分支和提交 SHA；
- 是否有未提交改动。





**iPhone 18 Pro 和 Mac Catalyst 原生开发包都使用同一个 Metro 服务器**，例如：

```
cd /private/tmp/opitor-raster.ExN1/livekit/mobile
OPITOR_BUILD=development npx expo start --dev-client --localhost
```

然后：

- Xcode 选 iPhone 18 Pro，运行 Development/Debug。
- Mac Catalyst 运行同一个 Development/Debug App。
- 两个原生端都从 Metro 加载 React Native 的 TS/JS，保存后一起 Fast Refresh。

需要重新编译的仍然是 Swift、Objective-C、原生模块、权限、Podfile 和 Xcode 配置。Web 端继续使用 Vite `5174`，因为它不是 Metro。

现在还需要把 Mac Catalyst 的 Development scheme 和 Metro 端口配置补齐，之后就能统一使用。