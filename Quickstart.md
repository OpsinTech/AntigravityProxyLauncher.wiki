# 安装与首次运行

## 1. 下载安装

从 [Releases](https://github.com/OpsinTech/AntigravityProxyLauncher/releases/latest) 下载对应架构的 `.dmg`：

| 你的 Mac | 下载 |
|---|---|
| Apple Silicon（M1/M2/M3/M4） | `…-macos_arm64.dmg` |
| Intel | `…-macos_x86_64.dmg` |

双击打开，把 `AntigravityProxyLauncher.app` 拖进 `/Applications/`。

## 2. 解除安全限制

首次打开若提示「无法验证开发者」，终端执行：

```bash
xattr -cr /Applications/AntigravityProxyLauncher.app
```

> 注意 App 名是 `AntigravityProxyLauncher.app`（**没有空格**）。2.x 文档里的 `/Applications/Antigravity\ Proxy\ Launcher.app` 是错的。

## 3. 激活

首次打开会弹出激活窗口，需要输入激活码：关注公众号 → 发送关键词「**激活码**」。激活状态记在本机，之后不再询问。

## 4. 确保上游代理在运行

Launcher 自己不产生网络，它把流量交给你的代理客户端（Clash / Mihomo 等）。默认上游是 `socks5://127.0.0.1:7897`，请先确认客户端在跑。

## 5. 确认连通

进入 **代理设置** → 核对类型 / 主机 / 端口 → 点 **检测**，看到绿色「已连接」再往下走。

## 6. 配模型映射（本项目的重点）

**代理设置**里打开「模型映射」→ 到[模型映射](Model-Routing)页：

1. 填厂商 API Key（DeepSeek / OfoxAI / CodeBuddy / TokenRouter，或本地服务地址）→ 测试连接
2. 加映射规则：源模型 → 目标厂商 + 目标模型
3. 点 **保存并应用**（热重载，不中断对话）

想要"小活用便宜模型、大活自动换强模型"，把目标服务商选成 `LLM Router`，用五档分流。

## 7. 启动目标

回到 **运行状态**：

| 目标 | 操作 |
|---|---|
| Antigravity / Antigravity IDE | 直接点 **启动应用**（不需要任何「修复」） |
| `agy` CLI | 先点一次 **生成 wrapper**，之后终端里直接 `agy` |

> 配置文件会自动创建在 `~/.config/antigravity/`，无需手动创建。

## 8. 确认真的走了代理

```bash
/Applications/AntigravityProxyLauncher.app/Contents/MacOS/AntigravityProxyLauncherCLI --verify-all
```

四个目标逐行给出结论；任何一行不是「就绪 / 免修复直启」，按该行提示处理。
