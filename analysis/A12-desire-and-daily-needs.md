# A12 — Desire (satisfaction) and daily needs: what moves a character

> **Status:** Draft
> **Date:** 2026-12-10
> **Asked by the owner:** "Let's do the desired system first. I want this system to become the main power that
> moves a character in the long term. And there is another system to drive them to do regular life, like eat,
> drink, sleep (a character has the chance to skip eat, drink, sleep, but it would lower some degrees (or one
> degree?), and when a degree is very low, they are forced to eat, drink, sleep). Please give me a draft."
> (Idea first written in [TODO.md](../TODO.md), 2026-12-10.)
> **Related plan documents:** [AI_CHARACTERS.md §5.1, §5.3, §5.4](../AI_CHARACTERS.md) (intents, plans,
> triggers), [TRAITS.md §2.3, §2.4](../TRAITS.md) (body status and levels), [ITEMS.md §7.1](../ITEMS.md) (needs),
> [ACTIONS.md](../ACTIONS.md) (`eat`, `drink`, `sleep`, `relax`, `pray`), [PLAN.md §6.2](../PLAN.md) (Stress, TBD),
> [A08](A08-plan-goals-and-responses.md) (goals and their worth), [A09 §4.11](A09-opinion-system.md) (trait changes)

## 1. The question
The owner wants **two systems** that move every character:

| System | Drives | Time scale | The owner's words |
|---|---|---|---|
| **1. Desire** (satisfaction) | **Long-term** behaviour: intents, plans, ambitions | Days, weeks | "the main power to move a character in the long term" |
| **2. Daily needs** | **Regular life**: eat, drink, sleep | Hours | "a chance to skip, but it lowers a degree; when very low, forced" |

What should each one look like, and how do they work together?

## 2. What we already know
- **Intents** (AI_CHARACTERS.md §5.1): every character has **one main ambition** and **1–3 current aims**, each with
  a strength (0–100), a reason, progress and a status. Today: *"Achieved: a new ambition grows from it."*
- **Three layers** (AI_CHARACTERS.md §5.3): ambition (*why*) → plan (*what*, written by the AI) → actions
  (*how*, run by the rules).
- **Goals in a plan** have a **worth** (1–5) and a `done_when` rule (A08 §4.1).
- **Body status** (TRAITS.md §2.3–2.4): **Hungry, Thirsty, Hot, Cold** have 3 levels (e.g. Peckish → Hungry →
  Starving). Level 3 for a long time can cause illness or death. **Tired** is a proposal there.
- **ITEMS.md §7.1:** two or three meals per game day; hunger and thirst lower health, skill and mood, and can kill;
  hungry characters may steal, beg or leave town.
- **Stress** is **TBD** (PLAN.md §6.2, open question 8): acting against your own personality builds stress; too
  much causes breakdowns and new negative traits.
- **Emotions fade** step by step, and traits change the speed (TRAITS.md §2.4: Vengeful → Angry fades slower).
- **The prototype** (A07) already has **hunger, thirst and fatigue** as numbers 0–100 (levels at 40 / 65 / 85),
  but characters follow a **fixed daily timetable** (eat at 12, sleep at 22, …). Needs do not choose actions yet.

## 3. System 1: Desire (satisfaction)

### 3.1 Options: one degree, or many?

| Option | What it is | Good | Bad |
|---|---|---|---|
| **D1. One number** | Each character has one **Satisfaction** (0–100). Every intent feeds it | Simple; easy to show and test; matches the owner's words ("the desired degree") | Does not tell **which** desire is unhappy |
| **D2. One per intent** | Each intent has its own satisfaction | Knows exactly what is wrong | Many numbers; hard to say "how happy is he overall?"; more work for the AI prompt |
| **D3. One number with reasons** *(proposal, recommended)* | Like D1, but every change records **a reason** and **which intent** (like opinions in A09) | Simple to use, and the AI and the log can still see **why** he is unhappy | A little more data than D1 |

### 3.2 The Satisfaction number (proposal, D3)
- **Range 0–100.** A new character starts at **50** (story characters: set by the writer).
- **Bands** (names shown to the player, like emotion levels):

| Value | Band | What it means |
|---|---|---|
| 80–100 | **Fulfilled** | Life is going his way. Calm, generous, patient |
| 50–79 | **Satisfied** | Normal |
| 25–49 | **Restless** | Something is missing. Looks for chances |
| 10–24 | **Frustrated** | Takes bigger risks; may gain Stress |
| 0–9 | **Desperate** | May do **unreasonable** things (§3.6) |

### 3.3 What raises it (proposal)

