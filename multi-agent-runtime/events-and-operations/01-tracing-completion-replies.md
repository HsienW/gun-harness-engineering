# Two `done` replies for one task. How many times did the work get done?

[English](./01-tracing-completion-replies.md) | [繁體中文](./01-tracing-completion-replies-zh-TW.md) | [简体中文](./01-tracing-completion-replies-zh-CN.md)

At the start of the morning shift, the operator sees two `done` entries under T17. Yesterday’s assignment called for adding one case to a shared test file, with “12-1號” as the input and “accept” as the expected outcome. The delivered revision, R2, contains exactly one such case. At handover, the question is whether both workers wrote to the file or one made the change and the other verified it.

## How many replies do the two entries represent?

Open both records and check where each came from and which Message ID it carries. If the sender and recipient each logged the same message, the operator can record one reply observed in two places. If the screen shows only the same Task ID and `done` on both rows, look up the messages before counting them. Two workers can send replies with identical text.

Suppose the operator finds the following two messages. The IDs in this example let us trace each reply to its assignment.

| Reply ID | Sender | Assignment referenced by `in_reply_to` | Reply |
|---|---|---|---|
| M3 | Worker A | M1 asked A to add the address case. | “I added ‘12-1號’. The change is in R2.” |
| M4 | Worker B | M2 reassigned the same work to B. | “I used R2 as delivered. ‘12-1號’ appears once, and the test passed.” |

T17 has two distinct replies. Even if the inbox shows that M4 arrived first, `in_reply_to` still links M3 to M1 and M4 to M2. Munder Difflin’s Hive uses this field to relate messages. To find the current assignee and recorded status of T17, check the task card. [Tracing an assignment after reassignment](../execution-lifecycle/01-reassignment-and-late-replies.md)

## R2 contains one case. How many writes took effect?

Open the shared file named in the assignment and compare R1 with R2. If the case was absent in R1, appears exactly once in R2, and its input and expected outcome match M2, the net change is one qualifying case. Follow A’s change record to R2 and check that B’s test record names that same revision. Those records support crediting A with the addition and B with verification. [Shared file revisions and acceptance criteria](../effects-and-recovery/01-retry-after-worker-handoff.md)

The diff shows which line was added between the two revisions. If someone added a second entry and removed it before delivery, the diff would look the same. Counting successful writes requires records of the writes that actually took effect on that file during the interval. If the records cover only tool call attempts or leave a gap, the write count is still unknown.

## What can the operator put in the handover note?

> T17 received two replies. In M3, A reported adding the case. In M4, B reported verifying it. I checked the shared file at R2. It contains exactly one entry for “12-1號” with the expected outcome “accept,” and B’s test record for R2 shows a pass. The number of successful writes is still unknown.

To determine whether T17 has been closed, check the coordinator’s acceptance record for the current assignment and the status on the task card. If the acceptance record names a different revision, flag that discrepancy for the next shift. Even with both replies marked `done`, the incoming operator can see which revision was checked and what still needs evidence.

**Still to test.** Run two exercises in a Munder Difflin test workspace. In the first, follow one reply and inspect the fields retained by the sender and the recipient. In the second, have A report the addition and B report verification, with A’s reply arriving late. In each run, collect the available message IDs, links to assignments, delivered revision, and task card status. Try reconstructing the handover note from those records. Which records persist and whether they establish the write count still need testing.

[Back to Events and Operations](./README.md)
