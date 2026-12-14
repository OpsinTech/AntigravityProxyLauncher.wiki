# 系统诊断

集中展示运行时文件的位置，方便排查与手工定位。

## 日志

| 项目 | 位置 |
|---|---|
| 运行时配置目录 | `~/.config/antigravity/` |
| Go 网关日志 | `~/.config/antigravity/mitm_proxy.log` |
| Wrapper 生成日志 | `~/.config/antigravity/patch.log` |

## 配置

| 项目 | 位置 |
|---|---|
| 偏好设置 | `~/.config/antigravity/settings.json` |
| 模型映射配置 | `~/.config/antigravity/model_routing.json` |
| 代理配置 | `~/.config/antigravity/proxy_config.json` |
| MITM CA 证书 | `~/.config/antigravity/goproxy_ca.pem` |
| 合并信任库（系统根 + 网关 CA） | `~/.config/antigravity/combined_ca.pem` |
| CLI wrapper | `~/.antigravity/antigravity/bin/agy` |

## 操作

- 点击 📋 **复制**路径
- 点击 📂 **在 Finder 中定位**（目录类条目直接开目录）
- 悬停显示完整路径

## 证书信任库

首页的「证书信任库」卡片显示当前合并包里的证书数与门槛（`minimumSystemRootCount = 100`）。低于门槛时不会导出 `SSL_CERT_FILE`——因为 Go 对它是**替换**语义，一份残缺库会让所有 HTTPS 报 `x509: certificate signed by unknown authority`。

## 3.0.0 删掉的条目

| 2.x 条目 | 说明 |
|---|---|
| Dylib 运行日志 | 没有 dylib 了 |
| `fakeip.lock` / `fakeip_map_<uid>.bin` | FakeIP 共享内存已随之移除 |
