# Multi-Agent Harness 的操作治理

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者可能把地址验证的修改改派给另一位 Worker，也可能让两人修改同一份文件。要把修改写入共享工作区，平台需要核对谁获准写入，以及这份修改基于哪个版本。

1. [任务从 A 改派给 B，原来的批准还有效吗？](./01-approval-after-reassignment-zh-CN.md)　换人接手前，核对批准涵盖的执行者、目标和操作，再确认前一位 Worker 是否已经写入。
2. [两位 Worker 都获准修改同一份文件，谁先动手？](./02-concurrent-writes-and-integration-zh-CN.md)　两人从同一版本开始修改，检查谁能更新共享分支，以及哪份测试记录可以用于验收集成结果。

[返回 Multi-Agent Harness（繁体中文）](../README-zh-TW.md)
