# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 重启后仍在同一个终端窗口中，旧进程的退出事件却可能在这时到达。为了保住新进程的输入通道，主进程需要辨认回调来自哪个进程实例。要接着处理先前的任务，还得核对原指派、消息和 CLI 会话。

[基础篇](./foundations/README-zh-CN.md) 从进程身份入手，再追查消息投递、CLI 回合和重启恢复。关于指派范围、授权和交付条件，可读 [Multi-Agent Harness](../multi-agent-harness/README-zh-CN.md)。

## Execution Lifecycle 执行生命周期

[执行生命周期](./execution-lifecycle/README-zh-CN.md) 从改派、停止请求和等待回复超时入手，查清哪次指派仍然有效、测试是否已结束，以及在整个 Task 的交付期限前还能等多久。

## Model and Tool Execution 模型与工具执行

[模型与工具执行](./model-and-tool-execution/README-zh-CN.md) 从 Worker 的回信追查 CLI 实际执行的命令，核对测试用例和受测版本，再看多位 Worker 如何轮流使用测试环境，以及平台如何为模型请求分配并发名额和 Token 预算。

## Effects and Recovery 副作用与恢复

[副作用与恢复](./effects-and-recovery/README-zh-CN.md) 从改派后的共享文件讲到平台重启后仍在运行的远程测试，核实哪些成果可以沿用、哪些用例需要重跑。如果测试意外创建了订单，再看谁能接手取消，以及如何分别确认补偿结果和验收结果。

## Events and Operations 事件与运维

[事件与运维](./events-and-operations/README-zh-CN.md) 从 T17 的两封 `done` 回复追查实际写入次数和交付用例数，再从指派消息和测试队列查出工作卡在哪一步。核对 T18 的模型费用时，还要找回重启前的用量，查清跨 Task 请求的费用如何分摊。

## 实现参考

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[返回知识库首页](../README-zh-CN.md)
