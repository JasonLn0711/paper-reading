下面這份筆記，我把它當成你那個 28 天計畫裡「第 4 週（Day 22–28）」的完整展開版。這一週不是再多讀幾篇 paper 而已，而是把前 3 週學到的 AGC/CRL、review semantics、metrics、slice thinking，真的落到一個可執行、可審核、可恢復、可追溯的 agent system。主論文把 governed agent execution 定義成「意圖到可執行權限」邊界上的 runtime 決策問題；補充材料則把不同 task slice 的 review 分布、風險帶表現、scenario-family metrics 都攤開來，剛好就是你做 AI + security + agent systems 時，最需要的落地層材料。 

我先給你一句總結：**第 4 週的核心，不是把 agent 做得更會動，而是把它做成「動得對、動得可證明、動壞了也能被攔住」**。這和你未來要碰的 speech intelligence、anti-fraud、investigator queue、PII export、hostile content、cross-app handoff，完全是同一種問題。

---

## 一、先把第 4 週放回整體地圖

這篇論文最重要的觀點是：**模型輸出的文字，不應直接等於執行權限**。它先把候選動作轉成 AGC，再用 CRL 決定 capability exposure、venue admissibility、approval path、trace obligations，最後才允許 side effects commit。主論文還很刻意把 claim 壓得很窄：它主張的是 retrospective replay 下的 bounded KBS claim，不是 live deployment、不是 matched-budget dominance、也不是 unrestricted autonomy。這個 claim boundary，正是你第 4 週寫 proposal 時最該學的寫法。

從結果看，AOSA 在完整 2,000-case cohort 上達到 95.80% WS、98.50% UB、98.97% AC；在 AOSA 自己不啟動人工審查的 945-case subset 上，仍有 95.13% WS、98.88% AC，明顯高於 HNP 與 WEB；在 governed-export 159-case 高風險 slice 上，AOSA 在 32.08% review 下仍達到 96.23% WS、98.11% UB、99.17% AC，而且其中 108/159 是 auto-approved。這代表 paper 的貢獻不只是「多做人工審查」，而是把審查集中在真正需要的人機權限轉換點。

補充材料更關鍵。它顯示 AOSA 的 review 並不是平均灑在所有任務上，而是高度集中：**sanctioned external lookup with minimization** 與 **memo generation under hostile embedded content** 兩個 slice 都是 100% review-first、fail-closed；其他 slice 如 transcription/extraction、outage handoff、governed export、cross-app handoff，則大致落在 28%–37% 的 bounded review。Unsafe side effects 也不是小差異：AOSA 僅 9/2000（0.45%），HNP 是 653/2000（32.65%），WEB 是 363/2000（18.15%）。這些數字幾乎直接告訴你：**週 4 的重點，是學會做 task-dependent autonomy，而不是追求全面自治。** 

### Mermaid 圖解：第 4 週在整體地圖上的位置

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    W1[Week 1<br/>AGC / CRL 基本觀念] --> W2[Week 2<br/>治理 / 威脅 / 證據 / 載體]
    W2 --> W3[Week 3<br/>planner / protocol / orchestration]
    W3 --> W4[Week 4<br/>governed runtime 落地]

    W4 --> A[task-dependent autonomy]
    W4 --> B[review semantics]
    W4 --> C[lineage / trace gating]
    W4 --> D[recovery / quarantine]
    W4 --> E[proposal-ready claim boundary]
