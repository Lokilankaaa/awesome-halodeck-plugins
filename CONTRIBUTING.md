# Contributing to Awesome HaloDeck Plugins

感谢你为 HaloDeck 掌机生态添砖加瓦！提交插件前，请先确认你的插件属于哪条通道：

## 通道 A：上架「官方纯净商店」（推荐）
适用于绝大多数工具、主题、性能辅助、连接增强、游戏记录等开源合规插件：
1. 源码必须公开托管在 GitHub，且**不得包含预编译黑盒二进制**（`.exe` / `.dll` / `.sys` 等）；C# 后端只提交 `backend-src/*.csproj` 源码，由 CI 洁净室编译。
2. 先在本地运行合规自检：
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\pack-plugin.ps1 -PluginDir <你的插件目录> -AuditOnly
   ```
3. 前往 [HaloDeck 主仓 `plugins/submissions/`](https://github.com/Lokilankaaa/HaloDeck/blob/main/plugins/submissions/README.md) 提交锁定 40 位 Commit SHA 的 JSON PR。
4. 合并后官方商店 CI 会自动编译上架，同时欢迎向本仓库提 PR 把插件补充到 `README.md` 的「官方纯净精选」表格中。

## 通道 B：登记「社区第三方插件源」（非官方担保）
适用于不在官方纯净商店收录范围的开源插件（如单机修改器等），或作者独立维护的多插件源：
1. 在你自己的公开 GitHub 仓库中维护标准格式的 `store.json`（必须使用 `https://` 且**必须为每个插件 `.zip` 资产提供 64 位 `sha256` 校验和**）。
2. Fork 本仓库并同时更新以下两处：
   - **`community-stores.json`**：追加一条源记录，**必须锁定不可变的 40 位 `pinnedCommit` SHA**，且 `storeUrl` 与 `fallbackUrl` 必须包含该 40 位 SHA（禁止 `@main` / `/main/` 等浮动分支，防事后静默投毒），同时提供唯一的 `id`、`name`、`author`、`category`、明确的风险提示 `warning`、`homepage`；
   - **`README.md`**：在「社区第三方插件与源」表格中追加对应一行。
3. 提交 PR 后，`.github/workflows/validate-stores.yml` 会自动执行全链路供应链校验：
   - 强制校验 40 位 `pinnedCommit` 与不可变 URL（拦截任何 `@main` / `@master` 浮动链接）；
   - 强制校验 `store.json` 中每个插件包含合法 64 位 `sha256` 且使用 `https://`；
   - 实际下载 `.zip` 核验真实 SHA-256 一致性，并解压执行零黑盒二进制与高危混淆脚本静态扫描。
4. 后续发布新版本时，只需提交一个更新 40 位 `pinnedCommit` 与对应 URL 的 1 行 PR 即可。

> **治理原则**：本仓库不收录闭源黑盒、混淆后门或针对联机网游的外挂/反作弊绕过工具；若登记源长期失效或出现恶意代码，维护者保留随时移除条目的权利。
