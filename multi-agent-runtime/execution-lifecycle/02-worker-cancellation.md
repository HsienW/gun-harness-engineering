# Did the worker stop when the coordinator asked?

[English](./02-worker-cancellation.md) | [繁體中文](./02-worker-cancellation-zh-TW.md) | [简体中文](./02-worker-cancellation-zh-CN.md)

When the operator says “Stop for now,” A has just saved the address validation function, B is running the tests, and C has yet to receive the assignment to prepare the report. The coordinator pauses new assignments for this task and asks B to stop. A few seconds later, the coordinator gets a `done` reply from B saying the “12-1號” test passed. Should the operator record the run as completed or interrupted?

In [What can the platform promise when the user says “Stop for now”? (Traditional Chinese)](../../multi-agent-harness/interaction-and-feedback/01-stop-across-workers-zh-TW.md), the coordinator first tells the user, “We’ve asked B to stop and are waiting for confirmation.” Before updating the user, the operator needs to check which work was still underway when the request went out.

| Progress at the time | What the operator should check | What the records establish |
|---|---|---|
| A saved the file. | Open A’s workspace and check the revision and the diff. | The diff shows which changes remain in the file. To confirm that A has stopped editing, check for writes still in progress under this assignment. |
| B was running tests. | Trace the assignment message to the test run ID and check the test runner’s final record for that run. | The record shows whether the test finished or stopped early. An acknowledgment of the stop request alone leaves the outcome open. |
| C had yet to receive the assignment. | Check the withdrawal and delivery records for the same message. | Record “not dispatched” only if the coordinator withdrew the message before dispatch. If it reached C’s inbox, check whether C started work. |

## B’s status just updated. How far did the stop request get?

Suppose B receives assignment M2 asking for verification of revision R2. The first test run selects no cases. The second picks up “12-1號”. Using the [run IDs from Model and Tool Execution](../model-and-tool-execution/01-tracing-worker-test-runs.md), we’ll call those runs E1 and E2. B is running E2 when the coordinator asks B to stop.

When an operator asks B to stop through the Munder Difflin interface, the main process receives `control:halt`, sets `halted` for B’s Agent ID, and immediately returns the control state. That acknowledgment confirms that the platform recorded a stop request for B. The call specifies neither M2 nor E2. If B has moved on to another assignment, check what B was doing when the request took effect. [How the main process handles a stop request](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/index.ts#L5793-L5797) · [Reading and writing the control state](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/control.ts#L91-L108)

B’s status line can refresh while the test is still running. When HookServer handles `Status`, it returns early and skips the halt check. At the next applicable hook, HookServer checks whether B’s `halted` flag is still set. If so, it returns `continue: false`. If that hook fires after the tool returns its results, E2 may already have finished. [How HookServer handles status updates and stop requests](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/core/hookServer.ts#L630-L659)

![After the main process records the stop request for B, HookServer skips the halt check for Status. E2 finishes normally and returns its results before HookServer returns continue: false at the next applicable hook.](../../assets/multi-agent-runtime/execution-lifecycle/02-worker-cancellation/halt-request-and-test-completion-en.svg)

## B’s CLI has exited. Do we still need to check E2?

Suppose the operator waits for a hook response that never comes, then learns that someone closed B’s terminal. There’s another delay here. In Munder Difflin, `kill(id)` calls `s.proc.kill()` and uses `ensureKilled` to schedule cleanup. The main process can remove the PTY from its registry and report success before the scheduled cleanup of the process tree runs. [Closing a PTY](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/pty.ts#L1081-L1097) · [When deferred cleanup runs](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/procKill.ts#L89-L108)

If the test runner started a child process, check that process’s exit record too. If B submitted the test to a remote service, look up the job ID for E2 on that service. The job may still show as running even after B’s CLI has exited. In that case, the operator can write “B’s CLI has exited. E2 is still running” and leave the job ID for the next shift.

## The passing result arrives after the stop request

Go back to the `done` reply. Following `in_reply_to` to M2 tells us which message B answered. Suppose the attachment shows that E2 ran “12-1號” on R2, with “accept” as both the expected and actual outcome. If the test runner also recorded a normal exit for E2, the operator can write “E2 finished and the case passed.” The timing of the reply alone can’t tell us whether B ran the test again after receiving the stop request.

What if the service lists E2 as interrupted, yet one row in the attachment says “passed”? Check which run that row belongs to. Even if it came from E2, it may describe a single case that finished before the interruption. Keep that result and use the service’s final record for the outcome of the run as a whole.

Suppose the platform normally assigns C to prepare the report when B’s `done` reply arrives. The coordinator checks that dispatch is allowed and prepares to queue the message. If the operator pauses the task in the meantime, the coordinator’s earlier check is already out of date. [When reassignment and task closure race](./01-reassignment-and-late-replies.md#when-reassignment-and-task-closure-race)

In this example, the platform checks that M2 is still current and the task still allows new assignments. It performs those checks and queues the message in a single operation. If the pause takes effect first, the platform simply files the test report under M2. If the message enters the queue first, the coordinator needs to check whether it can still be withdrawn before delivery. If it has already arrived, ask C how far the work has progressed.

## The outcome is still unknown at handover

Suppose the coordinator has waited 30 seconds for E2’s final record and still can’t reach the service. In this example, 30 seconds is the coordinator’s limit for waiting. The operator can stop waiting and leave the following handover note.

> We’ve paused new assignments. A’s changes remain in R2, and we withdrew C’s assignment before dispatch. The platform recorded the stop request for B. After 30 seconds, we still don’t know the outcome of E2, the test B ran for M2. Please check E2 with the service before deciding whether to rerun the test.

**Still to test.** In a Munder Difflin test workspace, have B run a test that logs when it starts, when it ends, and why it stopped if interrupted. Request a stop during one run and after another run finishes but before B replies. In a third run, let the CLI exit while the remote job continues. Each time, compare the stop acknowledgment, the hook response, the test service’s final record, and C’s inbox. For each CLI, verify whether it can interrupt a running tool. Also check whether the platform can prevent C’s assignment from reaching the inbox after a pause.

[Back to Execution Lifecycle](./README.md)
