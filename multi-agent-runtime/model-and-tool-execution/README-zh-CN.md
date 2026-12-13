# Multi-Agent Runtime 的模型与工具执行

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

协调者把测试交给 Worker，Worker 的 CLI 再根据模型发起的工具调用执行命令。收到“测试通过”的消息时，协调者手头可能只有一封回信，也可能拿得到那次运行的报告。要弄清楚测了什么，得先知道每份记录由谁留下，又能追溯到哪一次运行。

1. [B 报告“测试通过”，平台能查到哪一次工具调用？](./01-tracing-worker-test-runs-zh-CN.md)　从 T17 的回信追查测试命令和每条用例的结果，核对 B 用的工作区、交付版本，以及“12-1號”这条用例是否真的跑过。

[返回 Multi-Agent Runtime](../README-zh-CN.md)
