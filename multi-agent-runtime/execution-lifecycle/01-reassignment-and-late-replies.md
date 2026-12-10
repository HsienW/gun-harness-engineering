# The task has gone to B. Does A’s completion report still count?

[English](./01-reassignment-and-late-replies.md) | [繁體中文](./01-reassignment-and-late-replies-zh-TW.md) | [简体中文](./01-reassignment-and-late-replies-zh-CN.md)

The coordinator asks Worker A to check an address validation function. After waiting a while for a reply, the coordinator reassigns the same task to Worker B. Just after the ledger lists B as the assignee, A replies, “I ran the Taiwan address test case on R1. Report attached.” The operator can file that reply under A’s original assignment. Whether the report is enough to close the task depends on which version and test case B was asked to verify.

## Which assignment did A reply to?

Suppose both assignment messages carry the task ID T17. The original message to A is M1, and the new message to B is M2. A’s reply is marked `done`, and its `in_reply_to` field points to M1. The operator can follow that reference to the original message and confirm that A sent the reply before filing the report under the first assignment. If the reply mentions only T17 and the operator cannot trace it to an assignment, they can keep the attachment and ask A for a reference to the original message or the test record.

![A’s done reply arrives after T17 goes to B. It refers to M1. B’s progress on M2 still needs to be checked.](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/late-reply-after-reassignment-en.svg)

Munder Difflin’s Hive protocol uses `in_reply_to` to link a reply to an earlier message. A `done` reply can end that exchange. In the revision cited below, the task card separately records `assignee` and `status`, and the dispatch instructions tell the coordinator to record the assignee when sending the assignment. A’s reply shows that A reported back on M1. The task card lists B as responsible for T17. To find out whether B has read M2, the operator still needs to check B’s inbox and execution records. [Hive message protocol](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/HIVE.md#L96-L119) · [Task card fields](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L193-L210) · [Dispatch instructions](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L2695-L2697)

## How much of A’s report can B use?

| What does A’s report establish? | What should the task record say? |
|---|---|
| M2 still calls for testing the same address on R1. A’s report gives the input, the expected result, and the actual result. It meets the current acceptance criteria. | A reviewer authorized to accept the work can use A’s result and record who ran the test and which report supports acceptance. If the task closes on that basis, the coordinator must tell B to wrap up M2 and check whether B has already started work. |
| A tested R1, but M2 specifies R2 as the version to deliver. | Record the passing result against R1. B can reuse the test input. The result for R2 is still pending B’s report. |
| A wrote “passed,” but the attachment cannot be opened or the report omits the version tested. | Record the reply under M1, note which evidence is missing, and leave M2 as it stands. When A supplies the missing evidence, check it against the assignment in effect at that point. |

## When reassignment and task closure race

If A’s reply arrives first, the coordinator can review the work before deciding whether to assign it to B. A harder case to trace is when the reply handler reads T17 while M1 is still current, then someone else reassigns T17 to B under M2 while the handler is checking the report. If the handler marks T17 complete based only on the assignee it read earlier, it closes the new assignment too.

![M1 is current when the coordinator reads T17. During the review, T17 goes to B under M2. The completion write requires M1 to still be current, so M2 stays open.](../../assets/multi-agent-runtime/execution-lifecycle/01-reassignment-and-late-replies/conditional-task-completion-en.svg)

In this example, the handler can make closure conditional on T17 still pointing to the assignment it just reviewed. The check and the status update take effect in a single operation. If M2 has taken over, keep M1’s report and reread M2’s requirements before deciding whether to close the task. Checking the worker’s name alone leaves a gap. If T17 moves from A to B and then back to A, the two assignments to A can specify different versions or scopes.

**Still to test.** Using the same test task, have A’s reply arrive before reassignment in one run and after it in another. In a third run, reassign the task after the handler reads M1 but before it writes the result. For each run, compare the original message and reply IDs, check the final assignee and status on the task card, and see whether A’s work can still be retrieved. The conditional write is a design choice in this example. Munder Difflin’s actual behavior in these three sequences still needs testing.

[Back to Multi-Agent Runtime (Traditional Chinese)](../README-zh-TW.md)
