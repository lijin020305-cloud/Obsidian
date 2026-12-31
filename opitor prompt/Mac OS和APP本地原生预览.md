**iPhone 18 Pro 和 Mac Catalyst 现在都连到同一份 Metro 5193，Web 5174 和 API 8788 正常。**

- Xcode 打开 `mobile/ios/Opitor.xcworkspace`，选择 `OpitorMetro` scheme 和 iPhone 18 Pro，按 Run。Mac Catalyst 首次构建已成功并启动。
- 我已实测 iPhone 保存 TSX 后立即刷新，App 没有重启。Metro 也确认同时识别 iPhone 18 Pro 和 Catalyst 两个原生客户端。
- 原来的 `Opitor Preview` Release 包保留，Debug 使用独立标识。Web、API 和模拟器均返回正常。
- 分支 `feature/call-livekit`，HEAD 和远端一致：`a7550c91703275cc6d2d60c244c40b396f4f407c`。已有业务改动及本次开发入口均未提交，也未推送。
- 两端当前登录账号可能不同。已确认各自连接与热刷新入口，未改动登录会话。

之后改 React Native 的 TS/JS 会热刷新；改 Swift、原生模块或 Xcode 配置时需重新构建。入口说明在 [README.md](/private/tmp/opitor-raster.ExN1/livekit/mobile/macos/development/README.md)。