# A11 — Performance and cost of using AI for spill

> **Status:** Draft
> **Date:** 2026-12-10
> **Asked by the owner:** "This is only a thought so far, I need an analysis about performance and cost of using
> AI to produce spill."
> **Related plan documents:** [AI_CHARACTERS.md §2, §4.1, §8–§10](../AI_CHARACTERS.md),
> [A01](A01-ai-characters-and-cost.md) (AI cost, Final), [A04](A04-event-check-performance.md) (performance),
> [A09 §4.10, §4.12](A09-opinion-system.md) (spill; the AI spill idea), [A07](A07-tiny-prototype.md) (the prototype)

Prices are Anthropic Claude API list prices (the same as in A01). They change over time; re-check before
deciding. **All call counts, token sizes and speeds below are estimates**, not measurements. §6 says how to
measure them in the prototype.

## 1. The question
The owner's idea (A09 §4.12): when an effect lands on a character, a **chance** may trigger **spill**, and the
**AI** decides which of the character's opinions change. What would that cost, and how would it affect the game's
speed?

## 2. What we already know
- **Time:** 10 game minutes = 5 real seconds. **1 game day ≈ 12 real minutes**; Chapter 1 ≈ 1 game month ≈
  **6 real hours** (A01).
- **Chapter 1 cast (A01 §4.2):** ~20–27 **AI-played** characters (tiers 1–2), ~50–100 **background** characters
  (rules only).
- **AI cost today (A01 §4.4):** about **700 AI calls per real hour**; with the mix (Sonnet for dialogue with the
  player, Haiku for the rest) about **$0.47 per real hour**, about **$2.80 for Chapter 1**.
- **Prices:**

| Model | Input | Cached input | Output |
|---|---|---|---|
| Claude Haiku 5.5 | $0.10 / MTok | ≈ $0.01 (assumed, as in A01) | $0.50 / MTok |
| Claude Sonnet 5.5 | $2.00 | $0.10 | $10.00 |
| Claude Opus 5.5 | $4.00 | $0.20 | $20.00 |

  (MTok = a million tokens; a token is about ¾ of an English word. **Batch** requests cost 50% less, but answers
  can take minutes or longer, see §4.3.)
- **The prototype** reaches the AI through claude.ai (`window.claude`). There it costs the owner's **claude.ai
  usage**, not dollars, and has a **20-second wait** between calls (A07).
- **The rules part** of spill (rolling the chance, checking the AI's answer) is tiny work for a computer (A04).

## 3. Options
| Option | What decides spill |
|---|---|
| **A. Rules only** | The 12 fixed rules of A09 §4.10 (perhaps grown to 30–40 rules) |
| **B. AI for every effect** | One AI call each time an effect lands on any important character |
| **C. AI, grouped (the plan in A09 §4.12.3)** | AI characters: inside calls they make anyway (+ a call at once for large effects). Important rule-run characters: one **night reflection** call for several at once. Background: rules |
| **D. Rules first, AI corrects** | The rules apply a quick spill **at once**; later the AI (grouped, as C) **adjusts or adds** to it |

## 4. Analysis
### 4.1 How often spill is triggered (estimate)
**Effects per character:** about **20 per game day** (talks, deals, gifts, insults, things seen). Proposal for
the mix, with A09 §4.12.1 chances:

| Effect size | Share | Chance to trigger | Triggered per game day |
|---|---|---|---|
| Small | 75% (15) | 10% | 1.5 |
| Medium | 22% (4.4) | 40% | 1.8 |
| Large | 3% (0.6) | 90% | 0.5 |
| **Total** | 20 | | **≈ 3.8 per character per game day** |

(In wartime, large effects will be more common; in quiet days, fewer.)

**Chapter 1, per real hour** (5 game days):

| Who | Characters | Triggered spills per real hour |
|---|---|---|
| AI-played | 25 | 25 × 3.8 × 5 ≈ **475** (of which large ≈ **62**) |
| Important rule-run (proposal: the 30 most important tier 3) | 30 | 30 × 3.8 × 5 ≈ **570** |
| Background | ~70 | ~1,300 (rules only in options C and D: free) |

### 4.2 Token size of each kind of AI work (estimate)
| Kind | Input | Output | Notes |
|---|---|---|---|
| **Riding along** in a call the AI character makes anyway | +150 per waiting spill (the event) + 300 for the spill instructions, **cached** | +60 per spill (up to 3 changes) | No new call |
| **A call at once** (large effect) | ~2,500 (1,500 cached rules + 800 profile and opinions + 200 the event) | ~300 (incl. a little thinking, low effort) | 1 call |
| **Night reflection** (10 characters per call) | ~1,500 cached + 10 × 600 = 6,000 | 10 × 100 + 500 thinking = 1,500 | 1 call per 10 characters per night |
| **Option B**: one call per effect | ~2,500 (1,500 cached) | ~300 | 1 call per spill |

### 4.3 Cost per real hour and for Chapter 1 (~6 real hours)
**Option C (grouped), cost per real hour:**

| Part | Calls per hour | Haiku 5.5 | Sonnet 5.5 |
|---|---|---|---|
| Riding along (475 spills) | 0 new | ≈ $0.02 | ≈ $0.43 |
| At once, large effects (62) | 62 | ≈ $0.02 | ≈ $0.32 |
| Night reflection (30 characters, 5 nights) | 15 | ≈ $0.02 | ≈ $0.41 |
| **Total** | **~77** | **≈ $0.06** | **≈ $1.16** |
| **Chapter 1 (6 h)** | ~460 | **≈ $0.35** | **≈ $7** |

**Compared with today's AI cost (A01, the mix, $0.47 per hour):** with **Haiku** for spill, **+13%** (to about
$0.53 per hour, **$3.15 for Chapter 1**). With **Sonnet**, **+245%**.

