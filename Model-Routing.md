# 模型映射

**这是 Launcher 的核心功能。** 它把目标应用发出的 AI API 请求接住，按你的规则换成另一家的模型——客户端不用改、代码不用改、对话不用断。

## 前提

先在[代理设置](Proxy-Settings)里打开「模型映射」总开关；未开启时本页只显示「模型映射未启用」。

## 一、配置厂商

| 内置厂商 | 说明 |
|---|---|
| DeepSeek | 内置模型清单，含 reasoning 档位（`v4.1-flash` 支持 low/high/max） |
| OfoxAI | 第三方聚合 |
| CodeBuddy | 第三方聚合 |
| TokenRouter | 路由聚合 |
| Ollama / vLLM / LM Studio | 本地服务，各一份模板，填地址即可 |

在厂商卡片里填 **API 接入点** 与 **API Key**，点测试连接拉取模型清单（结果会缓存，下拉不再等网络）。

内置清单只增不减：你改过的 endpoint、启用状态、已有顺序都不会被版本升级覆盖。

## 二、三种转译方向

| 源格式 | 目标 | 说明 |
|---|---|---|
| Anthropic `/v1/messages` | OpenAI 兼容 | Claude Code、Antigravity 主路径 |
| Gemini `v1beta` | OpenAI 兼容 | 含 cloudcode 目录探测 |
| OpenAI `/v1/chat/completions` | OpenAI 兼容 | 厂商之间互转 |

三类都覆盖**流式响应**与**工具调用**（`tool_use` / `tool_calls`）。DeepSeek 的 thinking 模式会被自动关掉（除非显式开启），否则其 `reasoning_content` 回传要求会触发 400。

## 三、映射规则

「模型路由映射规则」里点 **添加规则**，字段：

| 字段 | 含义 |
|---|---|
| 源模型匹配名称 | 请求里出现的模型名（支持前缀/包含匹配） |
| 目标服务商 | 上面配置的厂商，或 `LLM Router` |
| 映射目标模型 | 该厂商下要用的模型 |
| 上下文窗口 | 覆盖默认窗口上限 |
| 最大输出 | 覆盖默认 max tokens |

指到 `LLM Router` 的规则会进入下方的分流子系统（见第四节）。

## 四、五档自动分流（重点）

分流刻意按**能力与成本**分档，而不是按"任务主题"：

| 档位 | 典型场景 |
|---|---|
| `cheap` | 一次性小改动、单符号、语法问答 |
| `mid` | 常规改代码、排查单个报错 |
| `strong` | 设计、跨模块重构、并发与性能 |
| `long` | 需要通读或批量处理大量文件 |
| `vision` | 请求里带图像 |

**判定用的是请求里能直接读到的结构事实**，优先级从硬到软：

1. **客户端显式指定** —— 模型名后缀或 `X-Route-Tier` 请求头，用户说了算
2. **有图片** → 必 `vision`（视觉模型是唯一选项）
3. **输入 token 超过 60k**（`LongContextThreshold`）→ 必 `long`（小窗口模型装不下）
4. **范围词**（"整个/所有/逐一/全库…"）→ `long`——这类活一定会用这些词，是语言习惯不是玄学
5. 都没命中 → 走关键词路由，再没命中 → 默认模型

为什么不用小模型或 embedding 猜难度：实测 embedding+质心 33%、Qwen2.5-0.5B 零样本 42%，都低于这套规则层——"难度/范围"在语义空间里几乎不可分。所以本包不引入任何模型依赖。

每次判定都会把 `Reason` 写进日志，**每一次路由都能解释**。

## 五、关键词路由（LLM Router）

在本页下方配置：

- **关键词（逗号分隔）** + **匹配模式** → 目标厂家 / 目标模型
- **默认模型**：关键词都没命中时用它
- 该功能有独立开关，未开启时规则不分流

优先级：**档位规则 > 关键词规则 > 默认模型**。

## 六、保存与应用

点 **保存并应用** → 通过 `SIGHUP` 让网关热重载：配置立即生效，**网关进程不重启，正在进行的对话不会中断**。只有网关没在跑时才退回重启流程。

规则文件：`~/.config/antigravity/model_routing.json`（可直接编辑后回界面点保存触发重载）。

## 七、验证它真的生效了

```bash
tail -f ~/.config/antigravity/mitm_proxy.log
```

| 日志行 | 含义 |
|---|---|
| `MITM intercept: <host>` | 该请求被接管（域名在白名单里） |
| `Tunnel passthrough: <host>` | 域名不在白名单，原样透传——**你以为在转译其实没有**，就是这一行 |
| 规则命中与目标模型 | 紧随其后的转译日志会写明源模型 → 目标厂商/模型 |

白名单在 `proxy_config.json` 的 `mitm.hosts`，默认：

```
api.anthropic.com   api.openai.com   generativelanguage.googleapis.com
cloudcode-pa.googleapis.com          daily-cloudcode-pa.googleapis.com
```

`daily-cloudcode-pa.googleapis.com` 必须单列：它是 `daily-` 前缀的同层标签，不是 `cloudcode-pa` 的子域，后缀匹配不到。

## 与 2.x 的区别

2.x 靠 dylib 在目标进程内拦截 `connect()` 再把流量导向网关，所以每换一次配置都要"重新修复"注入新的环境变量。3.0.0 的代理是进程启动时就知道的，规则改动只需热重载网关，**与代理交付彻底解耦**。
