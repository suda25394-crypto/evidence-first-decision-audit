# Evidence-First Decision Audit

[English](README.md) | [简体中文](README_zh.md)

An anti-sycophancy, evidence-first AI Agent Skill for high-stakes career, business, and investment decisions.

Most AI assistants default to polite validation ("Great idea! Here are some tips to make it work!"), or over-correct into unhelpful contrarianism when told to "be critical." **Evidence-First Decision Audit** enforces a structured, cross-platform protocol that separates real barriers from hype, isolates the top 3 load-bearing assumptions, runs a 12-month pre-mortem, and outputs the cheapest real-world falsification test plus explicit kill criteria.

## What Makes It Different

| Failure Mode of Vanilla AI | How This Skill Fixes It |
| :--- | :--- |
| Comforting filler and sycophancy | Restates your real constraints first; pairs every upside with its trade-off |
| Cherry-picking tweets or survivor stories | Enforces 3-tier evidence hierarchy (Primary data > Market reality > Social opinions) |
| Dumping 15 generic risks nobody reads | Steelmans first, then caps objections at the **top 3 load-bearing assumptions** |
| Caving when you push back—or digging in when you bring new facts | Built-in **Multi-Turn Pushback Protocol** (hold ground without new facts; update openly with new facts) |
| Endless planning loops ("meta-procrastination") | Auto-switches Quick vs. Deep mode, caps loops at 2–3 rounds, and outputs a 48h–1wk micro-test + kill criteria |
| Citations without links, numbers you cannot check | Every number carries a source link; snippet-only citations are labeled "snippet only, original not opened" |
| Jargon-heavy output (Steelman, pre-mortem, kill criteria) | Plain-language output discipline: mechanisms are translated into everyday words, one idea per paragraph |

## Before vs. After Example

**Prompt:** *"I'm thinking of quitting my job to build a solo AI newsletter and indie SaaS for 6 months. Don't comfort me—tell me if this actually makes sense."*

- **Vanilla AI**: *"That's an exciting leap! Many solo founders have succeeded in AI. Make sure you build an audience, stay consistent, and manage your runway carefully..."*
- **With `evidence-first-decision-audit`**:
  1. **Verdict upfront**: Flags the dual-front trap (building both media distribution and software from zero simultaneously) and separates viable primary track from speculative side bets.
  2. **Tiered evidence**: Checks median newsletter monetization rates, solo SaaS churn/distribution benchmarks, and your actual runway/opportunity cost instead of viral X threads.
  3. **Top 3 load-bearing assumptions** ranked by `impact × likelihood × cheapness to test`, each written as `Fails if ___`.
  4. **12-month pre-mortem**: Names the single most likely failure mode and its 90-day early warning signal.
  5. **Cheapest test + kill criteria**: E.g., validate 5–10 paid pre-orders or 10 customer interviews *before* resigning, with an exact stop-loss trigger.

## Repository Structure

```text
evidence-first-decision-audit/
├── SKILL.md        # Primary English skill (auto-responds in the user's language)
├── SKILL_zh.md     # Native Simplified Chinese version
├── README.md       # English documentation
├── README_zh.md    # Chinese documentation
└── LICENSE         # MIT License
```

## Installation

Works with any AI assistant or agent framework that supports `SKILL.md` or custom instructions.

### Claude Code / Codex / Agent Skills Standard
Copy this directory into your skills folder (e.g., `.claude/skills/evidence-first-decision-audit/` or `~/.claude/skills/evidence-first-decision-audit/`). The agent automatically loads `SKILL.md`.

### Gemini / ChatGPT / Custom GPTs / Cursor / Other Clients
- **Skill-enabled clients**: Import `SKILL.md` (or `SKILL_zh.md` for Chinese-first setups) as a custom skill.
- **Cursor**: Drop the body of `SKILL.md` into `.cursor/rules/evidence-first-decision-audit.mdc`.
- **ChatGPT / Web AI**: Paste `SKILL.md` into Custom Instructions, a Project/Gem instruction box, or the first turn of a decision thread.

## Usage Examples

- `"Run an evidence-first decision audit on switching from [Field A] to [Field B] given my current constraints: ..."`
- `"Don't comfort me. Stress-test my plan to invest 6 months into [Idea], check real market barriers, and give me kill criteria."`
- `"Quick mode: should I take offer A or offer B? Here are the real numbers..."`

## Lineage & honesty note

Built on Gary Klein's pre-mortem (1989, popularized by Kahneman), the steelman argumentation tradition, and SycEval (Fanous et al., Stanford, Feb 2025, https://arxiv.org/abs/2502.08177): across ChatGPT-4o, Claude-Sonnet, and Gemini-1.5-Pro on math and medical datasets, harmful regressive sycophancy (abandoning a correct answer to agree with the user) occurred in 14.66% of cases, and once triggered, sycophantic behavior persisted across turns 78.5% of the time. The Tiger/Paper-Tiger/Elephant failure tagging originates from Shreyas Doshi's risk-classification framework, adapted via directiveforge's pre-mortem skill; the future-headline failure narratives and audit-record saving are adapted from andrea-thaena/founder-skills. Mechanisms borrowed, wording rewritten. Further mechanism credits: load-bearing assumption ranking, `Fails if ___` falsification framing, and anti-fabrication from [phuryn/pm-skills (`strategy-red-team`)](https://github.com/phuryn/pm-skills/blob/main/pm-execution/skills/strategy-red-team/SKILL.md); premise restatement, top-3 objection cap, and anti-caving/anti-contrarianism guardrails from [OneWave-AI/claude-skills (`devils-advocate`)](https://github.com/OneWave-AI/claude-skills/blob/main/devils-advocate/SKILL.md); challenge-loop iteration cap and settled ledger from [aaddrick/contrarian](https://github.com/aaddrick/contrarian); Quick vs. Deep auto-depth mode switching from [vibeeval/vibecosystem (`premortem`)](https://github.com/vibeeval/vibecosystem/blob/main/skills/premortem/SKILL.md). This protocol provides decision discipline — downside first, failure rates priced in, kill criteria written before commitment. It does not guarantee more accurate decisions, and it preserves dissent and unverified assumptions instead of laundering them into false confidence.

## Install via skills.sh

```bash
npx skills add suda25394-crypto/evidence-first-decision-audit
```

## License

[MIT](LICENSE)