**Option B (AI for every effect)**, for the same 55 characters: 1,045 calls per hour, ≈ **$0.28** per hour with
Haiku (≈ $1.70 for Chapter 1), ≈ **$5.40** per hour with Sonnet (≈ $32). It also adds **+150% calls** to the 700
we already make, which is a problem for **speed** (§4.4), not only cost.

**Option D (rules first, AI corrects):** the same AI cost as C (the AI part is the same), plus free rules.

**Option A (rules only):** **$0**.

**The night reflection could use Batch requests (−50%)**, but batch answers may take minutes or more, and a game
night lasts only about 3–4 real minutes. Risky; **not recommended** for Chapter 1.

### 4.4 Performance (speed)
**The game never waits for the AI.** In all options the call runs in the background, as AI plans do today.

| Thing | Estimate | Effect in game time |
|---|---|---|
| An AI answer, Haiku 5.5 | ~1–2 real seconds | 2–4 game minutes |
| An AI answer, Sonnet 5.5 | ~3–6 real seconds | 6–12 game minutes |
| A night reflection (bigger) | ~3–8 real seconds | before morning: OK |
| Riding along | waits for the character's **next** call | could be **an hour of game time or more** (see the problem below) |
| The rules (roll, checks) | far below 1 millisecond | none |

**Problems and fixes:**
1. **The delay can matter.** If Brann insults Aldric and the player talks to Aldric 1 game minute later, the AI
   has not answered yet, so Aldric **doesn't seem upset**. Riding along makes this worse (the next call may be
   far away).
   - **Fix: Option D.** The rules apply a quick spill **at once** (Aldric −19 to Brann). The AI's answer later
     **adjusts** it (e.g. Brann −25, Mira −8). The player always sees a reaction at once.
   - **Fix: flush the queue.** If 5 spills are waiting, or 2 game hours pass, make the call anyway.
2. **Too many calls at once.** In a battle, dozens of large effects happen in a few minutes. **Fix:** group them:
   one call per character for all its battle effects; a cap of calls per real minute; the rules cover the rest.
3. **The prototype's 20-second wait** between calls (claude.ai): spill calls would **queue behind** plan calls.
   **Fix:** in the prototype, only riding along and the night reflection; no "at once" calls.
4. **The prompt gets longer** for AI characters (+~500 tokens when spills are waiting): about +0.1–0.3 s per
   answer. Small.

### 4.5 The small prototype (claude.ai)
- 2 AI characters (Aldric, Mira): their spills ride along (+0 calls). Large effects for them: ~1 per game day.
- 8 rule-run characters: 1 night reflection per game day.
- **About +1 to +2 AI calls per game day** (each game day = 12 real minutes). Cost: a little more of the owner's
  claude.ai usage; no dollars.

### 4.6 Good and bad

| | A. Rules only | B. AI every effect | C. AI grouped | D. Rules first, AI corrects |
|---|---|---|---|---|
| Covers every case | No | Yes | Yes (a bit late) | **Yes** |
| A reaction at once | Yes | No (1–6 s) | No (can be very late) | **Yes** |
| Extra cost, Chapter 1 (Haiku) | $0 | ≈ $1.70 | ≈ $0.35 | **≈ $0.35** |
| Extra calls per hour | 0 | +1,045 | +77 | **+77** |
| Same result each time (easy to test) | Yes | No | No | Partly (the rules part is) |
| Works with no AI (local page) | Yes | No | Falls back to rules | **Falls back to rules** |
| Work to build | 12 → 30–40 rules | Prompt + checks | Prompt + checks + queue + night call | **The most** (both, and merging them) |

### 4.7 The flow for every effect (Option D), and learning new rules from the log
**Discussed with the owner, 2026-12-10.** The system **does not need to know** whether an effect is covered by
the 12 rules. For an AI character, a triggered spill **always** goes to the AI, with or without a matching rule.

**The flow:**
1. **The rules write an effect record**: who did what to whom, the size (from the action's definition), who saw
   it. For every action and outcome.
2. **The rules roll the trigger chance** (A09 §4.12.1). This depends on the effect, **not** on the 12 rules. If
   the roll fails: no spill.
3. **The rules check the 12 patterns** (A09 §4.10). If one matches, its change is applied **at once**. If none
   matches, nothing is applied yet.
4. **AI-played character:** the record goes into the AI queue **in both cases**, with the rules' changes (if
   any). The AI **keeps, adjusts or adds** changes; the rules check them (A09 §4.12.2).
