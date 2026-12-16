# A12 — Desire (satisfaction) and daily needs: what moves a character

> **Status:** Draft
> **Date:** 2026-12-10 (updated 2026-12-12)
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

> **The rule for both systems (the owner, 2026-12-12):**
> - **Desire and Satisfaction** are the **main power** that drives a character towards **long-term aims**: a
>   **dream**, an **ideal world**, a **better self** (kinds of life goal, §3.9.1; revenge is a fourth).
> - **Daily needs** are short-term needs of the **body and mind** (Hunger, Thirst, Tiredness, Fun, Horny). They
>   **do not create Satisfaction**. They only **compete with plans for time**, and win when they become urgent
>   (§5).

## 2. What we already know
- **Intents** (AI_CHARACTERS.md §5.1): every character has **one main ambition** and **1–3 current aims** (the owner
  changes this in §3.9: few characters have a life goal, mostly Ambitious ones), each with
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
| A **good work day**, as a step of a **work intent** (§3.5.3, owner, 2026-12-12) | **+4** (Lazy ×0.6, Diligent ×1.3) | Hedda bakes a good batch for the inn's order |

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
| **R3. Fade to 0, plus small daily joys** | Fades to 0, but a normal day gives small gains: a good meal +1, time with family or friends +1, a day's work done +1 | Ties satisfaction to daily life; feels warm | Many small rules to balance; hard to test. **Goes against the owner's rule (2026-12-12, §1): daily needs must not create Satisfaction.** Not advised any more; the Fun need (§4.7) now covers small pleasures |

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

#### 3.5.2 The fun bonus, and a simulation of 50 rule-run characters (the owner asked, 2026-12-12)
**The owner's idea (question 3):** let **Fun** add to Satisfaction; because Fun fades faster, that part of
Satisfaction fades with it.

**My proposal for it: the fun bonus** (not decided yet):
- **Satisfaction = the main part (from aims) + a fun bonus.**
- **Fun bonus = up to +10:** +10 when Boredom is 0, falling to 0 when Boredom reaches 40 (§4.7). It needs no new
  number, and it fades **by itself** in about 2 days as Boredom rises.
- The **bands** and **Stress** (A13) use the **total**. The **new-aim rule** (§3.7) uses **only the main part**.
- Question 3 would become **R2 + the fun bonus** (instead of R3). The rule in §1 would read: "daily needs do not
  create Satisfaction, **except a small, temporary bonus from Fun**."

**The question:** with these rules, how many of 50 rule-run characters **pursue intents**?

**The simulation** (a throwaway script, 400 runs of 30 game days, averaged):
- **50 characters:** 10% Ambitious, 10% Content, 10% Lazy, 10% Diligent, 5% Greedy, 45% normal. All start at
  Satisfaction 50 with **1 intent** (Diligent, Greedy, Ambitious: 40% chance of 2). Life goals by §3.9.2 (5%;
  Ambitious 80%).
- **Intents:** strength 40–90, length 3–20 days; 70% achieved, 15% with a setback, 15% failed. Progress pays
  **+40 × strength** in total, half in parts, half at the end (§3.9). Small plan failures: 5% a day.
- **Fading:** −3 a day × traits (§3.5), down to the **resting value** (R2), and it stops there.
- **New aims** (§3.7): only when the main part is **below 40** and he has no aim; +10% a day (Lazy +5%, Diligent
  +15%). A life goal doubles the chance (my assumption: the life goal feeds intents).
- **Fun:** Boredom +16 a day (+24 in a dull job); fun actions by the skip chances of §4.3.

**Results** (average number of the 50 characters):

| Day | **Pursuing an intent** | Satisfied (50+) | Restless (25–49) | Frustrated or Desperate (below 25) | Average fun bonus |
|---|---|---|---|---|---|
| 1 | 49 | 27 | 23 | 0 | +2.7 |
| 5 | 42 | 10 | 39 | 1 | +2.4 |
| 10 | 34 | 9 | 36 | 5 | +2.8 |
| 20 | 32 | 5 | 38 | 7 | +3.1 |
| 30 | 35 | 2 | 39 | 9 | +2.8 |

**After the first 10 days, about 35 of 50 (70%) pursue an intent at any time.** The other 15 are in the **quiet
time** after an aim (§3.7): enjoying it, drifting, waiting for a new aim.

| Trait | Share pursuing (days 11–30) |
|---|---|
| Ambitious | 83% |
| Diligent | 80% |
| Greedy | 78% |
| Normal | 76% |
| Lazy | 55% |
| **Content** | **18%** |

**Comparing the variants** (pursuing, average of days 11–30):

| Variant | Pursuing | Frustrated / Desperate on day 30 |
|---|---|---|
| **A. R2 + fun bonus, new-aim rule on the main part** (the proposal) | **34.6** | 7.1 / 1.8 |
| B. R2, no fun bonus | 34.6 | 8.2 / 2.3 |
| C. R2 + fun bonus, new-aim rule on the **total** | 33.0 | 7.2 / 1.5 |
| D. Like A, **plus recovery**: below the resting value, +1 a day back up | 34.6 | 5.8 / **0.6** |

**What this shows:**
1. **The fun bonus does not change how many pursue intents** (A = B), because the new-aim rule ignores it. It
   changes how people **feel**: a little more Satisfied, a little less Frustrated. If the new-aim rule used the
   total (C), fun would make about **2 people fewer** pursue aims. So "main part only" keeps the rule in §1.
