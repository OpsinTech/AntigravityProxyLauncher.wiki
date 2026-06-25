# 安装与首次运行

## 1. 下载安装

从 [Releases](https://github.com/OpsinTech/AntigravityProxyLauncher/releases) 下载最新 `.dmg`，双击打开，将 `Antigravity Proxy Launcher.app` 拖入 `/Applications/`。

## 2. 解除安全限制

首次打开若提示"无法验证开发者"，打开终端执行：

```bash
xattr -cr /Applications/Antigravity\ Proxy\ Launcher.app
```

然后再次双击即可。

## 3. 确保代理已运行

Launcher 依赖上游 SOCKS5/HTTP 代理（如 Clash、Mihomo）。打开前请确保你的代理客户端已在运行且端口正确。

## 4. 打开应用

双击 `Antigravity Proxy Launcher.app`，你会在 Dock 和菜单栏看到图标。

## 5. 首次配置

- 进入**代理设置** → 确认或修改代理节点（主机、端口）
- 点击**检测**确认代理连通
- 如需模型映射，开启开关后前往**模型映射**页配置

> 配置文件会自动创建在 `~/.config/antigravity/`，无需手动创建。
