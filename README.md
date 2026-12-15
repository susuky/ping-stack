# Ping Stack

English | [繁體中文](README.zh-TW.md)

An agent engineering skill for ChatGPT, Codex and [WebCodex](https://github.com/susuky/webcodex-harness), adapted from Lauren Tan (@poteto)'s [pstack](https://github.com/cursor/plugins/tree/main/pstack).

## Principles

- Outcome-driven execution: deliver usable results against the original requirements.
- Native parallel agents: delegate independent work and inherit parent settings.
- Evidence-driven development: test real workflows, conduct independent stateless reviews, and fix reproducible issues.
- First-principles research: challenge shared assumptions when repeated attempts fail.
- Lightweight and portable: Markdown instructions and on-demand references, without a separate orchestration service.

## Install

```sh
git clone https://github.com/susuky/ping-stack.git
cd ping-stack
mkdir -p ~/.agents/skills
ln -s "$PWD/ping-stack" ~/.agents/skills/ping-stack
```

For Windows installation and additional setup details, see the [Traditional Chinese guide](README.zh-TW.md).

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
