# 模型映射

将 AI 应用的 API 请求（Anthropic Claude、Google Gemini）转译到第三方模型厂商。

## 前提条件

先在**代理设置**中开启「模型映射」开关。

## 配置厂商

1. 进入**模型映射**标签页
2. 勾选要启用的厂商（DeepSeek / OfoxAI / CodeBuddy）
3. 填写 API 接入点和 API Key
4. 点击 **测试连接** 验证连通性并拉取模型列表
5. 点击标题旁的链接图标可快速跳转到厂商官网查看 API Key

## 配置映射规则

1. 点击 **添加规则**
2. 选择源模型（如 Claude Sonnet 4.6）
3. 选择目标厂商和模型（如 DeepSeek → deepseek-v4-flash）
4. 点击 **保存并应用** 重启 MITM 代理使规则生效

## 示例

将 Anthropic Claude 请求转到 DeepSeek：

| 源模型 | 目标厂商 | 目标模型 |
|--------|---------|---------|
| Claude Sonnet 4.6 | DeepSeek | deepseek-v4-flash |
| Claude Opus 4.6 | DeepSeek | deepseek-v4-pro |

## 工作原理

dylib 拦截目标应用的网络请求 → 识别 AI API 域名 → 转发给本地 MITM 代理 → MITM 代理根据规则转译后发给第三方厂商。
