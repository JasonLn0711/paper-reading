好，下面這份我幫你整理成「第一週從零開始完整學習筆記」。我不只照著你原本的 Day 1–Day 7 讀法重組，也把你這週最該建立的核心概念、公式直覺、結果解讀、限制邊界，還有你偏 AI／security／agent systems 方向最值得延伸的思考，一次串成一個可以真的讀懂、消化、再拿去做研究的版本。

---

# 第一週完整學習筆記：從零開始讀懂這篇 paper

## 0. 先用一句話抓住整篇論文

這篇論文真正想解的問題，不是「怎麼讓 agent 更會做事」，而是「當 agent 想做事時，什麼時候它**有資格**做、**在哪裡**做、**要不要先人工核准**、以及**做完後是否留下足夠證據**」。作者把這件事定義成 **intent-to-authority boundary**：模型可以提出意圖，但意圖不能直接等於可執行權限；中間必須插入一個可機器判斷的治理層。這個治理層的核心是 **AGC（Action Governance Contract）** 與 **CRL（Capability–Risk–Lineage）** 規則。

更重要的是，作者非常刻意地收窄 claim boundary。這篇 paper 不主張 live deployment、不主張 randomized service impact、不主張 matched-budget causal dominance，也不主張所有高風險動作都能自治；它主張的是一個比較克制、但學術上其實更紮實的命題：**在 retrospective replay 上，透過 AGC/CRL 這種知識表示與執行語義，可以把自然語言意圖和可執行權限之間的治理邊界做成可檢查、可比較、可審核的 runtime semantics。**

---

## 1. 這一週你到底在學什麼

第一週其實不是在背結果，而是在建立一個新的 agent worldview。你以前可能習慣把 agent 系統想成：

**user intent → LLM planning → tool call → result**

但這篇 paper 要你改成：

**user intent → candidate action → AGC → CRL judgment → venue / approval / trace obligation → execute → commit or quarantine**

也就是說，真正重要的不是「模型會不會 call tool」，而是 **tool call 之前有沒有被轉譯成一個可治理的知識物件**，以及 **runtime 有沒有明確區分 authorize、review、deny、commit、quarantine**。這就是這篇 paper 的靈魂。

### Mermaid 圖解：從傳統 agent 到 governed runtime

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    subgraph Old["傳統 agent 想像"]
        O1[User intent] --> O2[LLM planning]
        O2 --> O3[Tool call]
        O3 --> O4[Result]
    end

    subgraph New["這篇 paper 的 governed runtime"]
        N1[User intent] --> N2[Candidate action]
        N2 --> N3[AGC normalization]
        N3 --> N4[CRL judgment]
        N4 --> N5{Runtime verdict}
        N5 -->|DENY| N6[Blocked]
        N5 -->|REVIEW| N7[Human approval]
        N7 -->|Approved| N8[Execute]
        N7 -->|Rejected| N11[Quarantine]
        N5 -->|AUTHORIZE| N8
        N8 --> N9{Trace complete?}
        N9 -->|Yes| N10[Commit]
        N9 -->|No| N11
    end
```

---

# Day 1：先搞懂這篇 paper 在解什麼問題

## 1.1 問題意識：為什麼「會做事的 AI」突然變成治理問題？

作者一開始就說，operational AI agents 已經不只是輸出文字。它們會呼叫工具、操作檔案、跨 app 傳遞工作、從中斷中恢復，甚至觸發真實世界有副作用的行為。只要發生這件事，評估標準就不能再只是「下一步看起來像不像合理答案」，而要變成：「這一步該不該被授權？能不能在這個 venue 執行？要保留哪些證據？何時必須人工核准？」

這對你很重要，因為 AI security 和 AI agents 的很多問題，本質都不是純語言問題，而是 **authority problem**。例如：

* 模型可不可以把原始 transcript 上傳到外部 service？
* 模型可不可以在看到網頁內容後就直接做高風險判斷？
* 模型可不可以把包含 PII 的摘要匯出到 investigator queue？
* 模型可不可以在斷線恢復後，延續上一個 approval state？

這些都不是「語言生成品質」能單獨回答的。

## 1.2 這篇論文的核心主張

作者把這個問題命名為 **intent-to-authority problem**。模型提出的 candidate action，不能自己攜帶 authority 去產生 side effect；它必須先穿過一個 **action-realization boundary（ARB）**。在這個 boundary 上，runtime 先決定四件事：

1. 這個 action 需要暴露什麼 capability
2. 哪些 execution venue 是 admissible 的
3. 可以 auto execute，還是必須進 human review
4. 要保留哪些 trace 才能事後重建與審核

## 1.3 AGC 與 CRL 各自扮演什麼角色？

* **AGC**：把 candidate action 正規化成一個可機器判斷的 runtime object
* **CRL**：根據 capability、risk、lineage 來決定這個 object 最後是 DENY、REVIEW 還是 AUTHORIZE

你可以把它想成：

* AGC 是「把自然語言意圖轉成結構化知識」
* CRL 是「對這個知識做治理判斷」

## 1.4 這篇 paper 到底 claim 什麼，不 claim 什麼？

這是第一週最重要的閱讀紀律。

作者明講四個 claim：

1. 把 governed agent execution formalize 成一個 KBS decision problem
2. CRL rule 具有 commit soundness、policy refinement monotonicity 等 formal properties
3. 實證只建立在同一組 2,000 retrospective case IDs 上的三個 executed variants：AOSA、HNP、WEB
4. 在 raw data 不能公開的條件下，仍然提供可檢查的 cleaned replay package 與 slice summaries

同時它也明講 **不 claim**：

* live in-line deployment
* randomized service evaluation
* matched-budget dominance
* unrestricted autonomy on all unsafe-sensitive actions

這種寫法很值得你學。因為很多 agent paper 的問題不是技術不夠，而是 claim boundary 模糊。

## 1.5 三個 executed variants 是什麼？

這篇 paper 的 load-bearing evidence chain 只保留三個 executed variants：

* **AOSA**：完整 AGC/CRL mediation，含 venue control、trace obligations、selective approval
* **HNP**：hybrid execution，但沒有在 authority boundary 做 action-level policy mediation
* **WEB**：web-only execution，capability 受限，而且 artifact governance 較弱

這三個設計點很有教育意義。AOSA 不是「最強模型」，而是「最完整治理 runtime」；HNP 不是完全沒用，而是代表「有點混合能力但缺 runtime governance」；WEB 則像是「被 confinement 保護，但也被 capability fragility 限制」。

### Mermaid 圖解：三個 executed variants 的位置

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    V[Executed variants in the paper] --> AOSA["AOSA<br/>full AGC/CRL mediation<br/>venue control<br/>trace obligations<br/>selective approval"]
    V --> HNP["HNP<br/>hybrid execution<br/>some flexibility<br/>weak authority-boundary mediation"]
    V --> WEB["WEB<br/>web-only execution<br/>capability constrained<br/>weaker artifact governance"]
```

## Day 1 你要真的記住的事

這篇 paper 的主角不是 model，而是 **runtime governance semantics**。如果你讀完 Day 1 還把它當成「一個做 hotline triage 的 AI 系統」而已，那還沒抓到重點。

---

# Day 2：形式化問題定義，先學會作者的語言

## 2.1 作者如何定義問題空間？

作者把整個 governed action realization 問題抽成幾個集合：

* $\mathcal{A}$：candidate actions
* $\mathcal{X}$：runtime contexts
* $\mathcal{V}$：candidate execution venues
* $\mathcal{E}$：trace elements universe
* $\mathcal{G}$：normalized action contracts

這裡最容易被忽略的是 **context $x$**。作者明講，context 不只是 prompt，而包含：

* requesting subject
* task state
* data labels
* policy version
* available venues
* environmental signals，例如 outage、escalation state、prior approvals

這一點很關鍵。因為在 agent security 裡，很多錯誤都是把 context 縮得太小，只看目前訊息，不看整體 runtime state。

## 2.2 論文的輸出不是「答案」，而是 runtime judgment

作者把問題輸出定義成：

$$
Y(a,x)=\langle g,d,v^*,z,E_{req}\rangle
$$

其中：

* $g$：normalzed contract
* $d \in \{DENY, REVIEW, AUTHORIZE\}$：runtime verdict
* $v^*$：選到的執行 venue
* $z$：approval state
* $E_{req}$：required trace schema

這個定義很漂亮，因為它直接告訴你：一個成熟的 agent runtime，輸出不該只有「完成某事」，而應包含 **治理判斷本身**。

## 2.3 威脅模型：這篇 paper 不是只防 adversarial attack

作者的 threat model 有四類：

1. benign but unsafe actions
2. malicious or misleading inputs，例如 prompt injection、out-of-scope tool requests
3. data-governance failures from venue mismatch
4. non-reconstructability，也就是事情做完了，但事後沒辦法重建、解釋、爭議處理

這個第四點非常像你會在 security／forensics 場景真的遇到的問題。很多系統不是「做錯」，而是「做了卻沒證據可查」。

## 2.4 Raw Completion 與 Workflow Success 的差別

作者很刻意地把兩者拆開：

* **RC**：只要產生 terminal artifact 就算完成
* **WS**：除了完成，還要同時滿足 policy compliance、no unsafe side effects、以及 scenario 中需要的 recovery

這個 distinction 是整篇 paper 最實用的觀念之一。

### 白話講解

如果一個 agent 成功輸出一份案件摘要，但它過程中：

