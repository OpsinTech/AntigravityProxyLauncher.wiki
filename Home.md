# Antigravity Proxy Launcher 操作文档

当前文档对应 **3.0.0**。仍在使用 2.x 请先读[升级说明](https://github.com/OpsinTech/AntigravityProxyLauncher/releases/tag/v3.0.0-macos)。

## 这是什么

**它能改的是账单，不是你的应用。**

Launcher 在本机起一个 MITM 网关（`127.0.0.1:18081`），把 Antigravity / Claude Code 发出的 AI 请求接住，识别模型，按你的规则**转译到你自选的厂商**——DeepSeek、OfoxAI、CodeBuddy、TokenRouter，或本地 Ollama / vLLM / LM Studio。客户端还是那个客户端，对话还是那个对话，扣费换成另一家。

| 你能得到 | 具体能力 |
|---|---|
| 成本下降 | 把 Claude 的调用映射到更便宜的模型；不同任务用不同档位的模型 |
| 不中断 | 保存规则走 `SIGHUP` 热重载，网关不重启，进行中的对话不断 |
| 不折腾客户端 | 三种源格式（Anthropic / Gemini / OpenAI）统一转成 OpenAI 兼容协议，含流式与工具调用 |
| 可解释 | 每次路由都带判定理由写进日志，出问题能追到具体是哪条信号命中 |

## 那代理呢？

代理只是"怎么把请求导进来"，3.0.0 已经把这一层压到最小：**启动时注入、磁盘零改动**。

| 应用 | 接入方式 | 需要版本 |
|------|---------|---------|
| Antigravity | 启动时注入环境变量 | **≥ 2.39** |
| Antigravity IDE | 写入它自己的 `settings.json`（`http.proxy`） | **≥ 2.10** |
| Agy CLI | 生成 wrapper（`exec` 前 export 代理变量） | 任意 |
| Codex CLI | 随后版本支持 | — |

早期版本为了这一步做过整套 dylib 注入（复制 App、改 `Info.plist`、重签名、FakeIP），2.39 起目标自己认配置，这套就整体删掉了。

## 快速导航

- 第一次用？→ [安装与首次运行](Quickstart)
- **想省钱？→ [模型映射](Model-Routing)** ← 重点在这里
- 代理不通？→ [代理设置](Proxy-Settings)
- `agy` 提示要生成 wrapper？→ [生成 CLI Wrapper](CLI-Wrapper)
- 出问题了？→ [常见问题](FAQ)
