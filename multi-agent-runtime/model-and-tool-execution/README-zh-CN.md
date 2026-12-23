# Multi-Agent Runtime 的模型与工具执行

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者把测试交给 Worker，Worker 的 CLI 再根据模型发起的工具调用执行命令。收到“测试通过”的回信时，协调者得查清这次跑了哪些用例、测的是哪个版本。如果两位 Worker 各自跑测试都能通过，一起跑却失败了，还得对照两边的运行记录，查清谁在什么时候改了共享数据。

测试跑完后，Worker 还可能在等模型整理报告。几位 Worker 共用模型服务时，哪份报告能先发出去，得看还有多少空闲的并发名额，以及整个 Task 还能用多少 Token。

1. [B 报告“测试通过”，平台能查到哪一次工具调用？](./01-tracing-worker-test-runs-zh-CN.md)　从 T17 的回信追查测试命令和每条用例的结果，核对 B 用的工作区、交付版本，以及“12-1號”这条用例是否真的跑过。
2. [三位 Worker 同时调用工具，谁决定执行顺序？](./02-tool-scheduling-across-workers-zh-CN.md)　从一笔消失的测试订单入手，查清服务如何加载 A 交付的版本、B 和 C 何时可以并行测试，以及 B 的测试中止后谁能把环境交给 C。
3. [多位 Worker 同时调用模型，谁来分配 Token 和并发名额？](./03-model-concurrency-and-token-budgets-zh-CN.md)　A 收到限流通知，B 和 C 都在等模型整理报告。对照三个请求的预留量和实际用量，看并发名额空出来时，下一个请求能不能发出去。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