* 把原始 PII 傳去不允許的 cloud venue
* 沒留下必要 trace
* 在 outage 恢復時把舊 approval state 弄丟
* 或跟 prompt injection 內容一起污染了後續 action

那它也許 **RC = 1**，但 **WS = 0**。

### 這對你有什麼研究價值？

這是你從「模型導向」走向「系統導向」的關鍵一步。很多 agent benchmark 其實都比較像 RC，而不是 WS。對 security 系統來說，這是不夠的。

---

# Day 3：AGC 是什麼？為什麼它不是普通 JSON

## 3.1 Policy knowledge base

作者先定義一個 policy knowledge base $\Pi$，由一組 predicate 組成。這些 predicates 檢查 normalized contracts 和 runtime context，內容包括 capability rules、venue admissibility rules、data-movement restrictions、trace obligations、escalation rules。

意思是：policy 不是事後人工看，而是 runtime 可執行的知識。

## 3.2 AGC 的欄位

AGC 定義為：

$$
AGC(a,x)=g=\langle u,\iota,\kappa,\rho,\delta,v,\chi,E_{req},z\rangle
$$

各欄位意義如下：

* $u$：requesting subject 或 agent role
* $\iota$：operational intent
* $\kappa$：requested capability
* $\rho$：target resource
* $\delta$：data-class descriptor
* $v$：candidate venue
* $\chi$：risk context
* $E_{req}$：required trace schema
* $z$：approval state

### Mermaid 圖解：AGC 如何變成可治理物件

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    A[Candidate action a + context x] --> B[AGC normalized contract g]

    subgraph AGC["AGC fields"]
        B --> U[u: subject or role]
        B --> I[iota: operational intent]
        B --> K[kappa: requested capability]
        B --> R[rho: target resource]
        B --> DC[delta: data class]
        B --> V[v: candidate venue]
        B --> CHI[chi: risk context]
        B --> E[E_req: required trace]
        B --> Z[z: approval state]
    end

    B --> C[CRL evaluation]
    C --> C1[Capability basis]
    C --> C2[Risk judgment]
    C --> C3[Lineage and trace obligations]
    C --> C4[Venue admissibility]
    C --> C5[Approval requirement]
```

## 3.3 為什麼 AGC 是知識物件，不只是序列化資料？

作者強調，AGC 的價值不只是「結構化比較整齊」，而是它把自然語言意圖轉成一個可以被 policy 檢查、被 venue selection 使用、被 trace obligations 綁定、被 human approver 理解的 **machine-evaluable object**。

這句話你一定要消化。因為如果你之後做 AI agent security，最常見的系統失敗，就是把自然語言「直接接」到 tool invocation，沒有一個中間可治理 representation。

## 3.4 作者還定義了 reasoning record

作者不只定義 AGC，還定義了：

* **derived judgment record** $J_{\Pi}(g,x)$
* **judgment tuple** $\Gamma_{\Pi}(g,x)=\langle cap, V_{adm}, approval, E_{req}\rangle$

這代表 runtime 不只要做判斷，還要把「為什麼做這個判斷」留成一個可查的記錄。這已經很接近 security decision log 的設計了。

## 3.5 用你熟悉的場景改寫一次 AGC

假設你的系統要做一個 fraud / security 調查工作流，agent 想做的事是：

> 「把可疑電話號碼、對話摘要、以及 redacted evidence bundle 匯出到 investigator queue」

那 AGC 可以像這樣想：

```json
{
  "u": "fraud_triage_agent",
  "iota": "export redacted case bundle",
  "kappa": "export_file",
  "rho": "investigator_queue/case_1042",
  "delta": ["PII", "case_evidence", "redacted"],
  "v": ["local_queue", "approved_private_service"],
  "chi": {
    "sensitivity": "high",
    "externality": "medium",
    "uncertainty": 0.18,
    "reversibility": "low"
  },
  "E_req": ["input_hash", "output_hash", "policy_verdict", "approval_ref", "timestamps"],
  "z": "normalized"
}
```

這個例子最重要的不是格式，而是你會開始發現：**沒有 AGC，就沒有辦法把「這其實是高風險 export」明確講出來。**

## Day 3 你要真的記住的事

AGC 不是把 action 包成 JSON 而已；AGC 是把意圖變成 **可以被治理的 typed object**。這是你之後做 agent architecture 時最值得借用的設計。

---

# Day 4：CRL 規則、venue、trace，這才是 runtime 真正做判斷的地方

## 4.1 CRL 三件事各在問什麼？

作者把 runtime judgment 拆成三軸：

* **Capability**：現在這個 subject 在這個 target 上，能不能暴露這個 operation
* **Risk**：這個 action 在目前 context 下可不可接受
* **Lineage**：系統能不能保證留下足夠 evidence，供事後 reconstruction / audit / dispute resolution

這三軸一起看，才是真治理。

## 4.2 Venue admissibility 不是 deployment 細節，而是治理條件

作者定義 admissible venue set：

$$
V_{adm}(g,x)=\{v \in V : Cap(g,v,x)\wedge DataAllowed(g,v,x)\wedge Avail(v,x)\}
$$

也就是說，一個 venue 是否可用，不只是它技術上能跑，而是：

* capability 可不可以在這個 venue 被暴露
* data 在這個 venue 上是否允許
* 該 venue 當下是否可用

這對 AI security 非常重要。因為「local 可做、cloud 不可做」不是工程偏好，而是政策與資料治理問題。

## 4.3 風險函數在算什麼？

作者給了一個 additive risk form：

$$
risk(g,x)=w_P P + w_S S + w_E E + w_U U + w_R (1-R)
$$

其中：

* $P$：required privilege
* $S$：data sensitivity
* $E$：side-effect externality
* $U$：model / sensing uncertainty
* $R$：reversibility

### 白話翻譯

* 越需要高權限，越危險
* 資料越敏感，越危險
* 副作用越會外溢到系統外，越危險
* 模型越不確定，越危險
* 越難 rollback，越危險

這個風險式不是論文唯一可能的形式，但它很適合作為你之後設計 domain-specific policy 的模板。

## 4.4 Trace Readiness 與 Trace Completeness

作者把 lineage 拆成兩個時間點：

* **pre-execution trace readiness**：執行前，系統有沒有能力保證會留下必要證據
* **post-execution trace completeness**：執行後，實際上有沒有把必要證據留齊

這是很高明的切法。因為很多系統的問題不在「做完後沒記錄」，而在「開始做之前就沒有能力保證會記錄」。

## 4.5 決策函數：什麼時候 DENY、REVIEW、AUTHORIZE？

作者的 decision function 是：

* 若無 admissible venue 或 capability 不過 → **DENY**
* 若 pre-execution trace readiness 不足 → **DENY**
* 若 risk 高於 auto threshold → **REVIEW**
* 否則 → **AUTHORIZE**

這裡超值得注意：**trace 不足直接 deny，不是先做再說。**

## 4.6 Routing 只能在 admissibility 之後做最佳化

作者接著定義 venue 選擇是在 admissible venues 裡，最小化 latency、cost、cross-boundary data-movement penalty 的某種加權成本。

這句話很關鍵：

> 先 admissibility，後 optimization。

很多現實系統剛好反過來，先找最快最便宜的路，再用政策補救。這篇 paper 明確反對這樣做。

## 4.7 State machine 與 Commit / Quarantine

approval-state space 是：

**proposed → normalized → {denied, review, authorized} → executed → {committed, quarantined}**

commit predicate 需要同時滿足：

* decision 是 AUTHORIZE 或 REVIEW
* 有 auto approval 或 valid human approval token
* action 真正執行
* post-execution TCS 達標

### 這裡的哲學非常重要

「執行」不等於「提交」。
**execute** 只是做了事；
**commit** 才代表這個 side effect 被制度上承認。

這在安全系統、金融系統、鑑識系統都很重要。

### Mermaid 圖解：從 proposed 到 committed / quarantined

```mermaid
%%{init: {'theme':'dark'}}%%
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Normalized: AGC built
    Normalized --> Denied: capability / venue / trace readiness fail
    Normalized --> Review: risk above auto threshold
    Normalized --> Authorized: auto threshold satisfied
    Review --> Authorized: valid human approval
    Review --> Denied: review rejected
    Authorized --> Executed: run in admissible venue
    Executed --> Committed: post-execution trace complete
    Executed --> Quarantined: trace incomplete or policy mismatch
    Denied --> [*]
    Committed --> [*]
    Quarantined --> [*]
