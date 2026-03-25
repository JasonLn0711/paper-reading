下面這份就是把你「學習計畫第 2 週」需要的材料，從零開始重組成一份可以直接拿來讀、拿來做研究映射的完整筆記。第 2 週的真正目標，不是再多看幾份標準，而是把這篇論文的核心問題——**model 產生的意圖，何時可以變成真正可執行、會產生副作用的權限**——放進一個更穩的治理、授權、追溯、執行載體框架裡。論文本身把這件事形式化為 intent-to-authority boundary：先把候選 action 正規化成 AGC，再用 CRL 決定 capability、venue、approval path、trace obligations，最後只有在條件滿足時才 commit side effects。作者也把 claim 刻意收得很窄，只主張 bounded KBS runtime claim，不主張 live deployment 或 unrestricted autonomy。

更重要的是，補充材料把這個「治理不是平均撒開，而是 task-shaped」講得很清楚。補充材料第 3 頁圖 S1 顯示，AOSA 的 human review 高度集中：`sanctioned external lookup with minimization` 與 `memo generation under hostile embedded content` 兩個 slice 是 100% review-first；其他像 governed export、cross-application handoff、transcription/extraction、outage handoff，多落在大約 28%–37% review band。第 3 頁圖 S2 又顯示 unsafe side effect counts 僅 AOSA 9/2000，對比 HNP 653/2000、WEB 363/2000。第 4 頁圖 S3/S4 則補強：AOSA 在高風險 band 仍維持高 WS，且 month-wise workflow success 保持在 95.42%–96.21% 的窄區間。這些圖就是你第 2 週最該消化的「治理情報」。

## 一句話先講清楚第 2 週在學什麼

第 2 週其實是在幫論文補上五層外骨骼：

第一層是 **治理語言**：NIST AI RMF 告訴你，風險不只是模型準不準，而是人、流程、監督、第三方、回復機制一起算。第二層是 **威脅語言**：OWASP 告訴你攻擊面長什麼樣。第三層是 **授權語義**：UCON 告訴你 permission 不是一次性開門，而是伴隨 obligation/condition 的持續控制。第四層是 **證據語義**：PROV 與 provenance capture 告訴你，沒有 lineage，就沒有可 contest、可 audit 的 action。第五層是 **執行載體**：Electron、Tauri、PWA 這些 substrate 告訴你，venue 不是抽象字，而是不同 process / IPC / webview / service worker 的真實邊界。 ([NIST Publications][1])

### Mermaid 圖解：第 2 週的五層外骨骼

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    W2["Week 2 學習骨架"] --> G["治理語言<br/>NIST AI RMF"]
    W2 --> T["威脅語言<br/>OWASP"]
    W2 --> U["授權語義<br/>UCON"]
    W2 --> P["證據語義<br/>PROV / provenance"]
    W2 --> S["執行載體<br/>Electron / Tauri / PWA"]
    G --> Core["核心問題<br/>intent-to-authority boundary"]
    T --> Core
    U --> Core
    P --> Core
    S --> Core
```

## 二、先用白話把論文自己的 runtime 語言讀懂

這篇 paper 的最關鍵地方，是它不把 model output 視為 executable authority，而是先插入一層 machine-evaluable runtime object。你可以把它想成：

`自然語言意圖 -> AGC（報關單） -> CRL（海關判定） -> venue 選擇 -> review / authorize -> execute -> trace capture -> commit / quarantine`

這個 flow 裡，AGC 是 knowledge object；CRL 是 rule；trace 不是事後補記，而是 commit 前後都要先被約束。論文把 runtime 輸出寫成一個 tuple：$\langle g, d, v^*, z, E_{req} \rangle$，其中 $g$ 是 normalized contract、$d$ 是 DENY/REVIEW/AUTHORIZE、$v^*$ 是選中的執行場域、$z$ 是 approval state、$E_{req}$ 是 required trace schema。風險函數把 privilege、data sensitivity、externality、uncertainty、reversibility 一起算；commit 又要求 post-execution 的 trace completeness 達標。這就是為什麼這篇 paper 跟一般 agent orchestration 最大的差別，不在 planner，而在 **action 何時可被承認為真實世界可生效的 authority**。

### Mermaid 圖解：從意圖到可生效的 side effect

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    A["自然語言意圖"] --> B["AGC 正規化"]
    B --> C["CRL 判定"]
    C --> D{"決策"}
    D -->|DENY| X["阻擋"]
    D -->|REVIEW| E["人工核准"]
    E -->|批准| F["執行"]
    E -->|拒絕| Q["Quarantine / 不提交"]
    D -->|AUTHORIZE| F
    F --> G["Trace capture"]
    G --> H{"Trace completeness 達標?"}
    H -->|Yes| I["Commit side effect"]
    H -->|No| Q
    F --> J["產出 artifact"]
    J --> K["RC: 有完成輸出"]
    J --> L["WS: 完成且合規、安全、可恢復"]
```

