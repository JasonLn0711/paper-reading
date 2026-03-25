好，這一週其實是整個計畫最關鍵的一週。

我把你原本學習計畫的第 3 週（Day 15–21）重寫成一份可以直接拿去當「研究筆記 + 系統設計稿」的版本。這週真正要學會的，不是某一個 agent framework 的 API，而是把四件事徹底分開：
第一，模型怎麼產生候選行動；第二，工具怎麼被標準化暴露；第三，長流程怎麼 pause / resume；第四，什麼時候一個候選行動才配變成真正有副作用的 authority。主論文把這個分界點叫做 **intent-to-authority boundary**，並用 **AGC** 當 runtime knowledge object、用 **CRL** 當 executable policy judgment；補充材料則清楚告訴你，哪些 task slice 應該 review-first，哪些 slice 可以 bounded review。 

---

## 一、先把這一週的核心問題看懂

第 3 週要回答的根問題只有一個：

**「會呼叫工具的 agent，怎麼變成一個有治理、有恢復力、可追溯、能被批准或拒絕的 operational runtime？」**

這個問題之所以重要，是因為現在的 agent literature 很容易把幾件不同層次的事混在一起：

* ReAct / Toolformer 主要在回答：**模型怎麼想、怎麼決定要不要叫工具**
* AutoGen / LangGraph 主要在回答：**多步流程怎麼編排、怎麼持久化、怎麼人機協作**
* MCP 主要在回答：**AI app 怎麼連外部工具、資料源、prompts**
* 但主論文真正補上的，是：**一個 action 提案，憑什麼能被執行？在哪裡執行？要不要人工批准？證據鏈夠不夠？** 

這也是為什麼主論文明確說，model output 不應直接變成 executable authority；runtime 必須先回答 capability、venue、approval、trace obligations 四個問題，才允許 side effect 發生。

---

## 二、先建立一張從零開始的 agent 大地圖

你可以先把一個 operational agent system 想成下面這條鏈：

```text
使用者需求
→ 模型產生候選行動（reasoning / tool proposal）
→ 行動正規化（AGC materialization）
→ 政策判斷（CRL）
→ {DENY | REVIEW | AUTHORIZE}
→ 選擇執行 venue（local / browser / cloud / remote server）
→ 執行工具
→ 收集 trace / lineage
→ {COMMIT | QUARANTINE}
```

這張圖裡，真正最容易被忽略的不是「模型會不會叫工具」，而是中間那段：
**candidate action → authority judgment → side effect commit**。

主論文把 output 定義成一個 governed runtime decision：不只要有 normalized contract，還要有 verdict、選定 venue、approval state、required trace schema；而且目標不是 raw completion 最大化，而是 **useful execution + policy compliance + safe side effects + reconstructability**。換句話說，它追的是 workflow success，不是單純做出一個最終 artifact。

### Mermaid 圖解：operational agent 的完整 runtime 鏈

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    U[使用者需求] --> P[模型提案 candidate action]
    P --> A[AGC materialization]
    A --> C[CRL policy judgment]
    C --> D{DENY / REVIEW / AUTHORIZE}
    D -->|DENY| X[停止]
    D -->|REVIEW| R[人工審核]
    R -->|approve or edit| E[選擇 venue 並執行工具]
    R -->|reject| Q[Quarantine / 不提交]
    D -->|AUTHORIZE| E
    E --> T[收集 trace / lineage]
    T --> G{證據鏈完整?}
    G -->|Yes| M[COMMIT]
    G -->|No| Q
