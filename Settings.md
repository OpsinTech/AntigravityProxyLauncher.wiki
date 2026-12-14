# 偏好设置

控制 Launcher 自身的行为。

## 当前托管方式

只读展示本地网关的托管状态与启动方式，用来判断「网关到底是谁在跑」。

## Launcher 更新

- **更新来源**：GitHub 仓库地址或自建 feed
- **授信域名**：仅自建 feed 时需要，逗号分隔
- **GitHub Token**：可选，把 API 限额从 60 次/小时提到 5000 次/小时
- **检查更新** / **强制刷新** / **恢复提醒**

## 保存

改完点 **保存并应用**。设置写在 `~/.config/antigravity/settings.json`。

## 3.0.0 删掉的设置

| 2.x 设置 | 为什么没了 |
|---|---|
| Google OAuth 的 Client ID / Secret | 内置账号体系（Keychain + TokenStore）已整体删除 |
| 配额监控轮询间隔、后台静默刷新 | 配额看板随之删除 |
| 环境变量 `AG_GOOGLE_CLIENT_ID` / `AG_GOOGLE_CLIENT_SECRET` | 同上，不再读取 |

> 配置文件里还留着 `diagnostic_reporting_opt_in` 这个字段——名字是历史遗留，它实际存的是**激活状态**。别手动改，改了需要重新输入激活码。
