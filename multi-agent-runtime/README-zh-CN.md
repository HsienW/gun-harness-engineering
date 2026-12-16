# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 重启后仍在同一个终端窗口中，旧进程的退出事件却可能在这时到达。为了保住新进程的输入通道，主进程需要辨认回调来自哪个进程实例。要接着处理先前的任务，还得核对原指派、消息和 CLI 会话。

[基础篇](./foundations/README-zh-CN.md) 从进程身份入手，再追查消息投递、CLI 回合和重启恢复。关于指派范围、授权和交付条件，可读 [Multi-Agent Harness](../multi-agent-harness/README-zh-CN.md)。

## Execution Lifecycle 执行生命周期

[执行生命周期](./execution-lifecycle/README-zh-CN.md) 从改派或发出停止请求后才收到的回信入手，查清哪次指派仍然有效、正在运行的测试如何结束，以及能否继续派工。

## Model and Tool Execution 模型与工具执行

[模型与工具执行](./model-and-tool-execution/README-zh-CN.md) 从 Worker 的回信追查 CLI 实际执行的命令，核对测试用例和受测版本，再看两位 Worker 共用测试环境时，谁决定执行顺序。

## Effects and Recovery 副作用与恢复

[副作用与恢复](./effects-and-recovery/README-zh-CN.md) 从两位 Worker 接手同一份共享测试文件谈起。前一位 Worker 没有回复时，接手者如何核实写入结果，再决定是否补写？

## Events and Operations 事件与运维

[事件与运维](./events-and-operations/README-zh-CN.md) 从 T17 的两封 `done` 回复追查指派与交付版本，说明值班人员如何核对回复数、实际写入次数和交付用例数。

## 实现参考

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[返回知识库首页](../README-zh-CN.md)
