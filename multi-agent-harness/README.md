# Multi-Agent Harness

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

The coordinator assigns a fix to one worker and testing to another. The implementer delivers revision B, and the verifier reports that the tests passed. Before handing the fix to the user, the coordinator needs to know which revision the verifier tested. The platform’s harness defines who takes the assignment, who may change its scope, and what evidence supports acceptance.

[Foundations](./foundations/README.md) follows an assignment from the first message through acceptance, then examines how to divide and revise the work. For message delivery and worker identity after a restart, see [Multi-Agent Runtime](../multi-agent-runtime/README.md).

## Coordinating workers

| Topic | Reading |
|---|---|
| Input and Context | [Which report can the next worker rely on?](./input-and-context/02-conflicting-worker-reports.md) · [Section index (Traditional Chinese)](./input-and-context/README-zh-TW.md) |
| Behavior and Capabilities | [Who should check the build records?](./behavior-and-capabilities/02-delegating-build-record-checks.md) · [Section index (Traditional Chinese)](./behavior-and-capabilities/README-zh-TW.md) |
| [Action Governance](./action-governance/README.md) | [Approval after reassignment](./action-governance/01-approval-after-reassignment.md) · [Concurrent edits and integration](./action-governance/02-concurrent-writes-and-integration.md) |
| Interaction and Feedback | [Stopping work and clarifying scope across workers (Traditional Chinese)](./interaction-and-feedback/README-zh-TW.md) |

## Reference implementation

* [munder-difflin](https://github.com/HarnessMD/munder-difflin)

[Back to the knowledge base](../README.md)