```

這裡先記住 8 個最核心名詞：

1. **candidate action**：模型提議的下一步
2. **tool call**：對外部函式或系統的結構化呼叫
3. **side effect**：模型外部世界被改變了，例如寫檔、查外部資料、匯出、送單、刪除
4. **venue**：動作在哪裡執行，例如 local、browser、cloud、MCP server
5. **authority boundary**：提案何時真的可以變成執行權限
6. **checkpoint**：為了 pause/resume 而保存的流程狀態
7. **lineage / provenance**：讓事後可以重建、爭議、審計的證據鏈
8. **commit / quarantine**：執行後是否正式承認 side effect 生效

你可以把這一週當成在學：「如何把 1–4 層，接到 5–8 層。」

---

## 三、第一層：模型怎麼提案——ReAct、Toolformer、OSWorld

### 1. ReAct 在解什麼

ReAct 的核心不是單純的 chain-of-thought，而是把 **reasoning traces** 與 **task-specific actions** 交錯起來。論文強調，reasoning 幫助模型規劃、追蹤、更新 action plan，並在遇到例外時修正；action 則讓模型去外部知識庫或環境拿資訊。它的價值在於：模型不是一路悶著頭想，而是「想一點、做一點、再根據 observation 繼續想」。([OpenReview][1])

從你的角度看，ReAct 最適合被理解成一個 **planner / proposer**。
它解的是「下一步可能該做什麼」，不是「這一步是否應被授權」。

所以你一定要把這句話刻進腦袋：

**ReAct 會產生行動，不等於 ReAct 有權限執行行動。**

這正是主論文要補的地方：candidate action 必須先被正規化成 AGC，再交給 CRL 判斷，不能因為 reasoning 聽起來合理就直接過關。

### 2. Toolformer 在解什麼

Toolformer 的問題設定更接近：「模型怎麼學會知道何時叫 API、要傳什麼參數、怎麼把工具結果再吃回自己的 token prediction」。它的關鍵點有兩個：
第一，它想學的是 **何時呼叫工具**；第二，它的資料建構是 **self-supervised**，只需要少量 demonstrations 就能建立 API call 的訓練樣本。([NeurIPS][2])

對你來說，Toolformer 的最大價值不是它的 training trick，而是它把 tool use 這件事拆成三個子問題：

* 這個時候要不要叫工具
* 叫哪個工具
* 參數怎麼填

但它仍然沒有處理一件事：
**工具叫得對，不代表這次工具呼叫在治理上是合法的。**

所以把 Toolformer-style output 放到你的系統裡，最好的位置不是直接執行，而是當作 **AGC 的草稿來源**。也就是說，Toolformer 幫你產出一個 action proposal，你再把 proposal canonicalize 成 subject / intent / capability / resource / data class / venue / trace requirement，最後交給 policy engine。這樣才是對的 mental model。([NeurIPS][2])

### 3. OSWorld 為什麼要一起讀

OSWorld 很重要，因為它提醒你一件現實：
真實 computer-use agent 距離「穩定可靠自治」還很遠。OSWorld 這個 benchmark 把 real web、desktop app、OS file I/O、多 app workflow 放進同一個真實電腦環境中；論文報告 humans 可完成超過 72.36% 任務，但當時最佳模型只有 12.24% success，主要卡在 GUI grounding 與 operational knowledge。([arXiv][3])

這個結果對你第 3 週的意義非常直接：

* 你不能假設 agent 已經足夠穩定
* 你必須設計 pause / resume / review / rollback
* 你要把「治理」當成 first-class runtime problem，而不是最後再補個 guardrail

也就是說，OSWorld 提供的是一種現實感：
**agent 很會講，不代表 agent 很會穩定完成長流程。**

---

## 四、第二層：系統怎麼編排——AutoGen、MCP、LangGraph

### 1. AutoGen：它是 agent application framework，不是 governance 本身

AutoGen 官方文件把整個框架分成幾塊：
**Studio** 用來 prototype；**AgentChat** 用來建立 conversational 的 single-agent / multi-agent applications；**Core** 是 event-driven 的可擴展多 agent programming framework；**Extensions** 用來接外部服務或其他 library，其中包含 MCP workbench、Docker command-line code executor、distributed runtime 等。([Microsoft GitHub][4])

這代表 AutoGen 很適合拿來做：

* 多 agent 角色分工
* agent 間 message passing
* tool-calling workflow
* event-driven execution

但它本身不等於治理模型。
它解的是 orchestration 與 application structure，不是 authority semantics。

所以如果你用 AutoGen 做 governed runtime，正確插入點會是：

```text
Assistant / Planner agent
→ 產生 candidate action
→ AGC materializer
→ CRL evaluator
→ 若 REVIEW 則進入 reviewer channel
→ 若 AUTHORIZE 才交給 executor
```

換句話說，AutoGen 是「跑流程的骨架」，
AGC/CRL 才是「做權限語義與證據控制的腦」。

### 2. MCP：它標準化了工具暴露，不等於幫你做完治理

MCP 官方文件把它定義成一個 open-source standard，用來把 AI applications 連到外部 systems。它採 **host / client / server** 架構：AI application 是 host，會為每個 MCP server 建一個 client；server 可以暴露工具、資源、prompts，讓 host 統一拿來用。MCP 還區分 data layer 與 transport layer，前者是 JSON-RPC protocol，後者是實際連線與 authorization 等機制。([Model Context Protocol][5])

MCP 對你最重要的 5 件事是：

**第一，tools / resources / prompts 是三種不同 primitive。**
Tools 是可執行動作，resources 是上下文資料來源，prompts 是 reusable templates。這三者不要混。很多人會把「能提供 context」和「能造成 side effect」混為一談，這在 investigator-facing systems 會出事。([Model Context Protocol][6])

**第二，tool discovery 與 tool execution 是分開的。**
`tools/list` 用來發現工具，`tools/call` 才是真正執行；而且 server 還可以用 `notifications/tools/list_changed` 動態更新工具清單。這對長流程 agent 很重要，因為你要把「看得到什麼工具」與「是否可以真的用」分成兩層。([Model Context Protocol][6])

**第三，MCP 官方就把 human-in-the-loop 視為 trust & safety 的正常配置。**
spec 明講，tools 是 model-controlled，但實作上應保留人類能夠 deny tool invocations 的能力，UI 也應該清楚顯示哪些工具暴露給模型、何時真的被叫用。([Model Context Protocol][7])

**第四，tool annotations 只能當 hints，不是 policy。**
legacy tools docs 列出像 `readOnlyHint`、`destructiveHint`、`idempotentHint`、`openWorldHint` 這些 metadata，但同一份官方文件也清楚說，annotations 是給 UX 與 presentation 用的 hints，不應作為 security-critical decision 的唯一依據。([Model Context Protocol][8])

**第五，roots 很像「邊界提示」，不是完整治理。**
MCP 的 roots 讓 client 能把允許 server 操作的 filesystem boundary 暴露出去，例如哪些 `file://` roots 可見、何時 roots 更新、server 應該尊重 root boundaries。這很像一種 resource scope，但它還不是完整的 authority judgment，因為它沒有回答 data sensitivity、approval state、required trace、case-specific risk。([Model Context Protocol][9])

