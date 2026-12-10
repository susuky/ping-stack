# Ping Stack：架構與設計方式

## 1. 設計目標

Ping Stack 的最佳化單位是一次完整委託：從理解目標到交付可以直接使用的成果。對 Ping 的 ChatGPT Pro 工作設定，主要成本是提前停止、使用者必須再次發訊息、重新解釋需求及返工。因此子代理按工作價值並行，繼承主代理設定；不引入額度或模型路由。

以原始需求、可觀察的完成條件與業務來源作為共同基準。簡單任務走最短路徑，複雜任務採證據驅動的實作與審查循環。

## 2. 邏輯架構

```mermaid
flowchart LR
    subgraph Policy["方法層：Ping Stack"]
        CORE["SKILL.md"]
        CORE --> VER["verification.md"]
        CORE --> EXP["experiments.md"]
        CORE --> RUN["runtime.md"]
        CORE --> SRC["sources.md"]
    end
    subgraph Execution["宿主執行層"]
        MAIN["主代理"]
        MAIN --> WORK["實作 / 研究子代理"]
        MAIN --> REVIEW["全新上下文審查代理"]
        MAIN --> TOOLS["宿主原生工具"]
        WORK --> TOOLS
        REVIEW --> TOOLS
    end
    CORE -. 工作協議 .-> MAIN
    subgraph Environments["工作環境"]
        TOOLS --> LL["WebCodex ll1"]
        TOOLS --> WIN["WebCodex Windows"]
        TOOLS --> LOCAL["Codex / 本機工具"]
    end
    LL --> PRODUCT["程式、UI、資料、文件、研究成果"]
    WIN --> PRODUCT
    LOCAL --> PRODUCT
    PRODUCT --> MAIN
```

| 層 | 責任 | 實際組成 |
| --- | --- | --- |
| 需求 | 明確目標、業務約束與完成條件 | 使用者當前要求與專案資料 |
| 方法 | 共用工程協議、按需載入方法 | SKILL.md 與四份 references |
| 執行 | 分工、實作、整合、裁定 | ChatGPT / Codex 原生代理與工具 |
| 環境 | 讀寫程式、執行命令、觀察成品 | ll1、Windows、本機工具 |
| 驗收 | 實際操作、獨立審查與修正 | 宿主提供的測試和審查能力 |
| 接續 | 保留任務識別與可觀察執行狀態 | 既有 task / job / process 與 Git |

這些層是職責劃分，實作為 skill 指引而非新增服務。所有操作使用宿主現有的授權與工具能力。

## 3. 執行與退出條件

```mermaid
flowchart TD
    A["重建原始目標與完成條件"] --> B["重現症狀 / 建立基線"]
    B --> C["按需平行實作並整合"]
    C --> D["真實操作、回歸與探索"]
    D --> E["獨立審查（實質多步變更）"]
    E --> F{"有有效未解問題？"}
    F -- 有 --> G["重現、裁定並修正"]
    G --> H{"同一前提連續兩次失敗？"}
    H -- 是 --> I["直接檢驗共同假設"]
    H -- 否 --> C
    I --> C
    F -- 無 --> J{"全部完成條件滿足？"}
    J -- 否 --> C
    J -- 是 --> K["執行已授權發布與保存，交付"]
```

簡單修改採短路徑，直接實作及驗證即可。分析或唯讀 review 依使用者要求交付調查結果。實質多步變更以獨立審查和實際驗收作為完成判準。外部權限、裝置或服務造成真正阻礙時，先完成其他已授權工作，保留尚未通過的條件與接續位置。

## 4. Stateless Review 的資訊邊界

```mermaid
flowchart LR
    REQ["原始需求 / 後續修正"] --> REVIEW["新上下文 reviewer"]
    BIZ["業務來源 / 驗收依據"] --> REVIEW
    PROD["當前成品 / 操作入口"] --> REVIEW
    DEV["實作者"] --> PROD
    DEV -. 作者自評不進入初始輸入 .-> HOLD["保留給主代理"]
    REVIEW --> FIND["觸發、實際、預期、證據"]
    FIND --> MAIN["主代理重現與裁定"]
    MAIN --> FIX["修正與受影響檢查"]
    FIX --> PROD
```

獨立性來自重新觀察與自行判斷。reviewer 得到完整原始要求，但初始輸入排除作者結論、自評及預設診斷；審查期間固定被審閱成品，避免同時改動污染觀察。只有實際重現且影響要求的問題進入修正，行為變更後以新上下文重審。

## 5. 研究與效能設計

研究與開發共用同一個完成協議，但研究的證據是評估器及實測資料。以固定工作負載、資料切分、種子和評估方法比較候選；記錄原始值、假設與保留理由。Kaggle 以官方規則、保留集泛化和提交路徑為基準。需要方案分岔時用 Arena 獨立產生候選；需要比較技能效果時用相同模型與條件的 Eval。

兩次修正依賴共同前提且在同一檢查失敗時，優先執行可以推翻該前提的觀察，而非繼續局部微調。

## 6. WebCodex 與跨平台

- ll1 負責 Linux 工作環境、專案實作、研究及其允許的工具；Windows 負責 Windows 專案、桌面與瀏覽器等允許的工具。
- 主代理依已註冊專案與現場工具 schema 建立或沿用任務。持續工作保留原 task、job、process ID 與輸出位置；用觀察工具讀取實際狀態，不為取得輸出重啟既有工作。
- 使用各平台原生 shell 及工作目錄，子代理使用宿主提供的能力。WebCodex 能力與 Codex 使用者技能探索分開；詳細方法見 [runtime.md](../.agents/skills/ping-stack/references/runtime.md)。
- 維護一份 Git repo，Linux 使用 symlink、Windows 使用 junction 指向 repo 的技能目錄。技能主檔相同，參考檔採相對路徑；更新以普通 Git 操作完成。

## 7. 與 pstack 的關係及取捨

| 來源機制 | Ping Stack 的設計 |
| --- | --- |
| poteto-mode | 以任務完整交付為核心的工程協議 |
| create-verification-skill | 優先維護現有驗收資料，需要時建立專案技能 |
| interrogate、blast-radius | 獨立重現、探索與影響範圍驗證 |
| attack-the-premise | 共同假設連續失敗後重新檢驗 |
| hillclimb、arena、eval | 研究、效能、候選方案和 skill 實驗 |
| laziness、context、automate-me | 最小充分改動、精簡接續、沉澱有效經驗 |

不採用 Cursor 專屬依賴、不建立模型路由、常駐協調服務或額外完整性驗證機制。保持 SKILL.md 精簡，由參考文件提供需要時才讀取的工程細節。

## 8. 初版驗證記錄

2026-12-10 初版使用三項隔離任務進行 forward test：編輯器反引號轉換及復原（9/9 語意驗收、另 15 個探索情境）、不同工作負載比例的效能比較（重算 55.0 ms / 60.5 ms，判定候選慢 10%）、簡單改字（其他內容保留）。另完成獨立 skill 與成品審查。這是初版任務記錄，尚未執行相同模型的有無 skill 受控比較。

後續優先用實際專案的可觀察完成率、使用者再次介入次數、回歸問題和交付耗時評估成效，依發現修正 skill。
