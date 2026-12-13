# Multi-Agent Runtime 的模型與工具執行

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

協調者把測試交給 Worker，Worker 的 CLI 再依模型提出的工具呼叫執行命令。協調者收到「測試通過」時，手邊可能只有一封回信，也可能拿得到那次執行的報告。要查清楚測了什麼，得先知道每份紀錄由誰留下，又能追到哪一次執行。

1. [B 回報「測試通過」，平台看得到哪一次工具執行？](./01-tracing-worker-test-runs-zh-TW.md)　從 T17 的回信追到測試命令與逐案結果，核對 B 用的工作區、交付版本，以及「12-1號」是否真的跑過。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
