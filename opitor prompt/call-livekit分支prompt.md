请在 feature/call-livekit 分支继续开发，固定维护同一套预览：

工作树：/private/tmp/opitor-raster.ExN1/livekit
Web：http://localhost:5174
后端：http://127.0.0.1:8788
Vite：ADJUTANT_API_TARGET=http://127.0.0.1:8788
手机：iPhone 18 Pro 模拟器的 Opitor Preview，使用 Release 内置代码包，连接 http://localhost:5174。

先核对分支、远端最新提交、未提交修改和服务实际运行目录；安全同步 origin/feature/call-livekit，保留所有本地改动。同一文件只安排一个写入者。

复用 ~/.codex/local-runtime/opitor/call-livekit/ 的现有配置、数据库和合法会话，两端使用同账号、同组织。不要切到 main、5173/8787 或 OpitorDev，不改用户权限，不自动换端口。

Web 修改由5174加载；后端修改后仅重启对应8788服务。手机代码变化后必须执行：
cd /private/tmp/opitor-raster.ExN1/livekit
OPITOR_DEV_SERVER=http://localhost:5174 python3 mobile/scripts/local-release-preview.py build
OPITOR_DEV_SERVER=http://localhost:5174 python3 mobile/scripts/local-release-preview.py open

不要擅自重做已有UI。完成后实际验证页面、业务接口和手机安装版本，报告提交SHA、未提交改动及验证结果。未经要求不推送、不部署。

本次修改需求：
【填写需求】