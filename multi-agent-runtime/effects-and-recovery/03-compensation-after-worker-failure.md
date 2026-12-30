# If one worker fails, should the others undo their work?

[English](./03-compensation-after-worker-failure.md) | [繁體中文](./03-compensation-after-worker-failure-zh-TW.md) | [简体中文](./03-compensation-after-worker-failure-zh-CN.md)

The operator opens test order O17. The address has a street name but no house number. It’s the address worker C submitted. The coordinator asks someone to cancel the order and later hears back that O17 has been canceled. Now that O17 no longer appears among the active orders, can the coordinator mark C’s test as passed?

In the [example of recovering a remote job after a platform restart](./02-partial-recovery-after-restart.md), A delivered build R2 of the address validation function. In run E2, B verified that it could save “12-1號” in an order and read it back unchanged. This time, C’s run E4 aborted after submitting the address. Using the original request ID, the operator finds that the service accepted the address and created O17. The assignment required R2 to reject an address with no house number before creating an order. **The fact that someone later canceled O17 confirms that the order existed in the first place.**

## C’s test failed. Can the team still use A’s and B’s work?

That depends on what the team needs it for. If A wants to find out which code let the address through, deleting R2 as soon as the failure comes in would force A to reconstruct the build under test. Restoring the entire test environment to its state before E2 could even erase the record of how E4 created O17.

| What remains from this run | What the operator does | What the evidence establishes |
|---|---|---|
| A’s build R2 | Keep the build and its ID. Hold off on delivering it to the user. | A can reproduce the problem with the same build. |
| B’s E2 report | Keep the results of saving and reading back “12-1號” and record the revision under test. | This case passed on R2. If the team delivers R3 instead, check the results for R3 against the assignment. |
| C’s E4 records | Before cleanup, save the original request, the service response, and the link between O17 and E4. | Even though the test aborted, the records show that R2 accepted the invalid address. |
| Active test order O17 | Check the order’s current status and any downstream jobs before deciding who can cancel it. | The order service’s records show which effects still need attention. |

## What can canceling O17 undo?

Suppose the test environment puts active orders in a simulated shipping queue. The order service allows cancellation while O17 is waiting, and the shipping process can claim only active orders. Once canceled, O17 stays in the order history, but the shipping process can no longer claim it. The platform issues a separate operation to counteract the effect of creating the order. In this example, that operation is a **compensating action**.

What if the shipping process has already claimed O17 and created shipment S8? The service now handles the shipment independently. Even if O17 shows up as canceled, S8 keeps moving. The operator needs to look up the shipping records for O17, ask someone with the right permissions to stop S8, and verify that it stopped. If a test notification has already reached an inbox, canceling the order won’t recall it. The handoff notes should include the notification ID, who received it, and whether anyone needs to send a correction.

![Cancel O17 while it’s still unclaimed. If shipment S8 already exists, stop it separately. In either case, check whether the notification arrived. Canceling the order cannot recall a delivered message.](../../assets/multi-agent-runtime/effects-and-recovery/03-compensation-after-worker-failure/order-compensation-scope-en.svg)

## C has exited. Who can take over the cancellation?

Suppose the shipping process hasn’t claimed O17 yet. B can run address tests, but the original assignment only authorizes B to clean up data that E2 created. B still has a record of an order for “12-1號”. If the coordinator says only “Please clean up that last order,” B could easily pick the wrong one by creation time alone.

In this example, the test environment administrator authorizes B to handle O17. The coordinator confirms that E4 has stopped writing, pauses admission of the next test suite to the shared environment, and sends B this assignment.

> Keep the failure records for E4. Cancel only O17, the order E4 created in the test environment. If the shipping process has already claimed it, report the shipment ID and leave the shipment alone. Include the order service’s operation ID and the lookup result in your reply.