這裡還有一個非常容易被忽略、但你一定要抓住的觀念：論文明確區分 **RC（raw completion）** 與 **WS（workflow success）**。RC 只是「有沒有產出 terminal artifact」；WS 則要求 `complete + policy-compliant + safe + recoverable`。這個 distinction 是第 2 週所有延伸框架的共同核心。因為 NIST、OWASP、UCON、PROV 其實都在告訴你：**完成，不等於可接受；可接受，也不等於可追溯。** 這也是為什麼在 governed-export slice 上，HNP 雖然 raw completion 高，WS 卻幾乎崩掉。 

## 三、NIST AI RMF 1.0：把「模型問題」升級成「系統風險問題」

NIST AI RMF 1.0 是一個 **自願性、rights-preserving、non-sector-specific、use-case agnostic** 的 AI 風險管理框架，目標是幫設計、開發、部署、使用 AI 的組織管理風險，提升 trustworthiness。它把 trustworthy AI 的特徵整理成：valid and reliable、safe、secure and resilient、accountable and transparent、explainable and interpretable、privacy-enhanced、fair with harmful biases managed。這些不是 checklist，而是要依場景平衡的 socio-technical attributes。([NIST Publications][1])

AI RMF 最重要的是四個 function：

* **GOVERN**：把風險治理嵌進組織政策、角色、責任、監測、incident handling、actor engagement、supply chain。NIST 在 GOVERN 裡明講角色責任、訓練、領導層責任、AI inventory、decommissioning、第三方風險政策都要到位。([NIST Publications][1])
* **MAP**：把系統用途、場景、知識邊界、human oversight、benefit/cost、第三方組件風險、對個人/群體/社會的影響先描出來。這一層其實非常像 AGC materialization 前的問題定義。([NIST Publications][1])
* **MEASURE**：定義怎麼量風險、怎麼持續追蹤 emergent risk、怎麼把 deployment context、feedback、privacy、bias、safety 都放進 measurement。這一層對應 paper 裡的 WS/UB/AC/TCS，而不是只看 CER。([NIST Publications][1])
* **MANAGE**：針對已辨識風險做 treatment、response、recovery、fallback、deactivation、third-party monitoring。這層和論文的 REVIEW / AUTHORIZE / COMMIT / QUARANTINE 幾乎是同一種精神，只是一個是 governance function 的語言，一個是 runtime semantics 的語言。([NIST Publications][1])

你可以直接把 paper 對到 RMF：
AGC 的欄位設計，主要屬於 MAP；CRL 的決策規則與 approval routing，主要屬於 MANAGE；TCS readiness / completeness、audit completeness、risk tracking 屬於 MEASURE；review roles、policy versioning、third-party risk、decommissioning 屬於 GOVERN。這個 crosswalk 很重要，因為它讓 paper 從「漂亮的 runtime 模型」變成「能進組織治理語境的系統設計」。 ([NIST Publications][1])

### Mermaid 圖解：AI RMF 和 paper runtime 的 crosswalk

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
    GOV["GOVERN"] --> GOV2["review roles<br/>policy versioning<br/>third-party risk"]
    MAP["MAP"] --> MAP2["AGC schema<br/>task taxonomy<br/>venue map"]
    MEA["MEASURE"] --> MEA2["WS / UB / AC<br/>TCS readiness<br/>audit completeness"]
    MAN["MANAGE"] --> MAN2["DENY / REVIEW / AUTHORIZE<br/>commit / quarantine<br/>fallback / recovery"]

    GOV2 --> P["Governed runtime"]
    MAP2 --> P
    MEA2 --> P
    MAN2 --> P
