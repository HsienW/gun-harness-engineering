# A wrote to the file but never replied. Can B retry after taking over?

[English](./01-retry-after-worker-handoff.md) | [繁體中文](./01-retry-after-worker-handoff-zh-TW.md) | [简体中文](./01-retry-after-worker-handoff-zh-CN.md)

In message M1 for task T17, the coordinator asks Worker A to append an address case to a shared test file. The starting revision, R1, has no such case. For acceptance, the file must contain exactly one entry with the input “12-1號” and the expected outcome “accept.” No `done` reply arrives from A, so the coordinator sends M2 assigning the same work to B. If A’s write succeeded, following the instruction to append the case again would leave two identical entries. Both tests could pass and the delivered file would still fail acceptance.

## Where should B look first?

B checks M2 for the target file, input, and expected outcome, then opens the file shared by both workers and compares it with R1. A may have an edited copy in a private workspace. The coordinator needs to inspect the file named in the assignment. The assignee on the task card tells the coordinator whom to ask for a progress update. The contents of the target file show whether the entry is there. [Tracing the original assignment after reassignment](../execution-lifecycle/01-reassignment-and-late-replies.md)

| What B finds | What to do next |
|---|---|
| The target file still matches R1 and the case is absent. The coordinator has confirmed that A has finished writing and that no file write is still in progress. | If M2 authorizes B to edit this file, B can append the case once, check that it appears exactly once, and record the revision delivered. |
| R2 contains one new entry compared with R1. Its input and expected outcome match M2, and the revision history traces the change to A. | B can verify the case on R2 and reply with the revision tested, crediting A with adding the case and B with verifying it. |
| The file already contains “12-1號” with the expected outcome “reject,” or a write from A could still complete after B reads the file. | Leave the file as it stands. For a conflicting outcome, ask the coordinator to resolve the discrepancy. For a pending write, wait for it to finish and read the target file again. |

## How can B create a duplicate after checking the file?

Suppose B reads R1. Only then does a write that A submitted earlier take effect. B’s comparison still shows a missing entry, but the shared file now contains it. Even if the task card already lists B, A’s write makes B’s earlier observation stale.

![B reads R1 with zero entries for “12-1號.” A’s write creates R2 with one entry. An unconditional append produces two. A write conditional on R1 leaves B to reread R2 and verify the existing entry.](../../assets/multi-agent-runtime/effects-and-recovery/01-retry-after-worker-handoff/read-before-late-write-en.svg)

In this example, if the storage system supports conditional writes, B can ask it to apply the change only if the target file is still at R1. The version check and the write then happen in a single operation. If A’s write has already produced R2, B rereads R2 and uses the table above to decide what to do. With an ordinary shared file, the coordinator can have the other writers finish and confirm that B has exclusive write access for this change. B can then reread the file and append the case if it is still missing. A reassignment notice alone cannot tell B when an earlier write finished.

## Who signs off on the recovery?

If B finds that A’s write succeeded, B can reply to M2, “I found A’s case in revision R2 of the shared file. There is exactly one entry for ‘12-1號.’ The expected outcome was acceptance, and the test passed. I used R2 as delivered.” The coordinator can check R2 and the test result against the current assignment, then record A’s change and B’s verification under T17. Even if A’s reply to M1 arrives later, the operator can still see which revision the coordinator accepted.

**Still to test.** In a Munder Difflin test workspace, start each run from the same R1. Have A exit before writing in the first run and after writing but before replying in the second. In the third, let A’s write take effect after B reads R1. For each run, record M1, M2, both workers’ operations, the delivered revision, and the number of matching entries. Compare those records with the result the coordinator logged. The conditional write is a design choice in this example. Munder Difflin’s handling of shared files in these three sequences still needs testing.

[Back to Effects and Recovery](./README.md)