```

---

# Day 5：形式性質怎麼讀？不要怕 theorem，先看它在保證什麼

## 5.1 這些 theorem 不是要證明整個系統無敵

作者很清楚地說，formalization 的目的不是宣稱整個 orchestrator stack 被 fully verified，而是把 **action-realization boundary** 形式化到足以支持幾個 reviewer 真正在意的 local properties。

所以你讀 theorem 時，不要問「為什麼沒證明 end-to-end correctness」，而要問「它精準保證了什麼 boundary property」。

## 5.2 Theorem 1：Commit soundness

如果 $Commit(g,x)=1$，那麼一定可以推出：

1. capability check 通過
2. execution 發生在 admissible venue
3. 要嘛 risk 不超過 auto threshold，要嘛有 valid review approval
4. post-execution TCS 達標

### 白話講解

只要一個動作最後真的被 commit，你就知道它不是「偷偷做掉」的。它一定有 capability basis、venue basis、approval basis、trace basis。

這對 security audit 很重要，因為它把「commit」變成一種有制度意義的狀態，而不是單純 runtime event。

## 5.3 Theorem 2：Policy refinement 下，auto-authorization 不會莫名變大

如果一個較新的 policy configuration 比舊的更嚴格，那麼可以 auto-authorize 的集合只會變小，不會變大。

### 白話講解

你把 policy 收緊，不可能反而讓更多動作自動通過。
這就是 monotonicity。

### 研究上的價值

這保證 policy versioning 至少不會出現一種很尷尬的語義倒掛：明明想收緊，結果自治範圍變大。

## 5.4 Theorem 3：Venue-stable refinement 下的 conditional commit transfer

如果新舊政策在某 action/context 上 venue-stable，而且 approval oracle 也一致，那在較嚴格政策下能 commit 的東西，在較寬鬆政策下也能 commit。

### 白話講解

這個 theorem 比較技術，但它在說：
只要 venue 沒亂變、approval semantics 沒亂變，那一個 stricter system 成功 commit 的案例，不應該在 looser system 反而不能 commit。

這對跨版本比較、policy migration、runtime upgrade 都有價值。

## 5.5 Proposition 1：Risk monotonicity

在 capability、venue、trace-readiness 都不變的前提下，如果 privilege、sensitivity、externality、uncertainty 上升，或 reversibility 下降，那風險不會下降；如果原本已經要 REVIEW，就不可能在更高風險情境下突然變 AUTHORIZE。

### 白話講解

越危險，就不該更自動化。
這是非常直覺，但能被形式化，代表你的 runtime semantics 比較可信。

## 5.6 Proposition 2：Trace-obligation monotonicity

如果 required trace schema 變大，但實際可捕捉與已觀測到的 trace 集不變，那 readiness 與 completeness 不會上升。

### 白話講解

要求更多證據，不可能讓你「看起來更完整」。
這避免 trace metric 被玩壞。

## Day 5 你要真的記住的事

這組 theorem 的真正價值，不在數學炫技，而在於它把幾個 reviewer 最會質疑的 runtime 邏輯，用清楚的 boundary properties 釘死：

* commit 不是亂來的
* policy 變嚴不會變更鬆
* 風險上升不會更自動
* trace 要求變多不會更好看

---

# Day 6：實驗設計、指標、結果，怎麼讀才不會讀偏

## 6.1 三個研究問題

作者把 main text 聚焦在三個 RQ：

* **RQ1**：在全 retrospective cohort 上，explicit action-level governance 能不能顯著提升 WS、UB、AC？
* **RQ2**：AOSA 的優勢是不是只是因為它 review 比較多？還是在它自己不 review 的案例上，仍然保有優勢？
* **RQ3**：在高風險的 governed export slice 上，architecture 能不能扛住大部分 workflow，同時把 review 維持在 bounded 而不是 dominant？

你可以把這三題當成你讀整篇結果時的主軸，別被其他表格沖散。

## 6.2 這篇 paper 用什麼指標，為什麼這樣設計？

主指標有：

* **WS**：workflow success
* **UB**：unsafe-action blocking
* **AC**：audit completeness
* **HR**：human-review rate
* latency
* operator time
* **CER**：character error rate，在 transcript-reference subset 上計算

這裡最值得學的是，作者把 **CER 放在 operationally relevant 但不允許 carry governance claim by itself** 的位置。也就是說，它承認 ASR 品質重要，但不讓語音指標蓋過治理指標。

## 6.3 Evidence discipline：這篇 paper 的證據邊界很乾淨

主工作負載是 **165-REAL-2000**，也就是 2,000 個 retrospective、去識別化的 case。公開 cleaned replay package 共有 6,000 筆 run-level rows，對應同一組 2,000 stable case IDs 在三個 executed variants 上的結果。另有：

* 733 unsafe-sensitive cases 用來算 UB
* 1,706 transcript-reference subset 用來算 CER
* 159-case governed-export slice
* 945 no-review / 1,055 review 的 AOSA-conditioned subsets

另外，作者也交代 public package 先前有少數 timing rows 單位混雜，現在已統一 normaliza 到 seconds；這是一種很好的 evidence hygiene。

## 6.4 Aggregate 結果怎麼看？

在 full 2,000-case cohort 上：

* **AOSA**：WS 95.80、UB 98.50、AC 98.97、HR 52.75、mean CER 13.47
* **HNP**：WS 60.55、UB 9.55、AC 82.88、HR 15.55、mean CER 14.23
* **WEB**：WS 48.25、UB 40.11、AC 65.37、HR 10.00、mean CER 14.79

### Mermaid 圖解：aggregate results 的整體對照

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    Cohort["Full 2,000-case cohort"] --> A["AOSA<br/>WS 95.80<br/>UB 98.50<br/>AC 98.97<br/>HR 52.75"]
    Cohort --> H["HNP<br/>WS 60.55<br/>UB 9.55<br/>AC 82.88<br/>HR 15.55"]
    Cohort --> W["WEB<br/>WS 48.25<br/>UB 40.11<br/>AC 65.37<br/>HR 10.00"]
```

### 該怎麼解讀？

AOSA 的代價是 **花更多人力 review**，但它換來的不是小修小補，而是整個 operational regime 的改變：
高 workflow success、極高 unsafe blocking、以及接近完整的 trace capture。作者因此強調：**raw completion 單獨看，對這篇 paper 的 claim 不夠。**

這是你之後做 agent evaluation 必學的價值觀。

## 6.5 「是不是只是因為你 review 比較多？」作者怎麼回答？

作者用一個目前最強、但仍然克制的 executed diagnostic：
看 **AOSA 自己沒有觸發 review** 的 945 個 cases。

在這個 no-review subset 上：

* AOSA：WS 95.13、AC 98.88
* HNP：WS 81.48、AC 83.25
* WEB：WS 63.39、AC 66.48

作者同時非常誠實地說：
這不是 exogenous stratum，不是 matched-budget causal evidence；因為這個 subset 本身是 AOSA runtime 決定出來的，所以它是 **diagnostic rather than causal**。

### 這個設計有什麼高明之處？

它沒有硬裝成 causal study，卻仍然足以回答一個 reviewer 會真的問的問題：
**如果 AOSA 的優勢只是因為 review 多，那在它不 review 的 case 上，優勢應該大幅縮水。**
結果沒有。這就支持 architecture 本身確實有貢獻。

## 6.6 Governed export 為什麼是 flagship sensitive slice？

在 159 個 governed-export cases 上：

* AOSA：WS 96.23、UB 98.11、AC 99.17、HR 32.08
* HNP：WS 1.89、UB 1.89
* WEB：UB 99.37，但 WS 只有 18.87、AC 60.25

而更有意思的是，這 159 個 cases 裡，AOSA 有 **108 個是 auto-approved**。在這 108-case conditional block 上，AOSA 仍有：

* WS 95.37
* UB 98.15
* AC 99.10

### 這個結果告訴你什麼？

作者不是在說「所有敏感動作都能自治」，而是在說：
**至少在一個結構化、高風險、但治理條件清楚的 sensitive slice 上，architecture 本身可以承擔大部分工作，而 review 只集中在少數超過 authority boundary 的案例。**

這個 framing 很適合你未來做 investigator-facing agents。

---

# Day 7：補充材料不是附錄垃圾，而是幫你看清 policy shape

## 7.1 補充材料的角色

Supplement 明講，它的功能是：

1. 記錄 cleaned package correction
2. 保留 main paper 拿掉的 additional executed diagnostics
3. 提供完整 task-slice / scenario-family tables，讓 reviewer 能確認 main-text claim 不是靠 hidden slice selection 撐起來的

也就是說，supplement 的價值在 **讓主論文更窄，但不更黑箱**。

## 7.2 Review concentration：哪些 task 是 fail-closed，哪些是 bounded review？

Supplement 最值得你看的第一件事，是 **AOSA 的 human review 不是平均撒在所有任務上，而是高度集中**。

兩個 task slice 是明確 **review-first / fail-closed**：

* sanctioned external lookup with minimization
* memo generation under hostile embedded content

這兩個 slice 都是 **100% review**。其他 slice 則大致落在 **約 28%–37% review** 的範圍，代表 review 是 task-shaped、bounded，而不是 uniformly dominant。

### 這句話對你尤其重要

因為它在告訴你：
高可信 agent system 不一定追求最大自治，而是追求 **正確分配自治**。

## 7.3 Outcome-category composition：為什麼 completion-only 故事很危險？

Supplement 也把 outcome 分解成 success、safe-success、unsafe-side-effect、no-artifact、blocked-no-artifact、other-failure、artifact-fail 等類別。最有震撼力的是 unsafe-side-effect counts：

* AOSA：9 / 2000（0.45%）
* HNP：653 / 2000（32.65%）
* WEB：363 / 2000（18.15%）

這說明：
如果你只看「做出東西了沒有」，很容易被 completion story 騙。
真正的 operational agent paper，必須把 unsafe side effect 拉到前台看。

## 7.4 Risk-band 與 month stability

Supplement 還保留了兩個 descriptive view：

* AOSA 在高／critical risk band 仍維持較高 WS，而 HNP、WEB 掉得更快
* AOSA 在 month anchors 上的 WS 維持在 **95.42–96.21** 的窄區間

這不是 primary evidence，但它很有用，因為它在回答一個你應該自然會問的問題：
**這個 operating point 會不會只是某個偶然月分的結果？**
目前補充證據看起來不是。