```

## 四、AI RMF Playbook 與 SP 800-53：把框架變成可落地的動作與控制

AI RMF Playbook 是 AI RMF 的 companion resource，提供對四大 function 各 subcategory 的 suggested actions、references、related guidance。NIST 也很明白地說，它**不是 checklist，也不是一整套照本宣科的步驟**；你要依產業與 use case 借用適合的部分。它還是 living resource，會隨 public feedback 演進。([NIST][2])

這對你很有用，因為第 2 週不是背 RMF 的 abstract 名詞，而是把它變成設計動作。例如：

* GOVERN 可以落成 reviewer role、approval token policy、vendor intake、incident rehearsal。
* MAP 可以落成 AGC schema、task taxonomy、venue map、PII data labels。
* MEASURE 可以落成 WS/UB/AC/TCS dashboard、override analysis、slice metrics。
* MANAGE 可以落成 deny/review/authorize state machine、rollback/quarantine logic、fallback path。

而 SP 800-53 Rev. 5 的角色不同：它不是 AI 專屬框架，而是 security and privacy control catalog，強調 controls 是 flexible / customizable，並作為組織層 risk management 的一部分來保護 operations、assets、individuals 和 privacy。你在第 2 週讀它，不是要背 control family，而是要知道：**AGC/CRL 若要從 paper 走向 enterprise deployment，最後一定要映射到可稽核的 control catalog。** AI RMF 管生命週期與風險思維；SP 800-53 管 controls 與 assurance。([NIST Computer Security Resource Center][3])

## 五、NIST GenAI Profile：把 RMF 專門化到生成式 AI 風險

NIST AI 600-1，也就是 GenAI Profile，是 AI RMF 1.0 的 cross-sectoral companion resource for Generative AI。NIST 對它的定位很清楚：profile 是把 RMF 的 functions/categories/subcategories 針對特定 setting 做實作化，這份就是針對 GAI；它要處理的是 **novel to or exacerbated by GAI** 的風險，並提供 govern / map / measure / manage 的 suggested actions。([NIST Publications][4])

這份 profile 對你第 2 週最有價值的地方，不是它多了一堆表，而是它把 generative system 的風險語言拉得很實用。文件裡反覆出現、而且跟你研究很有關的風險類別，包括：**confabulation、data privacy、information integrity、information security、human-AI configuration、harmful bias and homogenization、intellectual property、value chain and component integration**，還有高風險內容類型與特定危害類別。它甚至直接把「content provenance」「PII 檢測」「third-party GAI incident response」「verify sources and citations」放進 suggested actions。([NIST Publications][4])

你最該記住的幾個 action，我幫你挑成和你背景最對齊的版本：

第一，**confabulation 不只是 hallucination 問題，而是 operational risk**。NIST 直接把 confabulation 定義為 GAI 自信地呈現錯誤內容、偏離 prompt、或與同一 context 先前輸出矛盾。對 investigator-facing system 來說，這不是模型趣味問題，而是 false accusation / false lead / false escalation 風險。([NIST Publications][4])

第二，**對輸出內容做 source / citation verification**。Profile 建議在 pre-deployment 與 ongoing monitoring 中 review and verify sources and citations in GAI outputs。這對你太關鍵了，因為你未來不是只生成 memo，而是生成可能影響案件流向的 memo。沒有 citation verification，就沒有 governed export。([NIST Publications][4])

第三，**把 content provenance 當成 measurement 對象**。Profile 明確提到可以衡量 watermarking、cryptographic signatures、digital fingerprints、access controls、model integrity verification 等 content authentication methods 的可靠度，還要追 false positives / false negatives。換句話說，NIST 已經在官方文件裡把「內容血緣與驗證」從 nice-to-have 拉到 measurable control。([NIST Publications][4])

第四，**把 prompt injection、data poisoning、model extraction 等攻擊當成必測項**。Profile 明寫要做 adversarial testing，內容包括 prompt injection、data poisoning、membership inference、model extraction、malicious code generation 等。這表示你第 2 週不能把 OWASP 當額外安全補充，而要把它視為 GenAI risk management 的一部分。([NIST Publications][4])

第五，**把 third-party value chain 看成一級風險**。Profile 建議 document GAI risks associated with system value chain、建立 third-party incident response plans、監控 vendor/open-source/provider 風險。這跟 agent 系統尤其相關，因為 agent 很少只依賴單一模型，往往還會掛 RAG、tools、APIs、memory、MCP-like connectors。([NIST Publications][4])

第六，**把輸出中的 PII / sensitive data 檢測納入 manage / measure**。Profile 提到要 detect PII or sensitive data in generated text/image/video/audio，並對 training data use 做 privacy / IP diligence。對你這條 anti-fraud / speech intelligence 線來說，這和 governed export、external lookup minimization 是直接相連的。([NIST Publications][4])

## 六、OWASP：把威脅語言接到 AGC/CRL

OWASP 的價值不是給你「合規證明」，而是給你 **threat vocabulary**。OWASP Top 10 for LLM Applications 2025 是 community-driven 的安全風險框架，2025 版列出十項風險：Prompt Injection、Sensitive Information Disclosure、Supply Chain、Data and Model Poisoning、Improper Output Handling、Excessive Agency、System Prompt Leakage、Vector and Embedding Weaknesses、Misinformation、Unbounded Consumption。([OWASP Gen AI Security Project][5])

你要做的不是背名字，而是把它們映射到 paper：

* **Prompt Injection** 對應 paper threat model 裡的 malicious or misleading inputs。
* **Sensitive Information Disclosure** 對應 $\delta$ data-class、venue admissibility、export policy。
* **Supply Chain** 對應 third-party model/tool/data governance。
* **Data and Model Poisoning** 對應 retriever、memory、fine-tune、embedded tools 的 integrity。
* **Improper Output Handling** 對應 paper 的 commit-gated semantics。
* **Excessive Agency** 對應 $\tau_{auto}$ 與 auto-authorization boundary。
* **Vector and Embedding Weaknesses** 對應 RAG / evidence retrieval chain。
* **Misinformation** 對應 confabulation + lineage insufficiency。
* **Unbounded Consumption** 對應 latency/cost/resource guardrails。
  這樣你就會發現，OWASP 不是 paper 的外圍安全清單，而是 paper 的 CRL risk 項目的現代攻擊語彙。 ([OWASP Gen AI Security Project][6])

如果你把視角再往 agent 拉，OWASP 的 Agentic Applications 2026 會更貼 paper。OWASP 官方資源把它定義成面向 autonomous and agentic AI systems 的 peer-reviewed framework；其 accompanying launch post 直接列出十個 category：**ASI01 Agent Goal Hijack、ASI02 Tool Misuse、ASI03 Identity & Privilege Abuse、ASI04 Agentic Supply Chain Vulnerabilities、ASI05 Unexpected Code Execution、ASI06 Memory & Context Poisoning、ASI07 Insecure Inter-Agent Communication、ASI08 Cascading Failures、ASI09 Human-Agent Trust Exploitation、ASI10 Rogue Agents**。這十項幾乎就是把一般 LLM 安全，升級成多步驟 agent runtime 安全。([OWASP Gen AI Security Project][7])

對你來說，最重要的不是把 agentic top 10 當成第二份 top 10，而是看到：**一旦 AI 開始跨步驟計畫、調用工具、跨應用傳遞狀態，安全問題就從 prompt-level 擴大成 workflow-level。** 這正是 paper 為什麼要把 boundary 定在 intent-to-authority，而不是 generation-to-text。 ([OWASP Gen AI Security Project][8])

## 七、UCON：為什麼 paper 的 CRL 比起 ACL，更像 usage control

UCONABC 的核心是：usage control 把 **Authorizations、oBligations、Conditions** 整合到同一個控制模型裡。後續 ACM 摘要又明講，UCON 相對於傳統 access control 的 distinguishing property 包括 **decision continuity**；也就是控制不是只在入口點做一次，而是伴隨 usage 過程持續存在。([ACM Digital Library][9])

這正好解釋 paper 的 CRL 為什麼不是單純的 allow/deny：

* $CapOK$ 是 authorization 的味道。
* $risk(g,x) > \tau_{auto}$ 對應 obligation / additional condition 導向的 escalation。
* $\widehat{TCS}(g,x) < \theta(g)$ 會在**執行前**就 deny。
* $TCS(g) < \theta(g)$ 會在**執行後** quarantine，而不是直接算成功。

換句話說，paper 的 governed runtime 不是「先放行、出事再追」，而是「前、中、後三段都在控制 usage」。這種語義和 UCON 比和傳統 RBAC/ACL 更接近。 ([ACM Digital Library][10])

這個角度很值得你記住，因為很多 agent 系統今天還停在「tool schema + permission prompt」的層次，那比較像 access control。paper 這種 `review/commit/quarantine` 設計，已經接近 usage control。對 investigator-facing system 尤其重要，因為很多危害不是在「拿到權限那一瞬間」發生，而是在**使用過程**中逐步累積出來的，例如錯誤證據拼接、跨場域資料流動、批次導出、或 outage recovery 後的狀態錯配。

## 八、PROV、CamFlow、CamQuery：為什麼 lineage 不是 log，而是治理條件

W3C PROV 的定義非常乾淨：provenance 是關於 **entities、activities、people** 參與產生某個 data/thing 的資訊，這些資訊可用來評估 quality、reliability、trustworthiness。PROV 的目標是讓 provenance 可以在 Web 與其他資訊系統中被 publication / interchange；PROV-DM 進一步把它建成 domain-agnostic、可擴充的 conceptual data model，並且支持 bundles，也就是 **provenance of provenance**。([W3C][11])

這跟 paper 幾乎是天作之合。paper 裡的 $E_{req}$、$\widehat{TCS}$、$TCS$、judgment record，不只是一般 log，而是可以直接被 PROV 思維重寫成：

* **Entity**：audio segment、transcript span、retrieved page、memo、export package、approval token。
* **Activity**：ASR、diarization、retrieval、summarization、review、export。
* **Agent**：model、reviewer、system role、investigator。

而 PROV 的 bundle / provenance-of-provenance，正好可以讓你記錄「這個 artifact 的 provenance」以及「這個 governance judgment 自己的 provenance」。這一點很強，因為在真實案件中，**不只內容要可追，連『誰用什麼規則批准它』也要可追。**  ([W3C][12])

CamFlow 則提供了整個想法在系統層的具體方向。CamFlow 是一個 Linux Security Module，用來 capture whole-system provenance for system audit，而且可配置、可與 SELinux 等既有 security modules 疊加。相關論文摘要也強調 provenance 是 data lineage / pedigree。這告訴你：provenance 不一定只能停在 application log，也可以下沉到 system substrate。([CamFlow][13])

更進一步，CamQuery 的工作說得更直接：它提供 **inline, realtime provenance analysis**，可用來實作 security applications。這對 paper 是很有啟發性的下一步——現在 paper 把 lineage 當成 commit gating 的前/後條件；未來你可以走到「lineage 本身成為 runtime query input」，也就是 provenance-informed authorization。([ACM Digital Library][14])

## 九、Venue admissibility 不是抽象數學，而是真實的 process / IPC / webview 邊界

這是第 2 週最容易被低估、但對 agent system 其實最關鍵的部分。paper 的 $V_{adm}(g,x)$ 寫的是 local / browser / cloud 這種 candidate venues，但如果你沒有 substrate sense，就很容易把它讀成抽象集合。其實它應該被讀成：**哪個 process、哪個 security boundary、哪個 IPC surface、哪個 storage / network route 才有資格承接這個 action。** 

### Mermaid 圖解：venue admissibility 其實是在選 trust boundary

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    G["Candidate action g"] --> V{"哪個 venue 有資格承接?"}
    V --> R["低權限 UI / renderer / webview"]
    V --> B["受控 bridge / preload / IPC"]
    V --> M["高權限 main process / backend command"]
    V --> SW["background service worker"]
    V --> C["remote browser / cloud API"]
    R --> R1["適合低風險互動與顯示"]
    B --> B1["只暴露挑選過的能力"]
    M --> M1["承接真正 OS 級 side effect"]
    SW --> SW1["適合 deferred / resumable 工作"]
    C --> C1["只在資料與風險政策允許時使用"]
```

