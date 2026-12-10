# Ping Stack

一次委託，完整交付。Ping Stack 是一套給 ChatGPT、Codex 與 WebCodex 使用的 Agent Engineering Skill，源自 [pstack](https://github.com/cursor/plugins/tree/main/pstack) 的工程方法，針對平行開發、獨立審查、實際驗收及研究工作重新設計。

> Private repository — 包含個人工作流程與 WebCodex 整合細節。

## 核心設計

- **完成導向**：以原始需求、後續修正、實際驗收與可用成果決定何時交付。
- **原生平行代理**：按需分工、繼承主代理設定；不做模型、推理等級或費用路由。
- **證據驅動**：實際操作、獨立 Stateless Review、重現與修正形成閉環。
- **第一性原理**：遇到重複失敗時重驗共同假設；保留真正的業務規則。
- **輕量且可攜**：以 Markdown skill 及按需參考檔組成，使用宿主原生工具，不依賴 Cursor 或新協調服務。

## 系統架構

```mermaid
flowchart TD
    U["Ping：原始需求與完成條件"] --> H["ChatGPT / Codex 主代理"]
    S["Ping Stack · SKILL.md"] --> H
    S --> V["Verification"]
    S --> E["Experiments"]
    S --> R["Runtime"]
    S --> SRC["Sources"]
    V -. 驗收方法 .-> H
    E -. 研究方法 .-> H
    R -. 執行方法 .-> H
    H --> P["獨立實作 / 研究子代理"]
    H --> T["原生工具"]
    P --> T
    T --> L["WebCodex ll1"]
    T --> W["WebCodex Windows"]
    T --> N["本機工具 / Codex"]
    L --> A["專案與實際成果"]
    W --> A
    N --> A
    A --> Q["實際驗證與探索測試"]
    U --> D["Stateless Review"]
    A --> D
    Q --> J{"主代理裁定：驗收通過？"}
    D --> J
    J -- 否 --> H
    J -- 是 --> F["已授權的建置、部署、保存與交付"]
```

[完整架構與設計說明](docs/architecture.md) · [核心 Skill](ping-stack/SKILL.md) · [執行環境與接續](ping-stack/references/runtime.md)

## 使用

ChatGPT：選取已安裝的 `@ping-stack`，或直接要求使用 ping-stack 完成指定任務。
Codex：在已安裝技能的環境中指定 `$ping-stack`。
WebCodex：從已授權專案或技能清單讀取主檔，依任務載入參考文件；若專案尚未登記該技能，可由已授權的 repo 讀取主檔。

例如：

> 使用 ping-stack，沿用目前任務完成實作、實際驗收、獨立審查與修正，達到全部完成條件後交付。

## 安裝

使用已授權的 GitHub 帳號複製此 Private repo。

### Linux

```bash
git clone https://github.com/susuky/ping-stack.git
cd ping-stack
mkdir -p ~/.agents/skills
ln -s "$PWD/ping-stack" ~/.agents/skills/ping-stack
```

### Windows (PowerShell)

```powershell
git clone https://github.com/susuky/ping-stack.git
Set-Location ping-stack
$source = (Resolve-Path 'ping-stack').Path
$skills = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Path $skills -Force | Out-Null
New-Item -ItemType Junction -Path (Join-Path $skills 'ping-stack') -Target $source
```

技能原始碼位於 repo 的 ping-stack/；.agents 是 Codex 使用者端的安裝位置。上述安裝假設目標 `ping-stack` 入口尚不存在。若已安裝至同一份 repo 的 ping-stack/，只要在 repo 執行 `git pull --ff-only`，連結即指向更新內容。從舊版升級時，先將原本的使用者技能連結改指向 repo 的 ping-stack/。既有其他安裝應先確認來源再處理。

新對話中確認宿主能找到 `ping-stack`，並讀取主檔與任一參考文件。WebCodex 可直接讀取 repo 的 ping-stack/SKILL.md，或使用宿主的技能安裝功能。Codex 透過使用者技能目錄探索。

## 目錄

```text
ping-stack/
├── README.md
├── docs/
│   └── architecture.md
└── ping-stack/
    ├── SKILL.md
    ├── LICENSE
    ├── agents/openai.yaml
    └── references/
        ├── verification.md
        ├── experiments.md
        ├── runtime.md
        └── sources.md
```

## 來源與授權

工程方法參考 Lauren Tan（poteto）的 pstack；保留[上游 MIT 授權](ping-stack/LICENSE)及[來源對照](ping-stack/references/sources.md)。本 repo 為個人私有版本。
