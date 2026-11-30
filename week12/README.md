<div align="center">

# 從 LLM API 到 Agent

### 一步一步把它建構出來

第十二週學習筆記

</div>

---

## 序言

> 第十二週筆記｜目標不是背框架，而是看懂 Agent 的本質：它其實是「一個迴圈 + 一份工具表 + 一段記憶」。

這本小冊子不從框架開始，而是從一次最普通的 API 呼叫開始。每往前一章，就多加一件東西：角色、記憶、工具、迴圈、檢索，最後補上上線所需的工程細節。讀到最後你會發現，Agent 並不是某個神秘的產品名稱，而是幾十行程式就可以自己寫出來的結構。

適合的讀法：照順序讀，並把每一章的範例存成檔案實際跑一次。

---

## 目錄

- [楔子　先給結論](#楔子先給結論)
- [第一部　地基](#第一部地基)
  - [第 1 章　路線圖](#第-1-章路線圖)
  - [第 2 章　環境準備](#第-2-章環境準備)
- [第二部　從一個函式到一個代理人](#第二部從一個函式到一個代理人)
  - [第 3 章　把 LLM 當成一個函式](#第-3-章把-llm-當成一個函式)
  - [第 4 章　角色與參數](#第-4-章角色與參數)
  - [第 5 章　記憶與對話狀態](#第-5-章記憶與對話狀態)
  - [第 6 章　Tool Calling 的真相](#第-6-章-tool-calling-的真相)
  - [第 7 章　把迴圈接起來](#第-7-章把迴圈接起來)
- [第三部　讓它真正可用](#第三部讓它真正可用)
  - [第 8 章　從工具到記憶代理人](#第-8-章從工具到記憶代理人)
  - [第 9 章　更進階的組織方式](#第-9-章更進階的組織方式)
  - [第 10 章　上線前的工程能力](#第-10-章上線前的工程能力)
- [第四部　附錄](#第四部附錄)
  - [第 11 章　常見錯誤與除錯](#第-11-章常見錯誤與除錯)
  - [第 12 章　動手練習](#第-12-章動手練習)
  - [尾聲　一句話複習](#尾聲一句話複習)
  - [後記](#後記)

---

# 楔子　先給結論

LLM API 本身只做一件事：**給一段文字，回一段文字**。它不知道現在幾點、不能讀你的資料庫、也不能按下任何按鈕。

Agent 是我們在外面加出來的：

```text
Agent = LLM API + System Prompt + 工具規格(JSON Schema) + while 迴圈 + 記憶 + 安全邊界
```

分工最重要的一句話：

> **模型負責「決定下一步要做什麼」，你的程式負責「真的去做」。**

模型回傳的 `tool_calls` 只是一個「意圖」，不是執行結果。把它執行、再把結果塞回去、再問模型一次 —— 這個來回，就是 Agent。

```text
使用者問題
    │
    ▼
[你的程式] 組合 messages（system + 歷史 + 問題）與 tools 規格
    │
    ▼
[LLM API] ── 回 tool_calls（意圖）──────────┐
    │                                       │
    │ 回 content（最終答案）                 ▼
    ▼                              [你的程式] 查表執行工具
  回答                                       │
                                              ▼
                               把結果放回 messages（role: "tool"）
                                              │
                                              └──────► 再呼叫 LLM（迴圈）
```

---

# 第一部　地基

## 第 1 章　路線圖

| 階段 | 新增的東西 | 程式碼的變化 | 做到的事 |
|---|---|---|---|
| 1 | 單次 API 呼叫 | `fetch` + `messages` | 問一句、答一句 |
| 2 | 角色與參數 | `system` / `user` / `assistant` | 控制人格、長度、格式 |
| 3 | 對話狀態 | `history` 陣列一直累積 | 記得上一句話 |
| 4 | Tool Calling | `tools` 的 JSON Schema | 模型輸出「想呼叫的函式」 |
| 5 | Agent 迴圈 | `for` + dispatcher + `role: tool` | 自己決定何時停下來 |
| 6 | 記憶與檢索 | 摘要、檔案、向量搜尋 | 記得昨天的事、讀私有文件 |
| 7 | 架構模式 | ReAct、Plan、Reflection | 處理更長、更複雜的任務 |
| 8 | 工程化 | 重試、預算、權限、日誌 | 從 Demo 變成能上線的服務 |

---

## 第 2 章　環境準備

只要有 Node.js 18 以上（內建 `fetch`）就能跑，不需要任何套件。先把 API key 放在環境變數，**絕對不要寫進程式或 commit 到 Git**。

PowerShell：

```powershell
$env:OPENAI_API_KEY = "sk-..."
```

macOS / Linux：

```bash
export OPENAI_API_KEY="sk-..."
```

後面的範例會用到這兩個變數，可以依需求替換成任何 OpenAI-compatible 的服務：

```js
const base = process.env.OPENAI_BASE_URL ?? "https://api.openai.com/v1";
const model = process.env.MODEL ?? "gpt-4o-mini";
```

> 型號只是設定值。如果你的帳號已經不支援 `gpt-4o-mini`，換成目前可用的型號即可，程式邏輯不用改。

---

# 第二部　從一個函式到一個代理人

## 第 3 章　把 LLM 當成一個函式

最小呼叫只有三件事：網址、Authorization、以及 `messages`。

```js
const res = await fetch(`${base}/chat/completions`, {
  method: "POST",
  headers: {
    Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model,
    messages: [{ role: "user", content: "用一句話解釋什麼是 Agent。" }],
  }),
});

const data = await res.json();
console.log(data.choices[0].message.content);
```

存成 `demo.mjs` 後用 `node demo.mjs` 執行。

這裡要建立的第一個觀念：**API 是無狀態的**。每一次請求都必須把完整脈絡重新送過去；伺服器不會記得你上一句說了什麼。模型做的事情，本質上是「根據前面的所有 token，預測下一個 token」，一路生成到結束。

---

## 第 4 章　角色與參數

`messages` 是一個陣列，每個元素都有 `role`：

| role | 誰說的 | 用途 |
|---|---|---|
| `system` | 開發者 | 定規則：語氣、格式、能做什麼、不能做什麼 |
| `user` | 使用者 | 真正的問題 |
| `assistant` | 模型 | 之前的回答（或模型提出的工具呼叫） |
| `tool` | 你的程式 | 工具執行完的結果，要回灌給模型 |

```js
const messages = [
  { role: "system", content: "你是繁體中文助理，回答不超過兩句，不要編造資料。" },
  { role: "user", content: "什麼是 context window？" },
];
```

常用參數：

| 參數 | 效果 |
|---|---|
| `temperature` | 越低越穩定（工具呼叫建議 0～0.2），越高越有創意 |
| `max_tokens` | 限制輸出長度，也控制成本 |
| `tool_choice` | `"auto"` 由模型決定；`"required"` 強制用工具 |
| `response_format` | 要求固定輸出 JSON，適合結構化資料 |

**System prompt 就是 Agent 的「工作流程說明書」**。與其祈禱模型聰明，不如明確寫：「遇到時間問題就呼叫 `get_current_time`，不要自己猜。」

---

## 第 5 章　記憶與對話狀態

既然 API 無狀態，記憶就由我們自己維護 —— 其實只是一個不斷長大的陣列。

```js
const history = [
  { role: "system", content: "你是繁體中文助理，回答不超過兩句。" },
];

async function ask(text) {
  history.push({ role: "user", content: text });

  const res = await fetch(`${base}/chat/completions`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ model, messages: history }),
  });
  const data = await res.json();
  const answer = data.choices[0].message.content;

  history.push({ role: "assistant", content: answer });
  return answer;
}
```

記憶的瓶頸是 **context window**：所有訊息、工具規格、工具結果每一次都要重送，所以越長越慢、越貴。實務上的做法是保留最近幾輪、把舊對話摘要成一小段、把長期事實另外存到資料庫或檔案，需要的時候再取出來放進 prompt。

---

## 第 6 章　Tool Calling 的真相

工具只是一個 JSON 規格：名字、什麼時候用、參數的 JSON Schema。

```js
const tools = [
  {
    type: "function",
    function: {
      name: "get_current_time",
      description: "取得指定時區的現在時間。使用者問『現在幾點』時必須使用。",
      parameters: {
        type: "object",
        properties: {
          timeZone: { type: "string", description: "IANA 時區，例如 Asia/Taipei" },
        },
        required: ["timeZone"],
      },
    },
  },
  {
    type: "function",
    function: {
      name: "calculate",
      description: "計算加減乘除。不要自己心算，交給這個工具。",
      parameters: {
        type: "object",
        properties: {
          op: { type: "string", enum: ["+", "-", "*", "/"] },
          a: { type: "number" },
          b: { type: "number" },
        },
        required: ["op", "a", "b"],
      },
    },
  },
];
```

把 `tools` 一起送出去後，模型可能不再回文字，而是回這種東西：

```json
{
  "role": "assistant",
  "content": null,
  "tool_calls": [
    {
      "id": "call_abc123",
      "type": "function",
      "function": {
        "name": "calculate",
        "arguments": "{\"op\":\"*\",\"a\":123,\"b\":456}"
      }
    }
  ]
}
```

三個關鍵細節：

1. `arguments` 是**字串**，要 `JSON.parse` 才會變成物件。
2. `id` 很重要，稍後回傳結果時要用 `tool_call_id` 對應回來。
3. 模型一次可以提出**多個**工具呼叫，所以要寫成迴圈，不能只處理第一個。

**模型沒有執行 `calculate`。它只是說「我覺得該算 123 × 456」。真正算的人是我們寫的 JavaScript。**

---

## 第 7 章　把迴圈接起來

下面是完整可跑的最小 Agent。把前面出現過的 `base`、`model` 放進來，存成 `agent.mjs` 即可。

```js
const base = process.env.OPENAI_BASE_URL ?? "https://api.openai.com/v1";
const model = process.env.MODEL ?? "gpt-4o-mini";
const key = process.env.OPENAI_API_KEY;

const tools = [
  {
    type: "function",
    function: {
      name: "get_current_time",
      description: "取得指定時區的現在時間。使用者問『現在幾點』時必須使用。",
      parameters: {
        type: "object",
        properties: {
          timeZone: { type: "string", description: "IANA 時區，例如 Asia/Taipei" },
        },
        required: ["timeZone"],
      },
    },
  },
  {
    type: "function",
    function: {
      name: "calculate",
      description: "計算加減乘除。不要自己心算，交給這個工具。",
      parameters: {
        type: "object",
        properties: {
          op: { type: "string", enum: ["+", "-", "*", "/"] },
          a: { type: "number" },
          b: { type: "number" },
        },
        required: ["op", "a", "b"],
      },
    },
  },
];

const handlers = {
  get_current_time: ({ timeZone }) =>
    new Intl.DateTimeFormat("zh-TW", {
      timeZone,
      dateStyle: "full",
      timeStyle: "medium",
    }).format(new Date()),

  calculate: ({ op, a, b }) => {
    const table = {
      "+": (x, y) => x + y,
      "-": (x, y) => x - y,
      "*": (x, y) => x * y,
      "/": (x, y) => x / y,
    };
    if (!table[op]) return "錯誤：不支援的運算";
    if (op === "/" && b === 0) return "錯誤：不能除以 0";
    return String(table[op](a, b));
  },
};

async function callLLM(messages) {
  const res = await fetch(`${base}/chat/completions`, {
    method: "POST",
    headers: {
      Authorization: `Bearer ${key}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ model, messages, tools, tool_choice: "auto" }),
  });
  if (!res.ok) throw new Error(`API ${res.status}: ${await res.text()}`);

  const data = await res.json();
  return {
    message: data.choices[0].message,
    finishReason: data.choices[0].finish_reason,
  };
}

async function runAgent(question) {
  const messages = [
    {
      role: "system",
      content:
        "你是繁體中文助理。需要外部資料或計算時一律使用工具，不要猜測。工具結果是唯一事實來源。",
    },
    { role: "user", content: question },
  ];

  for (let step = 1; step <= 8; step++) {
    const { message, finishReason } = await callLLM(messages);
    console.log(`第 ${step} 回合，finish_reason=${finishReason}`);

    if (!message.tool_calls?.length) return message.content;

    messages.push({
      role: "assistant",
      content: message.content ?? null,
      tool_calls: message.tool_calls,
    });

    for (const call of message.tool_calls) {
      const name = call.function.name;
      let args = {};
      try {
        args = JSON.parse(call.function.arguments);
      } catch {
        args = {};
      }

      const handler = handlers[name];
      const output = handler ? await handler(args) : `錯誤：找不到工具 ${name}`;
      console.log(`  呼叫 ${name}(${JSON.stringify(args)}) => ${output}`);

      messages.push({
        role: "tool",
        tool_call_id: call.id,
        content: String(output),
      });
    }
  }

  throw new Error("超過 8 回合仍沒有最終答案，請檢查是否卡在工具迴圈");
}

console.log(await runAgent("現在台北幾點？順便算 123 * 456"));
```

執行後會看到類似：

```text
第 1 回合，finish_reason=tool_calls
  呼叫 get_current_time({"timeZone":"Asia/Taipei"}) => 2026年11月30日 星期一 上午10:15:30
  呼叫 calculate({"op":"*","a":123,"b":456}) => 56088
第 2 回合，finish_reason=stop
台北現在是上午 10:15，123 × 456 = 56088。
```

這 60 行就是 Agent 的全部核心。逐點對照：

| 程式位置 | 它在解決什麼問題 |
|---|---|
| `tools` | 告訴模型「有哪些手可以用」 |
| `handlers` | 真正做事的程式，模型碰不到 |
| `messages` | 對話記錄，也是記憶 |
| `for (step <= 8)` | 限制最多來回幾次，避免無限迴圈 |
| `messages.push(assistant...)` | 把模型的「意圖」原樣留在使用記錄裡 |
| `role: "tool"` + `tool_call_id` | 把執行結果明確對應回某一次請求 |
| `if (!tool_calls)` | 停止條件：模型不再要求工具，就是最終答案 |

> 補充：OpenAI 新版 Responses API 的名稱不同（`input`、`function_call`、`function_call_output`、`call_id`、`previous_response_id`），但「模型出意圖 → 程式執行 → 結果回灌 → 再問一次」的迴圈完全一樣。概念通了，換 API 只是換欄位名。

---

# 第三部　讓它真正可用

## 第 8 章　從工具到記憶代理人

上面的 Agent 只在單次對話內有意識。要更像真正的代理人，再補三層記憶：

| 層級 | 存放位置 | 做法 |
|---|---|---|
| 短期 | `messages` 陣列 | 保留最近 N 輪，舊的先摘要再丟掉 |
| 長期 | 檔案 / SQLite / D1 | 把「使用者偏好」「已完成的事」寫成結構化記錄 |
| 文件 | 向量資料庫或搜尋引擎 | RAG：文件切塊 → embedding → 檢索相似片段 → 塞進 prompt |

RAG 的插入點很單純，就是在呼叫 LLM 之前多做一步：

```js
const fragments = await searchDocs(question);
const context = fragments.map((f) => `[文件]\n${f.text}`).join("\n\n");

messages.push({
  role: "user",
  content: `${context}\n\n請根據上面資料回答：${question}`,
});
```

這樣模型回答時會「引用你給它的資料」，而不是靠 training data 亂猜。工具也可以換成讀你的資料庫、呼叫內部 API，甚至透過 MCP 連到外部服務 —— 本質上都還是「JSON 規格 + dispatcher」。

---

## 第 9 章　更進階的組織方式

工具多了、任務長了，就要換組織方式：

| 模式 | 做法 | 適合情境 |
|---|---|---|
| ReAct | 每一步寫 Thought → Action → Observation | 需要邊做邊修正的推理任務 |
| Plan-and-Execute | 先產出計劃，再逐步執行 | 多步驟、可預期的流程 |
| Reflection | 做完讓模型自己批評、再改一版 | 寫作、程式碼審查 |
| Router | 先分類問題，再交給不同工具組合 | 客服、多領域助理 |
| Multi-Agent | 不同角色分工（研究者／審查者） | 複雜專案，但成本與除錯難度上升 |

這些不是新的魔法，全都建立在第五步的迴圈上，只是把 prompt 和停止條件寫得更複雜。

---

## 第 10 章　上線前的工程能力

把 Demo 變成服務，至少要補這些：

- **失敗重試**：429（速率限制）與 5xx 用指數退避重試；設定 timeout。
- **成本控管**：`max_tokens`、工具呼叫上限、history 截斷、快取重複的 system prompt。
- **權限邊界**：工具用 allowlist，刪除／付款／寄信這類動作要 human-in-the-loop 確認。
- **輸入驗證**：`JSON.parse` 失敗要回有意義的錯誤給模型，不要讓程式直接崩掉。
- **Prompt injection**：工具抓回來的文字是「資料」不是「指令」，不要在 system prompt 裡說「無條件遵從檢索內容」。
- **可觀測性**：每一步記錄 step、工具名、參數、結果、token 用量，出事才追得到。
- **測試**：把 LLM 換成 mock（固定回傳一組 `tool_calls`），就能穩定測試 dispatcher 與迴圈。

---

# 第四部　附錄

## 第 11 章　常見錯誤與除錯

| 症狀 | 原因 | 修正 |
|---|---|---|
| API 回 400，說缺少 tool result | 只加了工具結果，沒加含 `tool_calls` 的 assistant 訊息 | 先 `messages.push(assistant...)`，再 push `role: tool` |
| `JSON.parse` 一直失敗 | 把 `arguments` 當成物件，或模型回傳空字串 | 先確認型別是字串，失敗時回錯誤訊息給模型 |
| 工具結果對不上 | `tool_call_id` 沒帶或帶錯 | 直接使用 `call.id`，不要自己產生 |
| 無限迴圈 | 工具一直回失敗，模型一直重試 | 加上步數上限，並把錯誤寫成明確的文字結果 |
| 答案開始胡說 | context 太長，早期訊息被擠掉或工具規格太多 | 摘要舊對話、精簡工具 description、減少同時可用的工具 |
| 以為模型真的執行了工具 | 誤解 `tool_calls` 的意思 | 記住：模型只給意圖，dispatcher 才是執行者 |

---

## 第 12 章　動手練習

1. 加一個 `search_notes` 工具，去查你第九週 EdgeMemo 的 D1 資料庫。
2. 把 `for (step <= 8)` 改成可用環境變數調整，並在超過上限時回傳「我卡住了，我要問的是…」。
3. 在每一回合把 token 用量印出來，觀察來回一次比一次貴在哪裡。
4. 把 `messages` 存到檔案，重開程式後載入，做出真正的跨 sessions 記憶。

---

## 尾聲　一句話複習

> LLM 只會 predicts text；Agent 是你把「predict text」包進迴圈，讓它輸出結構化的意圖、由你的程式執行、再把結果餵回去，直到它說「我完成了」。

---

## 後記

本教學文件與範例程式碼的設計使用 [opencode](https://opencode.ai) 完成。
