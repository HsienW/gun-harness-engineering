# Multi-Agent Runtime 的执行生命周期

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者改派工作后，原来的 Worker 才回复。另一位 Worker 收到停止请求后报告测试通过，还有一位过了等待时限仍未回复。值班人员要更新 Task，得先查清每条回复对应哪次指派，再查执行记录，分清谁还在等、哪些作业已经结束。

1. [Task 已改派给 B，A 的完成报告还算数吗？](./01-reassignment-and-late-replies-zh-CN.md)　沿着回信查到 A 的原指派，核对报告适用的版本，以及写入结案状态时谁还在负责这项 Task。
2. [协调者要求停止，Worker 真的停了吗？](./02-worker-cancellation-zh-CN.md)　协调者要求 B 停止后，查看 CLI 和测试工具的记录。测试中途停止了，还是跑完后 B 才回信？到了交班时仍查不到结果，该怎么记？
3. [Worker 迟迟没有回复，平台该等多久？](./03-worker-timeouts-and-deadlines-zh-CN.md)　协调者已等 30 秒，测试却只跑了 5 秒。根据这段时间差，判断还能等多久、能否改派，以及迟到的报告能否用于验收。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