B checks the queue and finds O17 still waiting. The shipping process could claim the order between that check and B’s cancellation request. In this example, the order service checks that O17 still belongs to E4, remains active, and hasn’t been claimed. It performs those checks and the cancellation in one atomic operation. If shipping claims the order first, the conditions no longer hold, and B reports the shipment ID as instructed. When another worker takes over, the platform also needs to recheck [which worker and actions the approval covers](../../multi-agent-harness/action-governance/01-approval-after-reassignment.md).

## The cancellation request timed out. Can the next worker send it again?

B sends the cancellation request but gets no response, and the CLI exits. The coordinator recovers K17, the operation ID B recorded before sending the request. The next worker needs to find out what the order service did when it received K17. Looking up E4 alone would lead back to the request that created O17.

![K17 canceled O17, but the response was lost. After B timed out and exited, the next worker looked up K17, confirmed the cancellation and the absence of a shipment, and recorded the result without sending another cancellation request.](../../assets/multi-agent-runtime/effects-and-recovery/03-compensation-after-worker-failure/cancellation-timeout-and-recovery-en.svg)

Suppose the order service supports lookups by operation ID. It also guarantees that, within a specified period, it will execute the same cancellation request only once if the caller resends it with the same ID. The service matches IDs within the same test project even when a different worker takes over. Once authorized, the next worker can act on the lookup result.

| What the order service shows | What the next worker does |
|---|---|
| K17 completed, O17 is canceled, and there’s no shipment. | Add the original result to the assignment. Verify that cleanup meets the requirements before handing the environment to the next test suite. |
| K17 is still in progress. | Keep checking K17 and hold the environment. A new ID would make the service treat the request as a separate operation. |
| No record of K17. O17 is still active and unclaimed. | Check the original request and the ID’s validity period. If the guarantee still applies, resend the same request with K17 and let the service check the cancellation conditions again. |
| The service rejected K17. O17 already has shipment S8. | Keep the reason for rejection and refer S8 to someone authorized to handle it. Record a separate operation ID for the attempt to stop the shipment. |

If the service can’t find K17 and the operator can’t read O17’s status either, set the environment aside for the administrator to investigate. Other tests can continue in a separate, isolated environment. Someone still needs to follow up on O17. [When can the next worker take over a shared test environment?](../model-and-tool-execution/02-tool-scheduling-across-workers.md)

## Can the coordinator close the task once compensation succeeds?

This time, the operator finds that K17 succeeded. The connection dropped while the order service was returning the result. The coordinator can close the cancellation assignment and record the test outcome and cleanup outcome separately in the handoff notes.

> E2 passed on R2. The test saved “12-1號” and read it back unchanged. E4 aborted, but the service records confirm that the address with no house number led to order O17. That acceptance check failed. K17 canceled O17, no shipment was created, and cleanup is complete. Hold R2 until A fixes the problem.

If the assignment had only asked whether R2 could reject this input, a reproducible failure report would complete the investigation. This assignment requires a revision that passes both tests. Once A delivers R3, B and C each need to run their tests on R3 before the coordinator can review the new reports. Even if R3 passes, the team keeps the record of E4’s failure on R2.

## What does a Munder Difflin task card prove?

In the pinned revision of Munder Difflin, Hive’s `patchTask()` finds the card by task ID and merges the updated fields. It then calls `writeTasks()` to write the ledger back to `tasks.json`. This code path doesn’t query the order service. If the “Cancel O17” card shows the work is complete, the operator can use the operation ID on the card to look up K17. If the card says only “handled,” the operator needs to ask the worker for the order service’s acknowledgment. [Updating a task card by ID](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L3352-L3364) · [Writing the task ledger](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L3298-L3316)

**Still to test.** Have E4 create O17 in an isolated environment. In one run, drop the response after cancellation succeeds. Have another authorized worker reuse K17 and check how many times the service actually canceled the order. In a second run, let the shipping process claim the order before cancellation. Check whether B stops after reporting S8 and whether the coordinator mistakenly hands the environment to the next test suite while the shipment is still active. In both runs, verify that E4’s failure record still points to R2. Retries using the same operation ID, conditional cancellation, and simulated shipping are design choices for this example.

[Back to Effects and Recovery](./README.md)
