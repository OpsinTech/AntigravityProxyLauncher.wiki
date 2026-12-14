# 日志文件位置

运行时数据统一在 `~/.config/antigravity/`（CLI wrapper 例外，见文末）。

## 目录结构

```
~/.config/antigravity/
├── proxy_config.json          # 代理配置（上游节点、日志级别、模型映射开关、mitm.hosts）
├── settings.json              # 偏好设置与激活状态
├── model_routing.json         # 模型映射规则
├── goproxy_ca.pem             # 网关 MITM CA
├── combined_ca.pem            # 系统根 + 网关 CA 的合并信任库
├── patch.log                  # wrapper 生成日志
└── mitm_proxy.log             # Go 网关日志
```

CLI wrapper（只有生成过 wrapper 才存在）：

```
~/.local/bin/agy                          # 符号链接
~/.local/bin/agy.original                 # 原文件备份
~/.antigravity/antigravity/bin/agy        # wrapper 脚本
~/.antigravity/antigravity/bin/agy-real   # 真二进制副本
```

## 怎么查看

- **系统诊断**页点 📂 直接定位
- 终端跟踪网关日志：

```bash
tail -f ~/.config/antigravity/mitm_proxy.log
```

## 排障流程

1. 把代理设置里的**日志级别**调到 `info` 或 `debug`
2. 复现问题
3. 看 `mitm_proxy.log`：
   - `MITM intercept: <host>` → 请求被接管，接下来看模型识别与规则命中
   - `Tunnel passthrough: <host>` → 域名不在白名单，原样透传
   - 只有 `Tunnel passthrough` 且你期望转译 → 检查 `proxy_config.json` 的 `mitm.hosts`

## 日志级别

| 级别 | 适用场景 |
|------|---------|
| error | 日常使用 |
| warn | 日常使用（默认） |
| info | 排查网络与路由 |
| debug | 排查转译细节，I/O 明显增加 |

## 2.x 里还存在、现在没有的

| 文件 | 说明 |
|---|---|
| `antigravity_proxy*.log` | dylib 运行日志，注入层已删除 |
| `fakeip.lock` / `fakeip_map_<uid>.bin` | FakeIP 共享内存与锁 |
