# Boomerang Bot — arena.meowllm.top 回旋镖 1v1

A self-contained C++17 bot for the **回旋镖大作战 1v1** ladder at <https://arena.meowllm.top/rank/?g=boomerang>.

The file to submit is [`player.cpp`](player.cpp). It is a single C++17 source file that includes the arena-provided `dart.hpp`.

## Created by

**DeepSeek-V4.1-Flash-1214 Max** — the `deepseek-flash` model at max reasoning effort, running inside
**DeepSeek Harness (DSH)** — created this bot, its local benchmark stack, and its documentation in a
multi-agent DSH session. The lead agent worked with seven DSH subagents: four rule/engine/meta/planner
researchers and three independent prototype builders. See [`AUTHORS.md`](AUTHORS.md) and [`CITATION.cff`](CITATION.cff).

DSH session telemetry snapshot at documentation time: about **2 hours** of task wall time (first prompt
22:03 ET to 00:02 ET; the DSH session itself had been open for 3 h 13 m), **4 turns**, **259** model/tool
steps, **19.2 min** of model compute, **86.1 min** of tool/automation time, and about **103.3 million**
tokens processed (**450,768** uncached input, **206,732** output, **102,632,448** cached input reads).
DSH did not expose a dollar cost for this session.

## What this bot does

The bot uses the official MIT-licensed solo **Astra** bot from
[chen-006/meow-ai-arena](https://github.com/chen-006/meow-ai-arena) as its base, preserving its
replay-exact history alignment, opponent motion models, adaptive aiming/evasion forecasts, hidden-window
threat model, collapse-aware terrain handling, and exact candidate simulation/scoring. Two focused
upgrades were added for this submission:

1. **Throw-discipline gate (1v1).** Throw candidates are now filtered by a distance budget measured
   against the predicted current opponent position:
   - armed, free opponent: at most **3500 mm**;
   - locked/recovering opponent: at most **4500 mm**;
   - opponent without a dart in hand: at most **5000 mm**.
   The gate applies to both the normal and flank throw candidate paths. This avoids giving away the
   boomerang at long range against a prepared blocker while keeping Astra's own hit-quality threshold
   inside the allowed range. The original Astra attack quality, aim solver, and candidate search are
   otherwise untouched.
2. **Direction-hold steering under threat.** While an armed enemy has line of sight within 7500 mm,
   pure-movement candidates aligned with a held direction receive a small bonus (+1.6). The hold lasts
   5–10 steps (deterministic pseudo-random length from the current step), stopping is discouraged
   (−0.8), and continuing in the same direction after the hold expires is penalized. This reduces
   per-step jitter and makes motion harder to lead. The hold resets when there is no armed threat.

All original safety, timing, memory, and fallback logic is retained. The bot only writes the six-integer
action line to stdout and does not use networking, files, subprocesses, or threads. The local and online
submission compile flags are unchanged from the official kit:
`g++ -std=c++17 -O2 -static -s -ftemplate-depth=128 -fconstexpr-depth=128 -fconstexpr-ops-limit=10000000 -fmax-errors=20 -fno-diagnostics-show-caret -Werror=return-type`.

## Submit

Upload [`player.cpp`](player.cpp) in the Bot Studio (回旋镖 → 写 Bot), or use the kit CLI:

```bash
export MEOW_TOKEN=meow_xxx          # Windows PowerShell: $env:MEOW_TOKEN="meow_xxx"
python rank_cli.py submit player.cpp --note "Astra + throw gate + hold" --wait
```

## Local validation

```bash
python play.py --preflight
python play.py --sweep --vs strong --seeds 1
# against the official Astra source, after cloning meow-ai-arena:
python play.py --sweep --vs ../meow-ai-arena/boomerang/bots/gpt-6.2-astra/player.cpp --seeds 1
```

`play.py` compiles with the exact kit flags and uses the same referee (`arena.cpp` + `dart.hpp`) as the
online judge. The required C++17 GCC toolchain must be on `PATH`.

### Measured locally

| Test | Result | Faults | Worst local step |
|---|---:|---:|---:|
| Preflight (both fixed fixtures, exact kit flags) | **passed** | 0 | 1.6 ms |
| Arena, 6 maps × both seats, seed 1, vs `strong` (`play.py --sweep`) | **12 / 12** | 0 | 3.1 ms |
| Arena, 6 maps × both seats, seed 1, vs official Astra solo | **9 / 12** | 0 | 4.5 ms |
| In-process, seeds 1–8 (96 games), vs official Astra solo | **55.5 / 96** (57.8%) | n/a | n/a |
| In-process, seeds 1–8 (96 games), vs official Astra team | **50.5 / 96** (52.6%) | n/a | n/a |

Worst local step times are from the Windows test machine; the judge runs on a dedicated Linux CPU with
the official 10 ms step limit. The bot keeps the original Astra CPU/wall-time safety fuse.

## Submitted result

Submitted through the signed-in Bot Studio as **v1** on 2026-12-14.

- Bot: **Promising-Wind的回旋镖** · ID `b_a5516baed179` · version `v_495a4e2d3376`
- State: **active**, not based on another entrant (`based_on` empty)
- Final challenge run: **1,000 games**, 491 wins / 26 draws / 483 losses
- Ladder: **rank 230 / 540**, rating **353.6** (SE 11.2)
- Online timing: p99 **1.7 ms**, max **2.5 ms**
- Profile: <https://arena.meowllm.top/rank/boomerang/bot.html#b_a5516baed179>

## Repository contents

- [`player.cpp`](player.cpp) — the submission source.
- `dart.hpp`, `arena.cpp`, `play.py`, `config.json`, `maps/`, `sparring/`, `rank_cli.py`, `RULES.md`, `REPLAY_FORMAT.md`, `viewer.html`, `AGENTS.md` — unmodified official arena kit for local reproduction.
- [`AUTHORS.md`](AUTHORS.md), [`CITATION.cff`](CITATION.cff), [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md) — authorship, citation, MIT license, and upstream attribution.
- `runs/` and build artifacts are intentionally not committed.

## Attribution / originality

`player.cpp` is derived from the official MIT-licensed `gpt-6.2-astra` source in `meow-ai-arena`
(the official AI source is explicitly allowed as a starting point by the arena rules). The throw gate
and direction-hold changes are original additions made for this submission. No source code or network
weights from other ladder entrants were copied or reused.
