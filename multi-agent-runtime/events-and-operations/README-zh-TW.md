# Multi-Agent Runtime 的事件與維運

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

同一筆 Task 經過兩位 Worker，隔天接班的人可能先看到回信，再找到交辦和驗收紀錄。本章從值班者手上的紀錄出發，沿著訊息 ID 找回各次交辦，再到交付版本核對 Worker 回報的結果。

1. [同一個 Task 出現兩封 `done`，到底完成了幾次？](./01-tracing-completion-replies-zh-TW.md)　查明畫面上的兩筆紀錄來自幾封信、各自回覆哪次交辦，以及檔案裡的一筆案例能證明什麼。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