| Cause | Change | Example |
|---|---|---|
| A **step** towards an intent (a plan action done) | **+1 to +3** | Aldric's patrol goes well; the captain notices |
| A **goal** of a plan done (A08) | **+ worth × 3** (worth 1–5 → +3 to +15) | Aldric gets the captain's praise (worth 3 → +9) |
| An **intent achieved** | **+30 to +50** (by intent strength) | Aldric is promoted to Captain → +45 |
| Something good that fits a desire, by luck | +2 to +10 | A rival for the same post leaves town |

The change is scaled by the **intent's strength** (strength 100 = full change; strength 40 = 40%).

### 3.4 What lowers it (proposal)

| Cause | Change | Example |
|---|---|---|
| **Fading** with time (§3.5) | −3 per game day (base) | Nothing happens towards his goal |
| A plan **action or goal fails** | −2 to −10 | The captain refuses to see him |
| A **setback** to an intent | −5 to −20 | Brann is promoted instead of Aldric |
| An **intent failed or lost** | −20 to −40 | The post of Captain is given away for good |

### 3.5 Fading, and traits that change it
The owner: satisfaction **fades like an emotion**. Proposal: **−3 per game day** towards 0, so a character must
keep pursuing his desires to stay satisfied. (A Chapter 1 month is about 30 game days, so a fully satisfied
character, doing nothing, reaches Restless in about 10 days.)

| Trait | Fade speed (proposal) | Why |
|---|---|---|
| **Content** | ×0.5 | Happy with what he has |
| **Patient** | ×0.7 | Can wait |
| **Zealous** | ×0.7 | Faith gives comfort |
| **Ambitious** | ×1.5 | Always wants more |
| **Greedy** | ×1.3 | Never enough |
| **Impulsive** | ×1.3 | Bored quickly |
| **Lazy** (owner, 2026-12-10) | **slower**; proposal ×0.6 | Doesn't mind when nothing happens |
| **Diligent** (proposal, the opposite of Lazy) | ×1.2 | Feels empty without work to do |

**Not fading below a floor?** A question for the owner (question 3): should satisfaction fade towards **0**, or
towards a **resting value** set by traits (e.g. Content rests at 40, Ambitious at 15)?

### 3.6 Low satisfaction: unreasonable behaviour and Stress
**When Frustrated or Desperate, the character's choices change** (proposal):
- **Re-plans sooner.** For AI characters, falling into a lower band is an **AI trigger** (AI_CHARACTERS.md §5.4):
  the AI is told *"you are Frustrated, because …"* (with the reasons, D3).
- **Accepts riskier plans:** risky actions' chance ×1.5 when Frustrated, ×2 when Desperate (on top of Impulsive /
  Cautious).
- **Coping actions** (proposal): drink too much (`drink` → Drunk), `brawl`, gamble, quarrel, sulk at home, pray
  for hours (Zealous), wander off, `steal`, leave town. Which one is chosen depends on traits and emotions.

