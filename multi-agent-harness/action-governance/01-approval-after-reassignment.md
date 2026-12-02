# Does A’s approval still apply when B takes over?

[English](./01-approval-after-reassignment.md) | [繁體中文](./01-approval-after-reassignment-zh-TW.md) | [简体中文](./01-approval-after-reassignment-zh-CN.md)

Suppose a maintainer approves one edit by worker A to the address validation function in a specified workspace. When A leaves, the coordinator reassigns the same task to B and attaches the original approval. The task is now B’s, but the approval names A. Before B writes, the platform must check whether B has write permission and whether the approval covers this particular write.

| What changed in the assignment? | What to check before writing | Who decides in this example? |
|---|---|---|
| B takes over from A. | Check whether the approval names a worker, a role, or a team. If it allows a worker in the same role to take over, check B’s current role, the expiry date, and the number of uses left. | Here the approval names A, so a maintainer with approval authority for the workspace must confirm B. If the original approval explicitly allows a handoff within the role, apply those terms. |
| The target changes from the address function to the order import module. | Check the resource ID and where the write will land against the files or workspace covered by the approval. | The new module falls outside the original approval. Check who can approve changes to that module, including whether the original maintainer has that authority. |
| The target stays the same, but the assignment now includes deployment after delivery. | Check the file write and deployment separately. Verify the deployment environment, the operation, and B’s eligibility to deploy. | The write can proceed under any terms that still apply. Someone with approval authority for the deployment environment decides on deployment. |

## Did A already make the change?

The task’s assignee field can change after A has already written the file. The coordinator should check the approval’s usage record and inspect the workspace diff. If A made the change and used the one-time approval, B can verify the result with read access. Another write requires approval that covers it. If the outcome is unclear, check A’s original operation before B tries again.

![Check whether A wrote the file, the outcome is unknown, or the write is still pending. Before writing, B needs write permission and approval for that operation.](../../assets/multi-agent-harness/action-governance/01-approval-after-reassignment/approval-and-write-evidence-en.svg)

The handoff record should let a reviewer find the original approval, both workers, the target and operation, and who decided to reuse the approval or grant a new one. The coordinator can forward the request. Approving a new resource or operation requires authority over it. The named, one-time approval in this example illustrates a governance decision. Whether Munder Difflin performs these checks when it executes an operation remains unverified. [Authorization and resource scope](../../agent-harness/action-governance/02-authorization-and-scope.md) · [Human confirmation and approval validity](../../agent-harness/action-governance/03-human-confirmation.md)

[Back to Multi-Agent Harness (Traditional Chinese)](../README-zh-TW.md)