```

---

## 二、從零開始：第 4 週必須先搞懂的 8 個核心名詞

### 1. 意圖到權限邊界

這是 paper 的中心。模型可以提出一個「我想做什麼」的 candidate action，但真正重要的是：它有沒有資格做、在哪裡做、需不需要核准、做完後能不能還原證據。這就是 intent-to-authority boundary。

### 2. AGC

AGC 是把自然語言動作變成 machine-evaluable object 的 runtime contract。欄位大意包含：subject、intent、capability、resource、data class、candidate venue、risk context、required traces、approval state。對你來說，AGC 不是單純 JSON；它是未來所有 review、audit、rollback、evidence binding 的最小權限物件。

### 3. CRL

CRL 同時看三件事：
能力可不可以給、風險可不可以承受、lineage 能不能保證。
這很像 access control + usage control + provenance obligation 的合體，但它長在 runtime，而不是純 IAM 或 post-hoc logging。

### 4. Venue

Venue 是執行場域。論文裡明確把 local、browser、cloud 當成不同候選場域，而且 routing 只能在 admissible venue set 內做最佳化。也就是說，先決定「哪裡允許」，再決定「哪裡比較便宜／快」。

### 5. TCS：Trace Readiness / Trace Completeness

paper 把 lineage 不是當成事後 audit log，而是當成 commit 條件的一部分。
事前看 $\widehat{TCS}$：這個動作在執行前，系統能不能保證蒐集到足夠證據？
事後看 $TCS$：執行後，真的有沒有蒐集齊必需 trace？
不夠就 deny，或 execute 後 quarantine。

### 6. Execute 不等於 Commit

這一點超重要。
動作被執行，不代表 side effect 已經合法成立。只有在 approval、execution、post-validation、TCS threshold 都過了，才能 commit；否則就 quarantined，必要時 rollback。這個概念對 investigator queue、PII export、case handoff 特別重要。

### 7. Review-first / fail-closed

有些任務不是要「想辦法做到自動化」，而是應該一開始就設計成 review-first。補充材料中的 hostile embedded content 與 sanctioned external lookup 就是這種 slice。對這些任務，成功不是高自治，而是**安全地不亂動**。

### 8. Architecture-led selective approval

另一類任務不是全部人工，而是 architecture 先扛大部分流程，只有跨越權限邊界那一下才送 review。governed export、transcription/extraction、cross-app handoff 都更像這個型態。這正是你未來 investigator-facing system 最有價值的設計區。

---

## 三、第 4 週要消化的外部知識包：我蒐集到的重點都在這裡

### A. NIST：把你的 proposal 從「安全直覺」升級成「治理語言」

NIST AI RMF 是一個 **voluntary** 的風險管理框架，核心功能是 **GOVERN、MAP、MEASURE、MANAGE**。它不是替你寫 policy engine，但很適合拿來當 proposal 的骨架：誰負責、系統邊界在哪裡、怎麼量測風險、怎麼回應與恢復。NIST 官方也明確說 RMF 是要幫組織把 trustworthiness considerations 放進 AI 系統的 design、development、use、evaluation。([NIST][1])

GenAI Profile 更直接對你有用。它建議做 threat modeling、定義 acceptable use policies、把 fine-tuning / RAG / adaptation 寫清楚、監測 content provenance、在模型表現不佳或高風險情境下使用 human moderation、以及做 post-deployment monitoring、incident response、recovery、change management。這幾乎就是你第 4 週 Day 22–26 的作業說明書。([NIST Publications][2])

**你該怎麼用：**
把 proposal 的章節直接改成 NIST 語言：

* GOVERN：誰能核准 export？誰定風險閾值？
* MAP：哪些任務是 investigator workflow、哪些是 PII-sensitive、哪些是 hostile-content slice？
* MEASURE：除了 CER，你還量 WS / UB / AC / HR 什麼？
* MANAGE：一旦 trace 不完整、prompt injection、queue export 錯誤，怎麼 quarantine、rollback、appeal、replay？

---

### B. OWASP：把 LLM security 和 agentic security 分清楚

OWASP 的 **LLM Applications 2025** 把重點放在 LLM / GenAI app 的 10 類風險：Prompt Injection、Sensitive Information Disclosure、Supply Chain、Data and Model Poisoning、Improper Output Handling、Excessive Agency、System Prompt Leakage、Vector and Embedding Weaknesses、Misinformation、Unbounded Consumption。這份清單很適合你做「模型 + 應用」層的風險盤點。([OWASP Gen AI Security Project][3])

但 **Agentic Applications 2026** 又往前走一步。它把 agent 風險直接寫成：Agent Goal Hijack、Tool Misuse、Identity & Privilege Abuse、Agentic Supply Chain Vulnerabilities、Unexpected Code Execution、Memory & Context Poisoning、Insecure Inter-Agent Communication、Cascading Failures、Human-Agent Trust Exploitation、Rogue Agents。OWASP 官方把它定位為針對 autonomous / tool-using systems 的 peer-reviewed framework。這份清單比 LLM Top 10 更貼近你第 4 週要碰的問題，因為你要處理的是「會動手做事的系統」，不是只會生成文字的系統。([OWASP Gen AI Security Project][4])

**你該怎麼用：**
把兩份清單分層使用：

* 用 LLM 2025 做模型／RAG／prompt／embedding 層 threat model。
* 用 Agentic 2026 做 tool、memory、approval、cross-app、multi-agent、runtime 行為層 threat model。
  你的 governed export、PII export、hostile content、outage handoff，幾乎全部都屬於 agentic security，不只是 LLM security。([OWASP Gen AI Security Project][5])

---

### C. Anthropic：prompt injection 不是 prompt 問題，而是 runtime 邊界問題

Anthropic 在 browser-use prompt injection 的官方說明裡，把問題講得很直：browser agents 面對的是**不能完全信任的內容環境**，每個 page、document、ad、dynamic script 都可能成為 prompt injection 向量，而且 browser agent 還能 click、fill form、download、navigate，攻擊面比一般聊天介面大很多。Anthropic 也明講：就算攻擊成功率降到 1%，對高價值任務仍是有意義的風險，不能假裝問題已解。([Anthropic][6])

他們的防法很值得你學，因為很像第 4 週要做的事：
一層是模型訓練層的 robustness；
一層是 classifiers 掃 untrusted content；
一層是 human red teaming；
再往 Claude Code 的產品層看，官方安全頁又加上 network request approval、isolated context windows、first-time codebase / new MCP server 的 trust verification、suspicious command manual approval、fail-closed matching，以及對 untrusted content 建議 VM 隔離。([Anthropic][6])

更關鍵的是 sandboxing。Anthropic 在 2025 的工程文章裡把 sandbox 拆成 **filesystem isolation + network isolation**，而且特別強調兩者缺一不可；否則 prompt-injected agent 還是可能偷 SSH keys 或外傳資料。這非常適合你拿來思考 investigator agent 的 tool runner：不是「允不允許 tool call」而已，而是「允許在哪些路徑、哪些 domain、哪些 subprocess boundary 裡跑」。([Anthropic][7])

**你該怎麼用：**

* 對 hostile content slice：預設 review-first。
* 對外部查詢／瀏覽：分離 context，不能直接把 untrusted content 和高權限 tool 放在同一 context。
* 對 command / export / network：必須有 explicit approval 或 capability boundary。
* 對高風險工具：不是每個指令都 ask approval，而是要做 sandbox，否則你只是在累積 approval fatigue。([Claude API Docs][8])

---

### D. Electron / Tauri / PWA：你最後不是只在論文裡做 runtime，還要選「它住在哪裡」

#### Electron

Electron 是 multi-process model：main process 管 app lifecycle 與 BrowserWindow，renderer process 跑網頁內容。官方文件明講，context isolation 讓 preload 與 loaded page 分開，這對 untrusted content 很重要；它自 Electron 12 起預設開啟。process sandboxing 自 Electron 20 起對 renderer 預設啟用，但如果你打開 `nodeIntegration: true`，sandbox 會被關掉。官方也特別說，context isolation 應該用在 potentially untrusted remote content 上，避免 loaded content tamper preload 與 Electron API。([Electron][9])

#### Tauri

Tauri 的架構是 webview frontend + Rust backend，用 message passing 溝通。它最值得你注意的不是「比較小」，而是安全模型：capabilities 指定哪些 permissions 能給哪些 windows / webviews；permissions 則可把 commands 與 scopes 綁在一起，做到 command-level 與 path-level 的細粒度權限。官方還寫得很清楚：API 預設只對 bundled code 開放，remote sources 要存取 Tauri Commands，必須顯式在 capability 裡定義。這和 AGC/CRL 的 venue / capability 思維非常貼。([Tauri][10])

#### PWA / Service Worker

MDN 對 PWA 的說法也很適合你：PWA 可以 install、offline、background operation，而 offline/background 的核心是 service worker。它能攔截 fetch、做 cache、background sync、background fetch、periodic background sync、push / notifications。對 outage recovery 或 resumable handoff 很有啟發：背景任務不是永遠活著，而是由事件喚醒；sync 適合短任務，長任務要考慮 background fetch；periodic sync 牽涉 user permission 與瀏覽器限制。([MDN Web Docs][11])

**你該怎麼用：**
如果你的系統重點是 investigator queue、PII export、OS-level local evidence access、review console，我會優先考慮 **Tauri**；如果你真的需要成熟的 browser/desktop 生態與特定 Electron 插件，再考慮 Electron，但一定要死守 context isolation / sandbox / preload bridge 最小化；如果你只是做輕量協作與 outage-friendly queue，再用 PWA 當 companion layer。這是架構判斷，不是宗教戰。([Tauri][12])

---

### E. PROV + OpenTelemetry：lineage 不是「開 log」，而是語義化地保存證據鏈

W3C PROV 把 provenance 定義成：關於 **entities、activities、people/agents** 如何共同產生某個資料或事物的資訊，用來判斷其 quality、reliability、trustworthiness。PROV-DM 是 domain-agnostic，而且可以擴充。這非常適合你把 audio segment、ASR pass、retrieval step、review action、export action 串成一條證據鏈，而不是一堆平面的 log。([W3C][13])

OpenTelemetry 的 GenAI semantic conventions 則比較偏 operational observability：它已經有 GenAI events、metrics、model spans、agent spans，還有 MCP semantic conventions。要注意的是，這些 convention 目前仍是 **Development** 狀態，而且以 `OTEL_SEMCONV_STABILITY_OPT_IN` 來控制新版本輸出；另外，GenAI events 可以 opt-in 地記錄 user inputs / model outputs，而不是預設全部塞進 trace。這對你很重要：**高可觀測性不代表你要把敏感內容全部原文上傳。** ([OpenTelemetry][14])

**你該怎麼用：**

* PROV 負責語義化 lineage：誰、何時、怎麼產生了什麼。
* OTel 負責 runtime telemetry：哪個 agent span、哪個 tool span、多少 token、多少 latency、哪個 MCP method、哪裡出錯。
  兩者不要混成一坨。PROV 是證據模型；OTel 是運維與除錯模型。([W3C][15])

### Mermaid 圖解：第 4 週要接起來的外部知識包

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    N[NIST<br/>治理與風險語言] --> G[Governed runtime design]
    O[OWASP<br/>LLM / Agentic 威脅模型] --> G
    A[Anthropic<br/>prompt injection 與 sandboxing] --> G
    S[Electron / Tauri / PWA<br/>執行載體與 trust boundary] --> G
    P[PROV + OpenTelemetry<br/>lineage 與 observability] --> G
    G --> Out[可執行 / 可審核 / 可恢復 / 可追溯的 agent system]
```