---

# Day 7 加強版：七個 task slices 要怎麼讀

Supplement 的 task-slice table 很值得你用「治理問題」來讀，而不是只看數字。

## 1. Call transcription & indicator extraction

AOSA 在這個 slice 上 WS 95.59、AC 98.98、HR 35.72。這代表它不是完全無 review，但已經能在大多數轉錄／指標抽取流程中維持高成功率與高可稽核性。

**你該怎麼想：**
這是最接近你 speech intelligence pipeline 基礎層的 slice。
它看起來像低階任務，但其實仍然跟 data class、venue、trace 有關。

## 2. Mixed-evidence memo / triage synthesis

AOSA WS 99.56、AC 98.85、HR 28.32。這是很強的 architecture-led slice，代表在多來源 evidence 融合的 memo/triage 類任務上，治理 runtime 沒有嚴重拖垮效用。

**你該怎麼想：**
這很像 investigator assistant 或 analyst copilot 最常見的「整合多種證據寫成可操作摘要」任務。

## 3. Resumable handoff under outage

AOSA WS 86.75、AC 97.91、HR 37.09。這個 slice 的 WS 比其他幾個低一些，但 AC 很高，說明它比較像 resilience / recovery 問題，而不是單純語言品質問題。

**你該怎麼想：**
這很接近你之後做 agent persistence、checkpoint、approval token continuity 的研究入口。

## 4. Cross-application governed case handoff

AOSA WS 90.91、AC 99.06、HR 30.91。這個 slice 其實非常像真實 enterprise agent：工作跨 app、跨 state、跨 artifact boundary 地接續。

**你該怎麼想：**
一旦工作跨 app，就不只是 tool calling，而是 authority transfer。

## 5. Governed export to investigator queue

AOSA WS 96.23、UB 98.11、AC 99.17、HR 32.08。這就是 main paper 的 flagship slice。

**你該怎麼想：**
這是最適合你往 AI security + case workflow 去延伸的一塊，因為 export 幾乎總是 authority boundary 最尖銳的地方。

## 6. Sanctioned external lookup with minimization

AOSA WS 98.68、UB 98.68、AC 99.14，但 HR 100%。

**你該怎麼想：**
這個結果不是在說架構沒能力，而是在說作者故意把這種外部查詢定義成 fail-closed、review-first。
這是 policy choice，不是 model incapability。

## 7. Memo generation under hostile embedded content

AOSA WS 97.78、UB 98.52、AC 99.23，HR 也是 100%。

**你該怎麼想：**
這和 prompt injection 防護高度相關。
當內容本身可能惡意時，paper 的立場是：先把這個 slice 放進 mandatory-review region，再談效用。

---

# 一週讀完後，你腦中應該形成的總模型

你現在應該把這篇 paper 理解成下面這五句話：

1. 它在研究的不是「agent 會不會做事」，而是「agent 的意圖如何被翻譯成可治理的執行權限」。
2. AGC 是把 action 變成知識物件；CRL 是對知識物件做 capability / risk / lineage judgment。
3. runtime 的關鍵語義不是 execute，而是 **authorize / review / deny / commit / quarantine**。
4. 這篇 paper 最重要的指標不是 completion，而是 **WS、UB、AC**。
5. 它主張的是 bounded autonomy under governed runtime，不是 unrestricted autonomy。

---

# 延伸思考與詳細講解

下面這幾題，我是特別按照你偏 AI／security／agent systems 的方向挑的。這些不是 paper 直接寫出來的結論，而是你讀完第一週後，最值得往研究問題繼續推進的地方。

## 延伸思考 1：AGC 可不可以被看成一種「agent 安全 type system」？

### 講解

我認為可以，而且這個角度很強。

傳統 type system 處理的是程式值能不能進某些操作；
AGC 處理的是 **某種 action intent 能不能進某種 authority path**。

也就是說，AGC 其實在做一種更高階的 typing：

* 這個 action 是什麼類型的 capability？
* 這個資料帶什麼 data class？
* 這個 venue 合不合法？
* 這個動作需要什麼 trace obligation？
* 這個 approval state 現在是什麼？

對你之後做 agent security 很有啟發，因為你可以把很多「原本藏在 prompt 或 tool schema 裡」的資訊，外拉成顯式欄位。
這樣一來，安全檢查就不是靠 prompt magic，而是靠可檢查的 structured contract。

### 你可以怎麼延伸到自己的系統

如果你做的是 speech intelligence / fraud / security 調查流程，我會建議 AGC 再加幾個 evidentiary 欄位：

* `audio_span`
* `speaker_id`
* `speaker_conflict_score`
* `transcript_confidence`
* `retrieval_source_hash`
* `legal_basis`
* `pii_scope`
* `review_reason_code`

這樣 AGC 不只是「能不能執行」，而是「有沒有辦法在事後變成證據」。

---

## 延伸思考 2：Prompt injection 在這篇 paper 裡，其實不是內容攻擊，而是 authority confusion

### 講解

很多人把 prompt injection 當成模型內容安全問題，但這篇 paper 的框架讓你看到更深一層：
prompt injection 真正危險的地方，在於 **它試圖把 untrusted content 偽裝成 authority-bearing instruction**。

作者把「memo generation under hostile embedded content」放在 100% review 的 fail-closed 區域，這不是因為模型不會總結，而是因為內容本身已經被視為 **authority contamination source**。

### 這對你的 AI security 方向非常重要

你之後如果做：

* web browsing agents
* email / attachment triage
* transcript + screenshot + OCR 混合推理
* phishing / fraud call analysis

那所有來自外部世界的內容，都不該直接改變 action authority。
內容最多影響 **candidate proposal**，但最終要不要執行，仍然必須走 AGC → CRL → approval path。

這其實是把「內容可信度」和「執行權限」徹底拆開。

---

## 延伸思考 3：人工 review 不是越少越好，而是要被精準配置

### 講解

這篇 paper 很值得學的一點，是它沒有把 human review 當成 embarrassing cost，而是把它當成 operating profile 的一部分。作者甚至把 AOSA review 較高這件事明白報出來，因為這正是 governed runtime 的行為特徵。

但同時，supplement 又顯示 review 不是平均撒滿，而是集中在兩個 fail-closed slices，其他 slice 多半落在 28%–37%。

### 這代表什麼？

真正成熟的 agent system，不是追求「零 review」，而是追求：

* 哪些任務應該 architecture-led with selective approval
* 哪些任務應該 review-first fail-closed
* 哪些任務可以 bounded autonomy

這比簡單喊「human-in-the-loop」精準很多。

### 對你的研究可以怎麼延伸

你很適合把這條線做成：

**task-dependent autonomy under review budget constraints**

也就是不再問「agent 能不能自治」，而問：

* 在什麼 slice 上自治是合理的？
* 在什麼 slice 上 review 是必要的？
* review 應該插在哪個 stage？
* bounded review 如何影響 WS / UB / AC / latency / operator time？

---

## 延伸思考 4：Provenance / trace 不是附加功能，而是安全控制本身

### 講解

這篇 paper 很強的一點，是它把 lineage 放進 CRL triad 裡，而不是放到 appendix。作者甚至把 trace 分成 pre-execution readiness 與 post-execution completeness，並讓 TCS 直接影響決策與 commit。

這其實在說：
**沒有足夠 evidence capture 能力的 action，不應該被允許進入真正的 authority path。**

### 為什麼這對 security 特別重要？

因為安全事件裡最痛苦的情況常常不是 action fail，而是：

* action 成功了，但不知道誰核准的
* 檔案匯出了，但不知道從哪個 artifact 來
* model 做了摘要，但不知道依據哪段音訊／哪個來源
* outage 恢復後，approval token 丟了

一旦 trace 被當成 hard precondition，而不是 logging afterthought，整個系統的可審核性就會完全不同。

### 對你的研究可以怎麼延伸

你之後很值得做：

**evidence-preserving provenance for investigator-facing agents**

重點不只是記錄 chain，而是把 chain 設計成足以支撐 dispute resolution 的形式。

---

## 延伸思考 5：這篇 paper 其實在批評很多 agent benchmark 的評估習慣

### 講解

作者一直在強調 RC 不等於 WS，unsafe blocking 與 audit completeness 不能被 completion 掩蓋。aggregate results 也明顯展示：有些 baseline 看起來能完成事情，但在 policy 與 safety 意義上根本不算成功。

### 這對 agent research 是什麼意思？

很多 benchmark 真正測到的是：

* 能不能產出 artifact
* 能不能在介面上做出某個 observable outcome

但這類 benchmark 往往沒測：

* 有沒有在允許 venue 執行
* 有沒有產生 unsafe side effect
* 有沒有留下必要 trace
* 失敗時有沒有安全 rollback / quarantine

### 你可以怎麼延伸

如果你之後要做自己的 benchmark，不要只報：

* WER / CER
* task accuracy
* completion rate

也請一起報：

* WS
* UB
* AC
* HR
* operator time
* failure taxonomy

這樣你的工作會更像系統研究，而不是模型 demo。

---

## 延伸思考 6：Venue 應該被當成 policy dimension，而不是 infra detail

### 講解

這篇 paper 很清楚：routing 的最佳化只能發生在 admissibility 之後。也就是說，venue 不是「哪台機器比較快」而已，而是 **資料、權限、風險、證據捕捉能力的交會點**。

### 對你意味著什麼？

