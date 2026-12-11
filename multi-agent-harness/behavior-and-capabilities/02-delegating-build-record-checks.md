# Only the build worker can read the records. Who should handle the check?

[English](./02-delegating-build-record-checks.md) | [繁體中文](./02-delegating-build-record-checks-zh-TW.md) | [简体中文](./02-delegating-build-record-checks-zh-CN.md)

The “revision tested” field in the test report is still blank. Worker A, who owns the report, has the input for the Taiwan address case. Worker B, who ran the test, has recovered the summary. It lists the test run ID `T42`, the case name, and the result: “passed.” Several builds ran on the main branch that day. Looking up the latest commit on the branch won’t tell A which one the test used.

In the example from the previous article, only build worker C can read this project’s build records. Before assigning the check, the coordinator confirms that C can also inspect the details of test run T42 and share the relevant IDs and revision with A. If C can read only the build records, the coordinator can ask B to look for the startup log from that run. Once B finds the artifact ID, C can trace it on the build side. If C has access to both sets of records, the coordinator can assign the whole check to C. A keeps responsibility for the original task and the report. [When a worker gets stuck, should it ask, hand off, or escalate? (Traditional Chinese)](./01-query-handoff-and-escalation-zh-TW.md)

## What should the coordinator ask C to do?

> Use the test run ID T42 from B to find the artifact that the Taiwan address case loaded. Trace that artifact to the build that produced it and the revision used for that build. Send A the IDs and the records they came from so A can match them to the test result. Use the existing records. If you can’t match two records, tell A which link is missing.

C starts with T42’s load record and works backward. Even if another build on the same branch succeeds, its artifact tells C nothing about what T42 loaded. In the table, `pkg-17` uniquely identifies that artifact. If the records show only a filename that gets reused, C needs to compare the artifact digests or unique IDs from the test and the build to confirm they refer to the same artifact.

| Record C checks | What C finds in this example | Question it answers |
|---|---|---|
| Execution details for T42 | The Taiwan address case loaded `pkg-17`. | Which artifact did B test when reporting a pass? |
| Build manifest and source record | Build `build-17` produced that same `pkg-17` artifact and checked out revision `9c41d2e`. | Which build produced the artifact, and which revision did it use? |

Once C matches the records, it can send A the reply below. The IDs are examples. In this scenario C may share the run ID, artifact ID, and revision. A can attach the reply to the report. Anyone with access to the build records can use the IDs to check the originals.

> I found the revision tested in T42. The load record for T42’s Taiwan address case identifies the artifact as `pkg-17`. It appears in the manifest for `build-17`, which checked out revision `9c41d2e`.

## What does A need before continuing?

![C traces T42 to the revision tested. Without a record of the artifact loaded, that revision is still unknown. A can count the pass toward delivery B once the revisions match.](../../assets/multi-agent-harness/behavior-and-capabilities/02-delegating-build-record-checks/tested-and-delivered-revision-en.svg)

A matches T42 and the case name in C’s reply to B’s summary. A can now report, “T42 passed the Taiwan address case on revision `9c41d2e`.” If the assignment calls for verification of delivery B, A also checks the implementer’s delivery record. If delivery B points to `9c41d2e`, A can count the pass toward delivery B and send worker B’s test summary and C’s reply to the coordinator for acceptance. [Who decides whether the work is complete once the replies arrive?](../foundations/02-delivery-and-acceptance.md)

If the delivery record names a different revision, C has still completed the check. Reading the same build records again won’t produce a test result for the delivered revision. A keeps T42 under the revision it tested and reports, “We still need a test record for this case on delivery B.” The coordinator can look for a run on the delivered revision before arranging another test.

If C finds the source record for `build-17` but can’t identify the artifact that T42 loaded, C can report, “I confirmed that `build-17` used `9c41d2e`. I’m missing the artifact ID for T42.” A can record “Taiwan address case passed, revision tested unconfirmed” beside T42. The coordinator can ask B to look for the startup log. If the original record is gone, a later test on the requested revision gets its own run ID so the gap in T42’s record stays visible.

[Back to Multi-Agent Harness](../README.md) · [Back to Behavior and Capabilities (Traditional Chinese)](./README-zh-TW.md)