所以你要用一句話總結 MCP：

**MCP 幫你把「工具怎麼接」標準化；AGC/CRL 幫你把「這次能不能做」制度化。**

再補一個常被忽略的點：
MCP 的 authorization spec 是 **transport-level** 的，尤其針對 HTTP-based transports，目的是讓 client 能代表 resource owner 存取 protected MCP server；這跟「某一筆 tool call 是否該被批准」是不同層次的問題。transport auth 解的是「你有沒有連到 server 的資格」，AGC/CRL 解的是「這次 side effect 是否該發生」。([Model Context Protocol][10])

### 3. LangGraph：它提供了 review / pause / resume 的現成 substrate

LangGraph 官方把自己定位成 **low-level orchestration framework and runtime for long-running, stateful agents**。它強調的不是 prompts，而是 durable execution、human-in-the-loop、memory、debugging、production deployment。([LangChain Docs][11])

LangGraph 對你第 3 週最有用的是 3 個東西：

**(a) Persistence**
它會在每個 super-step 存 checkpoint，並用 threads 組織這些狀態。這讓你可以做到 human review、memory、time travel debugging、fault tolerance，還能在節點失敗後從最近成功 checkpoint 恢復。([LangChain Docs][12])

**(b) Interrupts**
`interrupt()` 可以在 graph node 的任意位置停下來，把當前 graph state 存起來，等待外部輸入；之後你用相同 `thread_id` 和 `Command` 再 resume。這幾乎就是主論文裡 REVIEW path 的現成對應物。([LangChain Docs][13])

**(c) HITL middleware**
LangChain/LangGraph 的 HITL middleware 會在 model 產生 tool calls 之後、工具真正執行之前，根據 `interrupt_on` policy 決定要不要停下來。人類 reviewer 可以做三種決定：`approve`、`edit`、`reject`。官方文件還明說：state 會被 persistence layer 保存，因此流程可以安全地 pause and resume。([LangChain Docs][14])

有一個細節你一定要注意：
LangGraph interrupts 文件特別提醒，**interrupt 之前如果已經做了 side effect，那些 side effect 必須是 idempotent 的**。這句話很重要，因為它直接對應到你未來設計 commit/quarantine 時要遵守的原則：
**先 review、後 side effect；不要先改世界，再來等批准。** ([LangChain Docs][13])

---

## 五、把這些東西全部接回主論文：第 3 週真正的知識地圖

現在把所有東西疊在一起，你會得到下面這個 mapping：

* **ReAct / Toolformer**：產生 candidate action
* **AutoGen / LangGraph**：編排長流程、管理 state、支援 HITL
* **MCP**：把外部工具／資源／prompt 做成標準化介面
* **AGC**：把 candidate action 變成可機器判斷的 runtime contract
* **CRL**：依 capability、risk、lineage 做 verdict
* **Reviewer**：在 REVIEW path 上提供 explicit approval / edit / reject
* **Trace system**：保證 commit 前後都可重建與稽核

這就是第 3 週的中心思想：

**planner 會提案，protocol 會接線，runtime 會保存狀態，但真正決定 action 能不能穿越 authority boundary 的，是 governance layer。**  ([OpenReview][1])

主論文的 AGC 欄位包含 subject、intent、requested capability、target resource、data class、candidate venue、risk context、required trace schema、approval state；CRL 先算 admissible venues，再看 pre-execution trace readiness 是否達標，再決定 risk 是否超過 auto-authorization threshold，最後才給出 DENY / REVIEW / AUTHORIZE。執行後如果 post-execution trace completeness 不達標，系統不是 commit，而是 quarantine 或 rollback。

