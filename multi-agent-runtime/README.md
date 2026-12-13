# Multi-Agent Runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

A worker restarts in the same terminal window just as the old process reports its exit. To keep the new process’s input channel open, the main process needs to identify which process instance sent the callback. Resuming the previous task also requires checking the assignment, the messages, and the CLI conversation.

[Foundations](./foundations/README.md) starts with process identity, then follows message delivery, CLI turns, and recovery after a restart. For delegation scope, authorization, and acceptance criteria, see [Multi-Agent Harness](../multi-agent-harness/README.md).

## Execution Lifecycle

[The task has gone to B. Does A’s completion report still count?](./execution-lifecycle/01-reassignment-and-late-replies.md) Trace a late reply to its assignment, check which revision the report covers, and determine whether it can support closing the current task.

## Model and Tool Execution

[Model and Tool Execution](./model-and-tool-execution/README.md) traces a worker’s “test passed” reply to the command the CLI ran. Check which cases the test runner selected and which revision it tested.

## Effects and Recovery

[Effects and Recovery](./effects-and-recovery/README.md) follows two workers editing a shared test file. If the first worker never replies, what can the next worker check before repeating the write?

## Events and Operations

[Events and Operations](./events-and-operations/README.md) traces two `done` replies for T17 back to their assignments and the delivered revision. See what the operator can establish about the number of replies, successful writes, and cases in the file.

## Reference implementation

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[Back to the knowledge base](../README.md)
