# Effects and recovery in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

When a coordinator reassigns a task, the worker taking over may find that the previous worker has already changed the shared file. If the write went through but the reply never arrived, where can the new worker check the result? Who could still write to that file?

1. [A wrote to the file but never replied. Can B retry after taking over?](./01-retry-after-worker-handoff.md) Follow one address test case to decide when to append it, when to use the existing result, and when to ask the coordinator to resolve a discrepancy.

[Back to Multi-Agent Runtime (Traditional Chinese)](../README-zh-TW.md)
