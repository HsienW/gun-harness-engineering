# Events and operations in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

When two workers handle the same task, the operator on the next shift may see their replies before finding the assignments and acceptance records. This chapter follows message IDs back to each assignment, then checks the workers’ reports against the revision they delivered.

1. [Two `done` replies for one task. How many times did the work get done?](./01-tracing-completion-replies.md) Find out how many messages account for two entries on screen, which assignment each reply answers, and what a single test case in the file can establish.

[Back to Multi-Agent Runtime (Traditional Chinese)](../README-zh-TW.md)