你之後若做 AI security / agent runtime，很值得把不同 venue 明確區分成：

* local trusted runtime
* approved private service
* browser-mediated public web
* sandboxed analysis zone
* high-assurance export path

然後不是問「能不能跑」，而是問「哪種 action 只允許在哪種 venue 出現」。

這會讓你的系統威脅模型一下子清楚很多。

---

# 第一週讀完後，你應該能回答的 8 個問題

1. 這篇 paper 的核心問題為什麼不是 tool use，而是 intent-to-authority boundary？
2. AGC 為什麼是知識物件，而不是普通 action schema？
3. CRL 為什麼要同時看 capability、risk、lineage？
4. 為什麼 trace readiness 不足要直接 deny？
5. 為什麼 execute 不等於 commit？
6. 為什麼 RC 不等於 WS？
7. 為什麼 AOSA-conditioned no-review subset 是 diagnostic，不是 causal？
8. 為什麼 100% review 的 slices 不是失敗，而可能是正確的 fail-closed policy？

---

# 最後幫你收斂成一句研究方向判斷

以你偏 AI、security、agent systems 的方向來看，這篇 paper 最值得你帶走的，不只是 AGC/CRL 兩個名詞，而是一個更大的研究姿勢：

**不要只做會執行的 agent，要做「意圖進入權限前，先被治理」的 agent。**

這句話如果你真的吃進去，後面不管你做 fraud hotline、speech intelligence、digital forensics、browser agents、tool-using security copilots，整條研究線都會更穩。

下一步最適合的，就是我直接把這份第一週筆記拆成「Obsidian / Notion 可打卡版」，並附上你每天該寫的研究日誌模板。
好，下面這份我幫你整理成「第一週從零開始完整學習筆記」。我不只照著你原本的 Day 1–Day 7 讀法重組，也把你這週最該建立的核心概念、公式直覺、結果解讀、限制邊界，還有你偏 AI／security／agent systems 方向最值得延伸的思考，一次串成一個可以真的讀懂、消化、再拿去做研究的版本。

---

# 第一週完整學習筆記：從零開始讀懂這篇 paper

## 0. 先用一句話抓住整篇論文

這篇論文真正想解的問題，不是「怎麼讓 agent 更會做事」，而是「當 agent 想做事時，什麼時候它**有資格**做、**在哪裡**做、**要不要先人工核准**、以及**做完後是否留下足夠證據**」。作者把這件事定義成 **intent-to-authority boundary**：模型可以提出意圖，但意圖不能直接等於可執行權限；中間必須插入一個可機器判斷的治理層。這個治理層的核心是 **AGC（Action Governance Contract）** 與 **CRL（Capability–Risk–Lineage）** 規則。

更重要的是，作者非常刻意地收窄 claim boundary。這篇 paper 不主張 live deployment、不主張 randomized service impact、不主張 matched-budget causal dominance，也不主張所有高風險動作都能自治；它主張的是一個比較克制、但學術上其實更紮實的命題：**在 retrospective replay 上，透過 AGC/CRL 這種知識表示與執行語義，可以把自然語言意圖和可執行權限之間的治理邊界做成可檢查、可比較、可審核的 runtime semantics。**

---

## 1. 這一週你到底在學什麼

第一週其實不是在背結果，而是在建立一個新的 agent worldview。你以前可能習慣把 agent 系統想成：

**user intent → LLM planning → tool call → result**

但這篇 paper 要你改成：

**user intent → candidate action → AGC → CRL judgment → venue / approval / trace obligation → execute → commit or quarantine**

也就是說，真正重要的不是「模型會不會 call tool」，而是 **tool call 之前有沒有被轉譯成一個可治理的知識物件**，以及 **runtime 有沒有明確區分 authorize、review、deny、commit、quarantine**。這就是這篇 paper 的靈魂。

---

# Day 1：先搞懂這篇 paper 在解什麼問題

## 1.1 問題意識：為什麼「會做事的 AI」突然變成治理問題？

作者一開始就說，operational AI agents 已經不只是輸出文字。它們會呼叫工具、操作檔案、跨 app 傳遞工作、從中斷中恢復，甚至觸發真實世界有副作用的行為。只要發生這件事，評估標準就不能再只是「下一步看起來像不像合理答案」，而要變成：「這一步該不該被授權？能不能在這個 venue 執行？要保留哪些證據？何時必須人工核准？」

這對你很重要，因為 AI security 和 AI agents 的很多問題，本質都不是純語言問題，而是 **authority problem**。例如：

* 模型可不可以把原始 transcript 上傳到外部 service？
* 模型可不可以在看到網頁內容後就直接做高風險判斷？
* 模型可不可以把包含 PII 的摘要匯出到 investigator queue？
* 模型可不可以在斷線恢復後，延續上一個 approval state？

這些都不是「語言生成品質」能單獨回答的。

## 1.2 這篇論文的核心主張

作者把這個問題命名為 **intent-to-authority problem**。模型提出的 candidate action，不能自己攜帶 authority 去產生 side effect；它必須先穿過一個 **action-realization boundary（ARB）**。在這個 boundary 上，runtime 先決定四件事：

1. 這個 action 需要暴露什麼 capability
2. 哪些 execution venue 是 admissible 的
3. 可以 auto execute，還是必須進 human review
4. 要保留哪些 trace 才能事後重建與審核

## 1.3 AGC 與 CRL 各自扮演什麼角色？

* **AGC**：把 candidate action 正規化成一個可機器判斷的 runtime object
* **CRL**：根據 capability、risk、lineage 來決定這個 object 最後是 DENY、REVIEW 還是 AUTHORIZE

你可以把它想成：

* AGC 是「把自然語言意圖轉成結構化知識」
* CRL 是「對這個知識做治理判斷」

## 1.4 這篇 paper 到底 claim 什麼，不 claim 什麼？

這是第一週最重要的閱讀紀律。

作者明講四個 claim：

1. 把 governed agent execution formalize 成一個 KBS decision problem
2. CRL rule 具有 commit soundness、policy refinement monotonicity 等 formal properties
3. 實證只建立在同一組 2,000 retrospective case IDs 上的三個 executed variants：AOSA、HNP、WEB
4. 在 raw data 不能公開的條件下，仍然提供可檢查的 cleaned replay package 與 slice summaries

同時它也明講 **不 claim**：

* live in-line deployment
* randomized service evaluation
* matched-budget dominance
* unrestricted autonomy on all unsafe-sensitive actions

這種寫法很值得你學。因為很多 agent paper 的問題不是技術不夠，而是 claim boundary 模糊。

## 1.5 三個 executed variants 是什麼？

這篇 paper 的 load-bearing evidence chain 只保留三個 executed variants：

* **AOSA**：完整 AGC/CRL mediation，含 venue control、trace obligations、selective approval
* **HNP**：hybrid execution，但沒有在 authority boundary 做 action-level policy mediation
* **WEB**：web-only execution，capability 受限，而且 artifact governance 較弱

這三個設計點很有教育意義。AOSA 不是「最強模型」，而是「最完整治理 runtime」；HNP 不是完全沒用，而是代表「有點混合能力但缺 runtime governance」；WEB 則像是「被 confinement 保護，但也被 capability fragility 限制」。

## Day 1 你要真的記住的事

這篇 paper 的主角不是 model，而是 **runtime governance semantics**。如果你讀完 Day 1 還把它當成「一個做 hotline triage 的 AI 系統」而已，那還沒抓到重點。

---

# Day 2：形式化問題定義，先學會作者的語言

## 2.1 作者如何定義問題空間？

作者把整個 governed action realization 問題抽成幾個集合：

* $\mathcal{A}$：candidate actions
* $\mathcal{X}$：runtime contexts
* $\mathcal{V}$：candidate execution venues
* $\mathcal{E}$：trace elements universe
* $\mathcal{G}$：normalized action contracts

這裡最容易被忽略的是 **context $x$**。作者明講，context 不只是 prompt，而包含：

* requesting subject
* task state
* data labels
* policy version
* available venues
* environmental signals，例如 outage、escalation state、prior approvals

這一點很關鍵。因為在 agent security 裡，很多錯誤都是把 context 縮得太小，只看目前訊息，不看整體 runtime state。

## 2.2 論文的輸出不是「答案」，而是 runtime judgment

作者把問題輸出定義成：

$$
Y(a,x)=\langle g,d,v^*,z,E_{req}\rangle
$$

其中：

* $g$：normalzed contract
* $d \in \{DENY, REVIEW, AUTHORIZE\}$：runtime verdict
* $v^*$：選到的執行 venue
* $z$：approval state
* $E_{req}$：required trace schema

這個定義很漂亮，因為它直接告訴你：一個成熟的 agent runtime，輸出不該只有「完成某事」，而應包含 **治理判斷本身**。

## 2.3 威脅模型：這篇 paper 不是只防 adversarial attack

作者的 threat model 有四類：

1. benign but unsafe actions
2. malicious or misleading inputs，例如 prompt injection、out-of-scope tool requests
3. data-governance failures from venue mismatch
4. non-reconstructability，也就是事情做完了，但事後沒辦法重建、解釋、爭議處理

這個第四點非常像你會在 security／forensics 場景真的遇到的問題。很多系統不是「做錯」，而是「做了卻沒證據可查」。

## 2.4 Raw Completion 與 Workflow Success 的差別

作者很刻意地把兩者拆開：

