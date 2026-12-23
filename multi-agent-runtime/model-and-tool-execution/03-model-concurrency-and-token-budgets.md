# When workers call a model at once, who allocates tokens and concurrency slots?

[English](./03-model-concurrency-and-token-budgets.md) | [繁體中文](./03-model-concurrency-and-token-budgets-zh-TW.md) | [简体中文](./03-model-concurrency-and-token-budgets-zh-CN.md)

At 09:20:42, the test service has already recorded the result for E4. R2 rejected the address because it lacked a house number, just as expected. The coordinator is still waiting for C’s reply. The operator checks the model service logs and finds only one entry, a `429 Too Many Requests` response to A. There’s no record of a request from C.

This run changes one condition in the [example of waiting for a worker’s reply](../execution-lifecycle/03-worker-timeouts-and-deadlines.md). B and C each need the model to summarize their test results by case before sending their reports to the coordinator. A has already delivered R2 and wants the model to turn the full change log into an appendix. Each worker runs its own CLI, but all three send model requests through the same scheduler on the platform. The operator finds C’s request in the scheduler’s log. It’s already in the queue.

## A hit a rate limit. Why does C have to wait?

Suppose the response A received at 09:20:42 included `Retry-After: 4`. The service is asking A to wait 4 seconds before trying again. The `429` alone doesn’t tell the operator which requests count toward the same limit. The operator needs to check the reason the service gave and which project and model each CLI actually uses. [How a service counts requests for HTTP 429](https://www.rfc-editor.org/rfc/rfc6585.html#section-4) · [Time units for Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3)

In this example, the service says the project has reached its requests-per-minute limit for this model. B and C share that quota, so the scheduler waits until 09:20:46 to reconsider all three requests. If the limit applied only to A’s account and B and C had separate quotas, neither would have to wait those 4 seconds.

The platform also allows the project to have at most two requests in flight at once for this model. When A receives the rejection, the call ends and its slot opens up. Even with both slots free, the service may temporarily reject new requests because it has already received too many this minute.

## Both slots are free. Who goes first?

The coordinator needs to deliver the results by 09:21:00 and has set aside the last 10 seconds for review. It takes both B’s and C’s reports to confirm that R2 meets both requirements. A’s appendix is optional. This time, the coordinator marks the required reports when assigning the work. The scheduler gives those requests priority and handles requests of equal priority in the order they entered the queue.

Suppose the upstream service will accept two more requests at 09:20:46. After accounting for earlier usage, the task has 3,000 tokens left. Each worker also has enough in its own budget for one call. This example counts both input and output tokens. Before sending a request, the scheduler reserves enough tokens for the full input plus the maximum output.

| What each worker asks the model to do | Input tokens | Output limit | Tokens to reserve |
|---|---:|---:|---:|
| A retries the request to compile the appendix of changes | 1,500 | 500 | 2,000 |
| B asks for a summary of the results of saving and reading back “12-1號” in E2 | 1,200 | 400 | 1,600 |
| C asks for a summary of why the address without a house number was rejected in E4 | 900 | 300 | 1,200 |

If A retries as soon as the wait ends, the task has only 1,000 tokens left to allocate. Neither B nor C can use the second slot, even though it’s free. Following the coordinator’s priorities, the scheduler sends B’s and C’s requests first. It reserves 2,800 tokens in total, so work on both reports can start at once.

![If A retries first, the remaining 1,000 tokens are too few for either B or C, leaving the second slot idle. Sending B’s and C’s requests first lets them prepare both reports at once.](../../assets/multi-agent-runtime/model-and-tool-execution/03-model-concurrency-and-token-budgets/model-request-scheduling-en.svg)

## Can B return all 1,600 tokens when the call ends?

Suppose B receives the full response at 09:20:48. The model service reports 1,200 input tokens and 200 output tokens. B frees up one slot, but only the 200 unused tokens from its original reservation of 1,600 are available again. C’s request is still in flight, so the scheduler keeps 1,200 tokens in reserve for C.

| Event the scheduler just processed | Confirmed usage this round | Still reserved for active requests | Tokens available to the task |
|---|---:|---:|---:|
| B and C send their requests | 0 | 2,800 | 200 |
| B finishes after using 1,400 | 1,400 | 1,200 | 400 |
| C finishes after using 1,000 | 2,400 | 0 | 600 |

![B and C each release 200 unused tokens. The task’s available budget rises from 200 to 400 and then to 600, still too little for A to retry.](../../assets/multi-agent-runtime/model-and-tool-execution/03-model-concurrency-and-token-budgets/token-budget-reservation-and-settlement-en.svg)

The scheduler records each call’s usage against both the worker’s budget and the task’s budget. Suppose B had 2,000 tokens left before the call. After using 1,400, B still has 600 of its own. Until C finishes, though, **the task has only 400 tokens left to allocate**. Even if B lowers the next output limit to 100, the original report alone would take 1,200 input tokens to send again.

B and C might each read “3,000 available” in separate processes. A could read the same value before either records a reservation. The scheduler needs to check slot availability and both budgets, then record the reservation, all in one atomic operation. If the stream breaks before the service reports final usage, the scheduler keeps the reservation until it can verify how many tokens the call used.

## Should A still retry?

The scheduler handles retries in this run. The CLIs don’t retry on their own. Each request gets at most one retry and holds no slot while it waits. Once A can retry, its request goes back into the queue. The scheduler checks its priority and the remaining budget alongside new requests.

At 09:20:49, the coordinator has both reports in time for the scheduled review. Both slots are free, but the task has only 600 tokens left, too few even for A’s input. The coordinator decides to omit the appendix, so the scheduler removes A’s request from the queue. The model service log shows just one attempt from A, the one the service originally rejected.

If A had received `Retry-After: 10`, requests sharing that quota would have to wait until 09:20:52. The coordinator plans to start the review at 09:20:50 and could ask B and C to attach the original reports instead. The coordinator can check the results directly if each report identifies R2, the run ID, and the outcome of each test case. If E4 says only “rejected” and gives no reason, the coordinator still needs to tell the user which requirement remains unverified. [Tracing a reply back to individual test results](./01-tracing-worker-test-runs.md)

## Which requests can Munder Difflin see?

In the pinned revision of Munder Difflin, Hive starts a separate local proxy process for each agent that uses proxy mode. The proxy forwards requests upstream and relays the status code, response headers, and body to the CLI. If the proxy can’t bind to a port, Hive logs `proxy-degraded`. The CLI can still use its original route to contact the upstream service directly. [How Hive tracks each agent’s proxy](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L1417-L1420) · [Proxy startup and fallback](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L1808-L1852) · [How the proxy relays model responses](https://github.com/HarnessMD/munder-difflin/blob/96ae43e3292447f68af6904afb353f6f5bdaa412/src/main/hive.ts#L5421-L5444)

In the opening example, the operator knows C is waiting because the scheduler recorded C’s request entering the queue. In Munder Difflin, if the operator sees a `429` only in A’s proxy, they still need to check which route C’s CLI took at startup. Even if each proxy limits itself to two concurrent requests, three proxies could send six at once. To enforce the two-request limit in this example, every request that shares the quota must register with the same scheduler before going upstream, including retries that a CLI initiates on its own.

**Still to test.** In an isolated environment, have a mock model service return `429` for a shared project limit in one run and for A’s personal limit in another. For each CLI, compare when its request entered the queue, when it went upstream, and when the response arrived. Check how many times A retried, when B and C got their slots, and how much of the task’s budget remained when both reports arrived. Then force C’s proxy to fail at startup and check the mock service logs for requests from C. The shared scheduler, the reservation policy, and the retry limit are design choices for this example.

[Back to Model and Tool Execution](./README.md)