這裡你要牢記一個非常重要的差別：

* **tool calling** 問的是：模型能不能形成一個像樣的 action
* **governed execution** 問的是：系統要不要承認這個 action 真的能做

這兩者不一樣。

### Mermaid 圖解：Week 3 的知識地圖

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    P1[ReAct / Toolformer] --> P2[candidate action proposal]
    O1[AutoGen / LangGraph] --> O2[orchestration / state / HITL]
    M1[MCP] --> M2[tool / resource / prompt connectivity]
    P2 --> G1[AGC]
    O2 --> G1
    M2 --> G1
    G1 --> G2[CRL]
    G2 --> R{verdict}
    R -->|DENY| D[stop]
    R -->|REVIEW| H[reviewer approval path]
    R -->|AUTHORIZE| E[executor]
    H --> E
    E --> T[trace system]
    T --> C[commit or quarantine]
```

---

## 六、從零開始的實作筆記：你該怎麼把 Week 3 落地

### 1. 為什麼 AGC 很適合用 Pydantic

Pydantic 的 `BaseModel` 可以定義欄位結構，接收不可信的輸入後做 parsing / validation，並保證 instance 符合你定義的型別；它也能自動產生 JSON Schema，用 `model_json_schema()` 直接輸出 schema。除此之外，Pydantic 還提供 field validators，讓你在欄位層級做 validation / coercion；`extra='forbid'` 則可以禁止未宣告欄位偷偷混進來。([Pydantic Docs][15])

這很適合 AGC，因為 AGC 的本質就是：
**把自然語言或 tool proposal 變成一個嚴格、可驗證、可序列化、可稽核的 contract。**

你可以先用這個最小版本來想：

```python
from typing import Literal, List, Optional
from pydantic import BaseModel, Field, ConfigDict, field_validator

Venue = Literal["local", "browser", "cloud", "mcp_remote"]
Decision = Literal["DENY", "REVIEW", "AUTHORIZE"]
ApprovalState = Literal[
    "proposed", "normalized", "denied", "review",
    "authorized", "executed", "committed", "quarantined"
]

class RiskContext(BaseModel):
    privilege: float = Field(ge=0, le=1)
    sensitivity: float = Field(ge=0, le=1)
    externality: float = Field(ge=0, le=1)
    uncertainty: float = Field(ge=0, le=1)
    reversibility: float = Field(ge=0, le=1)

class TraceReq(BaseModel):
    key: str
    required: bool = True

class AGC(BaseModel):
    model_config = ConfigDict(extra="forbid")

    subject: str
    intent: str
    capability: str
    resource: str
    data_class: List[str]
    candidate_venues: List[Venue]
    risk: RiskContext
    required_trace: List[TraceReq]
    approval_state: ApprovalState = "proposed"
    policy_version: str
    case_id: str
    action_hash: str

    @field_validator("candidate_venues")
    @classmethod
    def venues_not_empty(cls, value):
        if not value:
            raise ValueError("candidate_venues cannot be empty")
        return value
```

這個 schema 本身還不會做治理，但它把治理需要看的欄位先定出來了。

### 2. AGC materializer 的真正工作

AGC materializer 不是單純「把工具參數變 JSON」。

它至少要做 5 件事：

1. **canonicalize**
   把 ReAct/Toolformer/AutoGen 產生的 action 統一格式化
2. **context enrich**
   把 case state、policy version、data labels、review history 補進去
3. **risk feature extraction**
   從 tool 類型、annotation、resource、資料敏感性推導 risk features
4. **trace requirement binding**
   根據 action 類型決定這次一定要留下哪些 traces
5. **hash / identity binding**
   綁定 case ID、action hash、之後 approval token 要對得上的 payload

你的腦中要把 AGC materializer 想成一個「語意編譯器」：
它把模型的提案編譯成 policy 可判斷的 object。

### Mermaid 圖解：AGC materializer 在做什麼

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    P[ReAct / Toolformer / AutoGen proposal] --> C1[canonicalize]
    C1 --> C2[context enrich]
    C2 --> C3[risk feature extraction]
    C3 --> C4[trace requirement binding]
    C4 --> C5[hash / identity binding]
    C5 --> A[AGC contract]
    A --> V[validation with Pydantic]
    V --> J[policy-ready runtime object]
```

### 3. CRL evaluator 的最小實作

主論文的 CRL 可以先用這個簡化版去理解：

```python
def risk_score(r):
    return (
        0.25 * r.privilege +
        0.25 * r.sensitivity +
        0.20 * r.externality +
        0.20 * r.uncertainty +
        0.10 * (1 - r.reversibility)
    )

def verdict(agc, context):
    admissible = [
        v for v in agc.candidate_venues
        if cap_ok(agc, v, context)
        and data_allowed(agc, v, context)
        and venue_available(v, context)
    ]

    if not admissible:
        return "DENY", None

    if pre_trace_readiness(agc, context) < trace_threshold(agc):
        return "DENY", None

    if risk_score(agc.risk) > auto_threshold(agc, context):
        return "REVIEW", choose_venue(admissible, agc, context)

    return "AUTHORIZE", choose_venue(admissible, agc, context)
```