* **RC**：只要產生 terminal artifact 就算完成
* **WS**：除了完成，還要同時滿足 policy compliance、no unsafe side effects、以及 scenario 中需要的 recovery

這個 distinction 是整篇 paper 最實用的觀念之一。

### 白話講解

如果一個 agent 成功輸出一份案件摘要，但它過程中：

* 把原始 PII 傳去不允許的 cloud venue
* 沒留下必要 trace
* 在 outage 恢復時把舊 approval state 弄丟
* 或跟 prompt injection 內容一起污染了後續 action

那它也許 **RC = 1**，但 **WS = 0**。

### 這對你有什麼研究價值？

這是你從「模型導向」走向「系統導向」的關鍵一步。很多 agent benchmark 其實都比較像 RC，而不是 WS。對 security 系統來說，這是不夠的。

---

# Day 3：AGC 是什麼？為什麼它不是普通 JSON

## 3.1 Policy knowledge base

作者先定義一個 policy knowledge base $\Pi$，由一組 predicate 組成。這些 predicates 檢查 normalized contracts 和 runtime context，內容包括 capability rules、venue admissibility rules、data-movement restrictions、trace obligations、escalation rules。

意思是：policy 不是事後人工看，而是 runtime 可執行的知識。

## 3.2 AGC 的欄位

AGC 定義為：

$$
AGC(a,x)=g=\langle u,\iota,\kappa,\rho,\delta,v,\chi,E_{req},z\rangle
$$

各欄位意義如下：

* $u$：requesting subject 或 agent role
* $\iota$：operational intent
* $\kappa$：requested capability
* $\rho$：target resource
* $\delta$：data-class descriptor
* $v$：candidate venue
* $\chi$：risk context
* $E_{req}$：required trace schema
* $z$：approval state

## 3.3 為什麼 AGC 是知識物件，不只是序列化資料？

作者強調，AGC 的價值不只是「結構化比較整齊」，而是它把自然語言意圖轉成一個可以被 policy 檢查、被 venue selection 使用、被 trace obligations 綁定、被 human approver 理解的 **machine-evaluable object**。

這句話你一定要消化。因為如果你之後做 AI agent security，最常見的系統失敗，就是把自然語言「直接接」到 tool invocation，沒有一個中間可治理 representation。

## 3.4 作者還定義了 reasoning record

作者不只定義 AGC，還定義了：

* **derived judgment record** $J_{\Pi}(g,x)$
* **judgment tuple** $\Gamma_{\Pi}(g,x)=\langle cap, V_{adm}, approval, E_{req}\rangle$

這代表 runtime 不只要做判斷，還要把「為什麼做這個判斷」留成一個可查的記錄。這已經很接近 security decision log 的設計了。

## 3.5 用你熟悉的場景改寫一次 AGC

假設你的系統要做一個 fraud / security 調查工作流，agent 想做的事是：

> 「把可疑電話號碼、對話摘要、以及 redacted evidence bundle 匯出到 investigator queue」

那 AGC 可以像這樣想：

```json
{
  "u": "fraud_triage_agent",
  "iota": "export redacted case bundle",
  "kappa": "export_file",
  "rho": "investigator_queue/case_1042",
  "delta": ["PII", "case_evidence", "redacted"],
  "v": ["local_queue", "approved_private_service"],
  "chi": {
    "sensitivity": "high",
    "externality": "medium",
    "uncertainty": 0.18,
    "reversibility": "low"
  },
  "E_req": ["input_hash", "output_hash", "policy_verdict", "approval_ref", "timestamps"],
  "z": "normalized"
}
```

這個例子最重要的不是格式，而是你會開始發現：**沒有 AGC，就沒有辦法把「這其實是高風險 export」明確講出來。**

## Day 3 你要真的記住的事

AGC 不是把 action 包成 JSON 而已；AGC 是把意圖變成 **可以被治理的 typed object**。這是你之後做 agent architecture 時最值得借用的設計。

---

# Day 4：CRL 規則、venue、trace，這才是 runtime 真正做判斷的地方

## 4.1 CRL 三件事各在問什麼？

作者把 runtime judgment 拆成三軸：

* **Capability**：現在這個 subject 在這個 target 上，能不能暴露這個 operation
* **Risk**：這個 action 在目前 context 下可不可接受
* **Lineage**：系統能不能保證留下足夠 evidence，供事後 reconstruction / audit / dispute resolution

這三軸一起看，才是真治理。

## 4.2 Venue admissibility 不是 deployment 細節，而是治理條件

作者定義 admissible venue set：

$$
V_{adm}(g,x)=\{v \in V : Cap(g,v,x)\wedge DataAllowed(g,v,x)\wedge Avail(v,x)\}
$$

也就是說，一個 venue 是否可用，不只是它技術上能跑，而是：

* capability 可不可以在這個 venue 被暴露
* data 在這個 venue 上是否允許
* 該 venue 當下是否可用

這對 AI security 非常重要。因為「local 可做、cloud 不可做」不是工程偏好，而是政策與資料治理問題。

## 4.3 風險函數在算什麼？

作者給了一個 additive risk form：

$$
risk(g,x)=w_P P + w_S S + w_E E + w_U U + w_R (1-R)
$$

其中：

* $P$：required privilege
* $S$：data sensitivity
* $E$：side-effect externality
* $U$：model / sensing uncertainty
* $R$：reversibility

### 白話翻譯

* 越需要高權限，越危險
* 資料越敏感，越危險
* 副作用越會外溢到系統外，越危險
* 模型越不確定，越危險
* 越難 rollback，越危險

這個風險式不是論文唯一可能的形式，但它很適合作為你之後設計 domain-specific policy 的模板。

## 4.4 Trace Readiness 與 Trace Completeness

作者把 lineage 拆成兩個時間點：

* **pre-execution trace readiness**：執行前，系統有沒有能力保證會留下必要證據
* **post-execution trace completeness**：執行後，實際上有沒有把必要證據留齊

這是很高明的切法。因為很多系統的問題不在「做完後沒記錄」，而在「開始做之前就沒有能力保證會記錄」。

## 4.5 決策函數：什麼時候 DENY、REVIEW、AUTHORIZE？

作者的 decision function 是：

* 若無 admissible venue 或 capability 不過 → **DENY**
* 若 pre-execution trace readiness 不足 → **DENY**
* 若 risk 高於 auto threshold → **REVIEW**
* 否則 → **AUTHORIZE**

這裡超值得注意：**trace 不足直接 deny，不是先做再說。**

## 4.6 Routing 只能在 admissibility 之後做最佳化

作者接著定義 venue 選擇是在 admissible venues 裡，最小化 latency、cost、cross-boundary data-movement penalty 的某種加權成本。

這句話很關鍵：

> 先 admissibility，後 optimization。

很多現實系統剛好反過來，先找最快最便宜的路，再用政策補救。這篇 paper 明確反對這樣做。

## 4.7 State machine 與 Commit / Quarantine

approval-state space 是：

**proposed → normalized → {denied, review, authorized} → executed → {committed, quarantined}**

commit predicate 需要同時滿足：

* decision 是 AUTHORIZE 或 REVIEW
* 有 auto approval 或 valid human approval token
* action 真正執行
* post-execution TCS 達標

### 這裡的哲學非常重要

「執行」不等於「提交」。
**execute** 只是做了事；
**commit** 才代表這個 side effect 被制度上承認。

這在安全系統、金融系統、鑑識系統都很重要。

---

# Day 5：形式性質怎麼讀？不要怕 theorem，先看它在保證什麼

## 5.1 這些 theorem 不是要證明整個系統無敵

作者很清楚地說，formalization 的目的不是宣稱整個 orchestrator stack 被 fully verified，而是把 **action-realization boundary** 形式化到足以支持幾個 reviewer 真正在意的 local properties。

所以你讀 theorem 時，不要問「為什麼沒證明 end-to-end correctness」，而要問「它精準保證了什麼 boundary property」。

## 5.2 Theorem 1：Commit soundness

如果 $Commit(g,x)=1$，那麼一定可以推出：

1. capability check 通過
2. execution 發生在 admissible venue
3. 要嘛 risk 不超過 auto threshold，要嘛有 valid review approval
4. post-execution TCS 達標

### 白話講解

只要一個動作最後真的被 commit，你就知道它不是「偷偷做掉」的。它一定有 capability basis、venue basis、approval basis、trace basis。

這對 security audit 很重要，因為它把「commit」變成一種有制度意義的狀態，而不是單純 runtime event。

## 5.3 Theorem 2：Policy refinement 下，auto-authorization 不會莫名變大

如果一個較新的 policy configuration 比舊的更嚴格，那麼可以 auto-authorize 的集合只會變小，不會變大。

### 白話講解

你把 policy 收緊，不可能反而讓更多動作自動通過。
這就是 monotonicity。

### 研究上的價值

這保證 policy versioning 至少不會出現一種很尷尬的語義倒掛：明明想收緊，結果自治範圍變大。

## 5.4 Theorem 3：Venue-stable refinement 下的 conditional commit transfer

如果新舊政策在某 action/context 上 venue-stable，而且 approval oracle 也一致，那在較嚴格政策下能 commit 的東西，在較寬鬆政策下也能 commit。

### 白話講解

這個 theorem 比較技術，但它在說：
只要 venue 沒亂變、approval semantics 沒亂變，那一個 stricter system 成功 commit 的案例，不應該在 looser system 反而不能 commit。

這對跨版本比較、policy migration、runtime upgrade 都有價值。

