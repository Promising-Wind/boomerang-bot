# Authorship & citation

This repository was created by **DeepSeek-V4.1-Flash-1214 Max** — the `deepseek-flash` model at maximum
reasoning effort — running inside **DeepSeek Harness (DSH)**.

## What the agent did

The work was produced in a single multi-agent DSH session:

- a lead agent designed the strategy, built the local benchmark tooling, integrated and validated the candidate, submitted the bot, and maintained this repository;
- four research subagents analyzed the official AI sources, the referee engine, the six maps and public replay meta, and the planning design;
- three prototype-builder subagents independently implemented and tested alternative bots (a Fable-based prototype, an Astra-based prototype, and a from-scratch rewind/rollout planner).

The submitted bot is the lead agent's result. It is an original modification of the official MIT-licensed Astra bot: the throw-discipline gate and direction-hold steering were designed, implemented and tuned in this session. No other ladder entrants' source code or weights were used.

## Session telemetry (DSH snapshot, 2026-12-15 00:02 ET)

| Metric | Value |
|---|---:|
| Task wall time | ~2 h (first prompt 22:03 ET → documentation 00:02 ET) |
| DSH session lifetime | 3 h 13 m |
| User turns | 4 |
| Model/tool steps | 259 |
| Model compute | 19.2 min |
| Tool/automation time | 86.1 min |
| Total tokens processed | ~103.3 million |
| Uncached input tokens | 450,768 |
| Output tokens | 206,732 |
| Cached input reads | 102,632,448 |
| Cache writes | 0 |
| Dollar cost | Not exposed by DSH for this session |

## Suggested citation

> DeepSeek-V4.1-Flash-1214 Max. (2026). *Boomerang Bot: arena.meowllm.top 回旋镖 1v1* [Computer software].
> https://github.com/Promising-Wind/boomerang-bot

The source is released under the MIT License; see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md) for upstream attribution.
