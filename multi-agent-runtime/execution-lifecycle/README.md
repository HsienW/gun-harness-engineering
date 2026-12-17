# The execution lifecycle in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

A’s completion report arrives just after the coordinator reassigns the work to B. Later, the coordinator asks B to stop, but B reports that the test passed. Before updating the task, the operator needs to match each reply to its assignment and check how the work in progress ended.

1. [The task has gone to B. Does A’s completion report still count?](./01-reassignment-and-late-replies.md) Trace A’s reply to the original assignment, check which revision the report covers, and see who still owns the task when the coordinator records its closure.
2. [Did the worker stop when the coordinator asked?](./02-worker-cancellation.md) Check the CLI and test runner records after the coordinator asks B to stop. Did the test stop early, did it finish before B replied, or is the outcome still unknown at handover?

[Back to Multi-Agent Runtime](../README.md)
