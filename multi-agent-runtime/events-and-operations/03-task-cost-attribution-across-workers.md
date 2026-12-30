# Five workers on one task. Which costs belong to it?

[English](./03-task-cost-attribution-across-workers.md) | [繁體中文](./03-task-cost-attribution-across-workers-zh-TW.md) | [简体中文](./03-task-cost-attribution-across-workers-zh-CN.md)

The handoff notes say, “The five workers on T18 spent $0.68 in total.” The incoming operator opens the cost ledger. B alone had already spent $0.24 before the platform restarted, yet the handoff sheet lists just $0.06 for B. Further down, the operator finds another $0.06 request that summarized reports for both T18 and T19.

B’s $0.06 is a cumulative reading since the restart. The other $0.06 is the cost of a single model call. Before telling the coordinator how much T18 cost, the operator needs to find out how much of B’s usage went uncounted and how the previous shift allocated the shared cost.

## What did each of the five workers do for T18?

In this run of the [example where an address test created an order by mistake](../effects-and-recovery/03-compensation-after-worker-failure.md), T18 covers both verifying R2 and cleaning up the test environment. A delivered the build, B verified “12-1號”, and C tested an address with no house number, which led to order O17. This time, D has authorization to cancel O17. E prepares the handoff report while also working on another task, T19.

This example estimates only the cost of the five workers’ model calls for this assignment, in US dollars. The coordinator’s own model usage and the cost of the remote test host are separate. The table reconstructs the handoff sheet using illustrative figures. The operator hasn’t checked the last column yet.

| Worker | Work the operator traced | Amount recorded for T18 (USD) |
|---|---|---:|
| A | Summarized the changes to the address validation function and delivered R2. | 0.30 |
| B | Checked what E2 read back and resumed the same conversation after the restart. | 0.06 |
| C | Investigated why the service accepted an address without a house number in E4. | 0.18 |
| D | Handled cancellation K17 and checked the status of O17. | 0.09 |
| E | Summarized the test results for T18, then wrote a joint summary for T18 and T19. | 0.05 |
| Total | | 0.68 |

## B’s ledger has four readings. Which ones count?

The previous shift copied B’s last reading. The operator uses B’s agent ID and CLI session ID to trace the conversation. The session ID stayed the same across the restart, but the process tracking usage restarted. The counter started at zero for this conversation, and B worked only on T18 throughout it.

| Sample time | Cumulative cost (USD) | New cost since the previous sample (USD) |
|---|---:|---:|
| 09:10 | 0.10 | 0.10 |
| 09:14 | 0.24 | 0.14 |
| 09:16, after the platform restart | 0.04 | 0.04 |
| 09:18 | 0.06 | 0.02 |

![B’s cumulative readings peaked at $0.24 before the restart and $0.06 afterward, for a total of $0.30. The last reading alone understates the cost. Adding all four counts some usage twice.](../../assets/multi-agent-runtime/events-and-operations/03-task-cost-attribution-across-workers/cost-counter-reset-and-recovery-en.svg)

The $0.24 at 09:14 already includes the $0.10 at 09:10. Adding all four readings gives $0.44. Taking only the last one misses the $0.24 from before the restart. From these four samples, **the ledger accounts for $0.24 plus $0.06, or $0.30 for B**. Replacing B’s entry with $0.30 raises the subtotal for all five workers from $0.68 to $0.92.

