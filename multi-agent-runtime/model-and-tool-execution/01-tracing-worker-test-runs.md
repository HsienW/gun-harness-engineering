# B says the test passed. Which tool call can the platform trace?

[English](./01-tracing-worker-test-runs.md) | [繁體中文](./01-tracing-worker-test-runs-zh-TW.md) | [简体中文](./01-tracing-worker-test-runs-zh-CN.md)

The handover note for T17 says that “B’s test record for R2 shows a pass.” In M4, Worker B wrote, “I used R2 as delivered. ‘12-1號’ appears once, and the test passed.” The `in_reply_to` field leads back to the assignment in M2. Where can the operator check whether B actually ran R2’s address validation function with “12-1號” as the input? [The two replies and the handover note for T17](../events-and-operations/01-tracing-completion-replies.md)

## Tracing M4 back to the CLI

Suppose B’s model reads the assignment and requests a tool call to run a test command. The CLI dispatches the call, receives the tool’s result, and passes it back to the model to draft a reply. If the conversation contains only “I’ll run the address tests,” the operator still needs to find the command the CLI ran and the result the tool returned for that call.

Munder Difflin’s main process starts the worker CLI through a pseudoterminal (PTY) and receives terminal output and process exit notifications. In a single CLI turn, B might inspect a file and then run the tests. Both tools can return their results while the CLI stays open. To find the test command’s exit code, check the record for the tool call that ran it. The PTY exit notification that arrives later tells you when the entire CLI process ended. [How responsibilities change hands at worker startup](../foundations/01-worker-identity.md)

If the platform can read the CLI’s tool records directly, the operator can use the tool call ID in B’s conversation to match the command with its result. If all you have is M4, ask B to attach the report for that run or provide a run ID you can look up. In the handover note, say whether the result came from the platform’s records or the report B attached.

## The command exited with code 0. Why check the test summary?

Suppose B first filters test names by “12-1號”. That string appears only in the test data. The test itself is called “accepts a hyphenated house number”. In this example, the test runner allows a filter to match no cases, so the command exits with code `0` even though the summary reads `0 tests`.

| What the operator finds | What the record establishes |
|---|---|
| M4 replies to M2 and says “The test passed on R2.” | B reported a result. The operator still needs to find the record for that test run. |
| The tool returned exit code `0`, and the summary for the same run shows `0 tests`. | The command finished normally without running any tests. Check the filter first. |
| The records for a single run identify B’s workspace, name R2 as the revision under test, and list the result for each case. For “12-1號”, the expected and actual outcomes are both “accept”. | This case passed on R2. The operator can give the coordinator the run record to check against the requirements in M2. |

## B ran the command twice. Which run does M4 refer to?

Call the run that selected no cases E1. B then filters by “accepts a hyphenated house number”, and the second run, E2, picks up “12-1號”. Suppose E1 identifies R2 as the revision under test, but the only record of E2 says “passed”. Can the operator combine the two records and write “R2 passed”? The code in B’s workspace may have changed between runs.

The coordinator can ask B for the working directory and revision recorded at the time of E2. If B had uncommitted changes, check whether the delivered code included those changes too. Once B confirms that E2 tested exactly what was delivered, B can follow up on M4 with this message.

> See the attached E2 report. I ran the test in B’s verification workspace. The code I tested matched the delivered revision R2. For “12-1號”, the expected and actual outcomes were both “accept”. E1 selected no cases, so I’m reporting the result from E2.

If B can’t recover the workspace records for E2, B can verify the checkout against R2 and rerun the test as E3. If it passes, the handover note can say “E3 verified R2. We still don’t know which revision E2 tested.”

**Still to test.** In a Munder Difflin test workspace, try each CLI with a command that selects no cases and then one that selects “12-1號”. For each run, record the exit code and individual test results the tool returns. Compare the records the platform can read directly with the terminal output and the worker’s attachments. E1 and E2 are labels for the two runs in this example. We still need to check which IDs each CLI provides and whether the platform can use them to retrieve the original results.

[Back to Model and Tool Execution](./README.md)
