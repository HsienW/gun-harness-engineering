# Multi-Agent Runtime 的模型与工具执行

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者把测试交给 Worker，Worker 的 CLI 再根据模型发起的工具调用执行命令。收到“测试通过”的回信时，协调者得查清这次跑了哪些用例、测的是哪个版本。如果两位 Worker 各自跑测试都能通过，一起跑却失败了，还得对照两边的运行记录，查清谁在什么时候改了共享数据。

1. [B 报告“测试通过”，平台能查到哪一次工具调用？](./01-tracing-worker-test-runs-zh-CN.md)　从 T17 的回信追查测试命令和每条用例的结果，核对 B 用的工作区、交付版本，以及“12-1號”这条用例是否真的跑过。
2. [三位 Worker 同时调用工具，谁决定执行顺序？](./02-tool-scheduling-across-workers-zh-CN.md)　从一笔消失的测试订单入手，查清服务如何加载 A 交付的版本、B 和 C 何时可以并行测试，以及 B 的测试中止后谁能把环境交给 C。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
