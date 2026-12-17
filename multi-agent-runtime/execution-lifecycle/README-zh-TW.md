# Multi-Agent Runtime 的執行生命週期

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

協調者把工作改派給 B，A 的完成回信才到。稍後協調者又請 B 停下來，B 卻回報測試通過。值班者要更新 Task，得先把回信對回原交辦，再查當時執行中的工作如何結束。

1. [Task 已改派給 B，A 的完成回報還算數嗎？](./01-reassignment-and-late-replies-zh-TW.md)　沿著回信找回 A 的交辦，核對報告適用的版本，以及結案寫回時誰還在負責這筆 Task。
2. [協調者要求停止，Worker 真的停了嗎？](./02-worker-cancellation-zh-TW.md)　從 B 的停止要求追到 CLI 與測試工具，分辨測試已中止、跑完才回信，或等到交班仍查不到結果。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