### 3.6.1 Stress: moved to A13
**The stress system now has its own report: [A13](A13-stress-system.md)** (owner, 2026-12-10). In short: a hidden
**Stress degree** (0–100) plus a visible **Stress emotion**. Low Satisfaction and bad daily needs push the degree
up (as do lies, acting against one's nature, work, sickness and wounds); sleep and slow fading bring it down.

### 3.7 Intents: achieved, removed, and new ones
The owner's rule:
1. **An intent is achieved** → a **big gain** in satisfaction, and the intent is **removed**.
2. Satisfaction then **fades** over the next days.
3. **When it stays low for a few days**, the character gets a **new intent** (or a new plan) to gain more.

**"Low for a few days" is a chance, not a fixed day** (owner, 2026-12-10): when satisfaction is **below 40**
and the character has **no active current aim** (or it is stuck, with no progress), he may get a new aim. **The
longer he has had no aim, the higher the chance.**

Proposal for the numbers: each night, chance = **+10% for every day** without an aim (day 1: 10%, day 2: 20%,
day 3: 30%, …), up to **90%**.

| Trait | Chance per day without an aim | Half of such characters have a new aim by about |
|---|---|---|
| Normal | +10% a day | **day 3** |
| **Lazy** (owner: longer than others) | +5% a day (proposal) | **day 5–6** |
| **Diligent** (proposal) | +15% a day | **day 2** |

When the roll succeeds:
- **Rule-run characters:** the rules pick a new aim from traits, background and memories (AI_CHARACTERS.md §5.1).
- **AI characters:** an AI trigger: *"you have been Restless for 4 days with no aim; your last aim was achieved /
  is stuck"*. The AI proposes a new aim or plan; the rules check it.

**Lazy characters wait longer** (owner, 2026-12-10): a **Lazy** character can live **longer than others with no
plan and no intent**. With his slower chance and his slower fading (§3.5), a Lazy man may drift for weeks, doing
only his job, his meals and his habits (§4.4).

**This changes AI_CHARACTERS.md §5.1** ("Achieved: a new ambition grows from it" **at once**). With the owner's
rule, there is first a **quiet time of enjoying it**, and the new aim comes only when satisfaction falls. It feels
more human: after the promotion, Aldric celebrates for a while before he wants more.

**What about the main ambition?** Proposal: only **current aims** are removed and replaced this way. The **main
ambition** (life goal) stays until achieved or broken (question 5).

### 3.8 How satisfaction moves characters: choosing what to do
"Wants to gain more" means **choosing the actions and plans with the biggest expected gain**:
- **Rule-run characters:** each option gets a score = **expected gain** (worth × intent strength × chance of
  success). The highest score wins, with some randomness.
- **AI characters:** the AI prompt shows **satisfaction, its band, its trend and the top 3 reasons**. The plan's
  goals already have a worth (A08), so the AI is asked to prefer plans that serve its strongest intents.
- **The lower the satisfaction, the more urgent:** a Desperate character takes long shots; a Fulfilled one rests.

**Example (Aldric, intent: become Captain, strength 80):**

| Day | Event | Satisfaction |
|---|---|---|
| 1 | Starts | 50 (Satisfied) |
| 2 | Brann is praised by the lord, not Aldric (setback −10 × 0.8) | 50 − 3 − 8 = **39** (Restless) |
| 3–4 | Nothing new; fading | **33** |
| 5 | Plan goal "win the captain's trust" done (worth 4 → +12 × 0.8) | 33 − 3 + 10 = **40** |
| 9 | **Promoted to Captain** (+45 × 0.8 = +36); intent removed | **≈ 70** (Satisfied) |
| 10–20 | Enjoys it; fades −3 a day | 70 → **≈ 37** |
| 21–24 | Below 40, no aim: chance 10%, 20%, 30%… each night → **new aim**, on about day 23 (e.g. "become a knight", or "marry Mira") | |

## 4. System 2: Daily needs (eat, drink, sleep)

### 4.1 Options: one degree, or one per need? (the owner asked)

| Option | What it is | Good | Bad |
|---|---|---|---|
| **N1. One per need** *(proposal, recommended)* | **Hunger, Thirst, Tiredness**, each 0–100 (100 = worst). Each is a body status with 3 levels (TRAITS.md §2.3) | Already in TRAITS.md and in the prototype; each need has its own clear fix (eat fixes hunger, not sleep) | Three numbers to watch |
| **N2. One "comfort" degree** | One number that all needs lower | Simple to show | A character who slept well but ate nothing looks "half OK"; the game can't tell **what** to do |
| **N3. Both** | N1, plus their sum lowers a general **well-being** | Good for the player's view | More parts; overlaps with Satisfaction and emotions |

### 4.2 How a need works (proposal, N1)

| Need | Rises (per game hour) | Level 1 / 2 / 3 at | Fixed by |
|---|---|---|---|
| **Hunger** | +3 (hard work +5; Cold ×1.3) | 40 / 65 / 85 | `eat` (a meal −60) |
| **Thirst** | +4 (heat, work, battle +7) | 40 / 65 / 85 | `drink` (−70) |
| **Tiredness** | +4 awake (hard work +6) | 40 / 65 / 85 | `sleep` (−12 per hour asleep), `rest` (a little) |

(The same thresholds as the prototype today: 40 / 65 / 85.)

### 4.3 Skipping, and being forced
Each time a need reaches a **chance to act** (meal time, a free moment, or a level going up):

| Need level | What happens (proposal) |
|---|---|
| **0** (below 40) | Does not think about it, unless it is a habit time (a meal at noon) |
| **1** (Peckish, Dry, Weary) | **Chance to skip: 70%** if busy with a plan action, 20% if not |
| **2** (Hungry, Thirsty, Tired) | **Chance to skip: 30%** if busy, 5% if not. Effects of level 2 (TRAITS.md §2.3) |
| **3** (Starving, Parched, Exhausted) | **Forced.** He drops what he is doing and eats, drinks or sleeps. If he has no food: buys, begs, steals (ITEMS.md §7.1). If Exhausted: falls asleep **where he is** |

**Traits change the chance to skip** (proposal): Diligent and Ambitious skip more (×1.3); Lazy skips less (×0.5);
a strong emotion (Furious, Terrified) or danger skips **always** until level 3.

**Skipping costs** (the owner asked: "lower some degrees, or one degree?"):
- **The need itself** keeps rising, so its level effects come (work worse, Angry comes more easily, …).
- **Satisfaction is not lowered** by skipping (proposal). Skipping is a **price paid for a desire**: Aldric skips
  dinner to finish his patrol report; he gets hungrier, but his satisfaction may go **up** from the report.
- **Exception:** being at level 2–3 for long **can** lower satisfaction a little (−1 per 6 game hours), because a
  hungry, tired man is not happy (question 8).

### 4.4 Habits: the daily timetable
The prototype uses fixed timetables. Proposal: keep them as **habits**, not orders.
- A habit time (noon meal, bedtime) gives a **chance to act** on the need, even at level 0.
- A plan action or a level-3 need **overrides** the habit.
- So a calm day looks the same as today's timetable, but a busy or desperate day breaks it.

## 5. How the two systems work together: who wins?
Every moment, the rules pick the character's next action in this order (proposal):

| Priority | What | Example |
|---|---|---|
| 1 | **Danger** (flee, defend) | Raiders attack the market |
| 2 | **Forced needs** (level 3) | Exhausted: sleeps on the bench |
| 3 | **A strong emotion** at level 3 (TRAITS.md §2.4) | Furious: attacks Brann |
| 4 | **Plan actions** (driven by **Satisfaction** and intents), **or** needs at level 1–2, by the skip chance (§4.3) | Finishes the report, or eats |
| 5 | **Habits** (the daily timetable) | Goes home at 22:00 |
| 6 | **Idle** (wander, chat, rest) | Sits at the well |

**In one sentence:** daily needs keep the body alive **now**; satisfaction pushes the life **forward**.

## 6. Cost and performance
- **The rules part** (numbers rising and falling, skip rolls) is tiny work for the computer, even for 100
  characters (A04).
- **AI calls:** a few more **triggers** for AI characters: a band drop, a new intent after "low with no aim", a
  breakdown. Estimate **+1 to +3 calls per AI character per game week**. Very small compared with A01's 700 calls
  per real hour.
- **The prompt grows** by ~60 tokens (satisfaction, band, trend, 3 reasons). Small.

## 7. Recommendation (proposal)
- **Desire:** **D3**, one Satisfaction number (0–100) with reasons; fades −3 a day, speed changed by traits; low
  bands bring riskier choices, coping actions and raise the **Stress degree** (the owner's design, [A13](A13-stress-system.md)); an achieved aim
  gives a big gain and is removed; below 40 with no aim, a **daily chance that grows** → a new aim.
- **Daily needs:** **N1**, Hunger, Thirst and Tiredness (adds **Tired** to body status); a chance to skip at levels
  1–2, **forced at level 3**; skipping does **not** lower satisfaction directly.
- **Daily timetable** becomes **habits**, which needs and plans can override.
- **Test it in the small demo** first (when the owner says to build it).

## 8. Questions for the owner
1. **Desire:** option **D1, D2 or D3** (one number with reasons)? Is the name **Satisfaction** good, or another word?
2. **Raises and lowers** (§3.3, §3.4): are the causes and sizes right?
3. **Fading** (§3.5): −3 a day? Towards **0**, or towards a **resting value** set by traits? Is the trait table
   right (with **Lazy ×0.6** and **Diligent ×1.2**, proposals)?
4. **Low satisfaction** (§3.6): are the bands, the riskier choices and the coping actions right?
   ~~Stress as a trait~~: the owner's design (2026-12-10): a **Stress degree** plus a **Stress emotion** ([A13](A13-stress-system.md)).
5. **New intents** (§3.7): a chance each night (owner), **+10% per day** without an aim, up to 90%? **Lazy +5%**,
   **Diligent +15%** (proposal)? Only **current aims** are removed and replaced, and the **main ambition** stays? (This changes AI_CHARACTERS.md §5.1.)
6. ~~Stress from acting against one's values~~: the owner (2026-12-10): it goes into the **one Stress degree**,
   with lies and pretending; no strain per mask ([A13](A13-stress-system.md)).
7. **Daily needs:** option **N1, N2 or N3**? Add **Tired** as a body status?
8. **Skipping** (§4.3): the chances, and does skipping lower satisfaction (proposal: no, except long level 2–3)?
9. **Priority order** (§5): right?
10. **The player:** the player has the same **needs** (forced sleep and eating apply to the player too)? Does the
    player have **Satisfaction**, and does it do anything (e.g. Stress), or is it only shown?
11. **Animals** (TODO new idea 2): should they later use the **same needs** system (eat, drink, sleep, plus mate)?
12. ~~The Stress details~~: **moved to [A13](A13-stress-system.md) §7** (2026-12-10).

## 9. The owner's decision
*(to be filled in when Final)*

## 10. Changes made to the plan documents
*(to be filled in when Final)*