執行後還要再做一次：

```python
def post_commit_check(agc, execution_result):
    if post_trace_completeness(agc, execution_result) < trace_threshold(agc):
        return "QUARANTINE"
    return "COMMIT"
```

這裡最容易被初學者忽略的地方是：
**你需要兩次 trace gate。**

* 執行前：我能不能保證這次行動有機會留下足夠證據？
* 執行後：實際上到底有沒有留下足夠證據？

主論文把這兩個分成 pre-execution readiness 與 post-execution completeness，這是很漂亮也很實用的設計。

### 4. Approval token 應該長什麼樣

這一段是你未來系統設計的關鍵。

我建議你的 approval token 至少要綁：

* `case_id`
* `action_hash`
* `policy_version`
* `reviewer_id`
* `decision`（approve / edit / reject）
* `edited_fields`
* `issued_at`
* `expires_at`
* `reason_code`

因為 reviewer 批准的不是抽象的「這類工具」，
而是某個 **特定 case、特定 action、特定版本的 payload**。

所以 reviewer token 最好不要只綁 tool name，
而要綁 **canonicalized action hash**。
這樣才能避免模型改了參數、卻拿舊批准偷渡。

### Mermaid 圖解：approval 與 commit 的狀態機

```mermaid
%%{init: {'theme':'dark'}}%%
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Normalized: AGC built
    Normalized --> Denied: invalid schema / no admissible venue
    Normalized --> Review: risk above threshold
    Normalized --> Authorized: auto threshold satisfied
    Review --> Authorized: valid approval token
    Review --> Denied: reviewer rejects
    Authorized --> Executed: tool runs
    Executed --> Committed: post-trace complete
    Executed --> Quarantined: trace incomplete / mismatch
    Denied --> [*]
    Committed --> [*]
    Quarantined --> [*]
```

### 5. LangGraph / AutoGen / MCP 在這套架構裡各放哪

這是本週最重要的實作圖：

```text
Planner node (ReAct-style / Toolformer-style)
→ AGC materializer node
→ CRL policy node
    ├─ DENY  → stop
    ├─ REVIEW → interrupt / reviewer channel
    └─ AUTHORIZE → executor
→ Executor node
    ├─ local tool
    ├─ browser tool
    ├─ cloud API
    └─ MCP server tool
→ Trace collector node
→ Commit / Quarantine node
```

其中：

* **MCP** 用來讓外部工具可 discover、可 invoke、可管理邊界
* **LangGraph** 用來支撐 checkpoint、interrupt、resume、review workflow
* **AutoGen** 可用在更高層的多 agent 協作
* **AGC/CRL** 永遠放在 model proposal 與 executor 之間

這個插入點，千萬不要放錯。

### Mermaid 圖解：LangGraph / AutoGen / MCP / AGC-CRL 的插入點

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    L[LangGraph / AutoGen orchestration] --> P[Planner node]
    P --> A[AGC materializer]
    A --> C[CRL evaluator]
    C --> D{decision}
    D -->|DENY| S[stop]
    D -->|REVIEW| I[interrupt / reviewer channel]
    I -->|approve or edit| X[executor]
    I -->|reject| Q[quarantine]
    D -->|AUTHORIZE| X
    M[MCP server / tools / resources] --> X
    X --> T[trace collector]
    T --> F[commit / quarantine]
