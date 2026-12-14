# Trading Backtest Discipline — free skill kit

**Kill zombie strategies early.** A free Petalworks skill kit for people
using AI agents (Claude Code, Codex, Cursor, …) to backtest or
paper-trade strategies — and who keep ending up with "inconclusive,
let's run it a bit longer."

The core flip: a strategy does not get to continue until you prove it
is bad. It must prove, by a deadline fixed in advance, that it is good
enough to deserve more of your time. There is no
"inconclusive-continue."

> **Paper only. No return promises. Not financial advice.**
> This kit evaluates backtests and paper (virtual) books. It does not
> place orders, connect to a broker, or approve live trading.

## What's inside

| File | What it is |
|---|---|
| [`trading-backtest-discipline/SKILL.md`](trading-backtest-discipline/SKILL.md) | The agent skill: hard rules, verdict state machine, pre-registration, after-cost benchmarks, activity floors, early-kill checks, LLM-seat reproducibility |
| [`templates/preregistration.md`](templates/preregistration.md) | Freeze everything before day 1 |
| [`templates/checklist-after-cost-benchmark.md`](templates/checklist-after-cost-benchmark.md) | Checkpoint checklist, in check order: risk → validity → activity → economics |
| [`templates/verdict-report.md`](templates/verdict-report.md) | One-page verdict, no wiggle room |
| [`examples/quickstart.md`](examples/quickstart.md) | 10-minute walkthrough: pre-register → checkpoint → verdict, using a worked case |
| [`examples/worked-example.md`](examples/worked-example.md) | Anonymized cases: how four real paper strategies died under this rubric, and why that was the win |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to propose a change without weakening the discipline |

No code, no dependencies, no API keys, no data feed. It is a rubric
and three templates your agent (or you, by hand) can run.

## Install

Clone or download this repository, then copy the skill folder into
your agent's skills directory:

```bash
# Claude Code
mkdir -p ~/.claude/skills
cp -r trading-backtest-discipline ~/.claude/skills/

# Codex
mkdir -p ~/.codex/skills
cp -r trading-backtest-discipline ~/.codex/skills/
```

For another agent that supports `SKILL.md` skills, copy the same
folder into that agent's skills directory (check its docs for the
path), or paste [`SKILL.md`](trading-backtest-discipline/SKILL.md)
into the conversation / project instructions. Restart the agent if it
does not pick up new skills live.

Keep `templates/` and `examples/` wherever you run evaluations — the
skill refers to them by their paths in this repository.

## Quickstart

1. **Pre-register.** Copy
   [`templates/preregistration.md`](templates/preregistration.md),
   fill in every blank, and timestamp it *before* the first
   backtest/paper day. No starting capital, no verdict.
2. **Run to the first checkpoint** (default D20 of a 56-trading-day
   screen). Do not tune parameters mid-window — a changed rule is a
   new strategy ID with a new window.
3. **Judge in check order** with
   [`templates/checklist-after-cost-benchmark.md`](templates/checklist-after-cost-benchmark.md):
   risk → data validity → activity → economics (after costs, against
   the frozen benchmark). First terminal hit stops.
4. **Write the verdict** with
   [`templates/verdict-report.md`](templates/verdict-report.md).
   Terminal, or `RUNNING` with the next checkpoint date. Never an
   extension.

With an agent, that is two prompts:

> "Pre-register this strategy idea under the backtest discipline skill."
>
> "Judge this backtest result — verdict only, no extensions."

New here? Follow [`examples/quickstart.md`](examples/quickstart.md)
first — it walks one anonymized case through all four steps.

## The verdicts, in one breath

`REJECTED-RISK` · `INVALID` · `REJECTED-INACTIVE` · `KILLED-FUTILE` ·
`REJECTED-ECON` · `REJECTED-BACKTEST` · `ARCHIVED-LOW-VALUE` ·
`ARCHIVED-UNPROVEN` · `SEAT-DEPENDENT` — all terminal — plus `ADVANCE`
(into the one pre-registered confirmation stage), `ADOPTED-PAPER`
(confirmation passed; still paper, never live approval), and `RUNNING`
(must carry the next checkpoint date). Definitions and check order are
in [`SKILL.md` §1](trading-backtest-discipline/SKILL.md).

## Hard boundaries

- **Paper only.** This kit evaluates backtests and paper (virtual)
  books. It does not place orders, connect to a broker, or approve
  live trading. "ADOPTED-PAPER" means adopted as a paper strategy —
  nothing more.
- **No return promises.** Nothing here predicts or guarantees profit.
  Most strategies tested honestly will be rejected; that is the kit
  working, not failing. Historical paper figures in the examples are
  illustrations of the rubric, not promises about anything.
- **Not financial advice.** It is an evaluation discipline, not a
  recommendation to buy or sell anything.
- Thresholds are policy judgments, not data-calibrated constants.
  Review them after your first full evaluation — tighten or loosen the
  *process*, never re-judge a finished run retroactively.

## License

[MIT](LICENSE). Free kit — a fuller pack (runner templates,
data-timestamp traps, multi-seat LLM evaluation harness) is in the
works from Petalworks.

---

# 交易回测纪律 — 免费技能包

