# Events and operations in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

One task has two completion replies, yet the delivered file contains only one new entry. On another task, the terminal keeps printing updates, but the test at the front of the queue never starts. To tell the next shift how far the work has progressed, the operator follows message IDs back to the assignments and checks the delivered revision, tool results, and test service records.

To report the cost at handoff, check whether the total includes usage from before the platform restarted and which tasks shared a model call.

1. [Two `done` replies for one task. How many times did the work get done?](./01-tracing-completion-replies.md) Find out how many messages account for two entries on screen, which assignment each reply answers, and what a single test case in the file can establish.
2. [All the workers are running. Why has the task stalled?](./02-diagnosing-stalled-tasks.md) Find out why B is waiting for C’s report and C is still in the queue. After the coordinator revises the instructions, check which records confirm that testing has started.
3. [Five workers on one task. Which costs belong to it?](./03-task-cost-attribution-across-workers.md) Recover usage missing from the handoff sheet after a restart. Trace a model request shared by two tasks to separate direct costs from costs that still need to be split.

[Back to Multi-Agent Runtime](../README.md)