2. **The bonus is small on average (+3)**, because Boredom comes back in about 2 days. So fun gives **little
   happiness**, as the owner wanted, and never replaces aims.
3. **Content people almost never start a new aim (18%).** Their resting value is **40**, and new aims come only
   **below 40**, so after their first aim they just live calmly. This matches "new aims come rarely" (§3.5.1);
   if it is too few, set Content's resting value to 38.
4. **Most people end up Restless (39 of 50).** With a resting value of 30, an ordinary person "at peace" shows as
   **Restless**. That may not fit "a normal life with little happiness". Options: rename the band 25–49 to
   **Calm** or **Getting by**, or raise the normal resting value to 40–45 (but then the new-aim rule must move,
   e.g. to below 45).
5. **Failures leave people stuck low.** With R2 as written, Satisfaction only fades **down**; after a failure it
   never comes back up by itself, so about **2 people are Desperate** by day 30. **Recovery** (D: +1 a day back
   to the resting value) cuts this to **0.6**. Proposal: add recovery.
6. **Frustrated people who remain** are mostly **Ambitious** (resting value 20) and **Greedy** (25), as designed
   (§3.5.1): they can't sit still.

#### 3.5.3 Work intents for ordinary people (the owner's decision, 2026-12-12)
**The owner's question:** "Content people make only possible intents, so most people will not sink to a low
level. Do we still need the resting value?"

**What the tests showed** (throwaway scripts, 300–400 runs of 30 game days, 50 rule-run characters):

| Rule | Desperate (0–9) on day 30 | Frustrated (10–24) | Pursuing an intent |
|---|---|---|---|
| Fade to 0 (R1), with possible intents for Content | **37 of 50** | 7 | ~31 |
| Resting value (R2) | **1** | 8 | ~29 |

1. **Fading does not stop while a character pursues an intent.** Progress pays about +1 to +2 a day; fading takes
   −3 a day. So even with possible intents, fading to 0 leaves most people Desperate by the end of Chapter 1.
