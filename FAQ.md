# 常见问题

## 点「启动应用」后能启动，但为什么没有「修复」按钮了？

3.0.0 不再修改目标应用。Antigravity ≥ 2.39 的 Go `language_server` 自己解代理（环境变量 → `scutil` → 直连），IDE 是 VS Code 分支、读自己的 `http.proxy`。启动时把配置交给进程就够了，「修复」没有存在意义。

## 状态显示「需升级」/ 请求没进网关

版本低于门槛：**Antigravity ≥ 2.39、Antigravity IDE ≥ 2.10**。升级目标应用即可，3.0.0 不提供注入兜底。

## IDE 里代理生效了，但终端里 `git`、`curl` 没走代理

设计如此。IDE 用的是它自己的 `settings.json`（`http.proxy` / `http.proxySupport` / `http.proxyStrictSSL`），只对该 IDE 进程生效，不写系统代理——这样才能和 aTrust / Tailscale / Clash 的系统级代理共存。

## `agy` 提示「需生成」或「版本过期」

官方自更新会把 `~/.local/bin/agy` 换回普通文件，绕过 wrapper。点一次 **生成 wrapper**，或：

```bash
/Applications/AntigravityProxyLauncher.app/Contents/MacOS/AntigravityProxyLauncherCLI \
  --target agy --patch-and-launch
```

状态行会说清是「需生成 / 版本过期 / 需修复」中的哪一种。

## 报 `x509: certificate signed by unknown authority`

合并信任库不完整。`SSL_CERT_FILE` 对 Go 是**替换**语义：指向一份残缺库就等于丢掉全部系统根。wrapper 只在证书数 ≥ 100 时才导出它。

处理：到**系统诊断**确认 `combined_ca.pem` 存在且证书数达标，必要时重建；临时绕过可先 `rm ~/.config/antigravity/combined_ca.pem` 让 wrapper 不导出它（此时网关 CA 仍通过 `NODE_EXTRA_CA_CERTS` 提供给 Node 程序）。

## 模型映射不生效

1. 先确认**代理设置**里「模型映射」开关是开的
2. 确认厂家卡片里填了 API Key 且测试连接成功
3. 点 **保存并应用**（`SIGHUP` 热重载，不重启网关）
4. 查 `~/.config/antigravity/mitm_proxy.log`：出现 `MITM intercept: <host>` 说明该请求被接管，只有 `Tunnel passthrough` 说明域名不在白名单

## 想彻底还原 CLI

```bash
rm -rf ~/.antigravity/antigravity
mv ~/.local/bin/agy.original ~/.local/bin/agy   # 首次生成时的备份
```

## 2.x 留下的 `Antigravity_Unlocked.app` 怎么办

可以删。想留着也行，3.0.0 不再维护它。要还原成官方形态：

```bash
scripts/agl_minimal_patch.sh status /Applications/Antigravity.app
scripts/agl_minimal_patch.sh revert /Applications/Antigravity.app
```

## macOS 提示「无法验证开发者」

```bash
xattr -cr /Applications/AntigravityProxyLauncher.app
```

注意 App 名没有空格（2.x 文档里写的 `Antigravity\ Proxy\ Launcher.app` 是错的）。

## 配置文件在哪

全部在 `~/.config/antigravity/`，详见[日志文件位置](Log-Files)，也可在**系统诊断**页逐个定位。
