# 日志文件位置

所有运行时数据统一在 `~/.config/antigravity/`。

## 完整目录结构

```
~/.config/antigravity/
├── proxy_config.json          # 代理配置
├── settings.json              # 偏好设置
├── model_routing.json         # 模型映射规则
├── goproxy_ca.pem             # MITM CA 证书
├── patch.log                  # 修复流程日志
├── mitm_proxy.log             # Go 代理日志
├── antigravity_proxy*.log     # dylib 运行日志
├── fakeip.lock                # FakeIP 锁文件
└── fakeip_map_<uid>.bin       # FakeIP 共享内存
```

## 如何查看日志

- 在**系统诊断**页中点击 📂 直接定位文件
- 终端查看：`tail -f ~/.config/antigravity/mitm_proxy.log`

## 排查问题时

1. 将代理设置中的**日志级别**切到 `debug` 或 `info`
2. 重新修复应用
3. 启动应用，复现问题
4. 查看 `~/.config/antigravity/antigravity_proxy*.log`

## 日志级别说明

| 级别 | 适用场景 |
|------|---------|
| error | 日常使用 |
| warn | 日常使用（默认） |
| info | 排查网络问题 |
| debug | 排查注入/dylib 问题 |