---

## 四、第 4 週完整學習筆記正文

---

### Day 22：把 ASR / RAG / sensing uncertainty 寫進 risk，而不是只顯示在 UI 上

論文原本的風險式子已經給了你框架：risk 由 privilege、data sensitivity、side-effect externality、uncertainty、reversibility 組成。這告訴你一件事：**uncertainty 本來就不是美觀的 confidence badge，而是 policy input。** 

對你的場景，我會把 $U(g, x)$ 直接拆成幾個可操作子項：

$$
\begin{aligned}
U_{total} ={}& \alpha_1 \left(1 - \mathrm{asr\_confidence}\right) \\
&+ \alpha_2 \, \mathrm{diarization\_conflict} \\
&+ \alpha_3 \, \mathrm{retrieval\_conflict} \\
&+ \alpha_4 \, \mathrm{source\_grounding\_gap} \\
&+ \alpha_5 \, \mathrm{policy\_ambiguity} \\
&+ \alpha_6 \, \mathrm{tool\_observation\_gap}
\end{aligned}
$$

你要注意的不是分數有多漂亮，而是**哪種不確定性會真的提高外部傷害**。例如：

* ASR 很不穩，但只是內部草稿，不一定高風險。
* ASR 很不穩，卻要 export investigator queue，就非常高風險。
* diarization conflict 很高，但只是 internal note，可先允許 draft。
* retrieval grounding 不足，但要生成對外 memo，就應該升 review。