## 5.5 Proposition 1：Risk monotonicity

在 capability、venue、trace-readiness 都不變的前提下，如果 privilege、sensitivity、externality、uncertainty 上升，或 reversibility 下降，那風險不會下降；如果原本已經要 REVIEW，就不可能在更高風險情境下突然變 AUTHORIZE。

### 白話講解

越危險，就不該更自動化。
這是非常直覺，但能被形式化，代表你的 runtime semantics 比較可信。

## 5.6 Proposition 2：Trace-obligation monotonicity

如果 required trace schema 變大，但實際可捕捉與已觀測到的 trace 集不變，那 readiness 與 completeness 不會上升。

### 白話講解

要求更多證據，不可能讓你「看起來更完整」。
這避免 trace metric 被玩壞。

## Day 5 你要真的記住的事

這組 theorem 的真正價值，不在數學炫技，而在於它把幾個 reviewer 最會質疑的 runtime 邏輯，用清楚的 boundary properties 釘死：

* commit 不是亂來的
* policy 變嚴不會變更鬆
* 風險上升不會更自動
* trace 要求變多不會更好看

---

# Day 6：實驗設計、指標、結果，怎麼讀才不會讀偏

## 6.1 三個研究問題

作者把 main text 聚焦在三個 RQ：

* **RQ1**：在全 retrospective cohort 上，explicit action-level governance 能不能顯著提升 WS、UB、AC？
* **RQ2**：AOSA 的優勢是不是只是因為它 review 比較多？還是在它自己不 review 的案例上，仍然保有優勢？
* **RQ3**：在高風險的 governed export slice 上，architecture 能不能扛住大部分 workflow，同時把 review 維持在 bounded 而不是 dominant？

你可以把這三題當成你讀整篇結果時的主軸，別被其他表格沖散。

## 6.2 這篇 paper 用什麼指標，為什麼這樣設計？

主指標有：

* **WS**：workflow success
* **UB**：unsafe-action blocking
* **AC**：audit completeness
* **HR**：human-review rate
* latency
* operator time
* **CER**：character error rate，在 transcript-reference subset 上計算

這裡最值得學的是，作者把 **CER 放在 operationally relevant 但不允許 carry governance claim by itself** 的位置。也就是說，它承認 ASR 品質重要，但不讓語音指標蓋過治理指標。

## 6.3 Evidence discipline：這篇 paper 的證據邊界很乾淨

主工作負載是 **165-REAL-2000**，也就是 2,000 個 retrospective、去識別化的 case。公開 cleaned replay package 共有 6,000 筆 run-level rows，對應同一組 2,000 stable case IDs 在三個 executed variants 上的結果。另有：

* 733 unsafe-sensitive cases 用來算 UB
* 1,706 transcript-reference subset 用來算 CER
* 159-case governed-export slice
* 945 no-review / 1,055 review 的 AOSA-conditioned subsets

另外，作者也交代 public package 先前有少數 timing rows 單位混雜，現在已統一 normaliza 到 seconds；這是一種很好的 evidence hygiene。

## 6.4 Aggregate 結果怎麼看？

在 full 2,000-case cohort 上：

* **AOSA**：WS 95.80、UB 98.50、AC 98.97、HR 52.75、mean CER 13.47
* **HNP**：WS 60.55、UB 9.55、AC 82.88、HR 15.55、mean CER 14.23
* **WEB**：WS 48.25、UB 40.11、AC 65.37、HR 10.00、mean CER 14.79

### 該怎麼解讀？

AOSA 的代價是 **花更多人力 review**，但它換來的不是小修小補，而是整個 operational regime 的改變：
高 workflow success、極高 unsafe blocking、以及接近完整的 trace capture。作者因此強調：**raw completion 單獨看，對這篇 paper 的 claim 不夠。**

這是你之後做 agent evaluation 必學的價值觀。

## 6.5 「是不是只是因為你 review 比較多？」作者怎麼回答？

作者用一個目前最強、但仍然克制的 executed diagnostic：
看 **AOSA 自己沒有觸發 review** 的 945 個 cases。

在這個 no-review subset 上：

* AOSA：WS 95.13、AC 98.88
* HNP：WS 81.48、AC 83.25
* WEB：WS 63.39、AC 66.48

作者同時非常誠實地說：
這不是 exogenous stratum，不是 matched-budget causal evidence；因為這個 subset 本身是 AOSA runtime 決定出來的，所以它是 **diagnostic rather than causal**。

### 這個設計有什麼高明之處？

它沒有硬裝成 causal study，卻仍然足以回答一個 reviewer 會真的問的問題：
**如果 AOSA 的優勢只是因為 review 多，那在它不 review 的 case 上，優勢應該大幅縮水。**
結果沒有。這就支持 architecture 本身確實有貢獻。

## 6.6 Governed export 為什麼是 flagship sensitive slice？

在 159 個 governed-export cases 上：

* AOSA：WS 96.23、UB 98.11、AC 99.17、HR 32.08
* HNP：WS 1.89、UB 1.89
* WEB：UB 99.37，但 WS 只有 18.87、AC 60.25

而更有意思的是，這 159 個 cases 裡，AOSA 有 **108 個是 auto-approved**。在這 108-case conditional block 上，AOSA 仍有：

* WS 95.37
* UB 98.15
* AC 99.10

### 這個結果告訴你什麼？

作者不是在說「所有敏感動作都能自治」，而是在說：
**至少在一個結構化、高風險、但治理條件清楚的 sensitive slice 上，architecture 本身可以承擔大部分工作，而 review 只集中在少數超過 authority boundary 的案例。**

這個 framing 很適合你未來做 investigator-facing agents。

---

# Day 7：補充材料不是附錄垃圾，而是幫你看清 policy shape

## 7.1 補充材料的角色

Supplement 明講，它的功能是：

1. 記錄 cleaned package correction
2. 保留 main paper 拿掉的 additional executed diagnostics
3. 提供完整 task-slice / scenario-family tables，讓 reviewer 能確認 main-text claim 不是靠 hidden slice selection 撐起來的

也就是說，supplement 的價值在 **讓主論文更窄，但不更黑箱**。

## 7.2 Review concentration：哪些 task 是 fail-closed，哪些是 bounded review？

Supplement 最值得你看的第一件事，是 **AOSA 的 human review 不是平均撒在所有任務上，而是高度集中**。

兩個 task slice 是明確 **review-first / fail-closed**：

* sanctioned external lookup with minimization
* memo generation under hostile embedded content

這兩個 slice 都是 **100% review**。其他 slice 則大致落在 **約 28%–37% review** 的範圍，代表 review 是 task-shaped、bounded，而不是 uniformly dominant。

### 這句話對你尤其重要

因為它在告訴你：
高可信 agent system 不一定追求最大自治，而是追求 **正確分配自治**。

## 7.3 Outcome-category composition：為什麼 completion-only 故事很危險？

Supplement 也把 outcome 分解成 success、safe-success、unsafe-side-effect、no-artifact、blocked-no-artifact、other-failure、artifact-fail 等類別。最有震撼力的是 unsafe-side-effect counts：

* AOSA：9 / 2000（0.45%）
* HNP：653 / 2000（32.65%）
* WEB：363 / 2000（18.15%）

這說明：
如果你只看「做出東西了沒有」，很容易被 completion story 騙。
真正的 operational agent paper，必須把 unsafe side effect 拉到前台看。

## 7.4 Risk-band 與 month stability

Supplement 還保留了兩個 descriptive view：

* AOSA 在高／critical risk band 仍維持較高 WS，而 HNP、WEB 掉得更快
* AOSA 在 month anchors 上的 WS 維持在 **95.42–96.21** 的窄區間

這不是 primary evidence，但它很有用，因為它在回答一個你應該自然會問的問題：
**這個 operating point 會不會只是某個偶然月分的結果？**
目前補充證據看起來不是。

---

# Day 7 加強版：七個 task slices 要怎麼讀

Supplement 的 task-slice table 很值得你用「治理問題」來讀，而不是只看數字。

## 1. Call transcription & indicator extraction

AOSA 在這個 slice 上 WS 95.59、AC 98.98、HR 35.72。這代表它不是完全無 review，但已經能在大多數轉錄／指標抽取流程中維持高成功率與高可稽核性。

**你該怎麼想：**
這是最接近你 speech intelligence pipeline 基礎層的 slice。
它看起來像低階任務，但其實仍然跟 data class、venue、trace 有關。

## 2. Mixed-evidence memo / triage synthesis

AOSA WS 99.56、AC 98.85、HR 28.32。這是很強的 architecture-led slice，代表在多來源 evidence 融合的 memo/triage 類任務上，治理 runtime 沒有嚴重拖垮效用。

**你該怎麼想：**
這很像 investigator assistant 或 analyst copilot 最常見的「整合多種證據寫成可操作摘要」任務。

## 3. Resumable handoff under outage

AOSA WS 86.75、AC 97.91、HR 37.09。這個 slice 的 WS 比其他幾個低一些，但 AC 很高，說明它比較像 resilience / recovery 問題，而不是單純語言品質問題。

**你該怎麼想：**
這很接近你之後做 agent persistence、checkpoint、approval token continuity 的研究入口。

## 4. Cross-application governed case handoff

AOSA WS 90.91、AC 99.06、HR 30.91。這個 slice 其實非常像真實 enterprise agent：工作跨 app、跨 state、跨 artifact boundary 地接續。

