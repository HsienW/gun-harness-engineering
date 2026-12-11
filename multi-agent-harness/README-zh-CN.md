# Multi-Agent Harness

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者把修复和测试交给两位 Worker。实现者交付版本 B，验证者回复“测试通过”。在向用户交付之前，协调者还得知道验证者测的是哪个版本。平台的 Harness 约定由谁接手、谁能调整要求，以及凭哪些证据验收。

[基础篇](./foundations/README-zh-CN.md) 从第一封指派消息写到验收，再讨论如何分工和调整要求。要追查消息何时送达、重启后由哪个 Worker 接收，可读 [Multi-Agent Runtime](../multi-agent-runtime/README-zh-CN.md)。

## 平台协作专题

| 类别 | 文章与索引 |
|---|---|
| Input and Context | [两位 Worker 得到不同结果，接手的人该相信哪一份？](./input-and-context/02-conflicting-worker-reports-zh-CN.md) · [章节索引（繁体中文）](./input-and-context/README-zh-TW.md) |
| Behavior and Capabilities | [只有构建 Worker 能查记录，这一步该交给谁？](./behavior-and-capabilities/02-delegating-build-record-checks-zh-CN.md) · [章节索引（繁体中文）](./behavior-and-capabilities/README-zh-TW.md) |
| [Action Governance](./action-governance/README-zh-CN.md) | [改派后的操作批准](./action-governance/01-approval-after-reassignment-zh-CN.md) · [并发修改与集成验收](./action-governance/02-concurrent-writes-and-integration-zh-CN.md) |
| Interaction and Feedback | [多位 Worker 如何停工、合并范围问题（繁体中文）](./interaction-and-feedback/README-zh-TW.md) |

## 实现参考

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[返回知识库首页](../README-zh-CN.md)