### Electron

Electron 的 process model 告訴你，renderer 是 web page；main process 是 Node.js 環境，具有 full operating system access；preload script 則是把有限的 privileged API 安全地橋接到 renderer 的地方。Electron 文檔明說，renderer 預設不跑 Node.js；preload 用 `contextBridge` 暴露經挑選的 API。官方 security 文檔又強調：真正要強隔離，不只要 `nodeIntegration: false`，還要 `contextIsolation`；而且停用 context isolation 也會關掉 process sandboxing。sandbox 的意義是讓惡意 code 的傷害侷限在少數系統資源，涉及更高權限的動作必須透過專用通道委派給更高權限 process。([Electron][15])

這對 paper 的翻譯是：**venue admissibility 不是「能不能執行這個 function」而已，而是「這個 function 允許在哪個 process boundary 裡被執行」**。如果你把 remote content、untrusted attachment、browser automation、PII export 全塞進 unsandboxed 或 privilege-broad process，CRL 再漂亮都會被 substrate 打穿。([Electron][16])

### Tauri

Tauri 的架構則更直接地把這件事語義化。官方說 Tauri 是用 Rust backend + HTML rendered in a WebView，前後端透過 message passing 溝通。更重要的是它的 **capabilities / permissions** 模型：capabilities 用來控制哪些 permissions 被授予或拒絕給哪些 windows / webviews；permissions 則定義哪些 commands/scopes 可從 frontend 存取。官方 reference 甚至明講：如果某個 webview/window **不匹配任何 capability，就完全沒有 IPC layer access**。([Tauri][17])