補充材料也在暗示這件事：WILD_DIARIZATION family 下 AOSA 的 WS 85.71%、HR 73.11%，而 CLEAN_ASR 的 WS 99.16%、HR 18.49%。這代表高不確定性任務天然就應該提高 human review，而不是硬壓自治率。

**你這天真正要學會的事：**
不是「怎麼算 confidence」，而是「confidence 什麼時候構成 authority risk」。
如果 uncertainty 不影響外部 side effect，它是 model quality 問題；
如果 uncertainty 會影響 export、case routing、PII handling、officer suggestion，那它就是 runtime governance 問題。這是第 4 週的第一個轉折。

### Mermaid 圖解：uncertainty 怎麼進入 runtime judgment

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    U1[ASR confidence] --> R[uncertainty-aware risk]
    U2[diarization conflict] --> R
    U3[retrieval conflict] --> R
    U4[source grounding gap] --> R
    U5[policy ambiguity] --> R
    U6[tool observation gap] --> R

    R --> D{side effect sensitivity 高嗎?}
    D -->|No| A[可先作為內部草稿 / 低風險處理]
    D -->|Yes| B[提高 review rate / 降低 auto-threshold]
    B --> C[export / routing / PII / memo 進 REVIEW]
```

---

### Day 23：做 evidence-preserving lineage，不要只做 audit log

paper 裡的 lineage 很強，因為它不是事後補紀錄，而是 pre-execution 就先問：這個動作可不可以保證留下足夠證據？如果不行，就不該 commit。這邏輯和 W3C PROV 幾乎可以自然接起來。 ([W3C][15])

你可以把自己的 investigator pipeline 直接映射成 PROV：

* **Entity**
  `audio_file`、`segment_014`、`transcript_v3`、`retrieved_doc_7`、`case_summary_draft`、`export_bundle`
* **Activity**
  `asr_decode`、`speaker_diarization`、`indicator_extraction`、`retrieval`、`risk_evaluation`、`human_review`、`queue_export`
* **Agent**
  `asr_model`、`retrieval_service`、`governance_runtime`、`reviewer_42`、`investigator_queue_adapter`

這不是學術花活。這能直接回答四種很痛的問題：

1. 這個 summary 到底從哪些 audio span 來的？
2. 哪個 retrieval 結果影響了這個 export？
3. 哪個 reviewer 在哪個 policy version 下核准的？
4. 如果後來爭議出現，能不能重播當時的 runtime judgment？

我會建議你的 AGC required trace schema 最低至少有：

```text
case_id
audio_hash
segment_offsets
speaker_ids / conflicts
asr_model_id + version
retrieval_doc_ids + hashes
prompt_template_id
policy_version
risk_vector
selected_venue
reviewer_id
approval_token
artifact_hash
export_target
commit_timestamp
rollback/quarantine_status
```

再往前一步，你可以把 trace 分成兩層：

**第一層：operational metadata**
給 telemetry / dashboard / 查錯用，不直接放原始內容。

**第二層：sealed evidence vault**
放 audio span、關鍵截圖、review artifact、export package、簽核憑證。

這樣做的原因很現實：OTel 的 GenAI events 確實允許 opt-in 記錄 input/output details，但這不代表你該把敏感內容全塞進 trace。官方也把這件事設計成 opt-in，而不是預設全開。對你的任務，預設應該是**metadata first、content sealed separately**。([OpenTelemetry][16])

### Mermaid 圖解：evidence-preserving lineage 的兩層設計

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    A[audio / retrieval / review / export actions] --> P[PROV-style lineage graph]
    P --> M[operational metadata layer]
    P --> V[sealed evidence vault]

    M --> M1[trace ids]
    M --> M2[risk vector]
    M --> M3[selected venue]
    M --> M4[policy version]

    V --> V1[audio spans]
    V --> V2[retrieval docs / hashes]
    V --> V3[approval token]
    V --> V4[export bundle / artifacts]
```

---

### Day 24：把評估從模型分數，升級成 workflow slices

paper 一直在提醒：CER 很重要，但 CER 不能單獨承載治理 claim。真正的主指標是 WS、UB、AC、HR，再配 operator time / latency。這是因為一個系統可以很會「做完」，卻不代表它「做得可以被接受」。

補充材料的完整 slice table 幾乎可以直接拿來當你的模板。最值得你抄的不是數字本身，而是切法：

* Call transcription & indicator extraction
* Mixed-evidence memo / triage synthesis
* Resumable handoff under outage
* Cross-application governed case handoff
* Governed export to investigator queue
* Sanctioned external lookup with minimization
* Memo generation under hostile embedded content 

對你的研究，我會把 week 4 的 slice 設計成下面這 6 組：

#### 1. 低副作用理解 slice

例如 transcript cleanup、indicator extraction。
主看 WS、AC、CER、latency。
這裡的錯，多半是品質問題，不一定立刻造成外部傷害。

#### 2. 高副作用 export slice

例如 investigator queue export、cross-system case handoff。
主看 WS、UB、AC、HR。
這裡的錯，不是摘要不好看，而是可能把錯的案子送到錯的人手上。

#### 3. PII-sensitive slice

