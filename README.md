<p align="center"><img src="assets/banner.svg" alt="ATLAS max: all of it, in one install" width="860"></p>
<p align="center"><img src="assets/stats.svg" alt="31 commands, 10 subagents" width="860"></p>

**Every part of ATLAS in one install.** It exists because two ATLAS builds side by side inject the rules and the reminder twice: this is the only way to have coding, the memory and video together.

```
/plugin marketplace add Z0CC0/ATLAS
/plugin install atlas-max@atlas
```

It needs `node` on the PATH and Claude Code 2.1.139 or later.

It ships off, and nothing changes until you type `atlas low` or `atlas high`. `atlas help` prints every command.

## What is inside

| part | what it gives you | read more |
|---|---|---|
| **The rules** | four dials: answers up to 51% shorter, questions before building, checks before claims, silence on request | [ATLAS](https://github.com/Z0CC0/ATLAS) |
| **Coding** | review, fix, plan, test, verify, ship, security audit, specs and changelogs | [ATLAS-code](https://github.com/Z0CC0/ATLAS-code) |
| **Memory** | notes brought back at every prompt and flagged when their code changes, a code graph, labels, a reader of shipped programs | [ATLAS-mem](https://github.com/Z0CC0/ATLAS-mem) |
| **Video** | screen recording with a camera that follows you, and video made with THE STUDIO, an editor it drives by commands while you watch (Windows, downloaded after a yes), or with frameworks on your machine | [ATLAS-video](https://github.com/Z0CC0/ATLAS-video) |

Each of those pages explains its part in full, says where others do it better, and lists what can be connected from outside.

## What it costs

It is the dearest ATLAS: 6,497 tokens in every chat even when switched off, and 9,000 on the first turn at `low`.

<p align="center"><img src="assets/first-turn.svg" alt="First-turn cost of each build" width="860"></p>
<p align="center"><img src="assets/session-40.svg" alt="A 40-turn session against no plugin" width="860"></p>

| build | what it is | commands | subagents | installed, switched off | first turn at `low` | first turn at `high` | 40 turns at `low` | 295 turns at `low` |
|---|---|---|---|---|---|---|---|---|
| [`atlas`](https://github.com/Z0CC0/ATLAS) | the rules, the dials, search and the browser | 5 | 2 | 1,232 | 3,349 | 3,531 | -18% | -33% |
| [`atlas-min`](https://github.com/Z0CC0/ATLAS/tree/main/atlas-min) | compression only | 1 | 0 | about 0 | 1,631 | 1,813 | -29% | -36% |
| [`atlas-video`](https://github.com/Z0CC0/ATLAS-video) | `atlas` plus video made on your machine | 7 | 2 | 1,686 | 3,805 | 3,987 | -16% | -33% |
| [`atlas-mem`](https://github.com/Z0CC0/ATLAS-mem) | `atlas` plus review, fix, a memory and a program reader | 10 | 5 | 2,577 | 4,697 | 4,879 | -12% | -32% |
| [`atlas-code`](https://github.com/Z0CC0/ATLAS-code) | `atlas` plus coding and documents | 27 | 10 | 5,609 | 8,112 | 8,330 | +5% | -30% |
| [`atlas-max`](https://github.com/Z0CC0/ATLAS-max) | all of it | 31 | 10 | 6,497 | 9,000 | 9,218 | +10% | -29% |

Below about 52 turns at `low` it costs more than no plugin. If you do not use all of it, a smaller build gives the same result for less. The savings on this build are assumed from `atlas`, not measured.

## Against the one project of this size

[ECC](https://github.com/affaan-m/ECC) (295,521 stars on 2026-11-02, MIT) is the all-in-one that the coding part was written after reading. ATLAS max loads 4,576 tokens of names and descriptions in every chat, and ECC 27,066, counted the same way. ATLAS also shortens answers, which we did not find in ECC as a skill. ECC does far more: 314 skills, learned instincts, parallel sessions and other hosts such as Codex and Cursor. Pick ATLAS for the cost and the measured numbers, and ECC for the breadth.

## Connections

Everything that can be attached from outside, with its advantages and disadvantages: [`connections.md`](connections.md).

---

[PolyForm Noncommercial 1.0.0 with additional terms](LICENSE): free to use, fork and change for noncommercial purposes, credit to Z0CC0 is required, and it may not be sold. Versions up to 0.1.4 stay under MIT. The bench behind every figure is in [ATLAS](https://github.com/Z0CC0/ATLAS).
