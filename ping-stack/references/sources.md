# 來源與維護

本 skill 依使用者的 ChatGPT Pro、Codex 與 WebCodex 工作方式改寫。核心設計參考 Lauren Tan（poteto）的 [pstack 官方來源](https://github.com/cursor/plugins/tree/main/pstack)，於 2026-12-10 讀取原始檔。

| 本 skill 機制 | 上游來源 |
| --- | --- |
| 自主推進與工作原則 | [poteto-mode](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/SKILL.md)、[worker](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/worker.md) |
| 專案驗收知識 | [create-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/create-verification-skill/SKILL.md)、[maintain-verification-skill](https://github.com/cursor/plugins/blob/main/pstack/skills/maintain-verification-skill/SKILL.md) |
| 實際重現與審查 | [interrogate](https://github.com/cursor/plugins/blob/main/pstack/skills/interrogate/SKILL.md)、[blast-radius](https://github.com/cursor/plugins/blob/main/pstack/skills/blast-radius/SKILL.md) |
| 推翻失敗前提 | [attack-the-premise](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-attack-the-premise/SKILL.md) |
| 實驗與量測 | [hillclimb](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/hillclimb.md)、[benchmark-checklist](https://github.com/cursor/plugins/blob/main/pstack/skills/benchmark-checklist/SKILL.md) |
| 候選與盲評 | [arena](https://github.com/cursor/plugins/blob/main/pstack/skills/arena/SKILL.md)、[eval](https://github.com/cursor/plugins/blob/main/pstack/skills/poteto-mode/playbooks/eval.md) |
| 最小充分改動、Context 與經驗保存 | [laziness-protocol](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-laziness-protocol/SKILL.md)、[guard-the-context-window](https://github.com/cursor/plugins/blob/main/pstack/skills/principle-guard-the-context-window/SKILL.md)、[automate-me](https://github.com/cursor/plugins/blob/main/pstack/skills/automate-me/SKILL.md) |

本版本以同模型繼承與宿主原生能力實作；獨立審查採全新上下文，完成判準來自使用者原始要求。成本／模型路由、IDE 特有 API 與自動外傳訊息均未引入。維護時先核對當前原始檔，再以實際任務 forward test 驗證變更。

保留 [上游 MIT 授權](../LICENSE)。安裝與更新使用現場 skill-creator 流程；驗證內容時讀取本版本的實際檔案。
