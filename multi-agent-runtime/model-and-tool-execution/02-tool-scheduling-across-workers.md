# Three workers call tools at once. Who decides what runs first?

[English](./02-tool-scheduling-across-workers.md) | [繁體中文](./02-tool-scheduling-across-workers-zh-TW.md) | [简体中文](./02-tool-scheduling-across-workers-zh-CN.md)

A is updating the address validation function. B needs to check whether an order can store “12-1號” as the house number. C needs to verify that the system rejects an address with no house number. Both test suites pass when run separately. When they run together, B sometimes reaches the last step and can’t find the order it just saved.

A look at the two test commands reveals that B and C connect to the same test environment. The test runner clears all orders before each suite starts. If C starts after B saves the order but before B reads it back, B’s order disappears.

## All three workers have started. What can they do right away?

The coordinator can send all three assignments at once. While A edits the code, B can prepare test data in its own workspace, and C can check the expected error message. Both need A to deliver the revision under test before they can run the integration tests. Even then, which worker gets to clear the orders first depends on which one gets exclusive access to the test environment.

| Operation | What to check before starting | Where to look |
|---|---|---|
| A edits the function while B and C prepare test cases. | The workers won’t overwrite each other’s files. | Each worker’s working directory and the paths it writes to. |
| B and C verify R2. | The code running in the test environment matches the revision A delivered as R2. | The ID of the build artifact A delivered and the service’s startup log showing which artifact it loaded. |
| B or C clears the test orders. | The previous run has finished cleanup, and the current run has exclusive access to the environment. | The environment name, run ID, and cleanup result recorded by the test service. |

## Can the platform decide which tool call runs first?

A CLI can read several files in parallel or wait for one tool to return before calling the next. Even if B’s and C’s CLIs each run their own calls in strict sequence, C can still clear the orders between B’s save and read. To find out who can coordinate all three operations, trace both execution paths to the point where they access the same data. [Tool dispatch and concurrency within a single agent](../../agent-runtime/model-and-tool-execution/03-tool-dispatch-and-concurrency.md)

In the revision of Munder Difflin linked below, an operator can use `control:gateTool` to restrict a particular agent’s use of a tool. When the CLI sends a `PreToolUse` event, HookServer passes the Agent ID and tool name to `toolDecision` to check whether the agent is paused or the tool is restricted. This check doesn’t look up who currently holds the test environment. Both calls can pass it and still clear the same set of orders. [Setting a tool restriction](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/index.ts#L5782-L5786) · [Checking a tool call before execution](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/core/hookServer.ts#L734-L751) · [Looking up restrictions by agent](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/control.ts#L111-L118)

## A is still editing the code. Which revision does B test?

Suppose the test service loads R1 when B starts it. A then writes R2 to the shared directory before B submits “12-1號”. If the service hasn’t reloaded the code since startup, R1 still handles the request. Even if B opens the file before replying and sees R2, the result belongs to R1.

In this example, A first delivers a fixed build of R2. Once the test service loads it, B checks the running revision and records the artifact ID alongside the test run ID, E2, in the report. A can keep working on the next revision. When C takes over, C also needs to check that the environment is still running R2. [Tracing a reply to a specific test run](./01-tracing-worker-test-runs.md)

## When B and C share an environment, who goes first?

Suppose B and C must both submit their jobs through the same test service. The service queues complete requests in the order it receives them and lets only one suite use the environment at a time. Even if the coordinator sends C its assignment first, B’s run E2 gets the environment if B’s request reaches the service first.

If B holds a lock only while clearing the orders, C can clear them again after B saves its order. To protect that order, **E2 must acquire the environment before clearing any data and hold it until it has read the order back and finished cleanup**. In one atomic operation, the service checks that the environment is available and registers E2 as its current holder. C’s request stays in the queue.

If C can use a different environment, check which database each reset command connects to. Switching working directories while keeping the same database connection settings still leaves B’s order at risk. Once you confirm that each suite clears a separate database, the two suites can run in parallel.

## B receives a stop request. When can C take over?

Return to the [example of a stop request during a test run](../execution-lifecycle/02-worker-cancellation.md). This time, the coordinator asks only B to stop. C’s assignment remains valid. B’s CLI has exited, but the test service still shows E2 as running. If C takes over now, E2’s final cleanup could delete the test data C just prepared.

The operator can check how E2 ended and then look up the cleanup result. If E2 stopped but cleanup failed, keep the environment out of use until it’s repaired. C can wait or switch to another environment known to be ready. The service can hand the original environment to C once it confirms that E2 can no longer write to it and cleanup is complete.

Suppose C’s run, E4, has just taken over when the service receives another release notification for E2. The service can mark the environment free only if E2 still holds it. The current holder is E4, so the late notification won’t let another suite start early.

**Still to test.** In an isolated test environment, pause B after it saves the order but before it reads it back. Have C request a data reset. Check whether B can retrieve the original order and whether C actually clears the data only after B finishes cleanup. In another run, ask B to stop while it waits to read the order, force cleanup to fail, and check whether C stays in the queue. After repairing the environment, let E4 take over. Resend E2’s release notification and verify that the service still lists E4 as the holder. The queue and handoff rules are design choices for this example. When integrating with Munder Difflin, verify that every CLI uses the same test service and that the execution records show these operations.

[Back to Model and Tool Execution](./README.md)
