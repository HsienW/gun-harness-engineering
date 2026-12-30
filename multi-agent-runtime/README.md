# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

A worker restarts in the same terminal window just as the old process reports its exit. To keep the new process’s input channel open, the main process needs to identify which process instance sent the callback. Resuming the previous task also requires checking the assignment, the messages, and the CLI conversation.

[Foundations](./foundations/README.md) starts with process identity, then follows message delivery, CLI turns, and recovery after a restart. For delegation scope, authorization, and acceptance criteria, see [Multi-Agent Harness](../multi-agent-harness/README.md).

## Execution Lifecycle

[Execution Lifecycle](./execution-lifecycle/README.md) covers reassignment, stop requests, and reply timeouts. Check which assignment is still current, whether the test has finished, and how much longer the coordinator can wait before the task is due.

## Model and Tool Execution

[Model and Tool Execution](./model-and-tool-execution/README.md) traces a worker’s reply back to the command the CLI ran. Check which test cases ran and which revision they covered, then see how workers take turns using a shared test environment and how the platform allocates concurrency slots and token budgets for model requests.

## Effects and Recovery

[Effects and Recovery](./effects-and-recovery/README.md) follows a shared file after reassignment and remote tests that keep running after the platform restarts. Check which results the coordinator can reuse and which cases need another run. If a test creates an order by mistake, see who can cancel it and how to verify the cancellation separately from the test result.

## Events and Operations

[Events and Operations](./events-and-operations/README.md) follows two `done` replies for T17 to investigate how many writes succeeded and how many cases the workers delivered. The operator then checks assignment messages and the test queue to locate a stall. To reconcile model costs for T18, the operator recovers usage from before a restart and checks how to split the cost of a request shared by two tasks.

## Reference implementation

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[Back to the knowledge base](../README.md)