5. **Rule-run character:** the flow stops at step 3 (or goes to the night reflection, if the owner chooses it,
   question 3).

**Examples (Aldric, AI-played):**
- **Covered:** Brann mocks the sword → rule 1: Brann −19 **at once** → later the AI: *"Brann −25 instead; Mira −8,
  she laughed"*.
- **Not covered:** Mira gives Aldric's usual seat by the fire to a stranger → no rule, nothing at once → later
  the AI: *"Mira −5, she put a stranger in my seat"*.

**Learning new rules from the log:**
- The trace log marks each AI spill as **"rule matched"** or **"no rule"**, with the event and the AI's changes.
- When we check the play logs, repeated **"no rule"** cases show **which new rules are missing**.
- **The owner decides every new rule** (owner, 2026-12-10). The AI does **not** create rules by itself. Claude
  may **suggest** candidate rules from the log (marked as proposals), with the log lines as evidence; the owner
  accepts, changes or rejects them.
- An accepted rule is added to the rule table (A09 §4.10 now; the plan documents when Final). Then it also works
  for **rule-run characters**, for free, and gives AI characters a quick reaction at once.

### 4.8 The owner's plan in the small demo, with Sonnet 5.5
**The owner's plan (2026-12-10):** Option D with the flow of §4.7; Sonnet 5.5; a night reflection for rule-run
characters; test in the small demo first.

**In the small demo (the prototype on claude.ai), it costs no dollars.** The AI calls use the owner's
**claude.ai usage**, as all prototype calls do (§2). Sonnet uses more of that usage than Haiku, but the number of
calls is very small:

| Part (small demo) | Calls per game day (12 real minutes) |
|---|---|
| Aldric and Mira: spills ride along in their plan calls | +0 |
| Night reflection: all 8 rule-run characters (the demo has fewer than 30, so all get it) | +1 |
| "At once" calls | none (the 20-second wait, §4.4 point 3) |
| **Total** | **about +1 call per game day** |

**One limit:** the prototype asks claude.ai for its **default model** (`modelTier: 'default'`), so it **cannot
choose Sonnet 5.5 exactly**. The answer comes from whatever model claude.ai gives. A true Sonnet-or-Haiku test
needs the game's own API calls with a key (not in the prototype). The test still shows whether the AI's spills
are **good and sensible**.

**If the same demo used the API with Sonnet 5.5 (for comparison only):**
- riding along: 2 characters × 3.8 spills ≈ 7.6 spills ≈ **$0.01** per game day;
- night reflection for 8 characters ≈ **$0.03** per game day;
- **total ≈ $0.04 per game day, ≈ $0.20 per real hour.** Very cheap at this size.

**For Chapter 1 the choice matters more:** Sonnet ≈ **$7**, Haiku ≈ **$0.35** per Chapter 1 (§4.3). The demo test
can show whether Sonnet's spills are clearly better before we decide this.

## 5. Recommendation
- **Option D: rules first, AI corrects, grouped like C.** It is cheap (about **+$0.35 per Chapter 1 with Haiku**,
  +13% of today's AI cost), always shows a reaction at once, and still gets the AI's richer reactions.
- **Use Haiku 5.5 for spill.** Spill is a short, narrow task; Sonnet would multiply the cost about 20 times for a
  small gain. Test both in the prototype to be sure (§6).
- **Limits:** flush a character's queue at 5 waiting spills or 2 game hours; group battle effects; a cap of spill
  calls per real minute.
- **The 12 rules stay**, and grow from the play logs: **new rules are decided by the owner**, never created by
  the AI (§4.7).

## 6. How to measure before deciding (proposal, only when the owner says to build it)
The prototype's trace log (A07) already records every AI call with its prompt and answer. A short test run could
log **effects per character per day**, **spills triggered**, **prompt and answer sizes**, and **answer times**, and
compare Haiku and Sonnet on the same events. That would replace the estimates in §4 with real numbers.

## 7. Questions for the owner
*The owner's answers (2026-12-10). The report stays **Draft** until the demo test is measured (question 4).*

1. ~~Option~~: **Option D**, with the flow for every effect and learning new rules from the log (§4.7).
2. ~~Model~~: **test in the small demo first, with Sonnet 5.5** (it costs no dollars there, §4.8). Note: the
   prototype cannot pick the exact model. The model for Chapter 1 is decided after the test.
3. ~~Rule-run characters~~: **in the small demo, test the night reflection** (for the ~30 most important ones; in
   the demo, all 8). This would change the tier rule in [AI_CHARACTERS.md §2](../AI_CHARACTERS.md) (tier 3 =
   rules only), but only when this report is Final.
4. ~~Measure first~~: **yes, measure first** (§6). **But no code for now**: first we check the open questions in
   the other reports.

## 8. The owner's decision
*(to be filled in when Final)*

## 9. Changes made to the plan documents
*(to be filled in when Final)*
