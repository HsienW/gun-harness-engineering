# Model and tool execution in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

The coordinator assigns a test to a worker. The model requests a tool call, and the worker’s CLI runs the command. When the worker reports that the test passed, the coordinator may have only the reply or may also have the report from that run. To find out what the worker tested, first check who produced each record and which run it refers to.

1. [B says the test passed. Which tool call can the platform trace?](./01-tracing-worker-test-runs.md) Follow the reply for T17 back to the test command and the results for each case. Check which workspace B used, whether B tested the delivered revision, and whether the test runner actually ran the “12-1號” case.

[Back to Multi-Agent Runtime](../README.md)
