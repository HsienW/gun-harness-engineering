<p align="center">
  <img src="./assets/00-gun-harness-engineering-logo.png" alt="chat-gun" width="1024"/>
</p>

<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README-zh-TW.md">繁體中文</a> |
  <a href="./README-zh-CN.md">简体中文</a>
</p>

---

## Gun Harness 是什麼?

這是一套討論 AI Agent 在真實產品中受到約束、完成執行、故障恢復的知識庫

- 這些內容起源自個人對於 [chat-gun](https://github.com/HsienW/chat-gun) 的實戰加上對 [claude-code-best/claude-code](https://github.com/claude-code-best/claude-code) 的研究與思考。
- 多 Agent 管理平台的案例來自 Munder Difflin，討論協調者如何委派、Worker 如何收件，以及平台憑哪些證據驗收。[munder-difflin](https://github.com/HarnessMD/munder-difflin)

### 首先！不用技術名詞，你能說清楚 Harness 跟 Runtime 是什麼嗎?

- 如果你回答不出來或答案有模糊點，先看[這篇](https://github.com/HsienW/ai-agent-coding-solution-kit/blob/master/agent-thoughts/ai-agent-basics/01-AI-Harness-Runtime-Jargon-Free.zh-TW.md) 能幫助你更清晰的區分兩者！

## 業務視角看 Harness 與 Runtime

- **Agent** = Harness + LLM 這是目前業界公認說法，在這基礎上往下拆分，如下圖:

<p>
  <img src="./assets/01-gun-harness-pyramid.webp" alt="gun-harness-pyramid" width="768" />
</p>

圖中由下而上可以看到四個部分 (最上層綁定的領域是跟隨業務來替換的，越往下越是 Agent 的通用能力)

1. Infra: 這是屬於模型範圍，例如: GPT-5 / GPT-6 和 Claude Opus / Sonnet 等系列都是大眾熟悉的模型。
2. Harness: 是模型的控制層，決定能力跟大方向的控制器，例如: 構建與編排層（Prompt / Workflow）、連接層（API / MCP 等協議、能力層（Skills / Tools） 都在這層。
3. Runtime: 是大方向已經被控制器定好之後，真正運行時的管控，例如: 沙箱環境、狀態與記憶、重試機制、節流、權限治理、Trace 觀測都在這。
4. Business: 是具體業務在前三層之上疊加不同 Domain 落地的範圍，其實也是現在 FDE 在做的事，例如: 教育、金融、航空等等不同業務領域的 Agent 落地。

**因為 Business 強綁定業務、而 Infra 歸屬模型能力跟模型訓練範疇，所以本庫只會聚焦在以下兩個的主線:**

- **Harness**： 產品如何決定 Agent 看見什麼、可以使用哪些能力、行動如何取得授權，以及人如何介入、跟追蹤路徑。
- **Runtime**： 一次 Agent Run 如何推進狀態、執行模型與工具、處理外部副作用、從失敗恢復，並留下可供營運者檢查的證據。

## 為什麼建立這個知識庫

Agent 架構常被寫成一張元件清單：Prompt、Memory、Tool、Workflow、Tracing、Evaluation。這類清單沒有回答誰擁有決策權、執行在哪裡跨越信任邊界，也沒有說明工具其實已成功、回應卻遺失時該怎麼辦。

本庫從幾個更接近實際運行的問題出發：

- 哪些責任屬於 Harness，哪些屬於 Runtime？
- 使用者輸入、歷史記憶與外部資料衝突時，誰有較高權威？
- 誰可以批准一次會改變外部世界的行動？
- 工具失敗如何回灌模型，又不破壞對話結構？
- 哪組識別碼可以串起使用者請求、Run、模型請求、工具呼叫與副作用？
- 程序崩潰後，哪些狀態可以安全恢復？
- 哪些能力已經走過正式執行路徑，哪些仍停在模組或規劃？

## 知識庫地圖

| 觀察視角 | Harness | Runtime |
|---|---|---|
| 業務 Agent（Chat Gun、CCB） | [客服與開發任務的能力、範圍與授權](./agent-harness/README-zh-TW.md) | [一次 Run 的推進、中斷與恢復](./agent-runtime/README-zh-TW.md) |
| 多 Agent 管理平台（Munder Difflin） | [跨 Worker 的委派、介入與交付驗收](./multi-agent-harness/README-zh-TW.md) | [Worker 身分、訊息投遞與任務恢復](./multi-agent-runtime/README-zh-TW.md) |

~~~text
gun-harness-engineering/
├─ README.md
├─ README-zh-TW.md
├─ README-zh-CN.md
├─ agent-harness/
│  ├─ foundations/
│  ├─ input-and-context/
│  ├─ behavior-and-capabilities/
│  ├─ action-governance/
│  └─ interaction-and-feedback/
├─ agent-runtime/
│  ├─ foundations/
│  ├─ execution-lifecycle/
│  ├─ model-and-tool-execution/
│  ├─ effects-and-recovery/
│  └─ events-and-operations/
├─ multi-agent-harness/
│  ├─ foundations/
│  ├─ input-and-context/
│  ├─ behavior-and-capabilities/
│  ├─ action-governance/
│  └─ interaction-and-feedback/
└─ multi-agent-runtime/
   ├─ foundations/
   ├─ execution-lifecycle/
   ├─ model-and-tool-execution/
   ├─ effects-and-recovery/
   └─ events-and-operations/
~~~

### Agent Harness

- Harness 是產品、模型、工具與 Runtime 之間的控制層。它規定 Agent 在什麼條件下理解任務、選擇能力並採取行動。
- 核心題目包括輸入正規化、Context 組裝、指令與能力配置、信任邊界、工具風險、Permission、Human Approval、執行中輸入、取消、追問與回饋。
- 閱讀可從 [Agent Harness 總覽](./agent-harness/README-zh-TW.md)開始。

| 分類 | 去閱讀 |
|---|---|
| Foundations | [傳送門](./agent-harness/foundations/README-zh-TW.md) |
| Input and Context | [傳送門](./agent-harness/input-and-context/README-zh-TW.md) |
| Behavior and Capabilities | [傳送門](./agent-harness/behavior-and-capabilities/README-zh-TW.md) |
| Action Governance | [傳送門](./agent-harness/action-governance/README-zh-TW.md) |
| Interaction and Feedback | [傳送門](./agent-harness/interaction-and-feedback/README-zh-TW.md) |

### Agent Runtime

- Runtime 是 Harness 使用的運行時核心，負責把一次 Agent Run 推進到合法的終止狀態。
- 目前涵蓋 Execution Identity、模型串流、工具排程、重試、錯誤回灌、Checkpoint、Interrupt、Resume、對話修復、Idempotency、Side-effect Ledger、Reconciliation、Compensation、Runtime Event、Tracing、Metrics 與上線門檻。
- 閱讀可從 [Agent Runtime 總覽](./agent-runtime/README-zh-TW.md)開始。

| 分類 | 去閱讀 |
|---|---|
| Foundations | [傳送門](./agent-runtime/foundations/README-zh-TW.md) |
| Execution Lifecycle | [傳送門](./agent-runtime/execution-lifecycle/README-zh-TW.md) |
| Model and Tool Execution | [傳送門](./agent-runtime/model-and-tool-execution/README-zh-TW.md) |
| Effects and Recovery | [傳送門](./agent-runtime/effects-and-recovery/README-zh-TW.md) |
| Events and Operations | [傳送門](./agent-runtime/events-and-operations/README-zh-TW.md) |

### Multi-Agent Harness

協調者如何分工、更正交辦，並判斷 Worker 交回的產物是否符合使用者要求？ [Multi-Agent Harness 總覽](./multi-agent-harness/README-zh-TW.md)

### Multi-Agent Runtime

Worker 重啟或任務改派後，沿著訊息追查誰接手、哪次寫入生效，以及驗收的是哪個版本。 [Multi-Agent Runtime 總覽](./multi-agent-runtime/README-zh-TW.md)

## 完整的 Harness 與 Runtime 交接流程

~~~text
產品接收互動
  → Harness 正規化輸入
  → Harness 組裝 Context、規則與能力
  → Runtime 執行模型與工具迴圈
  → Runtime 向 Harness 請求政策或人工決策
  → Runtime 產生訊息、事件與終止結果
  → Harness 顯示結果並承接下一次互動
~~~

這是責任邊界，不是目錄邊界。真實程式可能把兩邊寫在同一個模組裡；判斷時應追問的是，每個決策與狀態轉移究竟由誰持有。

## Engineering 標記

區分四種狀態：

| 狀態 | 意義 |
|---|---|
| 已觀察 | 已在拆解的 Claude Code 程式路徑中確認 |
| 已接入 | 已連上 Chat Gun 的正式執行路徑 |
| 模組可用 | Primitive 或模組已存在，正式接線仍不完整 |
| 規劃中 | 仍需實作與驗證的設計方案 |

類別、Schema 或單元測試存在，不等於端到端 Runtime 能力已經成立。

## License

本專案採用 [MIT License](./LICENSE)。Copyright (c) 2026 Hsien Wei。