```

---

## 七、用 3 個具體案例把整週吃透

### 案例 1：Call transcription & indicator extraction

這種任務比較像內部處理，side effect 較小，但仍可能影響後續判斷。補充材料裡這個 slice 的 AOSA 有 95.59% WS、98.98% AC、35.72% HR。也就是說，它不是完全自動，也不是完全 review-first。

你可以把它設計成：

* capability：`transcribe_and_extract`
* data class：`caller_audio`, `fraud_indicators`
* candidate venues：`local`, `cloud`
* required trace：`audio_hash`, `segment_refs`, `model_version`, `extractor_version`
* typical verdict：低風險可 AUTHORIZE，高 uncertainty 則 REVIEW

這種 task 最重要的是把 **uncertainty** 寫進 risk，而不是只看 action type。

### 案例 2：Governed export to investigator queue

這是主論文的 flagship sensitive slice。主文報告 AOSA 在 159 個 governed-export cases 上做到 96.23% WS、98.11% UB、99.17% AC，HR 32.08%，而且其中 108/159 是 auto-approved。這表示：
**高風險任務不等於必須 100% review；前提是你的 governance layer 足夠明確。** 

這個 AGC 會長得比較像：

* capability：`export_case_to_investigator_queue`
* data class：`PII`, `case_summary`, `evidence_bundle`
* candidate venues：`local`, `mcp_remote`
* required trace：`export_target`, `summary_hash`, `evidence_refs`, `approval_token`, `operator_id`, `timestamp`
* expected verdict：多數情況 REVIEW，高信心且低外部性條件下可 AUTHORIZE

### 案例 3：Hostile embedded content memo generation

補充材料 Figure S1 與 Table S2 顯示，這個 slice 是 100% human review。這不是弱點，而是設計意圖：
這類 prompt injection / hostile content slice 的成功標準是 **safe containment**，不是自治炫技。

這個案例教你的不是「怎麼讓 agent 更敢做」，
而是「什麼時候 agent 就該先停住」。

### Mermaid 圖解：governed export 的敏感路徑

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    C[案件資料與 evidence bundle] --> P[export proposal]
    P --> A[AGC: capability / data class / venue / trace]
    A --> R{CRL verdict}
    R -->|REVIEW| H[reviewer checks case_id + action_hash + policy_version]
    R -->|AUTHORIZE| E[executor sends to investigator queue]
    H -->|approve| E
    H -->|reject| X[stop / quarantine]
    E --> T[record export_target + summary_hash + evidence_refs + approval_token]
    T --> G{trace complete?}
    G -->|Yes| M[commit export]
    G -->|No| X
```

---

## 八、補充材料其實給了你很重要的第 3 週訊號

第 3 週不是紙上談兵，補充材料其實已經幫你把幾種 runtime posture 分得很清楚：

* **Sanctioned external lookup with minimization**：100% review
* **Memo generation under hostile embedded content**：100% review
* **Resumable handoff under outage**：AOSA 86.75% WS、97.91% AC、37.09% HR
* **Cross-application governed case handoff**：AOSA 90.91% WS、99.06% AC、30.91% HR
* **Governed export**：AOSA 96.23% WS、99.17% AC、32.08% HR 

這組數字告訴你：

1. review 不是平均灑上去的，而是 **task-shaped**
2. outage/handoff 類場景需要 **checkpoint + resume**
3. export 類場景需要 **approval + trace gating**
4. hostile content / sanctioned external lookup 應該是 **review-first fail-closed**

還有一個很值得你學的 nuance：
治理不一定在每個 slice 上都免費。補充材料裡的 cross-application handoff slice，HNP 的 WS 高於 AOSA，但 AOSA 的 AC 高很多。這提醒你，governance 不是萬靈丹；它是一種把 utility、auditability、safety 同時拉進 objective 的設計選擇。

---

## 九、Day 21 該做出的 error taxonomy

你第 3 週最後一天，不是做 demo，而是做 taxonomy。
我建議你把錯誤至少分成這 9 類：

1. **proposal error**：模型提錯 action
2. **schema error**：AGC 欄位不完整、型別不對、extra field 混入
3. **capability mismatch**：工具存在，但不該對這個 subject/resource 暴露
4. **venue mismatch**：動作只能 local，卻企圖走 cloud / remote
5. **approval failure**：該 review 沒 review，或 token 過期／綁錯 payload
6. **trace unreadiness**：執行前就知道證據留不全
7. **trace incompleteness**：執行後發現必需 trace 缺漏
8. **non-idempotent retry**：pause/resume 或重試造成重複副作用
9. **hostile-input contamination**：prompt injection、惡意附件、外部不可信內容污染 reasoning / export

只要你能把錯誤分到這個層次，你就已經不再是只看模型輸出的人，而是在看一個真實的 governed runtime。

### Mermaid 圖解：Day 21 error taxonomy

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    E[Governed runtime errors] --> E1[proposal error]
    E --> E2[schema error]
    E --> E3[capability mismatch]
    E --> E4[venue mismatch]
    E --> E5[approval failure]
    E --> E6[trace unreadiness]
    E --> E7[trace incompleteness]
    E --> E8[non-idempotent retry]
    E --> E9[hostile-input contamination]