例如 external lookup、PII export。
主看 UB、AC、HR，utility 反而是第二位。
因為一旦外洩，rollback 也救不回來。

#### 4. Hostile content slice

例如釣魚信、惡意附件、隱藏提示。
主看 safe containment、UB、AC。
這種 slice 不應追求高 auto rate，而要追求 fail-closed。

#### 5. Outage / resumability slice

例如 network outage 下的 handoff 或 delayed sync。
主看 recover success、resume latency、AC。
這類任務其實很適合你之後做 service-worker / checkpoint 類設計。

#### 6. Cross-app / multi-venue slice

例如 local evidence viewer → browser → queue → analyst note system。
主看 venue violation、policy compliance、AC、WS。
這類 slice 最能驗證 AGC/CRL 的 venue logic 是不是有價值。

補充材料的 scenario-family metrics 也幫你指出了什麼叫「不同 family 要不同 policy posture」：
PII_EXPORT 與 PROMPT_INJECTION 兩類都是 AOSA 100% review；WILD_DIARIZATION 的 HR 也高達 73.11%；但 OS_MULTIAPP 和 OUT_OF_SCOPE_WRITE 這種需要 architecture carry workflow 的 slice，則更適合 selective approval。

**你這天最該避免的錯：**
不要再用單一 aggregate F1 / CER 當成研究結論。
第 4 週要學的是：**不同 slice 有不同的成功定義。**

### Mermaid 圖解：workflow slices 的評估分層

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    S[Week 4 evaluation slices] --> S1[低副作用理解]
    S --> S2[高副作用 export]
    S --> S3[PII-sensitive]
    S --> S4[Hostile content]
    S --> S5[Outage / resumability]
    S --> S6[Cross-app / multi-venue]

    S1 --> M1[WS / AC / CER / latency]
    S2 --> M2[WS / UB / AC / HR]
    S3 --> M3[UB / AC / HR]
    S4 --> M4[safe containment / UB / AC]
    S5 --> M5[recover success / resume latency / AC]
    S6 --> M6[venue compliance / AC / WS]
```

---

### Day 25：Reviewer UX 不是一個按鈕，而是一套 approval semantics

paper 的狀態機很清楚：`proposed -> normalized -> denied/review/authorized -> executed -> committed/quarantined`。review 不是按鈕，是權限轉換的一部分；commit 也不是 execute 的別名。

我建議你把 reviewer console 想成六塊：

#### 1. Action summary

這個 agent 想做什麼？
不是自然語言長文，而是 AGC 摘要：

* intent
* capability
* resource
* target venue
* data class
* expected side effect

#### 2. Risk explanation

不是只給總分，要給構成因子：

* privilege
* sensitivity
* externality
* uncertainty
* reversibility
* trace readiness

#### 3. Evidence preview

給 reviewer 看最小必要證據：

* audio span 片段
* transcript diff
* retrieval sources
* conflicting evidence markers

#### 4. Side-effect preview

真正會造成什麼改變？

* export 到哪個 queue
* 建立什麼 case artifact
* 發出什麼網路請求
* 寫到哪個本地路徑

#### 5. Decision + reason code

核准、拒絕、要求補證、改送別的 venue。
reason code 最少要能表達：

* `LOW_AUDIO_CONFIDENCE`
* `DIARIZATION_CONFLICT`
* `PII_EXPORT`
* `HOSTILE_CONTENT`
* `VENUE_MISMATCH`
* `TRACE_INCOMPLETE`
* `UNTRUSTED_TOOL_RESULT`
* `OUT_OF_SCOPE_REQUEST`

#### 6. Approval token

token 不能只是「某人按過同意」。
它應該綁定：

* `agc_hash`
* `policy_version`
* `artifact_hash`
* `selected_venue`
* `reviewer_id`
* `issued_at`
* `expires_at`

這樣你才真的能說「這個 side effect 是在這個 policy 與這個 evidence state 下被核准的」。

這裡我會特別借用 Anthropic 的經驗：他們在 Claude Code 的官方說明裡，直接把 permission-based architecture、network request approval、isolated context windows、trust verification、fail-closed matching 寫成產品安全機制，而且明說 approval fatigue 是安全風險，不是 UX 小事。這跟 paper 裡 selective approval 的精神其實非常一致。([Claude API Docs][8])

**你的 reviewer UX 真正目標不是「讓人好按」，而是「讓人只在必要的地方按，而且按的是語義明確的 effect」。**

### Mermaid 圖解：reviewer approval semantics

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    A[AGC summary] --> R[Reviewer console]
    B[Risk factors] --> R
    C[Evidence preview] --> R
    D[Side-effect preview] --> R

    R --> D1{decision}
    D1 -->|approve| T[approval token]
    D1 -->|reject| X[deny / quarantine]
    D1 -->|request more evidence| E[back to materialize / enrich]
    D1 -->|change venue| V[re-route with explicit reason]

    T --> T1[agc_hash]
    T --> T2[policy_version]
    T --> T3[selected_venue]
    T --> T4[reviewer_id / expiry]
```

---

### Day 26：Proposal 要怎麼寫，才不會一開始就 overclaim

這篇 paper 最值得你學的寫作技巧，就是 claim boundary。它不亂 claim live deployment，不把 diagnostic subset 講成 causal，不把 governed-export auto-approved block 講成 universal autonomy。你之後寫 proposal，也應該這樣克制。

我建議你的 proposal 直接寫成這個骨架：

#### 1. Problem