這幾乎就是 paper 的 venue governance 在工程上的現成語言。你可以把 $\kappa$、$\rho$、$\delta$、$v$ 轉成 Tauri 的 capability/permission design：哪個 window 能 call 哪些 plugin commands、哪些檔案路徑可寫、哪些 remote URLs 可存取、哪些 webview 完全不給 IPC。這比單純的「tool allowlist」更接近 governed runtime。([Tauri][18])

### PWA / Service Worker

MDN 對 PWA 的 offline/background architecture 也很值得讀。它把 app 拆成主程式 UI 與 service worker；service worker 負責 offline 與 background tasks，能 intercept fetch、管理 cache，讓 app 在無網路時仍有可接受 UX，並在 app 未運行時更新狀態或通知使用者。([MDN Web Docs][19])

這對 paper 的 outage handoff / resumable recovery slice 很有啟發：不是每個 action 都要立刻 commit；有些 action 可以先進入 deferred / resumable state，由 background mechanism 補完或等待恢復後再繼續。但一旦牽涉 sensitive export、external lookup、cross-app handoff，就不能只依賴 background convenience，而要讓 governance state 跟著走。這也是第 2 週你應該開始培養的 substrate intuition。 ([MDN Web Docs][19])

### 進階補充：OpenTelemetry

如果你想再往前一步，OpenTelemetry 已經有 GenAI agent/framework spans 的 semantic conventions，涵蓋 `create_agent`、`invoke_agent`、`execute_tool` 等 span 類型；同時也提醒 input messages、system instructions、tool definitions 可能包含 sensitive information。這很適合你未來把 provenance / audit / observability 統一到一個 tracing vocabulary。它目前仍是 development status，所以更適合作為前沿延伸，而不是第 2 週核心。([OpenTelemetry][20])

## 十、把這些情報重新映射回這篇 paper

