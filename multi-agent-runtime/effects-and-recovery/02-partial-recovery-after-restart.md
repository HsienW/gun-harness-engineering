# Two of three workers finished. Where should the platform resume after a restart?

[English](./02-partial-recovery-after-restart.md) | [繁體中文](./02-partial-recovery-after-restart-zh-TW.md) | [简体中文](./02-partial-recovery-after-restart-zh-CN.md)

After the platform restarts, the coordinator can find only A’s delivery record. The task cards for B and C still say `doing`, and the coordinator’s inbox has no completion reply from either worker. The operator is about to reassign both address test suites when a check of the test service shows that C’s job is still running.

In the [example where three workers share a test environment](../model-and-tool-execution/02-tool-scheduling-across-workers.md), A has delivered build R2 of the address validation function. B’s run, E2, confirmed that an order can store “12-1號” as the house number. B finished cleaning up the environment but hasn’t replied yet. C has taken over the environment for run E4 to check that the system rejects an address with no house number. Just then, the desktop application hosting the coordinator crashes.

![After the restart, the coordinator reuses A’s build R2, records B’s result from E2, and tracks C’s run E4, which is still running remotely.](../../assets/multi-agent-runtime/effects-and-recovery/02-partial-recovery-after-restart/partial-recovery-after-restart-en.svg)

## Did the tests stop when the coordinator went down?

The test service in this example runs on another host. It can keep running jobs it has already accepted after the desktop application closes. If the coordinator resubmits both suites, the service queues two more jobs behind E4. If someone bypasses the queue and reruns B’s tests directly in the shared environment, the first step clears all orders, deleting the data C is using.

The operator pauses automatic reassignment for this task, leaves the original jobs in place, and looks up both run IDs in the assignment records. What if the platform crashed after submitting C’s request but before recording E4? If the platform saved the request ID before submission and the test service supports lookup by that ID, the operator can use it to find E4. If all the operator can find is a test with the same name, flag the run for investigation. Identify the job before deciding whether to resubmit the request.

## What should the operator check when the task card and test report disagree?

The task card shows the last progress update the coordinator recorded. A reply identifies the assignment the worker responded to. To decide which results still count, the operator checks the build artifact and the run records against the current acceptance criteria.

| What the operator sees after restart | What to check | How to proceed |
|---|---|---|
| A’s delivery record lists R2. | Retrieve the build artifact and compare its ID with the version the assignment currently requires. | If the artifact is usable and the version matches, reuse it. A can skip the rebuild. |
| B’s card still says `doing`. No reply has arrived. | Check which artifact E2 loaded, the result of each test case, and how the run ended. | If E2 used the R2 build A delivered and “12-1號” passed, attach the report to B’s original assignment. |
| C’s card also says `doing`. | Check the status of E4 and which run currently holds the shared environment. | If E4 is still running and holds the environment, keep tracking that job and let C retain access. |

## How can the operator tell that B finished testing without a reply?

The E2 report shows “accept” as both the expected and actual outcome for “12-1號”. The test service also recorded that E2 ended normally. Once the operator matches the artifact ID in the report to the R2 build A delivered, the operator can record B’s result. If B later sends `done` and both the reply and the report refer to E2, the coordinator counts that result only once. [Tracing a reply to the test command and individual case results](../model-and-tool-execution/01-tracing-worker-test-runs.md)

Suppose the delivery target changes to R3 during recovery. E2’s report only shows that “12-1號” passed on R2. If the new assignment requires both suites to pass on R3, both need to run on R3, even if C later submits a passing report for R2.

## C’s job stopped. When can C retry?

Suppose R2 is still the target. If E4 finishes and the report provides enough evidence for acceptance, the coordinator can simply record the result. This time, though, the operator finds that E4 aborted. The last log entry reads “Preparing to submit an address with no house number.” That line leaves open whether the request reached the service. The operator can look up the address service’s response by request ID and check the order database for any unintended writes.

If the system accepted the address without a house number and created an order, keep the order record as evidence and report the test failure. If the outcome is still unknown, preserve the available records. Wait for the test service to confirm that E4 can no longer write and for cleanup of the shared environment to finish. If the assignment is still valid, C can then rerun just the case with the missing result. If cleanup fails, repair the environment or switch to a separate, isolated one first. [Stop requests and tool termination records](../execution-lifecycle/02-worker-cancellation.md)

![After E4 aborts, check the service response and order records. If the outcome is unknown, retry the missing-house-number case as E5 only once E4 can no longer write, the environment is ready, and the assignment is still valid.](../../assets/multi-agent-runtime/effects-and-recovery/02-partial-recovery-after-restart/selective-retry-decision-en.svg)

Record the retry as E5 and keep the record of E4’s abort. When the coordinator updates the assignment, it writes the new status only if the reported run ID still matches the run the assignment is waiting for. Once E5 takes over, a late notification that E4 aborted stays on E4’s record. E5 can continue. [When reassignment and task closure race](../execution-lifecycle/01-reassignment-and-late-replies.md#when-reassignment-and-task-closure-race)

## When can the coordinator close the task?

While waiting for E5 to report back, the operator can leave this note for the next shift.

> A’s build R2 is still the target. We checked B’s report for E2. The “12-1號” case passed. C’s run E4 aborted, and we couldn’t find a result for the address without a house number. The shared environment is clean. C is rerunning just that case as E5. The overall task is still awaiting acceptance.

When E5 reports back, the coordinator checks that it loaded the same R2 build and that the service rejected the address specifically because the house number was missing. A report that says only “No order created” could also mean the connection failed. The coordinator still needs evidence that the validation function rejected the input. Once both suites meet the assignment’s requirements, the coordinator can record R2, E2, and E5 together in the acceptance record.

## Why is the task ledger empty after a restart?

In the revision of Munder Difflin linked below, Hive reads task cards from `tasks.json`. If the file becomes temporarily unreadable after a successful read in the same process, `ledgerNow()` can return the last contents it read. Just after the main process restarts, before the first successful read, the same error can yield an empty list. [Task card fields](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L193-L210) · [Reading and caching the ledger](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L3172-L3213)

If even A’s card is missing after the restart, first check that you opened the original Hive. Then check that the ledger exists and is readable. When preparing to write, `readLedgerForWrite` treats a missing file as an empty ledger. If an existing file fails to read or parse, it refuses to overwrite it. Reassigning all three jobs based on the empty list could duplicate work while E4 is still running remotely. [Checking the ledger before a write](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L3318-L3336)

**Still to test.** In an isolated test environment, have the platform exit at two different points in separate runs. First, let E2 finish and exit before B replies. Then, in another run, exit after the remote service accepts E4 but before the platform saves the job ID. After each restart, check whether you can recover R2 and E2 and count how many jobs the service created for the same request. Next, let E4 abort. Once E5 takes over, resend the notification that E4 aborted and check whether E5 can still pass acceptance. Looking up runs by request ID and retrying individual cases are design choices in this example. We still need to verify which records Munder Difflin and the test service retain.

[Back to Effects and Recovery](./README.md)
