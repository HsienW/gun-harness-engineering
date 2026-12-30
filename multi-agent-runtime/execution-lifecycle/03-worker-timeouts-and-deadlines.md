# How long should the platform wait for a worker to reply?

[English](./03-worker-timeouts-and-deadlines.md) | [繁體中文](./03-worker-timeouts-and-deadlines-zh-TW.md) | [简体中文](./03-worker-timeouts-and-deadlines-zh-CN.md)

The coordinator has waited 30 seconds for Worker C’s test result. Just as the operator is about to reassign the test, the service logs show that C’s job has been running for only 5 seconds. Both figures are correct.

Consider another run of the [example where three workers share a test environment](../model-and-tool-execution/02-tool-scheduling-across-workers.md). A has delivered build R2 of the address validation function. B’s run, E2, has confirmed that an order can store “12-1號” as the house number. Cleanup is still underway. The coordinator assigns the last check to C, who needs to verify that R2 rejects an address with no house number. The entire task is due in one minute.

## When does the 30-second wait start?

The coordinator starts a 30-second timer when it sends the assignment. The test service assigns run ID E4 as soon as it receives the request, but it starts timing the test only when E4 gets the environment. The operator puts both sets of records on the same timeline.

| Time | What the records show | Elapsed time |
|---|---|---|
| 09:20:00 | The coordinator asks C to report the test result for R2. | The wait for C’s reply begins. |
| 09:20:05 | The service accepts E4 while E2 still holds the environment. | The coordinator has waited 5 seconds. E4 joins the queue. |
| 09:20:25 | E2 finishes cleanup. E4 gets the environment and starts testing. | E4 spent 20 seconds in the queue. The coordinator has waited 25 seconds. |
| 09:20:30 | The coordinator’s reply timer expires. The service still shows E4 running. | The coordinator has waited 30 seconds. E4 has run for only 5 seconds. |

**The coordinator’s first wait has expired.** The operator can now record “No result from C yet. E4 is still running.” Even if C’s CLI exits at that moment, the operator still needs to look up the remote job by its run ID, E4. Recording a failed test requires evidence that the service accepted the address without a house number or that the result failed some other acceptance criterion. [What to check after the CLI exits](./02-worker-cancellation.md)

## Does C have enough time left?

Suppose the coordinator promises delivery by 09:21:00 and reserves the last 10 seconds to check both reports and reply to the user. C’s result needs to arrive by 09:20:50. At 09:20:30, **the coordinator can wait only 20 more seconds for a reply**. Starting another 30-second timer would use up the time set aside for review.

The test service in this example lets each job run for up to 40 seconds from the start of execution. E4 starts at 09:20:25, so it could run until 09:21:05. The coordinator could miss the delivery deadline even if the test finished within the service’s limit. The 20 seconds in the queue consumed a third of the remaining minute without counting toward the test’s running time.

![Of the 30 seconds the coordinator waited, submission took 5 seconds, queuing took 20 seconds, and E4 ran for 5 seconds. The coordinator can wait another 20 seconds and reserve 10 seconds for review and delivery. The dashed line extends to the test’s time limit.](../../assets/multi-agent-runtime/execution-lifecycle/03-worker-timeouts-and-deadlines/worker-timeout-and-task-deadline-en.svg)

If C still needs to wait for the address service to respond, prepare the report, and send it back, all those steps have to fit into the remaining 20 seconds. The operator can record 09:20:50 as the deadline for this assignment. If C is about to retry a query at 09:20:38 and needs 5 seconds to prepare and send the report, C can wait at most 7 seconds for the query. [Deadlines, budgets, and cancellation for a single run](../../agent-runtime/execution-lifecycle/03-deadlines-budgets-and-cancellation.md)

## Can the coordinator reassign the test as soon as the wait expires?

The operator first looks up the request C submitted to the test service. The service shows that E4 is running and still lists E4 as the holder of the environment. If another worker submits the same suite, the new job will simply queue behind E4. The coordinator can ask C for a progress update and keep tracking E4 until 09:20:50 at the latest.

If the status of E4 changes or the test service becomes unreachable, the operator can use the available records to decide what to do next.

| What the test service shows | What the coordinator can do |
|---|---|
| E4 is still queued. | Check whether the previous suite has started cleanup. Before asking another worker to resubmit the test, confirm that the service withdrew the original request from the queue. If E4 started as the request was being withdrawn, check the running job. |
| E4 has finished, but C hasn’t replied. | Retrieve the report for individual test cases. Check the version under test and why the service rejected the address. If the evidence is complete, the coordinator can review it for acceptance. |
| E4 aborted. The last entry shows that the address was submitted. | Check the address service’s response and the order records. If the outcome is still unknown, confirm that E4 can no longer write, the environment is ready, and the assignment is still valid. Then assess whether there’s time to rerun the case. |
| The test service is unreachable. | Keep the original request ID and last known status. Tell the user which result is still unconfirmed. Check the original job first when the service comes back. |

If the report is still missing at 09:20:50, the coordinator uses the reserved time to update the user. If both suites must pass for acceptance, the coordinator can report only partial results and the task remains open. Extending the deadline or stopping the original job requires separate action by someone with the authority to do so. [Finding the original job and rerunning missing cases after a restart](../effects-and-recovery/02-partial-recovery-after-restart.md)

## Can a report that arrives after the timeout still count?

In this run, the test service records a normal exit for E4 at 09:20:42. The coordinator receives C’s `done` reply at 09:20:47, 17 seconds after the first wait expired and 3 seconds before the scheduled review. The coordinator follows `in_reply_to` back to the original assignment and confirms that it still applies, that E4 loaded the R2 build A delivered, and that the address service rejected the input because the house number was missing. After checking B’s E2 report, the coordinator delivers both results at 09:20:54.

Suppose the same reply arrives at 09:21:08 instead. E4 still finished at 09:20:42. At handover, record separately when the test finished, when the coordinator received the report, and what the user actually received by the deadline. If the task changed hands in the meantime, keep the late report with the original assignment. Check the [current assignment and acceptance criteria](./01-reassignment-and-late-replies.md) to decide whether the result still applies.

![E4 finishes at 09:20:42 in both cases. In case A, the reply arrives at 09:20:47 and the coordinator delivers the verified results at 09:20:54. In case B, the reply arrives at 09:21:08, 8 seconds after the delivery deadline.](../../assets/multi-agent-runtime/execution-lifecycle/03-worker-timeouts-and-deadlines/late-result-delivery-en.svg)

## What does the 30-second timeout in Munder Difflin cover?

In the revision of Munder Difflin linked below, Hive generates the configuration for a Codex worker. If Hive finds the hook launcher, it configures hook commands for events such as `SessionStart`, `PreToolUse`, and `Stop` with `timeout = 30`. Those 30 seconds limit how long each hook command can run. If the log says the `SessionStart` hook timed out, the operator first checks whether C received the assignment and then whether the test service accepted a request. The hook log alone leaves open whether the service ever created E4. [How Hive sets the Codex hook timeout in seconds](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L3788-L3819)

**Still to test.** Use the same R2 build in an isolated environment. Let the coordinator’s wait expire at three different points in separate runs. In the first, C is still in the queue. In the second, the test is running. In the third, the test has finished but C hasn’t replied. Each time, record when the coordinator sent the assignment, when the job entered the queue, when testing started and finished, when the reply arrived, and when the user received the results. Check how many jobs the service created for that assignment. The reply timeout, test time limit, and time reserved for review are settings for this example. When integrating with Munder Difflin, verify which timestamps the platform provides and which the worker or test service needs to supply.

[Back to Execution Lifecycle](./README.md)
