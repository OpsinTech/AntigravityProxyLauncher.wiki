# Antigravity Proxy Launcher 操作文档

当前文档对应 **3.0.0**。如果你还在用 2.x，请先读[升级说明](https://github.com/OpsinTech/AntigravityProxyLauncher/releases/tag/v3.0.0-macos)。

## 这是什么

Antigravity Proxy Launcher 让 **Antigravity 桌面版、Antigravity IDE 与 `agy` CLI** 走你自己的代理服务器，并在中间把 AI 模型 API 请求**转译到第三方厂商**（如 Claude → DeepSeek），降低使用成本。

> **3.0.0 起不再修改目标应用的任何文件。** 代理配置在启动瞬间交给进程，进程退出即失效；「关于」里看到的仍是官方原版签名与版本号。2.x 的 dylib 注入链路（复制 App、改 `Info.plist`、重签名、FakeIP）已整体删除。

## 支持的应用

| 应用 | 接入方式 | 需要版本 |
|------|---------|---------|
| Antigravity | 启动时注入环境变量 | **≥ 2.39** |
| Antigravity IDE | 写入它自己的 `settings.json`（`http.proxy`） | **≥ 2.10** |
| Agy CLI | 生成 wrapper（`exec` 前 export 代理变量） | 任意 |
| Codex CLI | 随后版本支持 | — |

低于门槛的版本界面会直接提示升级，不会退回注入。

## 快速导航

- 第一次用？→ [安装与首次运行](Quickstart)
- `agy` 提示要生成 wrapper？→ [生成 CLI Wrapper](CLI-Wrapper)
- 代理不通？→ [代理设置](Proxy-Settings)
- 想用 DeepSeek 替代 Claude？→ [模型映射](Model-Routing)
- 出问题了？→ [常见问题](FAQ)
- 想彻底还原？→ [如何还原](FAQ#想彻底还原-cli)
