# 贡献指南

## 开发要求

- 使用言序 1.1.6 或更高版本。
- 保持纯言序核心和零宿主权限。
- 公共 API 使用明确中文命名，失败返回结构化问题和稳定代码。
- 新规则须覆盖正常、边界、无效输入、资源限制、树解释器和字节码路径。
- 文档示例必须可以直接运行。

## 本地检查

```sh
yanxu 查 src/言验.yx
yanxu 试 tests --json
yanxu 兼容 tests --json
yanxu 兼容 examples --json
yanxu 兼容 benchmarks --json
yanxu 包 锁 .
yanxu 包 锁 --离线 .
yanxu 编 . -o /tmp/yanxu-validate.yxb --release
```

还应对 `src/`、`tests/`、`examples/` 和 `benchmarks/` 中每个 `.yx` 文卷执行格式与静态检查，并确认 `yanxu 文 src/言验.yx` 与 `docs/API.md` 一致。

## 提交范围

一个提交只包含一个可独立验证的变化。不要提交构建产物、凭据、真实请求数据或依赖于不稳定公网服务的测试。
