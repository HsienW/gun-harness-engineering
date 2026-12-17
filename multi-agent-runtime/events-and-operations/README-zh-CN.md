# Multi-Agent Runtime 的事件与运维

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

同一个 Task 收到两封完成回复，交付的文件里却只多了一条记录。另一个 Task 的终端不断输出新消息，排在队首的测试却一直没开始。值班人员沿着消息 ID 找到指派消息，再查交付版本、工具返回结果和测试服务的记录，才能向下一班交代工作进展到了哪一步。

1. [同一个 Task 出现两封 `done` 回复，工作到底做了几次？](./01-tracing-completion-replies-zh-CN.md)　查清屏幕上的两条记录来自几封回信、每封信回复的是哪次指派，以及文件里的一条用例能证明什么。
2. [所有 Worker 都还在运行，为什么整个 Task 没有进展？](./02-diagnosing-stalled-tasks-zh-CN.md)　从 B 等待的回复和 C 排队的原因，查出两人为什么互相等待，以及更正指派后要看哪条记录才能确认测试已经开始。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
