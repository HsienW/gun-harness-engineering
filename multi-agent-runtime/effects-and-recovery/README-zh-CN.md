# Multi-Agent Runtime 的副作用与恢复

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

Worker 写完文件还没回复，接手的人就收到了同一项指派。协调者重启后，也可能看到两张停在 `doing` 的 Task 卡，其中一组测试早已跑完，另一组还在运行。要决定哪些操作需要补做，得先检查共享文件和测试服务，查清楚上一次执行留下了什么。

查到操作已经成功，有时反而得设法撤销。如果服务用一条本该被拒绝的地址创建了订单，值班人员还得追查订单去向、保留测试证据，才能判断要补偿到哪一步。

1. [A 已经写入文件，却没回信，B 接手后能再写一次吗？](./01-retry-after-worker-handoff-zh-CN.md)　以一条地址测试用例为例，判断何时可以补写、何时可以沿用现有结果，以及何时需要请协调者核实情况。
2. [三位 Worker 已完成两项工作，平台重启后从哪里继续？](./02-partial-recovery-after-restart-zh-CN.md)　找回 A 的构建产物和 B 的测试报告，跟踪 C 的远程作业，判断什么时候只需重跑缺少结果的用例。
3. [一位 Worker 执行失败，其他人已经完成的操作要撤销吗？](./03-compensation-after-worker-failure-zh-CN.md)　从 E4 意外创建的订单入手，判断哪些成果要保留、谁能接手取消，以及取消成功后为什么仍要记录验收失败。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
