# All the workers are running. Why has the task stalled?

[English](./02-diagnosing-stalled-tasks.md) | [繁體中文](./02-diagnosing-stalled-tasks-zh-TW.md) | [简体中文](./02-diagnosing-stalled-tasks-zh-CN.md)

At 9:10 a.m., the operator sees that C’s test is first in the queue. Ten minutes later, C is still first. All three worker processes are running, and a new line appears in B’s terminal every 30 seconds. “Should we give C a nudge?” the coordinator asks. The operator opens B’s terminal. Every new line says “Waiting for C’s test result.”

In the [example where three workers share a test environment](../model-and-tool-execution/02-tool-scheduling-across-workers.md), A has delivered build R2 of the address validation function. B needs to verify that an order can store “12-1號” as the house number. C needs to check that the system rejects an address with no house number. This time, the test service lets workers keep the test data in place after checking the results. It waits for the current worker to approve cleanup before handing the environment to the next suite.

## When did the task last make progress?

The operator finds the current assignments for this task and uses the run IDs that B and C reported to look up who has been using the shared environment. The service assigns an ID as soon as it receives a request, so the operator can look up queued jobs too. Here’s what the two checks ten minutes apart show.

| Record | 9:10 a.m. | 9:20 a.m. |
|---|---|---|
| A’s build R2 | The service loaded R2. The artifact ID matches A’s delivery record. | The same R2 build is still loaded. |
| B’s run E2 | B read back “12-1號” and the case passed. The service is waiting for B to approve cleanup. | B hasn’t authorized cleanup. E2 still holds the environment. |
| C’s run E4 | First in the queue, with no other jobs waiting ahead of it. | Still waiting for E2 to release the environment. The test hasn’t started. |

When E2 read the order back, the coordinator had a result to check against the acceptance criteria. Before E4 can start, E2 has to finish cleanup and the service has to hand the environment to E4. Being first in line tells C only that nobody else is waiting ahead of it. B left the queue as soon as it got the environment.

## Why hasn’t B approved cleanup?

The coordinator pulls up B’s assignment and spots the instruction “Clear the test orders only after both suites pass.” B attached the individual case results from E2 to its reply and said it would wait for C’s report before approving cleanup. The operator follows the reply’s `in_reply_to` field back to the original message and confirms that the instruction still applies. [Tracing a reply to the original assignment](./01-tracing-completion-replies.md)

If all the operator knows is that E4 is queued, E2 could still be reading the order back. If all the operator has is B’s message saying “Waiting for C,” C could already have finished, with the reply still in transit. B’s reply and the service records together explain the stall. **B is waiting for C’s result, and C can’t start until B finishes cleanup.**

![B waits for C to report a pass before approving cleanup. C’s run E4 cannot start until B’s run E2 releases the shared environment.](../../assets/multi-agent-runtime/events-and-operations/02-diagnosing-stalled-tasks/circular-wait-en.svg)

## B keeps calling a tool. How many times did the test run?

The operator gets B’s tool logs for those ten minutes and matches each request to its response by call ID. Each call has a different ID, but every call checks the same run, E4. The service answers “Queued” every time. Its job history shows just one E4 during that interval and no record of it starting. [Tracing a test command and its result through the CLI](../model-and-tool-execution/01-tracing-worker-test-runs.md)

If B asks the model what to do after every status check, those requests consume tokens. To see where the tokens went, the operator can match each model turn to the messages before and after the check. A single tool call can also print status updates at regular intervals. Counting lines of terminal output won’t tell the operator how many times the model ran.

C’s terminal could look just as busy if C resubmitted the test every 30 seconds while waiting for a result. In that case, use the request ID from each submission to check how many jobs the service created. If extra jobs are in the queue, ask C to stop resubmitting and identify the original E4 before dealing with the duplicates. Canceling by test name alone could cancel E4 too.

## When should the coordinator step in?

Ten minutes elapsed between the operator’s two checks. If E2 has moved from reading the order back to cleaning up by the second check, the operator can check again when cleanup is due to finish. If the latest status is unavailable, record the time and result of the last successful check and ask the team responsible for the test service to investigate. That ten-minute gap alone doesn’t establish that B is stuck.

In this case, the operator has confirmed that B and C are waiting for each other. The coordinator can check right away why the orders had to stay in place. Suppose the two reports with individual case results for R2 are enough for acceptance. If the coordinator has authority to change the cleanup schedule, it can revise B’s instructions.

> Save the E2 report first. Include the artifact ID for R2 and the value you read back for “12-1號”. Once you’ve saved the report, go ahead with cleanup without waiting for C’s reply. We’ll close the task once we’ve checked both suites’ results.

If the reviewer still needs to inspect the original order, the operator should leave the data in place and ask the reviewer when cleanup can start. Reassigning C’s test to another worker would still leave that worker waiting for E2 if it used the same environment. To run both suites at once, first verify that the other environment has loaded the same R2 build and that clearing its orders won’t touch E2’s database.

## The revised instructions arrived. How can the operator tell that work has resumed?

In Munder Difflin’s Hive, the worker’s CLI may still be processing the previous tool result when the Router delivers a message to the inbox. The operator can check which revision of the instructions B replied to. To find out whether cleanup actually happened for E2, the operator needs to check the test service. In this example, that service tracks the queue, which run holds the environment, and the outcome of cleanup. [When will the worker handle a delivered message?](../foundations/02-mailbox-and-cli-progress.md) · [Hive collaboration protocol](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/HIVE.md)

Suppose B replies “Got it,” but the service records a cleanup failure. The next shift needs to repair the environment. Even after asking B to stop, the operator needs to [check whether E2 can make further writes](../execution-lifecycle/02-worker-cancellation.md) before handing over the environment. If cleanup succeeds, check that E4 got the environment, loaded R2, and started the test for an address with no house number. Once the records show that C sent the request, the operator can leave this handover note.

![B receives the revised instructions and saves the report. After cleanup, the test service transfers the environment from E2 to E4. C submits an address with no house number on R2. The result still needs review.](../../assets/multi-agent-runtime/events-and-operations/02-diagnosing-stalled-tasks/verify-task-progress-en.svg)

> The “12-1號” case passed in E2, and B saved the report. After the coordinator revised the cleanup instructions, B finished cleanup and the test service handed the environment to E4. C submitted an address with no house number on R2. We still need to check why the service rejected it before we can accept the task.

**Still to test.** Run two exercises in an isolated environment. In the first, pause B just before it reads the order back. In the second, let B read it back and then wait for C’s test to pass before approving cleanup. Put C first in the queue both times. Ask the incoming operator to use the assignments, tool results, and environment records to identify what B is waiting for. In the second exercise, revise B’s instructions and compare when the message arrived, when E2 finished cleanup, and when E4 started testing. When integrating with Munder Difflin, check which records the platform provides, which the worker needs to attach, and which the operator must request from the test service.

[Back to Events and Operations](./README.md)