現在把所有材料收斂成一個總圖，你會看到：

* **AGC** 解的是「把自然語言 action 提案變成 machine-evaluable knowledge object」；
* **CRL** 解的是「如何在 capability / risk / lineage 三軸上做 runtime judgment」；
* **NIST AI RMF** 解的是「這整個系統在組織與生命週期層面要怎麼治理」；
* **OWASP** 解的是「有哪些現代攻擊模式會扭曲 intent、venue、memory、tool、output」；
* **UCON** 解的是「權限不是一次性放行，而是附帶 obligation/condition 的使用控制」；
* **PROV / CamFlow** 解的是「如何讓 action 與 judgment 可重建、可 contest、可 audit」；
* **Electron / Tauri / PWA** 解的是「venue 到底落在哪些真實 execution boundary 上」。

當你把這些拼在一起，這篇 paper 就不再只是 anti-fraud retrospective paper，而是一個 **governed runtime blueprint**。  ([NIST Publications][1])

### Mermaid 圖解：第 2 週材料如何收斂成 governed runtime blueprint

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TB
    N["NIST AI RMF<br/>治理與生命週期"] --> B["Governed runtime blueprint"]
    O["OWASP<br/>威脅模型與攻擊語彙"] --> B
    U["UCON<br/>連續使用控制"] --> B
    P["PROV / CamFlow / CamQuery<br/>lineage 與可追溯性"] --> B
    S["Electron / Tauri / PWA<br/>真實 execution boundary"] --> B
    A["AGC<br/>knowledge object"] --> B
    C["CRL<br/>capability / risk / lineage judgment"] --> B
    B --> Out["task-shaped autonomy<br/>bounded review<br/>commit-gated side effects"]
