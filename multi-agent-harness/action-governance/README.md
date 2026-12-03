# Action governance in a multi-agent harness

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

The coordinator may hand an address validation fix to another worker or ask two workers to edit the same file. Before accepting a change into a shared workspace, the platform needs to know who has approval to write and which revision the change started from.

1. [Does A’s approval still apply when B takes over?](./01-approval-after-reassignment.md) Check which worker, target, and operation the approval covers, then see whether the previous worker already made the change.
2. [Two workers can edit the same file. Who writes first?](./02-concurrent-writes-and-integration.md) Follow two edits from the same starting revision. Check who can update the shared branch and which test results support accepting the combined change.

[Back to Multi-Agent Harness (Traditional Chinese)](../README-zh-TW.md)
