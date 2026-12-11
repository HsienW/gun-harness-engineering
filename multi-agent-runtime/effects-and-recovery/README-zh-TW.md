# Multi-Agent Runtime 的副作用與恢復

[English](./README.md) | [繁體中文](./README-zh-TW.md) | [简体中文](./README-zh-CN.md)

協調者把 Task 改派給另一位 Worker 時，前一位 Worker 寫進共享檔案的內容也可能跟著交到接手者手上。若回信在寫入後中斷，接手者要去哪裡查結果？誰還有機會改動同一份檔案？

1. [A 已經寫入，卻沒回信，B 接手後能再做一次嗎？](./01-retry-after-worker-handoff-zh-TW.md)　從一筆地址測試案例判斷何時可以補寫、何時能沿用現有結果，以及何時要先請協調者釐清。

[回到 Multi-Agent Runtime](../README-zh-TW.md)
