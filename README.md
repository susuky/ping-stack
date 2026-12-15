# Ping Stack

English | [繁體中文](README.zh-TW.md)

An agent engineering skill for ChatGPT, Codex and [WebCodex](https://github.com/susuky/webcodex-harness), adapted from Lauren Tan (@poteto)'s [pstack](https://github.com/cursor/plugins/tree/main/pstack).

## Principles

- Outcome-driven execution: deliver usable results against the original requirements.
- Native parallel agents: delegate independent work and inherit parent settings.
- Evidence-driven development: test real workflows, conduct independent stateless reviews, and fix reproducible issues.
- First-principles research: challenge shared assumptions when repeated attempts fail.
- Lightweight and portable: Markdown instructions and on-demand references, without a separate orchestration service.

## Architecture

```mermaid
flowchart TD
    U["User: goals and acceptance criteria"] --> H["ChatGPT / Codex lead agent"]
    S["Ping Stack · SKILL.md"] --> H
    S --> V["Verification"]
    S --> E["Experiments"]
    S --> R["Runtime"]
    S --> SRC["Sources"]
    V -.-> H
    E -.-> H
    R -.-> H
    H --> P["Independent implementation / research agents"]
    H --> T["Native tools"]
    P --> T
    T --> L["WebCodex Linux"]
    T --> W["WebCodex Windows"]
    T --> N["Local tools / Codex"]
    L --> A["Projects and deliverables"]
    W --> A
    N --> A
    A --> Q["Real-world verification and exploratory testing"]
    U --> D["Stateless review"]
    A --> D
    Q --> J{"Acceptance criteria met?"}
    D --> J
    J -- No --> H
    J -- Yes --> F["Authorized release and delivery"]
```

## How it works

1. Reconstruct the original goal, constraints and observable acceptance criteria.
2. Reproduce the problem or establish a research baseline.
3. Delegate independent work in parallel and integrate results.
4. Exercise actual user workflows, run experiments and check adjacent behavior.
5. Request an independent review with a fresh context, reproduce findings and fix them.
6. Deliver when the agreed acceptance criteria are met.

For research, compare candidates under consistent evaluation conditions, record measurements and challenge assumptions that repeatedly fail. For long-running tasks, preserve existing task and process identities instead of restarting work.

## Install

```sh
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

### ChatGPT and WebCodex

Select the installed skill in ChatGPT, or ask the agent to read the skill from an authorized repository. WebCodex can load the skill through its project tools or skill installation mechanism.

Example request:

> Use ping-stack to complete this task, delegate independent work, verify the actual result, conduct an independent review, and fix reproducible issues before delivery.

Update an existing linked installation with `git pull --ff-only`. See the [Traditional Chinese guide](README.zh-TW.md) for additional setup details.

## Repository layout

```text
ping-stack/
├── README.md
├── README.zh-TW.md
├── LICENSE
├── docs/architecture.md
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

Use `$ping-stack` in a compatible Codex environment, or ask your agent to read [SKILL.md](ping-stack/SKILL.md) and apply it to the task.

## Documentation

- [Architecture](docs/architecture.md)
- [Core skill](ping-stack/SKILL.md)
- [Research and experiments](ping-stack/references/experiments.md)
- [Verification and independent review](ping-stack/references/verification.md)
- [Runtime and task continuation](ping-stack/references/runtime.md)
- [Upstream sources and attribution](ping-stack/references/sources.md)

The skill and detailed references are currently written in Traditional Chinese.

## License

[MIT](LICENSE). Based on Lauren Tan's pstack, with modifications by Hao-Ping Lin.