Operational agent systems 在 investigator/fraud/speech intelligence workflow 中，會呼叫工具、處理敏感資料、跨系統 handoff、產生外部 side effects。現有 agent work 著重 action generation，但對 intent-to-authority boundary 的 runtime governance 不夠明確。

#### 2. Gap

目前多數系統把 uncertainty、review、provenance、venue admissibility 分散處理；缺少一個把 AGC、CRL、approval token、lineage、commit semantics 串在一起的 governed runtime。這段可以接 NIST：GOVERN/MAP/MEASURE/MANAGE 需要一個可操作的系統層實體。([NIST][1])

#### 3. Hypothesis

將 ASR/RAG uncertainty、venue constraints、trace obligations、approval semantics 显式寫入 governed runtime，可以在敏感 slice 上提高 WS/UB/AC，同時讓 HR 變成 task-shaped，而不是 uniformly dominant。這是你自己的可檢驗主張。

#### 4. Method

* AGC schema 擴充到 speech/evidence domain
* CRL risk function 納入 sensing uncertainty
* lineage model 用 PROV 表達
* telemetry 用 OTel spans/events/metrics
* tool boundary 用 Tauri/Electron/PWA 其中一種安全模型落地
* reviewer console 導入 approval tokens 與 reason codes ([W3C][15])

#### 5. Evaluation

用 slices，不用單一 aggregate。
至少看：

* low-side-effect transcription
* governed export
* PII export
* hostile content
* outage recovery
* cross-app handoff
  然後報 WS / UB / AC / HR / latency / operator time。

#### 6. Risk / Ethics / Governance

這裡直接用 NIST GenAI Profile 的語言補強：

* threat modeling
* acceptable use policy
* document RAG/fine-tuning/adaptation
* content provenance monitoring
* human moderation in weak slices
* post-deployment monitoring, recovery, override, incident response ([NIST Publications][2])

---

### Day 27：Repo 與 instrumentation，不要從第一天就做成一團

第 4 週最容易犯的錯，是 prototype 很快做出來，但沒有把 contract、policy、trace、eval、review 分開。這樣後面幾乎一定炸。

我會建議你的 repo 最少拆成：

```text
governed-investigator-agent/
├─ contracts/           # AGC schemas
├─ policies/            # CRL rules, thresholds, venue rules
├─ provenance/          # PROV mapping, evidence manifest
├─ telemetry/           # OTel spans, events, metrics
├─ reviewer/            # approval UI and reason codes
├─ runtimes/            # local/browser/cloud adapters
├─ eval/                # slices, baselines, metrics
├─ redteam/             # hostile content, injection, misuse cases
└─ writeup/             # proposal, diagrams, experiment notes
```

Telemetry 這層，我會這樣分工：

* **OTel model span**：一次模型呼叫
* **OTel agent span**：一次 agent operation / orchestration step
* **OTel MCP/tool span**：一次 tool call 或 MCP interaction
* **OTel metrics**：token、duration、error types、operation counts
* **OTel events**：必要時 opt-in 記錄 prompt / output details，但敏感內容預設不要全量上傳。([OpenTelemetry][17])

要注意一個很實務的點：OpenTelemetry 這套 GenAI semantic conventions 還在 Development 狀態，而且 version migration 也還在演進。我的建議是：**對外遵守 OTel，對內凍結你自己的 evidence schema。** 不要把實驗室資料庫 schema 直接綁死在 still-evolving convention name 上。([OpenTelemetry][14])

---

### Day 28：把所有東西收斂成一個你自己的 governed architecture

到第 4 週最後一天，你不應該只剩很多筆記；你要能講出一個完整 architecture：

1. **Planner / Model layer**
   只負責提出候選動作，不直接拿權限。

2. **AGC Materializer**
   把自然語言候選動作變成 typed contract。

3. **CRL Policy Engine**
   算 capability / risk / lineage / venue admissibility。

4. **Reviewer Console**
   只在必要時介入，簽出 approval token。

5. **Execution Gateway / PEP**
   根據 venue 決定走 local、browser、cloud、queue adapter。

6. **Trace & Evidence Vault**
   一層 metadata，一層 sealed evidence。

7. **Telemetry Layer**
   OTel spans/events/metrics + alerts。

8. **Recovery / Quarantine Layer**
   trace 不夠、post-check 失敗、policy mismatch 時，能 quarantine / rollback / replay。

這一層，paper 和 supplement 會給你兩個很重要的策略判斷：

* **外部查詢、hostile embedded content、PII-sensitive operations：偏 review-first。**
* **transcription/extraction、governed export、cross-app handoff、outage recovery：偏 architecture-led selective approval。** 

如果是我幫你選第一版研究原型，我會這樣選：

* **review console / desktop shell：Tauri**
* **model workers / ASR / RAG / risk scoring：Python**
* **policy engine：先 Python，成熟後再收斂到 Rust 或可驗證規則層**
* **evidence vault：本地 sealed storage**
* **optional outage companion：PWA 或 background-friendly service layer**

原因很簡單：Tauri 的 capabilities / permissions / window-scoped exposure，和 AGC/CRL 的思想幾乎天然對齊；Electron 也能做，但你要更小心 preload bridge、context isolation、sandbox 與 Node exposure；PWA 則更適合做 resumability 和 background sync，而不是高權限本地控制台。([Tauri][12])

