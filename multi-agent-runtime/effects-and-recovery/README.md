# Effects and recovery in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

A worker writes to a file, but another worker gets the same assignment before the first can reply. After a restart, the coordinator may also find two task cards marked `doing` even though one test suite has finished and the other is still running. Before repeating any work, check the shared file and the test service to see what the previous runs have already done.

Sometimes the operator finds that an operation succeeded and now needs to undo its effects. If the service created an order for an address it should have rejected, the operator needs to trace the order and preserve the test evidence before deciding how much to undo.

1. [A wrote to the file but never replied. Can B retry after taking over?](./01-retry-after-worker-handoff.md) Follow one address test case to decide when to append it, when to use the existing result, and when to ask the coordinator to resolve a discrepancy.
2. [Two of three workers finished. Where should the platform resume after a restart?](./02-partial-recovery-after-restart.md) Recover A’s build and B’s test report, track C’s remote job, and decide when to rerun just the case that has no result.
3. [If one worker fails, should the others undo their work?](./03-compensation-after-worker-failure.md) Trace the order that E4 created by mistake. Decide which results to keep, who can take over the cancellation, and why the test still counts as a failure after cancellation succeeds.

[Back to Multi-Agent Runtime](../README.md)
