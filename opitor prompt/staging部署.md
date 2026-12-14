请把当前最新的 main 部署到 staging，并构建、发布新版安卓完整 App。

注意：安卓完整 App 在 `mobile/`，不要用 `app/` 下的 Capacitor 远程壳构建。Staging 包名是 `com.opitor.app.staging`，服务地址是 `https://staging.opitor.com`；按 `mobile/android` 的 staging 配置构建。发布前核对实际包名、版本、staging 地址、Firebase 项目和签名，确认 APK 是完整 App。

先读 staging 部署流程 `docs/product/staging/05-部署流程.md` 和安卓发布流程 `docs/product/staging/06-安卓发布流程.md`。从已提交并推送的最新 main 部署，完成健康检查和迁移核对后再发布安卓包到 staging 下载页 `https://staging.opitor.com/download/`。APK 与 ZIP 发布后，核对线上版本和下载哈希，并关闭临时 SSH 规则。
SSH 超时最可能是临时规则开到了错误的出口 IP。这个 Mac 走 HTTP 代理时，查询到的公网 IP 和 SSH 直连出口不同；我上次用 `curl --noproxy '*'` 查到真实 SSH 出口后，才成功连接。加 `known_hosts` 指纹只影响连通后的主机身份验证，解决不了端口超时；而 `adjutant-staging` 别名使用的是 `~/.ssh/known_hosts-staging`。

保留我工作区里已有的改动，不要提交仓库内容，也不要碰生产。