# PxDCA：專案背景與設計理念

## 1. 專案起點

AI 可以高速產生程式、架構與文件，但速度不能代替方向。需求未釐清就選技術、技術規劃自行擴張業務範圍、產出後沒有回頭核對來源，最後都會變成更快的偏離。

PxDCA 的目的是在實作之前建立可追溯的文字基線：先取得需求，再建立有需求依據的技術回應，最後檢查兩者是否對齊並指出下一個責任應由誰承接。

本專案原名為 `LogicMCP_Server`，現已正式改名為 **PxDCA**。更早的發展故事仍保留在 [The Story Behind LogicMCP](The-Story-Behind-LogicMCP)。

---

## 2. 三個必須分開的層次

### PDCA 是判斷精神

PxDCA 參考 PDCA，但不把它當成要求 AI 機械照念的四格表。它要求 AI 在工作中持續做到：

- 建立目前真正的 **Problem / Purpose**。
- 依據目的與證據 **Design / Develop response**。
- **Check / Challenge** 目的、證據、邊界與回應是否連接。
- 依檢查結果採取 **Action / Assume responsibility**：接受、修正、補問、暫停或移交責任。

這種精神從 Q0、逐題 QA、技術規劃到 PQ 對齊都存在；它不是另一條工作流，也不要求每個工作狀態各產生一套 P、D、C、A 文件。

### MCP FLOW 是文件相依流程

目前的工具有明確順序，原因是後一份文件需要前一份文件作為依據：

```text
PM 需求基線
    ↓
PG 技術回應
    ↓
PQ 上下對齊與 Handoff
```

這是 MCP 工具的輸入、狀態與輸出流程，不是把傳統 PDCA 硬套成狀態機。

### 文件是可交付證據

需求書、架構書與稽核報告不是目的本身。它們保存來源、回答、假設、決策、對應關係與未解風險，讓下一個執行者知道自己承接什麼，也知道哪些事情尚未被授權。

---

## 3. `x` 的多型態意義

`x` 表示工作脈絡可以改變，包括職務焦點、任務層次、領域焦點與責任移交狀態。它不是單純的循環次數，也不代表「每個 `P_x` 都必須完成自己的 DCA」。

規劃採 **Purpose × Response** 關係：

- 一個 Purpose 可能需要多個 Response。
- 一個 Response 也可能同時支援多個 Purpose。
- 每個重要回應都應能追溯目的、來源與邊界。

前一項工作的目的、證據、決策與檢查結果，也可以成為下一項工作的輸入：

```text
P1 / D1 / C1 / A1  ──Handoff──>  P2 ...
```

這表示責任可以展開與交付，不表示伺服器已實作無限遞迴或自動建立子工作階段。

---

## 4. PM、PG、PQ 是工作狀態

- **PM**：收集需求、釐清目的、範圍、限制與成功條件，形成需求基線。
- **PG**：承接已確認的 PM 證據，建立技術選型、模組責任、資料流程與驗證方式；不得自行擴增業務需求。
- **PQ**：檢查 PM 與 PG 的覆蓋、衝突、假設、風險與追溯關係，指出缺口應回到哪一端處理。

PQ 不是另一個獨立規劃任務，也不是永久擁有「絕對否決權」的職稱。它是一個對齊工作狀態，必須用證據說明處置理由。

同一個人或 AI 可以在 PM、PG、PQ 之間切換，但每次切換都必須清楚保留目前的責任邊界與證據來源。PDCA 判斷精神存在於三種狀態中，而不是要求三種狀態各跑一套獨立循環。

---

## 5. 四個公開 MCP Tools

PxDCA 目前只公開四個 Tools：

1. `generate_requirements`：以 Q0 開始或以 `session_id` 接續訪談，完成 PM 需求書。
2. `generate_architecture`：只承接同一個已完成的需求工作階段，建立 PG 技術規劃與架構書。
3. `run_audit`：以 PQ 視角檢查需求與技術回應，輸出稽核結論與 Handoff。
4. `generate_skill`：輸出可選的 `SKILL.md`；它不是前三個 Tools 的必要依賴。

真正讓 Client LLM 理解工作邊界與 PDCA 精神的是 Server 內部的 Prompt TXT。Policies、Profiles、Schemas、Validators、狀態轉移與 Renderers 都是私有實作，不會另外公開成一批 MCP Tools。

---

## 6. 輸入、狀態與輸出

```text
Q0
 ↓
generate_requirements ──逐題 QA、驗證、持久化──> PM 需求書
 ↓ 同一 session_id
generate_architecture ──需求證據對應──> PG 架構書
 ↓ 同一 session_id
run_audit ──PM ↔ PG 對齊──> PQ 報告 + Handoff
```

連線不是工作狀態。PxDCA 只保存已通過驗證的 session 狀態，讓使用者中斷後可以接續。相同工作階段完成架構或稽核後再次呼叫時，會回傳既有結果，避免重複生成。

---

## 7. Handoff 是 A 的可交付結果

PQ 的 Handoff 會保存：

- `disposition`：可移交、修正 PM、修正 PG、需要使用者決定或暫停。
- `recommended_owner`：建議由需求端、PM、PG、執行者或外部角色承接。
- `next_purpose`：下一項工作要解決的目的。
- `required_actions`：承接者必須處理的事項。
- `evidence_refs`：支持判斷的需求、發現或其他證據。
- `unresolved_risks`：移交前仍需看見的風險。

Handoff 是 `run_audit` 的輸出，不是第 5 個 Tool，也不會自動替使用者建立下一個 session。是否交付、修正或展開下一項工作，仍由使用者或被授權的執行者決定。

---

## 8. 目前能力與未來方向

目前版本聚焦在軟體、網站、API、資料、整合與功能開發之前的文字規劃。它輸出需求、技術架構、對齊稽核與責任移交依據；它不撰寫最終產品程式碼。

報告、RAG、知識管理、企業 Agent 等情境符合 PxDCA 的多型態方向，但需要各自的能力邊界與模板驗證。這些是未來可擴充範圍，不應被描述成目前已完成的內建能力。

[DevPDCA](https://github.com/mydrego-James/DevPDCA) 是可獨立使用的後續 Skill 核心，讓 AI 在實際開發或其他任務中延續 PDCA 判斷精神；它不會被包裝成 PxDCA MCP 的必要步驟。

---

## 9. 與 Git 的互補定位

Git 保存原始碼、Commit、Pull Request 與版本差異；PxDCA 保存產物之前的需求來源、規劃邊界、技術回應、檢查理由與 Handoff。兩者互補，但互不取代。

---

## 10. 開源與共同開發

PxDCA 的公開程式碼、預設 Prompt 與模板可在 [GitHub Repository](https://github.com/mydrego-James/PxDCA) 取得、研究、Fork 與改善。歡迎透過 [Issues](https://github.com/mydrego-James/PxDCA/issues) 回報可重現問題或提出具體改善，並透過 [Discussions](https://github.com/mydrego-James/PxDCA/discussions) 分享使用情境與概念討論。

客戶資料、依協議製作的專屬 Prompt／模板、客製方法、營業秘密與合約交付物不屬於公開儲存庫內容。

> PDCA shapes judgment, not ritual.

> AI 負責高速推進，PxDCA 負責保存目的、證據、邊界與責任。