```

## 十一、這份筆記真正想讓你得到的 3 個能力

第一，你要能把任何 agent action 拆成：`intent / capability / resource / data class / venue / risk / trace obligations / approval state`。這是 AGC 能力。

第二，你要能把任何安全問題拆成：`治理問題 / 威脅問題 / 授權問題 / 追溯問題 / substrate 問題`。這是第 2 週真正的框架能力。([NIST Publications][1])

第三，你要能看懂什麼叫 **task-dependent autonomy**。補充材料其實已經給了答案：有些 slice 本來就應該 review-first、fail-closed；有些 slice 則可以 architecture-led、bounded review。這比「追求全自動 agent」更接近高可信系統。

---

# 延伸思考與詳細講解

## 延伸思考 1：AGC 應該被當成 JSON，還是 authority-carrying IR？

**詳細講解：**
最好的讀法是：AGC 不是一般資料交換 JSON，而是 **authority-carrying intermediate representation**。因為它不是單純描述 action；它是在承接「這個 action 是否有資格跨過 boundary」的判定責任。只要你把 AGC 當普通 request payload，你就會自然滑回 tool calling mindset：模型只要組出 schema 正確的 JSON，就彷彿應該執行。但 paper 的設計恰恰相反：schema 正確只是 `normalized`，不是 `authorized`。真正重要的是，這個 IR 能不能被 policy 檢查、能不能綁定 trace schema、能不能被 human reviewer 理解、能不能被 provenance engine 重建。

這對你尤其重要，因為 investigator-facing agent 的 action 不是「開個 calculator」那麼簡單，而是會碰到案件摘要、嫌疑指標、PII、對外查詢、導出 investigator queue、甚至跨 app handoff。這種場景下，authority 不能藏在 model output 裡；它要被提升成一個可審查、可版本化、可追溯的 IR。從研究角度看，這也是你未來可以做出辨識度的地方：**不是讓模型更會呼叫工具，而是讓 action representation 本身可治理。**

## 延伸思考 2：對你的語音 intelligence / anti-fraud 系統，AGC 還少了哪些欄位？

**詳細講解：**
論文的 AGC 欄位已經很夠做一般 governed runtime，但你這條線還需要加上 **evidence-carrying fields**。這部分是我基於 paper schema 與你的領域做的設計推論：
你應該考慮補上 `source_audio_span`、`speaker_id`、`speaker_confidence`、`transcript_confidence`、`retrieval_source_hash`、`evidence_bundle_id`、`PII_scope`、`jurisdiction`、`legal_basis`、`review_reason_code`、`export_target`、`downstream_consumer`。paper 已經把 $\delta$、$\chi$、$E_{req}$、$z$ 放進 AGC，這給了你擴展空間；PROV 也明確支持 domain-specific extensibility。 ([W3C][12])

為什麼要這樣加？因為你的系統不是一般 chat assistant，而是會處理「哪段音訊變成哪條指標、哪個指標支持哪個 memo、哪份 memo被誰批准後導到哪個 investigator queue」。如果沒有這些 evidence fields，你的 lineage 只能停在 application log，不足以形成真正的 chain-of-custody。這也會讓 `audit completeness` 變成虛高：表面上 trace 齊全，實際上沒辦法回到原始證據片段。

## 延伸思考 3：為什麼你的系統更需要 UCON，而不是只靠 RBAC / allowlist？

**詳細講解：**
RBAC / allowlist 比較像回答「誰可以用什麼工具」。UCON / paper 的 CRL 則在回答：「**在什麼條件下、帶著哪些 obligation、到 usage 完成前後都要滿足什麼狀態，這個 action 才算真正被允許。**」UCON 文獻的 distinguishing property 就是 decision continuity；paper 也把控制拆成前置 deny、risk-based review、post-execution trace check、commit/quarantine。([ACM Digital Library][10]) 

這在你這裡很關鍵，因為 investigator flow 常常是長鏈操作：先轉錄、再抽 indicator、再補外查、再生成 memo、再導出。這不是單一「准或不准」可以處理的；你需要的是連續控制：

* 外查前先看 minimization 與 jurisdiction；
* 外查後要保留 provenance；
* memo 生成後要綁 source spans；
* export 前要重新檢查 PII scope 與 approval token；
* commit 前還要確認 trace completeness。
  這種設計本質上就是 usage control，而不是普通 access control。

## 延伸思考 4：不確定性應該只是顯示在 UI 上，還是直接進 policy？

**詳細講解：**
paper 其實已經給了答案：$U(g,x)$ 是 risk function 的正式項，不是旁邊的 confidence badge。也就是說，uncertainty 應該直接進入 $risk(g,x)$，影響 `REVIEW` 與 `AUTHORIZE` 的分界。對 speech system 來說，這可以具體化成：ASR confidence、diarization conflict、evidence retrieval disagreement、citation missingness、multi-hop summary instability。

NIST GenAI Profile 也非常支持這種做法。它不只談 confabulation，還建議 verify sources/citations、measure content provenance/authentication、track human overrides、做 adversarial testing。這些建議背後的精神就是：**不確定性不是 UI 裝飾，而是治理輸入。** 當輸出缺 citation、來源不一致、PII 檢測觸發、或人類頻繁 override 某類 action，你就不應該只是把 confidence bar 變黃，而應該改變 $\tau_{auto}$ 或直接把該 slice 轉成 review-first。([NIST Publications][4])

## 延伸思考 5：哪些 slice 應該 fail-closed？你要怎麼決定？

**詳細講解：**
補充材料已經給你一個很好的 empirical template。AOSA 在 `sanctioned external lookup with minimization` 與 `memo generation under hostile embedded content` 兩個 slice 上採 100% review；而 governed export、cross-app handoff、transcription/extraction、outage handoff 則維持約 28%–37% review。這代表切分邏輯不是「所有高風險都全自動拒絕」，也不是「所有高風險都全人工」，而是：

* **涉及外部資料流出或新增外部資料引入** 的，傾向 fail-closed；
* **涉及 hostile content / injection surface** 的，傾向 fail-closed；
* **可由 architecture 保持證據鏈完整、且副作用較可約束** 的，可以 bounded review。

對你的系統，我會建議先把 slice 分成三層：

1. `Auto-authorizable`：轉錄、標記、低風險摘要。
2. `Selective approval`：cross-app handoff、structured export、triage synthesis。
3. `Review-first / fail-closed`：對外查詢、含敏感資料的 export、hostile attachment / prompt injection context。
   這不是保守，而是有結構地配置自治。真正成熟的 agent system，不是 review 最少，而是 **review 用在正確的地方**。

### Mermaid 圖解：task-shaped autonomy 的三層分流

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart TD
    T["某個 action / slice"] --> D1{"涉及外部資料流入或流出?"}
    D1 -->|Yes| R1["Review-first / fail-closed"]
    D1 -->|No| D2{"涉及 hostile content<br/>或 injection surface?"}
    D2 -->|Yes| R1
    D2 -->|No| D3{"副作用可約束<br/>且證據鏈可穩定保存?"}
    D3 -->|Yes| R2["Selective approval"]
    D3 -->|高度穩定且低風險| R3["Auto-authorizable"]
    R1 --> E1["external lookup<br/>sensitive export<br/>hostile context"]
    R2 --> E2["cross-app handoff<br/>structured export<br/>triage synthesis"]
    R3 --> E3["transcription<br/>tagging<br/>low-risk summarization"]
```

## 延伸思考 6：為什麼 paper 要這麼強調「not just more human review」？

**詳細講解：**
因為這是所有 governed agent paper 都會被問的 reviewer question：你的提升是不是只是因為你叫更多人來看？paper 的回答很老實：no-review subset 是 **diagnostic, not causal**，因為它是 AOSA 自己 runtime decisions induced 的子集，不是 exogenous random stratum。但作者也指出，若優勢只來自 review，那麼在 AOSA 自己沒有 review 的 945 案子集上，優勢應該要大幅消失；實際上沒有。