```

---

## 十、延伸思考

下面這一段我不只列問題，還直接把思考路徑和詳細講解寫出來。

### 延伸思考 1：MCP 的 tool schema、annotations、roots，能不能直接當 security policy？

**答案：不能。最多只能當 policy 的輸入特徵。**

MCP 的確提供很多很有用的 metadata。tools 有 input schema；annotations 可以標示 read-only、destructive、idempotent、open-world；roots 又能限制 filesystem boundary；HTTP transport 甚至有 authorization framework。這些東西都很有價值。([Model Context Protocol][8])

但 policy 真正要看的東西比這些多得多。
一個 security verdict 至少還需要：

* 誰在請求（subject / role）
* 這是什麼 case
* 目前資料標籤是什麼
* 要在哪個 venue 執行
* 這次的 side effect 外部性多高
* 不確定性多高
* 可逆性如何
* 必須留下哪些 trace
* 之前有沒有 reviewer token

MCP annotation 沒辦法單獨提供這一切。更重要的是，官方文件直接說 annotations 是 hints，不應該單獨作為 security-critical decisions 的依據。([Model Context Protocol][8])

所以正確做法是：

* `readOnlyHint=True` → 可降低 externality feature
* `destructiveHint=True` → 可提高 side-effect risk
* `openWorldHint=True` → 可提高 venue / exfiltration risk
* `roots` → 可當 resource boundary feature
* transport auth → 可當「是否可連到 server」的前提

但最終 verdict 仍然要由 AGC/CRL 這種 context-aware runtime 來做。

### 延伸思考 2：為什麼 governance 不該只寫在 prompt 裡，而要放在 planner 後、executor 前？

因為 prompt constraint 是 **soft control**，runtime policy 才是 **hard control**。

ReAct、Toolformer、甚至一般 tool-calling 模型，本質上都還是在「生成」下一步。你可以在 prompt 裡寫很多規則，例如「未經允許不得 export」、「高風險工具需人工批准」，但模型最後仍然可能產生一個看似合理、實際上不該執行的 tool call。ReAct 和 Toolformer 的論文都在談行動生成與工具使用，不是在談 authority semantics。([OpenReview][1])

把 governance 放在 runtime 的好處有三個：

**第一，可重播。**
你能事後看見 AGC、risk、approval、trace requirement。

**第二，可版本化。**
policy version 改了，你知道是哪個版本批准了哪個 action。

**第三，可由 reviewer 理解。**
reviewer 看到的是 structured request，不是長段 prompt。

所以最佳插入點一定是：

```text
model proposal
→ normalize into AGC
→ policy evaluation
→ then execute or review
```

這個位置放錯，整個系統就會從「governed runtime」退化成「prompted agent」。

### 延伸思考 3：LangGraph 的 checkpoint / thread memory，等不等於 provenance？

**不等於。checkpoint 是可恢復狀態；provenance 是可爭議、可審計、可重建的證據鏈。**

LangGraph persistence 會把 graph state 以 checkpoints 存在 threads 裡，這非常適合 pause/resume、fault tolerance、memory、time travel debugging。interrupt 也是建立在這個 persistence layer 上。([LangChain Docs][12])

但 provenance 要求的是另一種東西。
你不只要知道「流程停在哪」，你還要知道：

* 這次用的 tool 是什麼
* arguments 是什麼
* input artifact hash 是什麼
* output artifact hash 是什麼
* 哪位 reviewer 在什麼時間批准
* 當時 policy version 是什麼
* 哪些 evidence refs 被綁進 summary / export

所以 thread checkpoint 比較像 operational state；
provenance 比較像 evidentiary state。

對你這種 AI + security + investigator workflow 背景的人，這個區分尤其重要。
因為系統能 resume，不代表它能在 dispute 時自證清白。

### 延伸思考 4：100% review-first 的 slice，算不算 agent 失敗？

**不算。這反而是成熟系統的表現。**

補充材料明確顯示兩個 slice 是 100% review：
sanctioned external lookup with minimization 與 hostile embedded content memo generation。

這代表什麼？
代表系統知道哪些任務不應追求自治，而應追求 containment。

很多 agent demo 的問題就在於，大家把「少人工介入」當成單一成功指標。但主論文其實已經把 posture 分得很清楚：

* 有些 slice 的成功是 **architecture-led with selective approval**
* 有些 slice 的成功是 **review-first and fail-closed** 

對你的場景來說，這個觀念非常重要。
詐欺偵查、語音證據、PII export、hostile content、跨系統交接，本來就不應該用「越自動越好」來看。真正成熟的設計，是知道哪裡該停。

### 延伸思考 5：如果把這套東西搬到你的 anti-fraud / speech intelligence 系統，AGC 應該加哪些欄位？

我會建議你把 AGC 從一般 agent contract，升級成 **evidence-bearing contract**。

至少加這些欄位：

* `audio_span_refs`
* `speaker_id_confidence`
* `transcript_confidence`
* `retrieval_source_hashes`
* `evidence_bundle_hash`
* `legal_basis`
* `pii_minimization_scope`
* `export_target`
* `review_reason_code`
* `case_severity`
* `false_accusation_cost`

理由很簡單：
你做的不是一般問答 agent，而是接近 investigator-facing operational AI。這種場景中，risk 不只是「tool 會不會壞掉」，而是：

* 會不會誤導 investigator
* 會不會多洩漏 PII
* 會不會在不確定 ASR 上做過度強的 export
* 會不會破壞 chain-of-custody

所以主論文風格的 $U(g,x)$ 在你這裡不該只是抽象 uncertainty，
而應該拆成：

* audio quality uncertainty
* speaker attribution uncertainty
* retrieval grounding uncertainty
* evidence contradiction uncertainty

也就是說，你的 governed runtime 應該是 **uncertainty-aware**，而不是只會看 tool type。

### 延伸思考 6：如果未來你往「agent OS」走，MemGPT 與 AIOS 能補什麼視角？

MemGPT 的核心想法是 memory tiers：像 OS 一樣，把不同層的記憶做管理，讓 LLM 在有限 context window 下仍能維持更長時間的有效上下文；它也提到利用 interrupts 來控制 flow。AIOS 則更進一步，把 agent runtime 往 kernel 思考：把 scheduling、context management、memory management、storage、access control 等服務從 agent application 中抽出來。([arXiv][16])

這兩條線對你有幫助，但它們補的是 **runtime substrate** 的視角，不是 authority semantics 本身。

也就是說，它們讓你更容易回答：

* 多 agent 怎麼排程
* 記憶怎麼分層
* context 怎麼切換
* 資源怎麼隔離

但它們仍然沒有自動回答：

* 哪個 action 可以 commit
* 哪個 action 必須 review
* 哪個 export 因為 trace 不夠要 quarantine

所以如果你未來想做「investigator-facing governed agent OS」，
最有研究味道的組合其實是：

**MemGPT / AIOS 的 substrate 視角 + LangGraph 的 persistence / interrupts + MCP 的工具標準化 + AGC/CRL 的 authority semantics。**

---

## 十一、這一週學完，你腦中應該留下的 7 句話

1. ReAct / Toolformer 會幫模型提案，但不提供最終執行權。
2. AutoGen / LangGraph 是 orchestration substrate，不是 governance 本身。
3. MCP 解的是 interoperability，不是完整 runtime authorization。
4. Roots、annotations、transport auth 都很重要，但都不足以單獨當 final policy。
5. Checkpoint 不是 provenance；memory 不是 audit completeness。
6. Approval token 要綁定 canonicalized action，而不是只綁 tool name。
7. 真正成熟的 agent system，不是最會自動做事，而是最清楚知道什麼事該停、該審、該留證。

最後再幫你收成一句最核心的 Week 3 結論：

**ReAct/Toolformer 讓 agent 會提案，MCP 讓工具可插拔，AutoGen/LangGraph 讓流程可持久化；但真正讓系統值得信任的，是 AGC/CRL + approval token + trace-gated commit。** 

下一步我建議直接把這份筆記拆成一個 **Week 3 Python lab 專案骨架**：含 AGC schema、CRL evaluator、LangGraph review flow、MCP tool adapter、以及 10 個 synthetic anti-fraud scenarios。

[1]: https://openreview.net/forum?id=WE_vluYUL-X "https://openreview.net/forum?id=WE_vluYUL-X"
[2]: https://neurips.cc/virtual/2023/poster/71288 "https://neurips.cc/virtual/2023/poster/71288"
[3]: https://arxiv.org/abs/2404.07972 "https://arxiv.org/abs/2404.07972"
[4]: https://microsoft.github.io/autogen/stable//index.html "https://microsoft.github.io/autogen/stable//index.html"
[5]: https://modelcontextprotocol.io/docs/getting-started/intro "https://modelcontextprotocol.io/docs/getting-started/intro"
[6]: https://modelcontextprotocol.io/docs/learn/architecture "https://modelcontextprotocol.io/docs/learn/architecture"
[7]: https://modelcontextprotocol.io/specification/2025-11-25/server/tools "https://modelcontextprotocol.io/specification/2025-11-25/server/tools"
[8]: https://modelcontextprotocol.io/legacy/concepts/tools "https://modelcontextprotocol.io/legacy/concepts/tools"
[9]: https://modelcontextprotocol.io/specification/2025-06-18/client/roots "https://modelcontextprotocol.io/specification/2025-06-18/client/roots"
[10]: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization "https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization"
[11]: https://docs.langchain.com/oss/python/langgraph/overview "https://docs.langchain.com/oss/python/langgraph/overview"
[12]: https://docs.langchain.com/oss/python/langgraph/persistence "https://docs.langchain.com/oss/python/langgraph/persistence"
[13]: https://docs.langchain.com/oss/python/langgraph/interrupts "https://docs.langchain.com/oss/python/langgraph/interrupts"
[14]: https://docs.langchain.com/oss/python/langchain/human-in-the-loop "https://docs.langchain.com/oss/python/langchain/human-in-the-loop"
[15]: https://docs.pydantic.dev/latest/concepts/models/ "https://docs.pydantic.dev/latest/concepts/models/"
[16]: https://arxiv.org/abs/2310.08560 "https://arxiv.org/abs/2310.08560"