**早点杀掉僵尸策略。** Petalworks 的免费技能包，给用 AI agent
（Claude Code、Codex、Cursor 等）做回测/纸面交易、却总得到
「证据不足，再跑一阵看看」的人。

核心翻转：不是你证明策略坏了它才停，而是它必须在事先定死的
截止日前证明自己好到值得继续。没有「inconclusive 就续跑」。

> **只做纸面。不承诺收益。不是投资建议。**
> 本包评估回测和纸面（虚拟）账本，不下单、不连券商、不批准实盘。

## 包含什么

| 文件 | 内容 |
|---|---|
| [`trading-backtest-discipline/SKILL.md`](trading-backtest-discipline/SKILL.md) | agent 技能本体：硬规则、判定状态机、预注册、成本后基准、活性下限、提前淘汰、LLM 席位可复现性 |
| [`templates/preregistration.md`](templates/preregistration.md) | 开跑前冻结一切 |
| [`templates/checklist-after-cost-benchmark.md`](templates/checklist-after-cost-benchmark.md) | 检查点清单，固定顺序：风险 → 数据有效性 → 活性 → 经济 |
| [`templates/verdict-report.md`](templates/verdict-report.md) | 一页判定，不留活口 |
| [`examples/quickstart.md`](examples/quickstart.md) | 10 分钟走通：预注册 → 检查点 → 判定（用一个脱敏案例） |
| [`examples/worked-example.md`](examples/worked-example.md) | 脱敏案例：四个真实纸面策略如何死在这套量表下，以及为什么那正是赢 |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | 如何提修改而不削弱这套纪律 |

没有代码、没有依赖、没有 API key、没有数据源——就是一套量表加
三张模板，agent 能跑，你手工也能跑。

## 安装

克隆或下载本仓库，把技能文件夹拷进你的 agent 的技能目录：

```bash
# Claude Code
mkdir -p ~/.claude/skills
cp -r trading-backtest-discipline ~/.claude/skills/

# Codex
mkdir -p ~/.codex/skills
cp -r trading-backtest-discipline ~/.codex/skills/
```

其他支持 `SKILL.md` 的 agent 同理（路径见其文档）；也可以把
[`SKILL.md`](trading-backtest-discipline/SKILL.md) 直接贴进对话或
项目指令。如果 agent 不热加载新技能，重启一次。

`templates/` 和 `examples/` 放在你做评估的地方即可——技能里按
本仓库的路径引用它们。

## 快速开始

1. **预注册。** 复制
   [`templates/preregistration.md`](templates/preregistration.md)，
   填满每一空，在第一个回测/纸面日*之前*打上时间戳。没有起始
   资金，就没有判定。
2. **跑到第一个检查点**（默认 56 个交易日筛选窗的 D20）。窗口内
   不许调参——改规则 = 新策略 ID + 新窗口。
3. **按顺序判定**，用
   [`templates/checklist-after-cost-benchmark.md`](templates/checklist-after-cost-benchmark.md)：
   风险 → 数据有效性 → 活性 → 经济（扣成本后、对冻结基准）。
   第一个终局命中即停。
4. **写判定**，用
   [`templates/verdict-report.md`](templates/verdict-report.md)。
   要么终局，要么 `RUNNING` 并带下一个检查点日期。永不延期。

用 agent 就是两句话：

> 「按回测纪律技能预注册这个策略。」
>
> 「判定这个回测结果——只要判定，不许延期。」

第一次用先看 [`examples/quickstart.md`](examples/quickstart.md)，
它把一个脱敏案例走完四步。

## 判定一览

`REJECTED-RISK` · `INVALID` · `REJECTED-INACTIVE` · `KILLED-FUTILE` ·
`REJECTED-ECON` · `REJECTED-BACKTEST` · `ARCHIVED-LOW-VALUE` ·
`ARCHIVED-UNPROVEN` · `SEAT-DEPENDENT`——均为终局——外加 `ADVANCE`
（进入唯一预注册的确认阶段）、`ADOPTED-PAPER`（确认通过；仍是纸面，
绝非实盘批准）、`RUNNING`（必须带下一个检查点日期）。定义与检查
顺序见 [`SKILL.md` §1](trading-backtest-discipline/SKILL.md)。

## 硬边界

- **只做纸面。** 本包评估回测和纸面（虚拟）账本，不下单、
  不连券商、不批准实盘。「ADOPTED-PAPER」只是采纳为纸面策略。
- **不承诺收益。** 这里没有任何东西预测或保证赚钱。诚实测下来
  大多数策略会被淘汰——那是工具在起作用，不是失败。案例里的
  历史纸面数字只是演示量表，不承诺任何事。
- **不是投资建议。** 这是评估纪律，不是买卖推荐。
- 阈值是政策判断、未经数据校准。跑完第一个完整评估对后复审：
  可以收紧或放宽*流程*，不得追溯改判已结束的运行。

## 许可

[MIT](LICENSE)。免费包——更完整的版本（runner 模板、数据时间戳
陷阱、多席位 LLM 评估框架）Petalworks 正在做。


## Waitlist

Want launch/update news? [Join the waitlist](https://petalworks.pages.dev/waitlist/?product=other&source=github-trading-backtest-kit) — one welcome email, then only real news. No spam, unsubscribe anytime.
