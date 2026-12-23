# Model and tool execution in a multi-agent runtime

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

The coordinator assigns a test to a worker. The model requests a tool call, and the worker’s CLI runs the command. When the worker reports that the test passed, the coordinator needs to check which cases ran and which revision they tested. If two workers’ tests pass separately but fail when run together, compare both execution records to see who changed the shared data and when.

Once the tests finish, workers may still be waiting for the model to summarize the results. When several workers share a model service, which report can go out first depends on how many concurrency slots are free and how many tokens the task has left.

1. [B says the test passed. Which tool call can the platform trace?](./01-tracing-worker-test-runs.md) Follow the reply for T17 back to the test command and the results for each case. Check which workspace B used, whether B tested the delivered revision, and whether the test runner actually ran the “12-1號” case.
2. [Three workers call tools at once. Who decides what runs first?](./02-tool-scheduling-across-workers.md) Investigate a missing test order. Check how the service loads the revision A delivered, when B and C can run in parallel, and who can hand the environment to C after B stops.
3. [When workers call a model at once, who allocates tokens and concurrency slots?](./03-model-concurrency-and-token-budgets.md) A hits a rate limit while B and C wait for the model to prepare their reports. Compare token reservations and actual usage across the three requests to see whether the next request can start when a slot opens up.

[Back to Multi-Agent Runtime](../README.md)
