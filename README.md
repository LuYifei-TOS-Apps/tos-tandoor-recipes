# Tandoor Recipes for TOS

Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Tandoor from the desktop or visit `http://<NAS IP>:19200` on a trusted network. Create the first administrator on the setup screen and sign in to add a recipe or make a meal plan.

The package starts a dedicated PostgreSQL database reachable by the application containers. On first installation it generates a database password and a Django signing key. The database, uploaded media and secrets are stored in TOS application data. Keep the secrets with the database and media when restoring a backup. Use the application export tool or stop Tandoor and PostgreSQL before making a filesystem backup.

Use a trusted HTTPS reverse proxy for remote access. Treat recipe links as private unless you want to share them.

[Upstream documentation](https://docs.tandoor.dev/) · [Upstream AGPL-3.0 with Commons Clause](https://github.com/TandoorRecipes/recipes/blob/2.7.8/LICENSE.md) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

请在已安装 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面打开应用，或在可信网络访问 `http://<NAS IP>:19200`。首次进入时创建管理员，登录后即可添加食谱或规划用餐。

安装包启动专用的 PostgreSQL 服务，并生成数据库密码与 Django 签名密钥。数据库、媒体与密钥存放在 TOS 应用数据目录。请使用应用导出工具，或在文件系统备份前停止应用和数据库。外网访问请使用可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
