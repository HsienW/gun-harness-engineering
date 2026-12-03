# Two workers can edit the same file. Who writes first?

[English](./02-concurrent-writes-and-integration.md) | [繁體中文](./02-concurrent-writes-and-integration-zh-TW.md) | [简体中文](./02-concurrent-writes-and-integration-zh-CN.md)

Workers A and B both start from revision B of the address validation function. A needs the validator to accept the Taiwanese house number `12-1號`. B needs it to keep rejecting addresses with a missing house number and return a clearer error. Both workers test their cases in their own workspaces. By the time worker B sends back the whole file, A’s change has landed in revision C. Overwriting C with that file would update the error message and could make the validator reject the house number A just fixed.

In this teaching example, the maintainer approves edits to the same file in each worker’s own workspace and appoints an integrator with permission to update the shared branch. A and B can start together. The coordinator gives each worker a behavior to change, a starting revision, and an acceptance case, and asks for the diff and test record. Whoever finishes first can submit the change for review. The integrator checks the current revision before deciding which change to accept into the shared branch and when. [Does A’s approval still apply when B takes over?](./01-approval-after-reassignment.md)

## What can B deliver after A’s change lands?

B could reply, “I started from revision B. I’ve attached my diff and test record. If the house number is missing, the validator returns ‘請填寫門牌’ (‘Please enter a house number’). I tested my workspace. I haven’t tested revision C with A’s change.” The integrator can now take B’s diff and check it against the behavior already in C.

| What the integrator finds on C | Who acts, and how |
|---|---|
| B changed only the missing-number message. A’s parsing rule is still in place. | The integrator applies B’s diff to C to produce candidate revision D. The verifier checks both cases on D. |
| B’s diff applies cleanly, but the new check rejects hyphenated house numbers before A’s rule can handle them. | The verifier reproduces the regression with `12-1號`. The coordinator gives B the failing input and revision C. B revises the check and sends it back to the integrator for review. |
| Both changes affect the same condition, and the current assignment leaves it unclear which house numbers to accept. | The integrator keeps both diffs. The coordinator asks the person responsible for the address rules to specify the expected result, then assigns a worker to adjust the code. |

If A and B edit the same shared workspace, one worker’s save can overwrite the other’s. The coordinator can give one worker the file to edit while the other prepares test inputs or supplies a diff from a separate copy. When editing passes to another worker, the new editor needs to reread the file and inspect any uncommitted changes. The branch can still point to the same commit even though the workspace contents have changed.

## Which revision can the team deliver?

![Both workers start from revision B. A’s change lands in C, then the integrator applies worker B’s diff to C to produce D. On D, verify that 12-1號 passes and that a missing number is rejected with the expected message.](../../assets/multi-agent-harness/action-governance/02-concurrent-writes-and-integration/verify-integrated-revision-en.svg)

Suppose the integrator builds D from C. The verifier reruns both inputs on D, records that `12-1號` passes and that a missing house number is rejected with “請填寫門牌,” and includes D’s revision ID in the reply. A’s and B’s earlier test records help trace any differences. The verifier’s reply shows how the two changes behave together. [Who decides whether the work is complete once the replies arrive?](../foundations/02-delivery-and-acceptance.md)

The integrator can advance the shared branch to the tested revision D on the condition that it still points to C. If another change lands while the tests are running, the update must stop. The integrator reads the new branch revision, compares the changes again, and sends the actual delivery candidate for verification. Recording the revision that landed alongside its test results lets the coordinator tell the user exactly which changes they will receive.

[Back to Action Governance](./README.md)