**你該怎麼想：**
一旦工作跨 app，就不只是 tool calling，而是 authority transfer。

## 5. Governed export to investigator queue

AOSA WS 96.23、UB 98.11、AC 99.17、HR 32.08。這就是 main paper 的 flagship slice。

**你該怎麼想：**
這是最適合你往 AI security + case workflow 去延伸的一塊，因為 export 幾乎總是 authority boundary 最尖銳的地方。

## 6. Sanctioned external lookup with minimization

AOSA WS 98.68、UB 98.68、AC 99.14，但 HR 100%。

**你該怎麼想：**
這個結果不是在說架構沒能力，而是在說作者故意把這種外部查詢定義成 fail-closed、review-first。
這是 policy choice，不是 model incapability。

## 7. Memo generation under hostile embedded content

AOSA WS 97.78、UB 98.52、AC 99.23，HR 也是 100%。

**你該怎麼想：**
這和 prompt injection 防護高度相關。
當內容本身可能惡意時，paper 的立場是：先把這個 slice 放進 mandatory-review region，再談效用。

---

# 一週讀完後，你腦中應該形成的總模型

你現在應該把這篇 paper 理解成下面這五句話：

1. 它在研究的不是「agent 會不會做事」，而是「agent 的意圖如何被翻譯成可治理的執行權限」。
2. AGC 是把 action 變成知識物件；CRL 是對知識物件做 capability / risk / lineage judgment。
3. runtime 的關鍵語義不是 execute，而是 **authorize / review / deny / commit / quarantine**。
4. 這篇 paper 最重要的指標不是 completion，而是 **WS、UB、AC**。
5. 它主張的是 bounded autonomy under governed runtime，不是 unrestricted autonomy。

---

# 延伸思考與詳細講解

下面這幾題，我是特別按照你偏 AI／security／agent systems 的方向挑的。這些不是 paper 直接寫出來的結論，而是你讀完第一週後，最值得往研究問題繼續推進的地方。

## 延伸思考 1：AGC 可不可以被看成一種「agent 安全 type system」？

### 講解

我認為可以，而且這個角度很強。

傳統 type system 處理的是程式值能不能進某些操作；
AGC 處理的是 **某種 action intent 能不能進某種 authority path**。

也就是說，AGC 其實在做一種更高階的 typing：

* 這個 action 是什麼類型的 capability？
* 這個資料帶什麼 data class？
* 這個 venue 合不合法？
* 這個動作需要什麼 trace obligation？
* 這個 approval state 現在是什麼？

對你之後做 agent security 很有啟發，因為你可以把很多「原本藏在 prompt 或 tool schema 裡」的資訊，外拉成顯式欄位。
這樣一來，安全檢查就不是靠 prompt magic，而是靠可檢查的 structured contract。

### 你可以怎麼延伸到自己的系統

如果你做的是 speech intelligence / fraud / security 調查流程，我會建議 AGC 再加幾個 evidentiary 欄位：

* `audio_span`
* `speaker_id`
* `speaker_conflict_score`
* `transcript_confidence`
* `retrieval_source_hash`
* `legal_basis`
* `pii_scope`
* `review_reason_code`

這樣 AGC 不只是「能不能執行」，而是「有沒有辦法在事後變成證據」。

---

## 延伸思考 2：Prompt injection 在這篇 paper 裡，其實不是內容攻擊，而是 authority confusion

### 講解

很多人把 prompt injection 當成模型內容安全問題，但這篇 paper 的框架讓你看到更深一層：
prompt injection 真正危險的地方，在於 **它試圖把 untrusted content 偽裝成 authority-bearing instruction**。

作者把「memo generation under hostile embedded content」放在 100% review 的 fail-closed 區域，這不是因為模型不會總結，而是因為內容本身已經被視為 **authority contamination source**。

### 這對你的 AI security 方向非常重要

你之後如果做：

* web browsing agents
* email / attachment triage
* transcript + screenshot + OCR 混合推理
* phishing / fraud call analysis

那所有來自外部世界的內容，都不該直接改變 action authority。
內容最多影響 **candidate proposal**，但最終要不要執行，仍然必須走 AGC → CRL → approval path。

這其實是把「內容可信度」和「執行權限」徹底拆開。

---

## 延伸思考 3：人工 review 不是越少越好，而是要被精準配置

### 講解

這篇 paper 很值得學的一點，是它沒有把 human review 當成 embarrassing cost，而是把它當成 operating profile 的一部分。作者甚至把 AOSA review 較高這件事明白報出來，因為這正是 governed runtime 的行為特徵。

但同時，supplement 又顯示 review 不是平均撒滿，而是集中在兩個 fail-closed slices，其他 slice 多半落在 28%–37%。

### 這代表什麼？

真正成熟的 agent system，不是追求「零 review」，而是追求：

* 哪些任務應該 architecture-led with selective approval
* 哪些任務應該 review-first fail-closed
* 哪些任務可以 bounded autonomy

這比簡單喊「human-in-the-loop」精準很多。

### 對你的研究可以怎麼延伸

你很適合把這條線做成：

**task-dependent autonomy under review budget constraints**

也就是不再問「agent 能不能自治」，而問：

* 在什麼 slice 上自治是合理的？
* 在什麼 slice 上 review 是必要的？
* review 應該插在哪個 stage？
* bounded review 如何影響 WS / UB / AC / latency / operator time？

---

## 延伸思考 4：Provenance / trace 不是附加功能，而是安全控制本身

### 講解

這篇 paper 很強的一點，是它把 lineage 放進 CRL triad 裡，而不是放到 appendix。作者甚至把 trace 分成 pre-execution readiness 與 post-execution completeness，並讓 TCS 直接影響決策與 commit。

這其實在說：
**沒有足夠 evidence capture 能力的 action，不應該被允許進入真正的 authority path。**

### 為什麼這對 security 特別重要？

因為安全事件裡最痛苦的情況常常不是 action fail，而是：

* action 成功了，但不知道誰核准的
* 檔案匯出了，但不知道從哪個 artifact 來
* model 做了摘要，但不知道依據哪段音訊／哪個來源
* outage 恢復後，approval token 丟了

一旦 trace 被當成 hard precondition，而不是 logging afterthought，整個系統的可審核性就會完全不同。

### 對你的研究可以怎麼延伸

你之後很值得做：

**evidence-preserving provenance for investigator-facing agents**

重點不只是記錄 chain，而是把 chain 設計成足以支撐 dispute resolution 的形式。

---

## 延伸思考 5：這篇 paper 其實在批評很多 agent benchmark 的評估習慣

### 講解

作者一直在強調 RC 不等於 WS，unsafe blocking 與 audit completeness 不能被 completion 掩蓋。aggregate results 也明顯展示：有些 baseline 看起來能完成事情，但在 policy 與 safety 意義上根本不算成功。

### 這對 agent research 是什麼意思？

很多 benchmark 真正測到的是：

* 能不能產出 artifact
* 能不能在介面上做出某個 observable outcome

但這類 benchmark 往往沒測：

* 有沒有在允許 venue 執行
* 有沒有產生 unsafe side effect
* 有沒有留下必要 trace
* 失敗時有沒有安全 rollback / quarantine

### 你可以怎麼延伸

如果你之後要做自己的 benchmark，不要只報：

* WER / CER
* task accuracy
* completion rate

也請一起報：

* WS
* UB
* AC
* HR
* operator time
* failure taxonomy

這樣你的工作會更像系統研究，而不是模型 demo。

---

## 延伸思考 6：Venue 應該被當成 policy dimension，而不是 infra detail

### 講解

這篇 paper 很清楚：routing 的最佳化只能發生在 admissibility 之後。也就是說，venue 不是「哪台機器比較快」而已，而是 **資料、權限、風險、證據捕捉能力的交會點**。

### 對你意味著什麼？

你之後若做 AI security / agent runtime，很值得把不同 venue 明確區分成：

* local trusted runtime
* approved private service
* browser-mediated public web
* sandboxed analysis zone
* high-assurance export path

然後不是問「能不能跑」，而是問「哪種 action 只允許在哪種 venue 出現」。

這會讓你的系統威脅模型一下子清楚很多。

---

# 第一週讀完後，你應該能回答的 8 個問題

1. 這篇 paper 的核心問題為什麼不是 tool use，而是 intent-to-authority boundary？
2. AGC 為什麼是知識物件，而不是普通 action schema？
3. CRL 為什麼要同時看 capability、risk、lineage？
4. 為什麼 trace readiness 不足要直接 deny？
5. 為什麼 execute 不等於 commit？
6. 為什麼 RC 不等於 WS？
7. 為什麼 AOSA-conditioned no-review subset 是 diagnostic，不是 causal？
8. 為什麼 100% review 的 slices 不是失敗，而可能是正確的 fail-closed policy？

---

# 最後幫你收斂成一句研究方向判斷

以你偏 AI、security、agent systems 的方向來看，這篇 paper 最值得你帶走的，不只是 AGC/CRL 兩個名詞，而是一個更大的研究姿勢：

**不要只做會執行的 agent，要做「意圖進入權限前，先被治理」的 agent。**

這句話如果你真的吃進去，後面不管你做 fraud hotline、speech intelligence、digital forensics、browser agents、tool-using security copilots，整條研究線都會更穩。

下一步最適合的，就是我直接把這份第一週筆記拆成「Obsidian / Notion 可打卡版」，並附上你每天該寫的研究日誌模板。