2. **A bonus when a new intent starts** (the owner's idea: a new plan is an exciting moment) helps, but not alone:
   with a +30 bonus and fading to 0, still 20 of 50 end Desperate. (Not decided; see question 3.)
3. **Gains from work** keep people up. But if work pays more than fading, people climb above 40 and **never start
   a new aim** (a new aim comes only below 40): at +4 a work day as a plain gain, 31 of 50 were Satisfied and
   **none** of them had an intent on day 30. Happy, but no stories.

**The owner's design (2026-12-12):** ordinary people **still have intents**, and their **daily work is part of a
possible intent** (e.g. "finish the mill's big order", "save money for a new roof"). Each good work day is a
**step** of that intent, so a little progress in work encourages them to keep going. Not "always": **a high
chance**, so there is some variety (a Lazy son, a man between jobs).

**The rules** (proposed and accepted by the owner, 2026-12-12):
- **The resting value (R2) stays** as the floor (§3.5.1).
- **Who keeps a work intent** (a habit set once, at creation):

| Who | Chance to have the work-intent habit |
|---|---|
| Normal | 80% |
| Content | 85% |
| Diligent | 95% |
| Lazy | 50% |
| Ambitious, Greedy | 0%: they use the normal rules (§3.7), with bigger intents |

  Characters **without** the habit use the normal new-aim rule (§3.7: below 40, a growing chance).
- **A work intent is a possible intent** (it succeeds most of the time; cf. the Content rule, §3.7.1).
- **A step = +4 for a good work day** (about 3 of 4 work days are good), × the intent's strength; Lazy ×0.6,
  Diligent ×1.3. Bad work days give nothing; plan failures and setbacks still count (§3.4).
- **The next work intent:** after one ends (achieved or failed), a **chance each day** to start the next:
  **40%** (Diligent 60%, Lazy 25%). Most start again within 1–3 days; some take a week. The 40-rule (§3.7) does
  **not** apply to work intents.

**The result** (300 runs, step +4):

| | Below 25 | Restless (25–49) | Satisfied or better | Pursuing intents |
|---|---|---|---|---|
| Work intents "always" | 7 | 37 | 6 | 38 |
| **Work intents by a high chance** (decided) | **7** | **38** | **4** | **35** |

About **35 of 50** pursue intents at any time. The people below 25 are mostly **Ambitious and Greedy**, as designed:
work is not enough for them, so they drive the story.

**Still open** (question 3): the fun bonus, recovery, the new-intent bonus, the name of the band 25–49, and the
trait table for fading.

#### 3.5.4 Do we still need the resting value? The bad circle (the owner asked, 2026-12-12)
**The owner's question:** with work intents (§3.5.3), do we still need the resting value? And how fragile is a
balance without it: how many bad days push a character into a **bad circle**, and how many people fall in?

**Why work intents alone are not enough:** +4 is paid only on good work days (about 3 of 4, one rest day a week),
× strength (65% on average), so a worker really gains about **+1.7 a day** against fading of **−3 a day**. The
step that balances fading **without** a resting value is about **+9** (+7 is a little too low).

**How many bad days to fall.** A **bad day** = a day with no gain (a rest day, a bad work day, a day between
intents). From Satisfaction 50, bad days in a row to fall below 25:

| Who | Fading a day | Without a resting value | With a resting value |
|---|---|---|---|
| Ambitious | −4.5 | 6 days | rests at 20: already low (by design) |
| Greedy | −3.9 | 7 days | stops at 25 |
| Diligent | −3.6 | 7 days | **never** (stops at 30) |
| Normal | −3 | 9 days | **never** (stops at 30) |
| Lazy | −1.8 | 14 days | **never** (stops at 35) |
| Content | −1.5 | 17 days | **never** (stops at 40) |

With a resting value, bad days alone never push an ordinary person into trouble; only a **big hit** does (a
failed intent, about −15 to −35, or a setback).

**The bad circle:** below 25, Stress rises each day (A13 §4.1); Stress makes him worse at work (A13 §4.4:
Strained = "a little worse at work") → fewer good work days → fewer gains; low Satisfaction also means riskier
plans (§3.6), which fail more → he sinks further. A13 gives no sizes, so the test assumed (proposal):

| Stress level | Good work days | Other |
|---|---|---|
| none | 75% | plan failures 5% a day |
| Strained (40+) | 65% | Frustrated: plan failures 7.5% a day; Desperate: 10% |
| Stressed (60+) | 50% | |
| Breaking (80+) | 35% | a 30% chance a day to miss work (breakdown) |

**How many fall in** (a throwaway script, 200 runs × 50 rule-run characters, the rules of §3.5.3, Stress by A13):
ordinary people only (Normal, Content, Lazy, Diligent: about 42 of 50), **stuck below 25 for 7+ days**:

| Rule | Day 30 | Day 60 | Reached Breaking (all 50), by day 60 |
|---|---|---|---|
| Resting value, +4 (**decided**) | 4 | 9 | 2 |
| Resting value, +4, **plus recovery** | 3 | 5 | 0.4 |
| No resting value, +7 | 8 | 14 | 17 |
| No resting value, +9 (balanced) | 9 | 14 | 16 |

(Ambitious people are below 25 in every version: their resting value is 20 by design. Greedy people sit at the
edge: 35–100% stuck, by version.)

**What this shows:**
1. **Without a resting value, nothing stops the fall.** About **60%** of falls come from ordinary bad days, not a
   big hit. Once in the circle, people rarely get out. By day 60 about **1 in 3** of all people reach Breaking.
2. **"Balanced" (+9) does not help.** The average stays at 50, but each person goes up and down by luck; with no
   floor, the unlucky ones drift down and the circle catches them.
3. **The decided design has a weak point too:** with a resting value but **no recovery**, a big failure leaves a
   person stuck low (about **80%** of falls come from a big hit), because nothing brings him back up. By day 60
   about 9 ordinary people. **Recovery** (+1 a day back up to the resting value, question 3b) cuts this about in
   half.

**Advice (2026-12-12):** keep the resting value (decided) **and add recovery**. Not decided yet: the owner will
continue later.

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

**Work intents** (§3.5.3, owner, 2026-12-12) follow their own rule: the next one comes by a daily chance
(40%; Diligent 60%, Lazy 25%), not only below 40.

**What about the life goal?** Only **intents** are removed and replaced this way. The **life goal** stays: it is
**hard to remove or change**, even after many failures (the owner, 2026-12-12). How it can end: §3.9.4.

#### 3.7.1 How the rules make an intent for a rule-run character (proposal, 2026-12-12)
**Today** (AI_CHARACTERS.md §5.1): a table of **intent types** (wealth, rank, love and family, duty, faith,
revenge, survival…) with their typical sources (traits, background, job). Intents are made **at the start**,
**by events** (a memory of a wrong → revenge) and **by the new-aim rule** (§3.7). **Missing:** the steps the
rules follow, and **how hard** the intent is. Proposal:

**When:** at the start of the game; when the new-aim roll succeeds (§3.7); when an event creates one (a
memory, a turning point, §3.9.2–3.9.3); when a life goal needs its next step (§3.9).

**Step 1. Candidates from templates.** A **template list** (like the life goal templates): for each intent type,
a few forms with a measure, e.g. *earn [N] silver*, *harvest [N] bushels*, *become [rank]*, *marry [person]*,
*pay back [person]*, *learn [skill] to [level]*. About 30–50 templates for Chapter 1.

**Step 2. Weight each candidate** by where it comes from:

| Source | Example | Weight |
|---|---|---|
| **His job** (A10) | A baker: sell more bread, a new oven | High |
| **His situation** (money, home, family) | Poor: earn money; single and fond of someone: court her (A14) | High |
| **His traits** | Greedy: wealth; Zealous: faith; Kind: help someone | Medium |
| **His values** (A09) | Family first: build a house for his children | Medium |
| **Recent memories and events** | A wrong: revenge (§3.9.3); a debt: repay it | High while fresh |
| **His life goal**, if any | The next step towards it | Highest |

**Step 3. Choose the difficulty.** The rules estimate his **chance of success** from his skills, money, rank,
contacts and the time (3–20 days):

| Difficulty | Chance of success | Example for a poor labourer |
|---|---|---|
| **Easy** | 80%+ | Earn 3 silver this week |
| **Normal** | 50–80% | Earn 10 silver in two weeks |
| **Hard** | 20–50% | Become a sergeant this month |
| **Very hard** | below 20% | Marry the steward's daughter |

**Traits change which difficulty he picks:**

| Who | Easy | Normal | Hard | Very hard |
|---|---|---|---|---|
| Normal | 30% | 50% | 17% | 3% |
| **Content** (the owner's rule, 2026-12-12) | **55%** | **43%** | 2% | **0%** |
| Lazy | 60% | 35% | 5% | 0% |
| Diligent | 15% | 50% | 30% | 5% |
| Ambitious | 5% | 30% | 45% | 20% |

**The owner's rule (2026-12-12): Content people rarely make a difficult intent; they always make a possible
one.** (The numbers in the Content row are a proposal.)

**How the chance of success is worked out (proposal, the owner asked, 2026-12-12).** It is only an
**estimate** used to pick and size the intent. The real result comes later from play: his actions, rolls and
events.

*A. The gap:* compare **what he can expect to get** in the time (from his job, skills and money) with **what is
needed**. Their ratio **r** = expected ÷ needed gives a base chance:

| r (expected ÷ needed) | 2 or more | 1.5 | 1.0 | 0.75 | 0.5 | 0.25 | less |
|---|---|---|---|---|---|---|---|
| **Base chance** | 95% | 85% | 65% | 45% | 25% | 8% | 2% |

(Between two columns, take the value in between.)

*B. How "expected" is measured, by kind of intent:*

| Kind | Expected | Needed | Obstacles (multiply) |
|---|---|---|---|
| **An amount** (earn, harvest, sell, save) | His normal gain per day (wage or output, A10; minus food and rent) × days | The amount | Bad times: war, a poor harvest ×0.7 |
| **A rank or post** (sergeant, captain, guild master) | How good the **superior** believes he is (his perception of his work, and trust) (A20 §4.3; A10's field levels are removed) | What the superior looks for in the post | No free post ×0.3; a rival: × his standing (below) |
| **A person** (court, marry: A14) | His **perceived** attraction and affection from her | The level for the next stage (A14 §4.4) | Her family against it ×0.5; each step of rank between them ×0.5; a rival ×0.7 |
| **A skill or a work level** (learn to read, master the sword) | His learning chance (A19 §4.6) or his work level and its pace (A20 §4.2) × days of practice | The skill, or the work level wanted | No teacher ×0.5 |
| **Revenge or a fight** (§3.9.3) | His fighting power + allies | The target's power + guards | Cannot reach the target ×0.3 |

**Standing against a rival** (for posts): 0.5 + (the decider's opinion of him − the opinion of the best rival) ÷
200, kept between 0.1 and 0.9 (opinions from A09). If the captain likes him at +40 and his rival at 0, his standing
is 0.7.

*C. Perception: he judges by what he believes* (the rule in A14 §4.2.1: only what the character perceives
counts). He uses his **own perception** of skills, opinions and feelings, which can be wrong. Traits also bend
the estimate:

| Trait | Change to his estimate |
|---|---|
| **Proud**, **Ambitious**, **Impulsive** | **+10 to +15** points (thinks it is easier than it is) |
| **Cautious**, **Craven**, **Paranoid** | **−10 to −15** points (thinks it is harder) |

So a Proud young soldier may choose "become captain" as **Normal** when it is really **Very hard**. He fails, his
Satisfaction falls, and he learns: a good story. A Cautious man may miss a real chance.

**Example:** a poor labourer earns 1 silver a day and keeps about 0.6 after food. *"Earn 10 silver in 14 days"*:
expected 14 × 0.6 = 8.4; r = 0.84 → base about **52%**, so **Normal**. *"Earn 10 silver in 7 days"*: r = 0.42
→ about **20%**, **Hard**. A Content labourer (Easy 55%) picks something like *"earn 3 silver this week"*
(r = 1.4 → about 81%).

**Cost:** a few multiplications per candidate, a few times a game day for the whole town: tiny (A04).

**Step 4. Fill in the amount** to fit the difficulty and his means: a labourer's "Normal" is 10 silver, a
merchant's "Normal" is 100.

**Step 5. Strength and worth:**
- **Strength** (40–90) comes from the weight in step 2: a life-goal step or a fresh wrong is strong; a vague wish
  is weak.
- **A harder intent pays more Satisfaction** when achieved (proposal): Easy ×0.7, Normal ×1, Hard ×1.5, Very hard
  ×2. So Content people gain **small, sure** happiness; Ambitious people gamble on **big** wins and often fail.

**Step 6. Check it:** reachable in the middle term (3–20 days; a life goal may be longer); not against his
traits (an Honest man does not choose "steal 10 silver"); not the same as an intent he has already.

**Example:** Hobb the baker, 52, **Content**, married, a little money. Candidates: *sell 20 extra loaves to the
garrison* (job, high), *buy a new oven* (job, high), *see his daughter married* (family, medium). Roll: **Easy**
(55%). He picks *sell 20 extra loaves this week* (strength 50). He does it in 5 days and is content again. He
does **not** choose "become the supplier of the whole army".

**AI-played characters** do not use these steps: the AI writes their intents, and the rules check them (step 6)
(AI_CHARACTERS.md §5.1). Proposal: the AI prompt also tells a Content character to prefer **possible** aims.
Proposal: the rules also work out the **chance of success** (above) and put it in the AI's prompt (*"your chance
to become Captain: about 30%"*), so the AI does not guess and stays consistent with the rules.

**Rule-run characters need no AI for intents** (2026-12-12): the steps above, including the chance of success,
use only numbers the game already has (wages, skills, money, rank, opinions, perceptions, traits).

**One exception: a rare AI call at a turning point** (the owner, 2026-12-12). When a **turning point** gives a
rule-run character a **life goal** (§3.9.2), **one AI call** writes it, so life goals are more varied than the
templates (*"rebuild the mill my father built, with stone this time, so no raider can burn it"*). Details
(proposal):
- The AI gets the event, the character's traits, values, job and memories, and the **kind** chosen by the rules
  (dream, ideal world, better self, revenge). It writes the life goal **and its milestones in rule-checkable
  terms** (a `done_when`, as in A08). The rules check it (step 6).
- **One call can cover several characters** touched by the same event (the survivors of a burned street), as in
  A11's night reflection.
- **How often:** only at turning points, **a few times a chapter**. If the AI is not available, the rules use the
  life goal templates instead.
- **Cost** (A11 prices): about **$0.002 per call** with Haiku, **$0.015** with Sonnet. Even 30 calls in Chapter 1
  cost under **$0.50**: very small next to A01's ≈ $2.80.
- After the life goal is written, the character is **still rule-run**: his intents towards it come from the steps
  above.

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
2. ~~Only characters with the trait Ambitious have a life goal.~~ **Changed by the owner (2026-12-12):** **few
   people** have a life goal; **Ambitious** characters have a **high chance**, others a small one (§3.9.2). Being
   AI-played does not give a life goal by itself.
3. **A life goal is single** (one per character). **Intents can be several**; some traits give a chance of
   **more** intents.
4. **Only a few people** have a chance to **gain** Ambitious.
5. **Everyone else still has intents**, and an intent must be **reasonable** and reachable in the **middle term**.
   Examples: a poor man wants to **earn 10 silver coins**; a farmer wants to **harvest 15 bushels**.

| Layer | Who has it | How many | How long | Example |
|---|---|---|---|---|
| **Life goal** | **Few**: Ambitious characters usually, others rarely (§3.9.2) | **One** | A chapter or the whole story | Become lord of the county; found a merchant house; become a knight |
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
- **Losing Ambitious** (A09 §4.11 trait changes, e.g. after being maimed): a **dream** is **not** dropped at once
  (§3.9.4). Each game week he has a **10% chance** to give it up (Satisfaction −20, Stress +5, A13). An **ideal
  world**, **better self** or **revenge** goal is not touched, because it does not depend on ambition.
- **Gaining Ambitious** is rare: e.g. through long Jealousy (TRAITS.md §2.4), a big success, or a turning point
  (A09 §4.11). Proposal: a low chance, and only from such events.
- **Age** changes the chances of **Ambitious** and **Content**: see §3.9.5 (the owner, 2026-12-12).

#### 3.9.1 Four kinds of life goal (the owner, 2026-12-12)
**The owner's decision:** a life goal can be of three kinds: a **dream**, an **ideal world**, or a **better self**.
A fourth kind, **revenge**, was added by the owner on the same day (below).
The examples and where each comes from are a proposal.

| Kind | What it is | Comes from (proposal) | Examples | Its intents (steps) |
|---|---|---|---|---|
| **Dream** | Rise in the world: rank, power, wealth, fame | **Ambitious**, Greedy, Proud | Become lord of the county; become a knight; found a merchant house | Become Captain; earn 100 silver; win the lord's favour |
| **Ideal world** | Change the world around him to match his **values** (A09 concepts) | Strong values (A09): faith (Zealous), justice, loyalty, family; Kind | Build a chapel for the town; end the bailiff's corruption; free his lord from prison; make the frontier safe for farmers | Raise money for the chapel; collect proof against the bailiff; find allies |
| **Revenge** (owner, 2026-12-12) | Pay back a **wrong** done to him or those he loves. The target can be **a person, a group, or a country** | A **shock**: a serious wrong (§3.9.3) | Kill the one-eyed soldier who raped Mira; destroy the bandit gang that burned his farm; make the enemy kingdom pay for his brother's death | Find out who did it; get a weapon and train; find allies; get close to the target |
| **Better self** | Improve **himself**: a skill, a virtue, a flaw overcome | Traits he wants to change, a shame, a model he admires (A14: deeds seen) | Master the sword; learn to read; stop drinking; overcome cowardice (Craven → Brave); be worthy of his father's name | Train every day for a month; win a duel; a week without drink |

**How each kind pays Satisfaction** (proposal): the same as today (§3.3, milestones +10 to +20, achieved +60).
- **Better self** links to the trait-change rules (A09 §4.11): achieving "overcome cowardice" **is** the change
  from Craven to Brave, and is a big Satisfaction gain.
- **Ideal world** links to **values**: a man gains **more** from steps that match his strongest values.
- The world can **block** an ideal: if the chapel burns in the war, it is a **setback** (−5 to −20), and he may
  choose to rebuild or give up (a Stress cost, A13).

#### 3.9.2 Who has a life goal (the owner, 2026-12-12; the numbers are a proposal)
**The owner's idea:** **not many people have a life goal.** Most people just want to **live a normal daily life
and enjoy some little happiness**. But **Ambitious** people still have a **high chance** to have one.

**Chance to have a life goal** (checked when the character is made, and again at turning points, below):

| Who | Chance | Usual kind |
|---|---|---|
| **An ordinary person** | **5%** | Any, by his values and traits |
| **Ambitious** | **80%** | Mostly a **dream** (about 70%); sometimes an ideal world or a better self |
| A **very strong value** (A09: strength 80+, e.g. faith for a Zealous man) | **+15%** | **Ideal world** |
| A **flaw he hates** (Craven, Drunkard…) or someone he **admires** deeply | **+10%** | **Better self** |
| **Content** or **Lazy** | ×0.3 | — |
| **Story characters** | Set by the writer | — |

So in a town of about 100 people, perhaps **8 to 12** have a life goal: the few Ambitious ones, a pious man who
wants a chapel, a young soldier who wants to be as brave as his father. Everyone else lives by **intents**.

**Turning points can give a life goal** (the owner agrees, 2026-12-12: a big event has a **high chance**; the
numbers are a proposal). Only people **deeply touched** by the event roll, so life goals stay few:

| How he was touched | Chance |
|---|---|
| **Lost** something huge: family, home, honour, a limb; or **was saved** from death | **60%** |
| **Took part** in it: fought in the battle, helped save the town | **40%** |
| **Saw it** close (A02: who is affected) | **20%** |
| Only **heard** of it | 0 |

**Traits do not change these chances** (owner, 2026-12-12): a turning point can shock anyone. It might even turn a
**Lazy** man **Diligent** (a trait change, A09 §4.11). A character who already has a life goal may **change** it
instead, but only at **one quarter** of the chance (15% / 10% / 5%), because a life goal is hard to change
(§3.9.4).

Examples:
- the town is burned by raiders → **ideal world**: "make the frontier safe";
- he runs away in battle and is shamed → **better self**: "never be a coward again";
- a knight saves his life → **dream**: "become a knight".
This makes life goals part of the **story**: the war of Chapter 1 can turn ordinary people into people with a
mission.

**What "a normal life with little happiness" means in the rules** (it keeps the rule in §1):
- **Small intents** give the small happiness: buy a new coat, save for a cow, marry, a good harvest, see his
  daughter wed. They pay Satisfaction **as aims** (§3.3), not as daily needs.
- **The resting value** (R2, §3.5.1) lets an ordinary person stay **calm** without big achievements.
- **The Fun need** (§4.7) covers the pleasures of each day: the tavern, a festival, friends. It gives **Joyful**,
  not Satisfaction.

#### 3.9.3 Revenge: a life goal or an intent? (the owner, 2026-12-12; the details are a proposal)
**The owner's decision:** revenge on a **person, a group or a country** is a kind of life goal, but it can also be
just an **intent**. Which one depends on the **shock degree**: how hard the wrong hit this character.

**The shock degree** (proposal): set once, when he learns of the wrong, from **how big the wrong is** and **how
close** it is to him. Traits do not change it (as with turning points, §3.9.2).

| Shock | Examples of the wrong | Revenge becomes |
|---|---|---|
| **Small** | Insulted, cheated in a deal, beaten in a brawl, a rival takes his post | Maybe an **intent**, if he is still Angry (level 2+) the next day. Middle term: "pay Brann back", "shame him in front of the captain" |
| **Serious** | Robbed of his savings, shamed in public, wounded, a friend hurt | A **strong intent** (strength 60–90). If the wrong **happens again**, it may grow into a life goal |
| **Huge** | Family or lover **killed**, home burned, he or a loved one **raped** (A15 §4.2.1), **maimed**, betrayed by his lord | A **life goal** (a turning point, §3.9.2: 60% if he lost the person, 40% if he was there, 20% if he saw it); otherwise a strong intent |

**How close** (proposal): a wrong to **himself** or his **family / lover** counts in full; to a **friend**, one step
smaller; to someone he only knows, two steps smaller (a huge wrong to a stranger gives at most a small intent).

**The target decides how long it takes:**
- **A person** (the one-eyed soldier): can be reached in a chapter. Often an intent, or a short life goal.
- **A group** (a bandit gang, a noble family, a company of soldiers): many steps. Usually a life goal.
- **A country** (the enemy kingdom): very long, often the whole story. Always a life goal; its intents are steps
  such as "kill their captain", "join the lord's army", "burn their supply camp".

**Links (proposal):**
- **Emotions:** revenge is fed by **Angry** (Furious) and **Sad** (grief) (TRAITS.md §2.4: grief with someone to
  blame brings Angry). **Vengeful** keeps Angry longer, so his revenge **lasts longer** before it fades.
- **Forgiving:** a revenge **intent** can be forgiven fairly easily, in time, by a Kind or Fair man (the intent is
  dropped, Stress −). A revenge **life goal** is forgiven **very rarely**: only at a new turning point, such as
  the enemy saving his life (§3.9.4).
- **Satisfaction:** achieved revenge pays like any aim (an intent +30 to +50; a life goal +60). But **Kind**
  characters may feel **Stress** after killing (acting against one's nature, A13).
- **Revenge can spread:** killing the one-eyed soldier may give **his** brother a revenge intent. Feuds are good
  story.
- **AI_CHARACTERS.md §5.1** already lists revenge as an intent type ("a memory of a serious wrong"). This report
  adds the **shock degree** and the **life goal** form (only when Final).

#### 3.9.4 A life goal is hard to remove or change (the owner, 2026-12-12; the details were proposed and accepted the same day)
**The owner's rule:** a life goal is **hard to remove or change**, even when he **often fails** to move forward.

**A life goal ends in only three ways:**

| Way | When | Effect |
|---|---|---|
| **1. Achieved** | Its end condition is met | Satisfaction **+60** or more (§3.9). An Ambitious man may choose a new, bigger one |
| **2. Impossible** | It can **never** be reached: the target dies by another hand, the chapel's town is gone, the country falls to someone else | Satisfaction **−20 to −40**. It may **turn into a new goal**: *"They took my revenge from me, so I will destroy their whole company."* |
| **3. Given up** (rare) | Only at a **Breaking** stress breakdown (A13 §4.4), or at a **new huge turning point** at one quarter of the chance (15% / 10% / 5%, §3.9.2) | Satisfaction −20, Stress +5. A Breaking man who gives up may get a lasting bad trait (A13) |

**Special cases:**
- **Losing Ambitious:** a dream is **not** dropped at once; a **10% chance each week** to give it up (§3.9).
- **Forgiving revenge:** easy for a revenge **intent**, **very rare** for a revenge **life goal** (§3.9.3).

**Failing often keeps the goal:**
- Each **failed step** costs Satisfaction as usual (§3.4: a failed plan −2 to −10, a setback −5 to −20).
- He then makes **a new intent by another path** (the new-aim rule, §3.7): if the captain won't promote him, he
  tries to win the lord's favour instead.
- **Long failure** brings low Satisfaction, then **Stress** (A13 §4.1), then breakdowns. An obsessed man may become
  **Paranoid** or **Cruel** through the Breaking rules (A13 §4.4). **That is a story, not a bug**: the man who
  never gives up his revenge, even when it destroys him.

#### 3.9.5 Age: young people are more Ambitious, old people more Content (the owner, 2026-12-12; numbers accepted the same day)
**The owner's idea:** **old** people have **more chance** to get **Content** and **less chance** to get
**Ambitious**. **Young** people are the opposite. (Ambitious / Content are a pair of opposites, TRAITS.md §3, so a
character has at most one of them.)

**1. When a character is made** (accepted, 2026-12-12): the chance of each trait by age.

| Age | Ambitious | Content | Neither |
|---|---|---|---|
| 16–25 | **18%** | 4% | 78% |
| 26–40 | 12% | 8% | 80% |
| 41–55 | 7% | 14% | 79% |
| 56+ | 3% | **22%** | 75% |

(Overall, for a normal town, this is close to the 10% / 10% used in the simulation, §3.5.2.)

**2. As time passes** (accepted, 2026-12-12): a small chance to **move one step** along the pair, checked **once a game
year** (and at the start of each new chapter, if years pass between chapters):

| Age | Ambitious → neither | Neither → Content | Neither → Ambitious |
|---|---|---|---|
| Under 30 | 2% | 2% | 4% |
| 30–50 | 5% | 5% | 2% |
| Over 50 | 10% | 10% | 1% |

- **Events count more than age** (the owner, 2026-12-12). A turning point, a big success or long Jealousy can give Ambitious at any
  age (§3.9; A09 §4.11). **A turning point can shock anyone** (§3.9.2).
- **Losing Ambitious with age** follows §3.9.4: a dream is **not** dropped at once (10% a week to give it up).
  So an old man may keep the dream of his youth for a long time: a good story.
- **Chapter 1 is about 30 game days**, so this matters mostly **between chapters** and when making characters.
  The **player** follows the same rules (question 10).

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
  hungry, tired man is not happy (question 8). Proposal (2026-12-12): **only Hunger, Thirst and Tiredness**, the
  needs that threaten the body. Fun and Horny cost **Stress only** (§4.7, A15 §4.5.1), never Satisfaction. This
  keeps the rule in §1: needs only take away when the body is in real trouble; they never give.

### 4.4 Habits: the daily timetable
The prototype uses fixed timetables. Proposal: keep them as **habits**, not orders.
- A habit time (noon meal, bedtime) gives a **chance to act** on the need, even at level 0.
- A plan action or a level-3 need **overrides** the habit.
- So a calm day looks the same as today's timetable, but a busy or desperate day breaks it.

**Test with no timetable at all (2026-12-13): [A17](A17-life-without-routine.md).** The owner's idea is that daily
life comes from needs and intents, not from a timetable. In the test, people with a work intent still worked on 26 of
30 days; people without one hardly worked. A17 lists the gaps (everyone starts at dawn, no breakfast, naps, idle
evenings) and asks whether to drop this habit timetable.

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
- **The rule (owner, 2026-12-12, §1):** desire drives long-term aims; daily needs only compete for time and never
  create Satisfaction.
- **Desire:** **D3**, one Satisfaction number (0–100) with reasons; fades −3 a day **to a resting value (R2)**
  (decided, 2026-12-12), speed changed by traits; ordinary people have **work intents** by a high chance, a good
  work day = a step of +4 (decided, 2026-12-12, §3.5.3); low
  bands bring riskier choices, coping actions and raise the **Stress degree** (the owner's design, [A13](A13-stress-system.md)); an achieved aim
  gives a big gain and is removed; below 40 with no aim, a **daily chance that grows** → a new aim. Life goals
  of three kinds: **dream, ideal world, better self** (owner, §3.9.1).
- **Daily needs:** **N1**, Hunger, Thirst and Tiredness (adds **Tired** to body status); a chance to skip at levels
  1–2, **forced at level 3**; skipping does **not** lower satisfaction directly. Plus **Fun** (Boredom), the
  owner's decision (2026-12-11, §4.7): not forced, but risky choices when Fed up. Plus **Horny** (A15 §4.5.1),
  kept small. Only Hunger, Thirst and Tiredness can lower Satisfaction (when bad for long).
- **Daily timetable** becomes **habits**, which needs and plans can override.
- **Test it in the small demo** first (when the owner says to build it).

## 8. Questions for the owner
1. ~~Desire~~: **D3**, one number with reasons (owner, 2026-12-10). *The name:* "Satisfaction" is used for now;
   tell me if you want another word.
2. ~~Raises and lowers~~ (§3.3, §3.4): **yes** (owner, 2026-12-10).
3. **Fading** (§3.5): −3 a day? ~~Fade to 0 (R1), to a resting value (R2), or to 0 plus small daily joys (R3)?~~
   **Decided (owner, 2026-12-12): R2**, plus **work intents** for ordinary people (§3.5.3): a high chance to have
   one (Normal 80%, Content 85%, Diligent 95%, Lazy 50%, Ambitious / Greedy 0%); a good work day is a step of
   **+4** × strength; the next work intent by a daily chance (40%, Diligent 60%, Lazy 25%).
   **The owner asked (2026-12-12):** do we still need the resting value? The bad-circle test (§3.5.4): yes;
   without it about 1 in 3 reach Breaking by day 60. **Advice: add recovery** (+1 a day back up), not decided.
   **Still open:** a **new-intent bonus** (the owner's idea, 2026-12-12: a new plan is exciting; proposal +10 to
   +20 × strength)?
   **60-day test of the current rules (2026-12-13):** [A16](A16-satisfaction-60-days.md): 63% of Ambitious people
   reach Breaking; recovery halves breakdowns. Without a resting value (version B): 24 of 50 reach Breaking by day 60.
   **Advice (2026-12-12): R2.** R3 goes against the owner's rule in §1 (needs do not create Satisfaction).
   **The owner's idea (2026-12-12):** Fun adds to Satisfaction and fades with it. Proposal: **R2 + the fun bonus**
   (up to +10, from Boredom; the new-aim rule ignores it) **+ recovery** (+1 a day back up to the resting value).
   The simulation (§3.5.2): about **35 of 50** pursue an intent at any time. Also: rename the band 25–49 (most
   people sit there), or raise the resting value?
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
    strength in total)? Does the **player** have a life goal (by the same chances as others, §3.9.2, or chosen at creation)?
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
    Satisfaction, question 3)? (Advice 2026-12-12: no, R3 goes against the rule in §1.)
17. **Kinds of life goal** (§3.9.1, the owner, 2026-12-12: dream, ideal world, better self, **revenge**). Check the examples
    and where they come from. ~~Who can have one~~: **few people**; Ambitious a high chance (owner, 2026-12-12,
    §3.9.2). Check the numbers: ordinary 5%, Ambitious 80%, a very strong value +15%, a flaw he hates +10%,
    Content / Lazy ×0.3; turning points (high chance, owner): lost or saved 60%, took part 40%, saw it 20%; a lost Ambitious drops only a dream. **Revenge** (§3.9.3): the shock degree (small / serious / huge, by the wrong
    and how close it is); small → maybe an intent, serious → a strong intent, huge → a life goal by the turning
    point chances; the target (person, group, country) sets how long it takes; Kind or Fair may forgive?
    ~~How a life goal ends~~: **hard to remove or change** (owner, 2026-12-12); only achieved, impossible, or
    given up at Breaking or a new turning point (15% / 10% / 5%); losing Ambitious: 10% a week; revenge life
    goal rarely forgiven; failing often keeps the goal (accepted, 2026-12-12, §3.9.4).
18. ~~Age and Ambitious / Content~~ (§3.9.5): old people more Content, young people more Ambitious; the numbers
    are **OK**; **events count more than age** (owner, 2026-12-12).
19. **How the rules make an intent** (§3.7.1, proposal): templates, weights by source, a **difficulty** (Easy /
    Normal / Hard / Very hard, from the chance of success), the amount, strength, and a check. **Content** rarely
    picks a difficult intent (the owner's rule, 2026-12-12): Easy 55%, Normal 43%, Hard 2%, Very hard 0%? A harder
    intent pays more (×0.7 to ×2)? The other trait rows? **The chance of success** (owner asked, 2026-12-12):
    the gap ratio r (expected ÷ needed) → a base chance (r 1.0 = 65%); obstacles multiply; he judges by his
    **perception**; Proud / Ambitious / Impulsive +10–15, Cautious / Craven / Paranoid −10–15?
    ~~AI for rule-run characters?~~ No AI for their intents; **a rare AI call writes the life goal at a turning
    point** (owner, 2026-12-12). Check: several characters per call; templates if no AI; cost under $0.50 a
    chapter; the chance of success also goes into AI characters' prompts?

## 9. The owner's decision
*(to be filled in when Final)*

## 10. Changes made to the plan documents
*(to be filled in when Final)*
