# The execution lifecycle in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

One worker replies after the coordinator reassigns the work. Another reports a passing test after a stop request. A third hasn’t replied when the coordinator’s timer expires. Before updating the task, the operator matches each reply to its assignment and checks the run records to see who is still waiting and which jobs have ended.

1. [The task has gone to B. Does A’s completion report still count?](./01-reassignment-and-late-replies.md) Trace A’s reply to the original assignment, check which revision the report covers, and see who still owns the task when the coordinator records its closure.
2. [Did the worker stop when the coordinator asked?](./02-worker-cancellation.md) Check the CLI and test runner records after the coordinator asks B to stop. Did the test stop early, did it finish before B replied, or is the outcome still unknown at handover?
3. [How long should the platform wait for a worker to reply?](./03-worker-timeouts-and-deadlines.md) The coordinator has waited 30 seconds, but the test has run for only 5. Work out how much longer to wait, whether to reassign the test, and whether a late report can still count.

[Back to Multi-Agent Runtime](../README.md)
