请帮我发布 iOS 新版本，按以下流程操作：

1. 先确认要上传的 IPA 路径、Bundle ID、版本号、构建号和签名团队，核对它们与本次发布目标一致，并记录 IPA 的 SHA-256。
2. 检查 IPA 是否适用于 App Store Connect 上传。发现明显错误时先停下来，说明具体问题，不要上传。
3. 使用 Transporter 上传这份 IPA 到 App Store Connect。若 Transporter 提示存在相同版本和构建号的包，先核对是本次要上传的同一份 IPA，再决定替换。
4. 等待并确认 Transporter 显示交付成功。之后查看 App Store Connect 的处理状态；若还在处理中，告知我等待处理完成后再检查。
5. 处理完成后，报告构建状态、Apple 返回的警告或错误，以及 IPA 路径、版本号、构建号和 SHA-256。
6. **只上传构建，不提交 App Review，不发布到 App Store。** 提交审核或发布需要我另行明确要求。
7. 不要在聊天中索要或发送 Apple ID 密码、验证码、私钥或 API 密钥。遇到登录或系统授权提示时，让我在本机处理，然后继续。