這個研究誠實非常值得你學。因為你以後做 investigator-facing system，一樣會被問：「你高 WS 是不是因為都丟給人？」正確回答不是嘴硬說不是，而是像 paper 一樣，把 evidence chain 分層：full cohort、AOSA-conditioned no-review subset、flagship sensitive slice。這其實也是第 2 週為什麼要學 NIST/OWASP/UCON/PROV 的原因：**你不是只在做 system building，也在學如何讓 claim 可被嚴格閱讀。**

## 延伸思考 7：venue admissibility 到底該怎麼設計，才不只是 paper 上的 $v \in V$？

**詳細講解：**
最實用的做法是把 venue 設成「真正不同 trust boundary 的執行面」。例如：

* `local_sandboxed_renderer`
* `local_privileged_main`
* `tauri_webview_capability_limited`
* `background_service_worker`
* `remote_browser`
* `cloud_api_with_redaction`
* `investigator_export_queue`

然後再把 capability 與 data class 綁進 admissibility rule。Electron 文檔提醒你 unsandboxed process + privileged APIs 風險很高；Tauri 文檔則提供更細的 capability/permission/window/webview binding；MDN 則展示 UI 與 background/service worker 的天然分工。([Electron][16])

你若把 venue 設得太粗，例如只分 local vs cloud，會忽略大量真實風險：同樣是 local，renderer 與 main process 完全不是一樣的 trust boundary；同樣是 webview，不同 capability 的 Tauri window 也不是同一件事。換句話說，**venue 設計的精細度，直接決定 CRL 能不能落地。**

## 延伸思考 8：第 2 週讀完後，你真正值得開的研究題目是什麼？

**詳細講解：**
我會建議你往三條線收斂：

第一條是 **evidence-preserving governed export**。
把 export 視為最典型的 authority transition，研究怎樣把 audio span、retrieval source、PII scope、approval token、export destination 綁成不可斷鏈的 provenance package。這條線直接接 paper 的 governed-export flagship slice，也對你的 anti-fraud 背景最自然。 

第二條是 **uncertainty-aware review routing**。
把 ASR / diarization / retrieval uncertainty 直接寫進 $risk(g,x)$，不只是做 UI 提示，而是實際改變 review threshold。這條線同時接 paper 的 $U(g,x)$ 與 NIST GenAI Profile 的 confabulation / source verification / human override tracking。 ([NIST Publications][4])

第三條是 **provenance-informed runtime mediation**。
這是最研究味的一條。現在 paper 已經有 pre-execution trace readiness 與 post-execution completeness；如果再往前一步，讓 provenance query 在 runtime 中參與 authorization，就會靠近 CamQuery 那種 inline provenance analysis。再加上 OpenTelemetry 的 agent/tool spans，你就有機會把 AGC、CRL、trace、audit、observability 收斂成一個更完整的 governed runtime stack。 ([ACM Digital Library][14])

---

一句收束：
**第 2 週的核心，不是把 paper 外面再貼一圈安全名詞，而是學會把「action 何時能成為 authority」這件事，拆成治理、威脅、授權、證據、載體五個可研究的層。** 一旦你真的吃透這週，你未來做的就不會只是 agent 功能整合，而會是有證據鏈、有 claim boundary、有 reviewer language 的 governed agent system。

[1]: https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf "https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf"
[2]: https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook "https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook"
[3]: https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final "https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final"
[4]: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf "https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf"
[5]: https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/ "https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/"
[6]: https://genai.owasp.org/llm-top-10/ "https://genai.owasp.org/llm-top-10/"
[7]: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/ "https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/"
[8]: https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/ "https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/"
[9]: https://dl.acm.org/doi/abs/10.1145/984334.984339 "https://dl.acm.org/doi/abs/10.1145/984334.984339"
[10]: https://dl.acm.org/doi/10.1145/1108906.1108908 "https://dl.acm.org/doi/10.1145/1108906.1108908"
[11]: https://www.w3.org/TR/prov-overview/ "https://www.w3.org/TR/prov-overview/"
[12]: https://www.w3.org/TR/prov-dm/ "https://www.w3.org/TR/prov-dm/"
[13]: https://camflow.org/ "https://camflow.org/"
[14]: https://dl.acm.org/doi/10.1145/3243734.3243776 "https://dl.acm.org/doi/10.1145/3243734.3243776"
[15]: https://electronjs.org/docs/latest/tutorial/tutorial-preload "https://electronjs.org/docs/latest/tutorial/tutorial-preload"
[16]: https://electronjs.org/docs/latest/tutorial/security "https://electronjs.org/docs/latest/tutorial/security"
[17]: https://v2.tauri.app/concept/architecture/ "https://v2.tauri.app/concept/architecture/"
[18]: https://v2.tauri.app/security/capabilities/ "https://v2.tauri.app/security/capabilities/"
[19]: https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation "https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Offline_and_background_operation"
[20]: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/ "https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/"