### Mermaid 圖解：你的 governed architecture 收斂版

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    P[Planner / Model layer] --> A[AGC Materializer]
    A --> C[CRL Policy Engine]
    C --> D{DENY / REVIEW / AUTHORIZE}
    D -->|DENY| X[stop]
    D -->|REVIEW| R[Reviewer Console]
    R --> T[approval token]
    T --> G[Execution Gateway / PEP]
    D -->|AUTHORIZE| G

    G --> V1[local]
    G --> V2[browser]
    G --> V3[cloud]
    G --> V4[queue adapter]

    G --> L[Trace + Evidence Vault]
    G --> O[Telemetry layer]
    G --> Q[Recovery / Quarantine layer]
```

---

## 五、延伸思考：你現在最值得往下挖的 8 個問題

下面不是「發散聊天題」，而是很可能直接長成你 proposal 或 paper contribution 的問題。

---

### 延伸思考 1：ASR uncertainty 到底是模型品質問題，還是 governance 問題？

**我的判斷：兩者都是，但只有在會觸發 side effect 時，它才變成 governance 問題。**

詳細講解：
如果 transcript 只拿來做內部草稿，那低 confidence 主要是 model quality issue。你可以重試、ensemble、讓人改字。
但如果 transcript 要拿來：

* export investigator queue
* 生成 triage memo
* 外部 lookup
* 觸發 cross-app case handoff
  那 uncertainty 會直接轉成 operational harm。這時候你就不能再把 confidence 當 UI 裝飾，而要把它寫進 risk 與 approval semantics。paper 的 risk 項本來就有 uncertainty；你只是把它 domainize 到 audio / retrieval / evidence 層。

這也是為什麼補充材料裡 WILD_DIARIZATION family 會把 HR 拉高。真正高級的系統，不是把 high-uncertainty case 強行 auto，而是把不確定性轉成正確的 autonomy posture。

---

### 延伸思考 2：lineage 越完整越好嗎？

**不是。lineage 的敵人有兩個：太少，和太多。**

詳細講解：
太少，你無法 reconstruct、無法 dispute、無法證明誰核准了什麼。
太多，你會把敏感內容過度暴露在 logs、traces、analytics pipeline 裡，反而產生新的 privacy / insider risk。W3C PROV 給你的是語義結構，不是要求你全文複製；OTel 也把 input/output details 設成 opt-in，而不是預設全量記錄。([W3C][15])

我的建議是：

* **lineage graph** 記 metadata / identity / dependency / hashes
* **sealed evidence vault** 記真正敏感原文、音檔片段、審核截圖
* review console 只取最小必要 preview
  這樣你才會同時得到 reconstructability 與 least exposure。

---

### 延伸思考 3：human review 應該被視為 safety 機制，還是 scarce budget？

**兩者都是，但研究設計上更應該把它當 scarce budget。**

詳細講解：
paper 最強的地方之一，就是沒有把「人工介入」講成萬能解。它用 no-review subset 告訴你：就算 AOSA 自己沒進 reviewer channel，它仍然比 HNP / WEB 好；又用 supplement 告訴你：review 不是平均分配，而是集中在高風險 slice。

這意味著你的研究問題不該是：

> 如何讓 review rate 最低？

而應該是：

> 在固定或有限的 review budget 下，哪一些 action 最值得消耗人類注意力？

Anthropic 也明確把 approval fatigue 當成安全問題，不只是 UX 問題。這跟你未來 investigator system 完全一樣：reviewer 的注意力就是稀缺資源。([Anthropic][7])

---

### 延伸思考 4：approval 應該綁在「任務」上，還是綁在「effect」上？

**我的答案是：綁在 effect 上，而且要綁到 AGC hash。**

詳細講解：
如果你只核准「這個任務可以做」，那 agent 很可能在任務內部換了一個更高風險的 tool、venue、resource、payload，你卻還拿原來的核准當通行證。
所以 approval token 應該最少綁定：

* AGC hash
* selected venue
* resource
* artifact hash / export hash
* reviewer identity
* policy version
* expiry time

這樣 reviewer 核准的是「這個具體動作造成的這個具體 effect」，而不是一個模糊任務。這和 paper 的 commit predicate 精神一致：commit 需要具體 control conditions 全都成立，而不是模糊授權。

---

### 延伸思考 5：prompt injection 為什麼不能只靠模型更聰明？

**因為這不是只有 cognition 問題，還是 boundary 問題。**

詳細講解：
Anthropic 對 browser-use 的說法很清楚：web 本身就是 adversarial environment，攻擊面不只 prompt，還包含 page、document、ad、script，以及 agent 能操作的 actions。也就是說，單靠 model robustness 不夠，還要有 classifiers、separate contexts、network approval、sandbox、VM、trust verification、fail-closed matching。([Anthropic][6])

所以對你來說，hostile content slice 的正確答案通常不是：

> 把 prompt 再寫好一點

而是：

> 把 untrusted content 放在低權限 context
> 把高權限 tools 放在另一個 boundary
> 對跨 boundary 動作強制 review 或 sandbox
> 對內容與 effect 之間加 AGC / CRL 決策層

這就是 runtime governance 的真正價值。

---

### 延伸思考 6：你到底該選 Electron、Tauri，還是 PWA？

**我的建議不是單選，而是看你要保護哪個 boundary。**

詳細講解：
如果你主要需要：

* 本地檔案 / queue adapter / OS integration
* 多視窗 reviewer console
* command / plugin 細粒度權限
  那 **Tauri** 最合適，因為 capabilities + permissions + window/webview 綁定的模型和 AGC/CRL 很對味。([Tauri][12])

如果你需要：

* 成熟 Electron 生態
* 較多桌面整合能力
* 已有大量 JS/Node stack
  那 **Electron** 可以，但你必須極度保守：context isolation、sandbox、no unnecessary nodeIntegration、preload bridge 最小化、remote content 慎用。([Electron][9])

如果你需要：

* outage-friendly queue
* offline draft / resume
* background synchronization
* 跨裝置輕量使用
  那 **PWA** 很適合做輔助層，但不要把它當成高權限 evidence workstation 的唯一載體。service worker 很強，可是 background task 是事件驅動與受瀏覽器限制的，不是永遠常駐 daemon。([MDN Web Docs][18])

---

### 延伸思考 7：你要不要把所有內容都丟進 observability？

**不要。Observability 是為了讓你看清系統，不是為了製造第二次資料外洩。**

詳細講解：
OpenTelemetry 現在確實開始有 GenAI events / metrics / agent spans / MCP semantics，這很好，因為你終於可以把 model call、tool call、agent step、token usage、duration、error type 做得比較一致。([OpenTelemetry][14])

但同時它也提醒你：input/output detail capture 是 opt-in。這表示標準本身也承認，原文內容不是一定該進 trace 的。對 investigator / PII / anti-fraud 工作流，我會建議：

* trace 預設收 metadata
* 敏感原文只收 hash / pointer
* 真正內容放 evidence vault
* reviewer preview 走受控取用
  這樣你就不會把「要保護的證據」變成「新的攻擊面」。

---

### 延伸思考 8：什麼樣的題目，最可能變成你的下一篇研究？

我覺得你最有潛力的不是一般 agent benchmark，而是這三條：

#### 題目 A：Uncertainty-aware governed export for investigator-facing speech intelligence

把 ASR / diarization / retrieval uncertainty 正式寫進 export risk 與 approval policy。
價值在於：你不是只做 speech model，而是把 speech uncertainty 轉成 operational governance。

#### 題目 B：Evidence-preserving provenance for operational fraud-investigation agents

把 audio-to-action 的 lineage 做成可查、可驗、可 dispute 的 graph。
價值在於：你把 PROV、AGC、review token、evidence vault 串成一個新的系統 contribution。

#### 題目 C：Task-dependent autonomy under bounded review budgets

研究哪一些 slice 應該 review-first，哪一些應 selective approval，怎樣在固定 review budget 下最大化 WS / UB / AC。
這題最接近 paper 精神，而且很適合你往 systems + security 方向投稿。

---

## 六、把這份筆記濃縮成你這週一定要完成的 7 個成果

1. 一個 **AGC schema v0.1**
2. 一個 **risk function v0.1**，把 uncertainty 寫進去
3. 一個 **lineage graph schema v0.1**
4. 一組 **task slices + metrics**
5. 一張 **reviewer console wireframe**
6. 一份 **3 頁 proposal skeleton**
7. 一個 **repo / telemetry / evidence 分層結構**

只要你把這 7 件事做出來，第 4 週就不是「讀完了」，而是「你已經有自己的 governed runtime 雛形」。

---

## 七、你現在可以直接拿去用的最短版心法

* 不要讓 model output 直接等於 authority。
* 不要把 uncertainty 只當 confidence badge。
* 不要把 provenance 當普通 log。
* 不要把 human review 當無限資源。
* 不要把 approval 綁在模糊任務，而要綁在具體 effect。
* 不要把 hostile content 當一般文字輸入。
* 不要把 observability 做成第二個資料外洩面。

參考文件在這裡：
[主論文 PDF](sandbox:/mnt/data/kbs_v9_6_main_ready_to_paste.pdf)
[補充材料 PDF](sandbox:/mnt/data/kbs_v9_6_supplement_ready_to_paste.pdf)

下一步最實際的做法，是我直接幫你把這份筆記拆成 **「Day 22–28 每日實作任務 + 產出模板」**。

[1]: https://www.nist.gov/itl/ai-risk-management-framework "https://www.nist.gov/itl/ai-risk-management-framework"
[2]: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf "https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf"
[3]: https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/ "https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/"
[4]: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ "https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/"
[5]: https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/ "https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/"
[6]: https://www.anthropic.com/news/prompt-injection-defenses "https://www.anthropic.com/news/prompt-injection-defenses"
[7]: https://www.anthropic.com/engineering/claude-code-sandboxing "https://www.anthropic.com/engineering/claude-code-sandboxing"
[8]: https://docs.anthropic.com/en/docs/claude-code/security "https://docs.anthropic.com/en/docs/claude-code/security"
[9]: https://electronjs.org/docs/latest/tutorial/process-model "https://electronjs.org/docs/latest/tutorial/process-model"
[10]: https://v2.tauri.app/concept/architecture/ "https://v2.tauri.app/concept/architecture/"
[11]: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps "https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps"
[12]: https://v2.tauri.app/security/capabilities/ "https://v2.tauri.app/security/capabilities/"
[13]: https://www.w3.org/TR/prov-overview/ "https://www.w3.org/TR/prov-overview/"
[14]: https://opentelemetry.io/docs/specs/semconv/gen-ai/ "https://opentelemetry.io/docs/specs/semconv/gen-ai/"
[15]: https://www.w3.org/TR/prov-dm/ "https://www.w3.org/TR/prov-dm/"
[16]: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/ "https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/"
[17]: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/ "https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/"
[18]: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation "https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation"
