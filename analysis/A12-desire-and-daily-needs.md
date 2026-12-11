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
- **Intents** (AI_CHARACTERS.md §5.1): every character has **one main ambition** and **1–3 current aims** (the owner
  changes this in §3.9: only Ambitious characters have a life goal), each with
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
| **D3. One number with reasons** *(**chosen by the owner, 2026-12-10**)* | Like D1, but every change records **a reason** and **which intent** (like opinions in A09) | Simple to use, and the AI and the log can still see **why** he is unhappy | A little more data than D1 |

### 3.2 The Satisfaction number (D3, chosen by the owner, 2026-12-10)
- **Range 0–100.** A new character starts at **50** (story characters: set by the writer).
- **Bands** (names shown to the player, like emotion levels):

| Value | Band | What it means |
|---|---|---|
| 80–100 | **Fulfilled** | Life is going his way. Calm, generous, patient |
| 50–79 | **Satisfied** | Normal |
| 25–49 | **Restless** | Something is missing. Looks for chances |
| 10–24 | **Frustrated** | Takes bigger risks; may gain Stress |
| 0–9 | **Desperate** | May do **unreasonable** things (§3.6) |

### 3.3 What raises it (accepted by the owner, 2026-12-10)

| Cause | Change | Example |
|---|---|---|
| A **step** towards an intent (a plan action done) | **+1 to +3** | Aldric's patrol goes well; the captain notices |
| A **goal** of a plan done (A08) | **+ worth × 3** (worth 1–5 → +3 to +15) | Aldric gets the captain's praise (worth 3 → +9) |
| An **intent achieved** | **+30 to +50** (by intent strength) | Aldric is promoted to Captain → +45 |
| Something good that fits a desire, by luck | +2 to +10 | A rival for the same post leaves town |

The change is scaled by the **intent's strength** (strength 100 = full change; strength 40 = 40%).

### 3.4 What lowers it (accepted by the owner, 2026-12-10)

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

#### 3.5.1 Fading to 0, or to a resting value? (explained for the owner, 2026-12-10)
**What a "resting value" is:** the level where satisfaction **stops fading** when nothing happens. With fading
to **0**, a character who achieves nothing ends at 0 (Desperate). With a resting value, he ends at his **normal
level**, for example 30 (Restless, but calm).

**Why it matters: the math with fading to 0.** A normal man (no special traits) at 50, with no progress:

| Day | Satisfaction (−3 a day) | Band | Stress from it (A13 §4.1) | Stress, normal working day (A13 §4.3: −1 a day) |
|---|---|---|---|---|
| 0–3 | 50 → 41 | Satisfied | 0 | goes **down** |
| 4–8 | 38 → 26 | Restless | 0 | goes **down** |
| 9–13 | 23 → 11 | **Frustrated** | +2 a day | net **+1** a day |
| 14+ | 8 → 0 | **Desperate** | +4 a day | net **+3** a day: **Breaking** (80+) by about day 38, Insanity possible by about day 51 |

So **with fading to 0, everyone who does not achieve things slowly breaks down**: the quiet farmer, the old
widow, the Content baker. Fading to 0 only works if **every** character always has aims that make progress. The
new-aim rule (§3.7) helps (below 40 → a new aim within a few days), but **rule-run background characters** have
simple aims ("work, eat, save money") and may not make enough progress. The town could fill with desperate,
stressed people for no story reason.

**The good side of fading to 0:** strong pressure. Nobody can sit still; everyone is pushed to act. This is the
owner's idea: satisfaction is "the main power that moves a character".