In the pinned revision of Munder Difflin, the main process checks whether a usage sample with a `sessionId` has changed before appending it to the cost ledger. When `CostLedgerTotals` reads `cost-ledger.jsonl`, it groups samples by `agent_id` and `session_id`. If the cumulative `usd` value falls below the previous peak by more than the tolerance for floating-point error, it keeps that peak and starts a new segment with the latest reading. It then totals the amounts by agent. [How the main process records usage](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/index.ts#L2573-L2588) · [Why the counter resets on restart](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/costLifetime.ts#L6-L23) · [How the ledger sums segment peaks by agent](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/costLifetime.ts#L162-L187)

How much the operator can recover depends on what the platform recorded before it restarted. Suppose B made another model call after 09:14, but the platform exited before writing the new reading. The highest recorded value for that segment would still be $0.24. To recover the missing usage, the operator needs to look up that request in the model service’s usage records. The four samples alone can’t supply it.

## How did E’s share come to $0.05?

The operator checks E’s handoff sheet and finds that the previous shift assigned only half of the shared request to T18. E first spent $0.02 summarizing the test results for T18, then $0.06 writing a joint summary for T18 and T19. The previous shift saw two task IDs in the summary and assigned $0.03 to each.

To check that split, the operator first needs to know how many model calls produced the two summaries. Suppose the scheduler records the assignment ID and purpose before sending each request, then saves the request ID and usage the service returns. Following E’s assignments, the operator finds two requests.

| Model request | Purpose | Estimated cost (USD) | What the operator can attribute so far |
|---|---|---:|---|
| Q51 | Summarize only the E2 and E4 reports for T18. | 0.02 | Assign the full amount to T18. |
| Q52 | Summarize T18 and T19 in a single call for the handoff. | 0.06 | Record the cost as shared and keep Q52 for reconciliation. |

Both handoff records cite Q52, but the model service processed it only once. Assigning $0.06 to each task would count the same call twice. An equal split makes the totals match, but has the team agreed to split shared summaries evenly? Suppose T18 supplied two full reports and T19 contributed a single sentence. Counting the task IDs in the summary tells the operator nothing about how many tokens each task used.

The operator checks the assignments and model usage for A through D. All four worked exclusively on T18 during this period and spent $0.87 in total. Adding E’s Q51 brings **the model cost directly attributable to T18 to $0.89**. Subtracting the $0.03 that the previous shift allocated to T18 from the revised subtotal of $0.92 gives the same result.

The team hasn’t agreed on a split, so the operator lists the $0.06 for Q52 separately as a shared cost. Adding that to $0.89 gives $0.95, which matches the five workers’ combined usage for the period. If the team later agrees to split the cost evenly, T18 gets $0.92 and T19 gets $0.03. The shared amount then drops out of the total as a separate entry.

![T18 accounts for $0.89 directly. Count the $0.06 for Q52 once. An equal split would assign $0.92 to T18 and $0.03 to T19, keeping the total at $0.95.](../../assets/multi-agent-runtime/events-and-operations/03-task-cost-attribution-across-workers/cross-task-cost-attribution-en.svg)

## C’s test failed and D checked once. Do both costs count?

After C’s E4 failed, the coordinator still needed C to find out why the service accepted the invalid address. That analysis counts toward T18 if the operator can trace the assignment to the model request and its actual usage. D got no response when canceling O17 and confirmed the cancellation only after looking up K17. The order service canceled the order once, but D’s CLI could have called the model before sending the request and again after checking the result.

The operator matches both model responses to D’s original assignment. Their estimated costs were $0.05 and $0.04, accounting for the $0.09 on the sheet. If the CLI polls for updates within one tool call, extra lines of terminal output alone can’t establish how many more times the model ran. [Status checks and actual test runs](./02-diagnosing-stalled-tasks.md#b-keeps-calling-a-tool-how-many-times-did-the-test-run)

Likewise, the tokens the scheduler reserved for B included output tokens the model never used. To verify the cost, check the usage the model reported, the applicable rates, and how the service calculates charges. If only the reservation is available, flag the entry for review. [Reserving tokens and reconciling usage](../model-and-tool-execution/03-model-concurrency-and-token-budgets.md)

## Which figure should the next shift start with?

> So far, we can attribute $0.89 of the five workers’ costs directly to T18. That includes the $0.24 recovered for B before the restart. E’s Q52 cost another $0.06 shared by T18 and T19. The split is still open. These estimates cover model usage and exclude the coordinator and the test host. Use Q52 to cross-check the two handoff sheets and avoid counting it twice.

If the next shift has only Munder Difflin’s cumulative totals by agent, the operator still needs to check which assignments each worker took during that period. If E has only a total and no details for Q51 and Q52, even the $0.02 goes back under review. Keeping the original readings and the basis for each allocation tells the next shift which entry to correct.

**Still to test.** In an isolated environment, have B resume T18 with the same session ID. Restart the platform before it writes a usage sample in one run and after it writes the sample in another. Compare the readings across the restart, the totals by agent, and the model service’s records. Then have E summarize T18 alone before preparing a joint summary for both tasks. Check how many times the shared request appears across both handoff sheets and how many times its cost enters the total. The request IDs, amounts, and allocation scenarios are illustrative. When integrating with Munder Difflin, verify which CLIs report usage per request and whether each request can be traced to its assignment.

[Back to Events and Operations](./README.md)
