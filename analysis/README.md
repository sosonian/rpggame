# Analysis reports

This folder holds the **analysis reports**. Each piece of analysis work gets its own report.
The **plan documents** in the main folder (PLAN.md, AI_CHARACTERS.md, ACTIONS.md, IDEAS.md, EVENTS.md,
WARFARE.md, ITEMS.md) hold only the **agreed design**.

## How it works

1. **The owner asks a question** that needs analysis, e.g. *"Should events be checked after every action, or
   every time unit?"*
2. **A new report is written** in this folder, with status **Draft**. The plan documents are **not** changed yet.
3. **The owner reads it, asks questions, and decides.** The report is revised as needed.
4. **When the owner decides, the report becomes Final.** It records the decision and the date.
5. **Only then are the plan documents updated.** They get the decision, a short summary, and a link to the report.

## Report status

| Status | Meaning |
|---|---|
| **Draft** | Being worked on. Nothing in the plan documents has changed because of it |
| **Final** | The owner has decided. The plan documents have been updated |
| **Replaced** | A later report took its place (the report says which) |

## Reports

| # | Report | Date | Status | Plan documents updated |
|---|---|---|---|---|
| A01 | [AI-played characters: approaches and cost](A01-ai-characters-and-cost.md) | 2026-11-20 (updated 2026-11-27) | Final | AI_CHARACTERS.md |
| A02 | [Who is affected, and who notices?](A02-who-is-affected.md) | 2026-11-27 | Final | EVENTS.md §1.4, §1.6, §1.7; TRAITS.md |
| A03 | [When to check for events](A03-event-check-timing.md) | 2026-11-27 | Final | EVENTS.md §5 |
| A04 | [Performance of event checks](A04-event-check-performance.md) | 2026-11-27 | Final | EVENTS.md §5.7, AI_CHARACTERS.md §2.3 |
| A05 | [Storing faded memories: mark, don't delete](A05-memory-storage.md) | 2026-11-27 | **Draft** | — |
| A06 | [The size of the town, and how long walking takes](A06-town-size-and-walking.md) | 2026-11-27 | **Draft** | — |
| A07 | [A tiny prototype: 10 characters reacting to each other](A07-tiny-prototype.md) | 2026-12-03 | Final | PLAN.md §8, §9; CLAUDE.md |
| A08 | [Goals of a plan, and responses to actions](A08-plan-goals-and-responses.md) | 2026-12-09 | **Draft** | — |
| A09 | [A richer opinion system: opinions about anything](A09-opinion-system.md) | 2026-12-09 | **Draft** | — |
| A10 | [Jobs, and the experience they give](A10-jobs.md) (experience system removed: see A20; job list kept) | 2026-12-09 | **Draft** | — |
| A11 | [Performance and cost of using AI for spill](A11-ai-spill-cost.md) | 2026-12-10 | **Draft** | — |
| A12 | [Desire (satisfaction) and daily needs](A12-desire-and-daily-needs.md) | 2026-12-10 | **Draft** | — |
| A13 | [The stress system](A13-stress-system.md) | 2026-12-10 | **Draft** | — |
| A14 | [The romance system](A14-romance-system.md) | 2026-12-11 | **Draft** | — |
| A15 | [Intimacy: sex actions, the prostitute job, Lustful / Chaste, the general's bargain](A15-intimacy.md) | 2026-12-11 | **Draft** | — |
| A16 | [Satisfaction of 50 rule-run characters over 60 days, with and without a resting value](A16-satisfaction-60-days.md) ([charts](A16-satisfaction-60-days.html)) | 2026-12-13 | **Draft** | — |
| A17 | [Daily life without a routine: do people still go to work?](A17-life-without-routine.md) ([charts](A17-life-without-routine.html)) | 2026-12-13 | **Draft** | — |
| A18 | [Trade and prices: how characters know prices, and how they trade](A18-trade-and-prices.md) | 2026-12-13 | **Draft** | — |
| A19 | [The skill system: know-how, strategies and perks learned by work](A19-skill-system.md) | 2026-12-14 | **Draft** | — |
| A20 | [Jobs, works and skills: the job system re-designed](A20-jobs-works-skills.md) | 2026-12-14 | **Draft** | — |
| A21 | [Default knowledge and known events](A21-default-knowledge-and-known-events.md) | 2026-12-17 (updated 2026-12-31) | Final (§10 opened, Draft) | EVENTS.md §1.8, MEMORIES.md §1.1, TRAITS.md §2.6, IDEAS.md §3.6, PLAN.md §6.11, WARFARE.md §4.1, §4.7, §4.9 |
| A22 | [Battle and fighting: fear in battle, steadying the shaken, and how fights play](A22-battle-and-fighting.md) | 2027-01-02 | **Draft** | — |
| A23 | [2.5D or a 3D engine: showing parry, dodge and combat positioning](A23-2-5d-or-3d.md) | 2027-01-03 | **Draft** | — |

## Template for a new report

```markdown
# A00 — Title

> **Status:** Draft | Final | Replaced
> **Date:** YYYY-MM-DD (updated YYYY-MM-DD)
> **Asked by the owner:** "the question, in the owner's words"
> **Related plan documents:** links

## 1. The question
## 2. What we already know (facts and earlier decisions)
## 3. Options
## 4. Analysis (good and bad of each option)
## 5. Recommendation
## 6. The owner's decision (filled in when Final)
## 7. Changes made to the plan documents (filled in when Final)
```
