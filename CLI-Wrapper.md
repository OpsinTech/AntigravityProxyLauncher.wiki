# 生成 CLI Wrapper

「wrapper」取代了 2.x 的「修复应用」——**只针对 CLI**。桌面版 App 不需要这一步：Launcher 在启动它们时直接注入环境变量。

## 为什么 CLI 需要它

`agy` 是 Go 程序，只读 `ProxyFromEnvironment`（环境变量），既不读系统代理，也不认 `DYLD` 注入。而终端里启动它的进程不是 Launcher，没法由 Launcher 交环境变量给它。所以做法是：把真二进制挪到一边，原地放一个同名脚本，`exec` 之前 export 代理变量。

## 操作步骤

1. 在**运行状态**页把目标切到 `agy`
2. 确认代理连通性为「已连接」
3. 点击 **生成 wrapper**
4. 流程走 `检测 CLI → 生成代理 wrapper → 验证 wrapper`，最后显示「CLI wrapper 就绪」

也可以走命令行（`--target` 指定目标）：

```bash
/Applications/AntigravityProxyLauncher.app/Contents/MacOS/AntigravityProxyLauncherCLI \
  --target agy --patch-and-launch
```

## 生成了什么

```
~/.local/bin/agy                          # 符号链接 → wrapper
~/.local/bin/agy.original                 # 首次生成时备份的原文件
~/.antigravity/antigravity/bin/agy        # wrapper 脚本
~/.antigravity/antigravity/bin/agy-real   # 真二进制副本
```

wrapper 全文没有 `DYLD` / `codesign` / `entitlements`，核心是：

```bash
export AGY_CLI_DISABLE_AUTO_UPDATE="1"
export HTTPS_PROXY="http://127.0.0.1:18081"
export NO_PROXY="127.0.0.1,localhost"
exec "$SCRIPT_DIR/agy-real" "$@"
```

另外会按需导出 `SSL_CERT_FILE` / `NODE_EXTRA_CA_CERTS` 让 Go 与 Node 信任网关 CA——注意 `SSL_CERT_FILE` 对 Go 是**替换**语义，所以只有在合并信任库证书数 ≥ 100 时才导出，避免一份残缺库让所有 HTTPS 失效。

## 什么时候需要重新生成

| 现象 | 原因 | 处理 |
|---|---|---|
| 状态显示「需生成」 | `~/.local/bin/agy` 被官方自更新换回了普通文件 | 再点一次 **生成 wrapper** |
| 状态显示「版本过期」 | 真二进制已升级，wrapper 元数据还是旧版本 | 同上 |
| 状态显示「需修复」 | wrapper 缺失 / 不可执行 / 脚本头不是我们的 | 同上 |

Launcher 按修改时间判断真二进制是否比副本新，会自动刷新副本，并清理官方更新残留的 `*.old` 备份（每个几百 MB）。

## 与 2.x 的区别

2.x 的「修复」会复制整个 App、注入 dylib、重签名，产生 `*_Unlocked.app`；3.0.0 对 App 什么都不做，只给 CLI 留一个 wrapper 脚本。
