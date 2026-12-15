# 執行環境與長任務接續

## 依現場能力執行

核心工作流使用讀寫檔案、執行命令、建立獨立代理與觀察成品等能力。先讀現場工具 schema，再呼叫實際提供的名稱與參數。所有必需步驟都能由 ChatGPT、Codex、WebCodex 或一般開發工具完成。

| 能力 | 對應方式 |
| --- | --- |
| 原始碼與命令 | 當前 workspace、WebCodex Linux／Windows 的檔案與執行工具 |
| 平行代理與獨立審查 | ChatGPT collaboration 工具，或宿主原生的新上下文代理 |
| 介面操作 | 現場可用的瀏覽器控制、Playwright、手機／桌面工具 |
| 持續工作狀態 | WebCodex task／job／process、宿主程序或既有任務紀錄 |
| 版本與交付 | 專案既有版本控制、建置與使用者授權的發布流程 |

本 skill 沒有套件、特定 IDE、特定模型或 MCP server 的必裝依賴。參考檔全部從目前 skill 目錄相對讀取。

## ChatGPT 子代理

使用現場 collaboration 工具。獨立審查及盲測在支援該參數的環境用 `spawn_agent` 的 `fork_turns: "none"`；新 prompt 明確附上原始需求與必要材料。省略 `model` 與 `reasoning_effort`，沿用父代理設定。

持續實作可保留有價值的工作上下文；下一輪獨立審查使用新的上下文，不讓已完成審查的同一代理假裝失去記憶。

沒有該工具名稱時使用宿主真正提供的能力。若環境缺少獨立代理，完成所有可執行實作及檢查，把尚未完成的獨立審查如實保留。已明確禁止外部 worker 的環境不再以 CLI、SDK 或其他包裝啟動相同 worker。

## WebCodex

Linux 與 Windows 採相同任務語意；工具 namespace 依現場載入。

1. 新工作先 `projects_list`，以確切 project 建立 `work_on_project` 任務。原任務接續則讀 `task_get`；未知 ID 時先 `task_list`。
2. 每個使用者發起且持續工作的回合，依工具指示顯示一次 `task_present`。使用者明確要求跨對話接手才 `task_takeover`。
3. 讀取適用 AGENTS.md 與工作區狀態；同一 repo 的其他任務可能共用檔案。先分配寫入範圍，保留他人的修改。
4. 運行工作後保留回傳的 `task_id`、`job_id`、`process_id` 與輸出 cursor。pending job 用 `job_get`，程序輸出用 `read_process`；讀取實際 outcome、exit code 及剩餘輸出。
5. 回應遺失時沿用既有識別與 `request_id` 查詢。不要為了繼續觀察而重新執行命令、建立替代任務或重啟 agent。
6. 按實際輸出更新任務摘要與計畫，全部驗收完成才標 completed。

執行 shell 時優先傳明確 argv；Linux 使用 bash，Windows 使用 PowerShell。先發現實際工作目錄及 shell，不把一台主機的路徑或 quoting 規則套到另一台。

瀏覽器驗證優先使用適合的連接器與目標主機的瀏覽器工具，按現場插件說明執行。讀取或測試正式資料的範圍沿用目前授權。

## Codex 與 SDK

使用已安裝的 skill 與宿主原生工具。Codex CLI 的使用者 skills 放在 `~/.agents/skills/`，專案 skills 放在 `.agents/skills/`；Windows 使用對應使用者目錄。ChatGPT 個人 skills 使用現場 skill-creator 的保存方式。

當工作明確使用且已授權 Codex SDK 時，沿用現有專案整合與登入方式；先讀本機版本及相關文件再呼叫。新獨立審查使用新 thread，接續既有程序才 resume 原 thread。不要為使用這個 skill 另建 SDK 協調服務，或自行改用計費 API 憑證。

安裝後從宿主技能清單確認名稱，並實際讀取 `SKILL.md` 及一個參考檔。手動使用時直接要求「使用 ping-stack 完成這項工作」，再附任務。

## 等待、阻礙與長工作

子代理或程序執行時，主代理處理其他獨立工作。觀察既有 job／process 的新輸出，優先用完成通知或有界等待，避免高頻輪詢。

只剩等待時，依當前工具回傳的有效指示使用等待或接續機制。WebCodex 明確要求本輪持續觀察時，持續 `job_get`／`read_process`；提供且適用 `task_wait` 時，先成功保存該次等待再交接。保留原始識別，接續時先消費工具要求的 resume 資料。不要要求使用者發一則「繼續」來代替可用等待機制。

出現實際錯誤先讀輸出並定位原因；工具權限拒絕時維持其邊界，以允許的方式完成其餘目標。紀錄可以恢復工作的下一個動作，不假稱未執行的工作仍在背景運行。

Context 變長時把大量原始材料交給子代理閱讀，主線保留目標、有效約束、重要決策與證據入口。接近接續點，更新既有短紀錄，不另建多套狀態檔。
