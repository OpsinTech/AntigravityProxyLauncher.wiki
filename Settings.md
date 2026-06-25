# 偏好设置

控制 Launcher 自身行为。

## 外观

- **隐藏 Dock 图标**：重启后生效，仅保留菜单栏图标

## 配额监控轮询

- **配额信息后台静默自动刷新**：自动定时同步配额数据
- **轮询时间间隔**：默认 60 秒，可自定义

## Google OAuth 登录

- **Client ID / Client Secret**：已内置默认值，开箱即用
- 如需用自己的，在 Google Cloud Console 创建后替换
- 环境变量 `AG_GOOGLE_CLIENT_ID` / `AG_GOOGLE_CLIENT_SECRET` 优先级最高

## Launcher 更新提醒

- **更新来源**：GitHub 仓库地址
- **检查更新**：手动触发
- **强制刷新**：清除缓存后重新检查
- **恢复提醒**：取消已忽略的版本

## GitHub Token

可选配置，提升 API 请求限额（60 次/小时 → 5000 次/小时）。Token 权限只需 `public_repo` 或无权限即可。

## 保存

设置修改后点击**保存并应用**生效。