**The outcome of fading to 0 with today's rules** (a small simulation, asked by the owner, 2026-12-10). Each
character starts at Satisfaction 50 and Stress 10, works a normal day and sleeps well (A13 §4.3: −1 Stress a
day). Gains use §3.3 (a step +1–3, a goal +worth × 3, all × the intent's strength):

| Character | Gains (average) | Day 10 | Day 30 (end of Chapter 1) | Breaking (Stress 80+) |
|---|---|---|---|---|
| 1. **Stuck**: no progress at all | 0 | 20, Frustrated | **0, Desperate**; Stress 58 | **day 38** |
| 2. **Ordinary worker**: a small step each day (+2), a small goal each week (worth 2), strength 60 | ≈ +1.7 a day | 36, Restless | **10, Frustrated**; Stress 13 | **day 53** |
| 3. The same worker, **Content** (fades ×0.5) | ≈ +1.7 a day | 51, Satisfied | **55, Satisfied**; Stress 0 | never |
| 4. The same worker, **Ambitious** (fades ×1.5) | ≈ +1.7 a day | 21, Frustrated | **0, Desperate**; Stress 56 | **day 38** |
| 5. **Busy AI character**: steps +3 a day, a goal (worth 3) every 3 days, strength 80 | ≈ +5 a day | 66, Satisfied | **100, Fulfilled**; Stress 0 | never |

**What this shows:**
1. **There is no stable middle.** If a character's gains are **below 3 a day**, he sinks to 0 and breaks down;
   **above 3 a day**, he climbs to 100 and stays there. Almost nobody stays near 50.
2. **Everything depends on what counts as a "step".** If a day of ordinary work counts as a step towards "save
   money", the worker may get enough; if not, every ordinary townsperson is Desperate by the end of Chapter 1.
3. **An ordinary Ambitious worker breaks down as fast as a man with no progress at all** (Breaking by day 38).
4. **The top is a problem too.** A busy character reaches **100 and stays there**, with no pressure left. (In real
   play, an achieved aim is removed, so his gains stop and he fades again; the new-aim rule (§3.7) then starts him
   again. That part works.)
5. **The new-aim rule does not save the stuck ones:** a new aim gives no satisfaction by itself, only its
   progress does.

So fading to 0 **works only if every character's gains are tuned to about 3 a day**, which is hard for 100
background characters with simple aims. This is the main reason for a resting value (R2) or small daily joys
(R3).

**Options:**

| Option | How it works | Good | Bad |
|---|---|---|---|
| **R1. Fade to 0** | As now | Strongest push to act; simplest | Anyone without progress breaks down (above); needs good aims for **every** character |
| **R2. Fade to a resting value** *(proposal, recommended)* | Fades −3 a day **down to** a resting value set by traits, and stops there | Ordinary people stay calm; only **real setbacks** (failures, losses, hunger) push them below. Still pushes to act: the resting value is **below 40**, so a new aim still comes (§3.7) | A little less pressure; one more number per character (from traits, so no extra work) |
| **R3. Fade to 0, plus small daily joys** | Fades to 0, but a normal day gives small gains: a good meal +1, time with family or friends +1, a day's work done +1 | Ties satisfaction to daily life; feels warm | Many small rules to balance; hard to test |

**Resting values for R2** (proposal):

| Who | Resting value | Band at rest | What it means |
|---|---|---|---|
| Normal | **30** | Restless | Wants something, but calm; gets new aims (below 40) but **no Stress** (above 25) |
| **Content** | 40 | Satisfied (at the edge) | Happy with an ordinary life; new aims come rarely |
| **Lazy** | 35 | Restless | Drifts happily |
| **Ambitious** | 20 | **Frustrated** | Can't sit still: an idle Ambitious man **slowly gains Stress** (+1 a day on a normal day), so he must act |
| **Greedy** | 25 | Restless (at the edge) | Never quite satisfied |

**With R2, the same normal man** settles at **30** after about 7 days and **stays there**: Restless, looking for
a new aim, but not stressed. His Stress still falls on a normal day.

### 3.6 Low satisfaction: unreasonable behaviour and Stress
**When Frustrated or Desperate, the character's choices change** (accepted by the owner, 2026-12-10):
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

**What about the life goal?** Only **intents** are removed and replaced this way. The **life goal** (only for
Ambitious characters) stays until achieved or broken: see §3.9 (the owner's design, 2026-12-10).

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

### 3.9 Three layers of wanting: life goal, intents, plans (the owner's design, 2026-12-10)
**The owner's design:**
1. **A new top layer: the life goal.** It takes a **long time** to achieve: a whole chapter, or even the whole
   story.
2. **Only characters with the trait Ambitious have a life goal.** Even an **AI-played** character has **no** life
   goal if he is not Ambitious.
3. **A life goal is single** (one per character). **Intents can be several**; some traits give a chance of
   **more** intents.
4. **Only a few people** have a chance to **gain** Ambitious.
5. **Everyone else still has intents**, and an intent must be **reasonable** and reachable in the **middle term**.
   Examples: a poor man wants to **earn 10 silver coins**; a farmer wants to **harvest 15 bushels**.

| Layer | Who has it | How many | How long | Example |
|---|---|---|---|---|
| **Life goal** | **Only Ambitious** characters | **One** | A chapter or the whole story | Become lord of the county; found a merchant house; become a knight |
| **Intent** | **Everyone** | One or more | Middle term (proposal: a few game days to a few weeks) | Earn 10 silver; harvest 15 bushels; become Captain; marry Mira |
| **Plan → actions** | Everyone (AI or rules) | One at a time | Hours to days | Buy beer, hire a helper, sell to the garrison (AI_CHARACTERS.md §5.3) |

**This changes AI_CHARACTERS.md §5.1**, where today **every** character has "one main ambition and 1–3 current
aims". (Only when this report is Final.)

**Details to fill in (proposals):**
- **How many intents:** normally **1–2**. **Diligent**, **Greedy** and **Ambitious**: a chance of **one more**.
  **Lazy** and **Content**: usually **1**.
- **Middle term:** an intent should be reachable in about **3 to 20 game days** (Chapter 1 is about 30).
- **Intents are measurable** where possible: an **amount** and a **target** (10 silver, 15 bushels, the rank of
  Captain), like goals in A08.
- **Intents come from the character's life:** his job (A10), his needs, his traits and memories. A poor man's
  intents are small; a merchant's are bigger.
- **The life goal feeds intents:** an Ambitious man's intents are usually **steps** towards his life goal
  ("become Captain" on the way to "become a knight").
- **Satisfaction from the life goal:** a **milestone** (a big step, e.g. becoming Captain on the way to
  knighthood) gives **+10 to +20** on top of the intent's own gain. **Achieving** the life goal: **+60** or more.
  An Ambitious man who achieves it may, by chance, choose a **new, bigger** life goal.
- **Losing Ambitious** (A09 §4.11 trait changes, e.g. after being maimed): the life goal **fades and is
  dropped**, maybe with a Stress cost (A13).
- **Gaining Ambitious** is rare: e.g. through long Jealousy (TRAITS.md §2.4), a big success, or a turning point
  (A09 §4.11). Proposal: a low chance, and only from such events.

**Love and marriage are intents, not a life goal** (my advice, **accepted by the owner, 2026-12-11**):
- **Marriage is an intent, open to everyone** ("win Mira's heart", "marry Mira"). It is born from **love** (a
  high love opinion, A09), not from ambition. A long courtship is split into **steps**, each a middle-term intent
  that pays out satisfaction.
- **Values give non-Ambitious people their long-term direction.** A09 concepts (love, family, faith, loyalty…)
  work as **life-long leanings**: a man who values family highly keeps forming intents like "marry", "build a
  house for my children", and gains **more** satisfaction from intents that match his values. Most people have no
  grand plan, but they know what matters to them.
- **Ambitious people may still use marriage for ambition**, e.g. "marry into the Count's family" as a step or
  milestone towards a life goal.
- **How love intents appear** will be designed in a separate **romance system** ([TODO.md](../TODO.md), owner,
  2026-12-11).

**How this helps the fading problem (§3.5.1)** (proposal): if intents are **measurable**, then **every bit of
progress can pay out** satisfaction. Proposal: an intent is worth a total gain (e.g. **+40** × strength), paid
**in parts as progress is made**, and the rest when achieved.
- *Example:* a poor man wants to earn 10 silver (strength 60) and earns 1 silver a day. Each silver pays
  +40 × 0.6 ÷ 10 ≈ **+2.4** a day; he finishes on day 10.
- That is close to the fading of −3 a day, so he **sinks only slowly** while working, and **jumps up** when he
  reaches his aim. A clear answer to "what counts as a step" (§3.5.1, point 2).
- It still needs to be checked against R1, R2 and R3 (question 3).

## 4. System 2: Daily needs (eat, drink, sleep, fun, sex)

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
| **Tiredness** | +4 awake (hard work +6); **depends on the action** (§4.5) | 40 / 65 / 85 | `sleep` (−12 per hour asleep), `rest` (−3 per hour) |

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

### 4.5 Tiredness from actions (the owner's rule, 2026-12-11; amounts are a proposal)
**The owner's rule:** doing an action **raises the Tiredness degree** (the "exhaust degree"), and **how much
depends on the action**.

**How it adds up (proposal):** Tiredness per game hour = **+2 for being awake** + **the action's cost**. This keeps
§4.2: a normal working day is +4 an hour, hard work +6 an hour.

**Ongoing actions** (cost per game hour of doing them):

| Effort | Cost / hour | Total with being awake | Examples |
|---|---|---|---|
| **Rest** | −5 (instead of the +2) | **−3** | `rest` (sitting, lying awake) |
| **Sleep** | −14 (instead of the +2) | **−12** | `sleep` (as §4.2) |
| **Still** | +0 | +2 | `talk`, `chat`, `gossip`, `eat`, `drink`, `wait`, `read`, `pray`, `trade`, being on watch while sitting |
| **Light** | +1 | +3 | `go_to` (walking), shopping, writing, light crafts (tailor, scribe), `guard` (standing) |
| **Normal work** | +2 | +4 | most jobs' `work` (A10), `patrol`, riding, `gather`, `make` |
| **Hard** | +4 | +6 | smithing, field work at harvest, building, carrying loads, `train`, `hunt`, marching |
| **Very hard** | +8 | +10 | running, `flee`, chasing, climbing, swimming |
| **Battle** | +15 | +17 | fighting in a battle (WARFARE.md) |

**Short actions** (a cost **per use**, on top of the hour they happen in):

| Action | Cost per use | Why |
|---|---|---|
| `recall` | +2 | The owner's rule: it **costs stamina** (ACTIONS.md decision 15). A mental effort |
| A fight: `brawl`, a duel, an attack | +10 to +20 (longer fight = more) | A few minutes of all-out effort |
| `make_love` | +5 | A body effort (A15) |
| `fondle` | +1 | Small |
| `steal`, a fast `escape` | +3 | A short burst of tension and movement |
| Most talk actions: `seduce`, `threaten`, `insult`, `request`… | +0 | No body effort (their strain goes into **Stress**, A13) |

**Who tires faster or slower (proposal):**

| Who | Change to the action cost (not to sleep or rest) |
|---|---|
| **Strong** | ×0.8 |
| **Sickly**, **Ill**, **Wounded** | ×1.5 (as A07: "Tired faster") |
| Age **50+** | ×1.2 |
| Hungry or Thirsty at level 2 or more | ×1.2 |
| Used to it: a job's normal work (a smith smithing) | ×0.8 *(maybe later, with skills)* |

**Tiredness also limits actions (proposal):**
- **Level 2 (Tired):** hard, very hard and battle actions **work worse** (TRAITS.md §2.3).
- **Level 3 (Exhausted):** he **cannot start** hard actions, and is forced to sleep (§4.3), except in **danger**
  (§5, priority 1). In a battle or a chase, an Exhausted man fights badly and may fall.

**Examples (proposal numbers):**
- **A harvest day:** a farmer is awake 15 hours: 10 hours of field work (10 × 6 = 60) and 5 still or light hours
  (about 12). Tiredness 0 → **72 (Tired)** by evening. 7 hours of sleep (−84) bring him back to 0.
- **The day of the attack:** Aldric has walked and talked all morning (5 hours, about 15). Then he `flee`s from the
  market for 30 minutes (+5), and fights at the gate for 2 hours (+34) and in 3 brawls (+45). He is at **99
  (Exhausted)**: once the danger ends, he falls asleep where he stands.

**One question here:** is the exhaust degree the **same number as Tiredness** (proposal, simpler: one number;
"stamina" in ACTIONS.md and MEMORIES.md means the same thing), or a **second, short-term "stamina"** that a few
minutes' rest refills, while Tiredness needs sleep (more real, but one more number)? (Question 14.)

### 4.6 How long actions take (the owner's rule, 2026-12-11; amounts are a proposal)
**The owner's rule:** an action also **takes time**, and how long depends on the action. While he does it, the
character does nothing else, and the world goes on around him.

The time unit is **10 game minutes = 5 real seconds** (AI_CHARACTERS.md decision 4). So 1 game hour = 30 real
seconds, and 1 game day ≈ 12 real minutes.

| Length | Game time | Real time | Examples |
|---|---|---|---|
| **A moment** | about 2 game minutes (several fit in one time unit) | about 1 second | `greet`, `give`, `pay`, `insult`, `threaten`, `steal` (a purse), a drink of water |
| **Short** | 10 game minutes (1 unit) | 5 seconds | one exchange of `talk` / `chat` / `gossip`, `request`, `seduce` (one try), buying one thing, `fondle`, `recall` (one memory), a short `pray` |
| **A fight** | 2–10 game minutes | 1–5 seconds | `brawl`, a duel (battles use finer steps, WARFARE.md) |
| **Medium** | 30–60 game minutes | 15–30 seconds | `eat` a meal (30 min), a long talk or a deal (30 min), `make_love` (30–60 min), `read`, shopping at the market, a church service |
| **Long, length chosen** | hours | minutes | `work` (a shift of 4–10 hours), `sleep` (until rested, or a set hour), `rest`, `train` (1–3 hours), `patrol` (2–4 hours), `gather`, `hunt` (half a day) |
| **Set by the thing made** | from the recipe | — | `make`: a loaf, a horseshoe, a sword each take their own time (ITEMS.md) |
| **Set by distance** | from walking speed | — | `go_to`: about 12 game minutes across the town (A06); riding is faster |

**Tiredness and time together:** a long action pays its **cost per hour** (§4.5) for each hour it lasts; a short
action pays its **cost per use** once.

**Rules around time (proposal):**
- **Long actions can be interrupted** by danger, a forced need, a strong emotion or someone talking to him (§5).
  He keeps what he has done so far: 3 hours of a 6-hour shift give half the pay.
- **Faster or slower:** **Quick** ×0.8 for body actions (fight, run, work by hand); **Tired** (level 2) ×1.2;
  **Exhausted** ×1.5; later, **skill** in a job makes work faster.
- **The player** chooses how long for the "length chosen" actions (e.g. "work until noon", "sleep until dawn"), and
  can stop them at any time. While the player sleeps or works, the game may run faster (AI_CHARACTERS.md: speed
  control).

### 4.7 A fourth need: Fun (the owner's decision, 2026-12-11; details are a proposal)
**The owner's decision (2026-12-11):**
- **No separate Joy degree.** Joy stays the **Joyful emotion** (hours). Lasting happiness is **Satisfaction** (days
  and weeks).
- **Add a fourth daily need: Fun.** Characters **seek pleasure** when life is dull. This brings the tavern, games
  and festivals to life.

**How it works (proposal):** the same form as the other needs (§4.2): a number **0–100, 100 = worst**, with 3
levels at **40 / 65 / 85**. The number is called **Boredom** (it rises, like Hunger); the need is **Fun**.

| Level | Name (proposal) | Effect |
|---|---|---|
| 1 | **Restless** | Looks for something to do in free time; a small chance to drift to the tavern |
| 2 | **Bored** | Works a little worse; Annoyed comes more easily (TRAITS.md §2.4); fun actions get a high chance in free time |
| 3 | **Fed up** | **Not forced** like hunger (it does not kill), but **risky choices**: a drinking bout, gambling too much, picking a fight, leaving a post early, an affair. A story driver |

**What raises it (per game hour awake):**

| Situation | Boredom |
|---|---|
| Normal day | **+1** (so a dull life reaches Restless in about 2.5 days, Bored in about 4) |
| The same work every day, or idle with nothing to do (a guard on a quiet wall, a prisoner) | +1.5 |
| Something new is happening (news, a stranger, danger, a battle) | **0**: no boredom in exciting times |
| Asleep | 0 |

**What lowers it: fun actions** (they also take time, §4.6, and some cost Tiredness, §4.5, or money):

| Action | Boredom | Notes |
|---|---|---|
| `relax` at the tavern: drinking, songs, talk | −15 per hour | Costs money (a drink); a chance to meet people (ACTIONS.md) |
| `chat` / `gossip` with friends | −8 per hour | Free |
| *`gamble`* (new, proposal) | −25 per hour | Money won or lost; Greedy and Impulsive like it |
| *`dance`* / a festival, a feast, a wedding (new, proposal) | −30 per hour | Events (A14 §4.7: the wedding); Tiredness +1 per hour |
| *`play`*: music, dice, stories, games (new, proposal) | −15 per hour | Free; some need an item (a lute, dice) |
| `make_love` | −30 per use | With Joyful (A15 §4.2.2) |
| `hunt` (for pleasure), `train` for a Brave soldier | −10 per hour | Work that some enjoy |
| `pray` (only Zealous) | −10 per hour | A Zealous man finds joy in faith |

**Traits change it (proposal):**

| Trait | Effect |
|---|---|
| **Diligent** | Boredom rises ×0.7; work lowers it a little (−3 per hour of work) |
| **Lazy** | Boredom rises ×1.3 |
| **Content** | ×0.7 (simple pleasures are enough) |
| **Impulsive**, **Lustful** | ×1.2; at Fed up, risky choices are more likely |
| **Zealous** | Sees drinking and gambling as sin: uses `pray`, `chat`, festivals instead |

**Links to the other systems (proposal):**
- **Joyful:** a fun action has a chance to give **Pleased** (+1 level of Joyful), more for the best ones (a
  festival, `make_love`).
- **Stress (A13):** Bored or Fed up for long adds a little Stress (**+0.5 a day**), like other needs at level 2–3.
- **Satisfaction:** a fun action is **not** an aim, so it does not raise Satisfaction (unless an intent is about
  it). This keeps Fun separate from Satisfaction.
- **Priority (§5):** Fun is a **level 1–2 need**, chosen by the skip chance (§4.3). At level 3 it is not
  forced, but its risky choices get a much higher chance.
- **The player** has the same need (question 10). The player sees Restless / Bored / Fed up as a body-and-mind
  status.

### 4.8 A fifth need: Horny (the owner's decision, 2026-12-11)
Sex is a fifth daily need, for characters **18 or over** only: young, male and Lustful characters need it more. It
works like Fun (§4.7): not forced, but risky choices at level 3. It is **kept small** (owner, 2026-12-11): an ordinary
young man about **once every 2 days**, the lowest-priority need, mostly handled quietly in the rules. Because it is 18+ content, the details are in
**[A15 §4.5.1](A15-intimacy.md)**.

**So the daily needs are now five:** Hunger, Thirst, Tiredness, Fun (Boredom), Horny.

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
  1–2, **forced at level 3**; skipping does **not** lower satisfaction directly. Plus **Fun** (Boredom), the
  owner's decision (2026-12-11, §4.7): not forced, but risky choices when Fed up.
- **Daily timetable** becomes **habits**, which needs and plans can override.
- **Test it in the small demo** first (when the owner says to build it).

## 8. Questions for the owner
1. ~~Desire~~: **D3**, one number with reasons (owner, 2026-12-10). *The name:* "Satisfaction" is used for now;
   tell me if you want another word.
2. ~~Raises and lowers~~ (§3.3, §3.4): **yes** (owner, 2026-12-10).
3. **Fading** (§3.5): −3 a day? **Fade to 0 (R1), to a resting value (R2), or to 0 plus small daily joys (R3)?**
   (Explained in §3.5.1, 2026-12-10.) Is the trait table right (with **Lazy ×0.6** and **Diligent ×1.2**,
   proposals)?
4. ~~Low satisfaction~~ (§3.6): the bands, the riskier choices and the coping actions: **accepted** (owner,
   2026-12-10). Stress: the owner's design, a **Stress degree** plus a **Stress emotion** ([A13](A13-stress-system.md)).
5. **New intents** (§3.7): a chance each night (owner), **+10% per day** without an aim, up to 90%? **Lazy +5%**,
   **Diligent +15%** (proposal)? Only **intents** are removed and replaced; the **life goal** stays (§3.9).
6. ~~Stress from acting against one's values~~: the owner (2026-12-10): it goes into the **one Stress degree**,
   with lies and pretending; no strain per mask ([A13](A13-stress-system.md)).
7. **Daily needs:** option **N1, N2 or N3**? Add **Tired** as a body status?
8. **Skipping** (§4.3): the chances, and does skipping lower satisfaction (proposal: no, except long level 2–3)?
9. **Priority order** (§5): right?
10. **The player:** the player has the same **needs** (forced sleep and eating apply to the player too)? Does the
    player have **Satisfaction**, and does it do anything (e.g. Stress), or is it only shown?
11. **Animals** (TODO new idea 2): should they later use the **same needs** system (eat, drink, sleep, plus mate)?
12. ~~The Stress details~~: **moved to [A13](A13-stress-system.md) §7** (2026-12-10).

13. **Life goal and intents** (§3.9, the owner's design): check the details: 1–2 intents (Diligent, Greedy,
    Ambitious: a chance of one more; Lazy, Content: 1); middle term = 3–20 game days; measurable intents; life
    goal milestones +10 to +20, achieved +60; losing or gaining Ambitious; **progress pays out** in parts (+40 ×
    strength in total)? Does the **player** have a life goal (only if Ambitious)?
14. **Tiredness from actions** (§4.5, the owner's rule, 2026-12-11): are the **amounts** right (still +0, light +1,
    normal work +2, hard +4, very hard +8, battle +15 per hour; `recall` +2, a fight +10 to +20, `make_love` +5
    per use)? The trait changes (Strong ×0.8, Sickly/Ill/Wounded ×1.5, age 50+ ×1.2)? And **one number**
    (Tiredness = stamina) or **two** (a short-term stamina, plus Tiredness)?
15. **How long actions take** (§4.6, the owner's rule, 2026-12-11): are the lengths right (a moment ≈ 2 game
    minutes, short = 10 minutes, a meal 30 minutes, `make_love` 30–60 minutes, work shifts 4–10 hours)? Can long
    actions be **interrupted** and keep part of the result? Quick ×0.8, Tired ×1.2, Exhausted ×1.5?
16. ~~A Joy degree?~~ **No separate Joy degree**; instead a **fourth need, Fun** (owner, 2026-12-11, §4.7). Check
    the details: the number called **Boredom** (0–100, levels Restless / Bored / Fed up at 40 / 65 / 85); +1 an
    hour (+1.5 dull, 0 in exciting times); the fun actions and amounts, with new actions `gamble`, `dance`, `play`;
    the trait changes; at Fed up **not forced** but risky choices; Stress +0.5 a day when Bored for long; fun does
    **not** raise Satisfaction. Also: with Fun added, do we still want **R3** (small daily joys raise
    Satisfaction, question 3)?

## 9. The owner's decision
*(to be filled in when Final)*

## 10. Changes made to the plan documents
*(to be filled in when Final)*
