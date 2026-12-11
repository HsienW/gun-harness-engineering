# Multi-Agent Runtime 的事件与运维

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

同一项 Task 经过两位 Worker，第二天接班的人可能先看到回复，随后才找到指派消息和验收记录。本章从值班人员手头的记录入手，沿着消息 ID 找到每次指派，再对照交付版本核实 Worker 报告的结果。

1. [同一个 Task 出现两封 `done` 回复，工作到底做了几次？](./01-tracing-completion-replies-zh-CN.md)　查清屏幕上的两条记录来自几封回信、每封信回复的是哪次指派，以及文件里的一条用例能证明什么。

[返回 Multi-Agent Runtime（繁体中文）](../README-zh-TW.md)
