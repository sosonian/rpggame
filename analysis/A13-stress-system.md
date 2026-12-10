# A13 — The stress system

> **Status:** Draft
> **Date:** 2026-12-10
> **Asked by the owner:** "We have many details about the stress system, right? I think we need a separate file
> for the stress system." (Moved out of [A12 §3.6.1](A12-desire-and-daily-needs.md), where it was first designed.)
> **Related plan documents:** [PLAN.md §6.2](../PLAN.md) (Stress, TBD; open question 8),
> [AI_CHARACTERS.md §3](../AI_CHARACTERS.md) (Stress row, TBD), [TRAITS.md §2.2–2.4](../TRAITS.md) (emotions and
> levels), [MEMORIES.md](../MEMORIES.md) (fading, details), [A12](A12-desire-and-daily-needs.md) (Satisfaction and
> daily needs), [A09 §4.11](A09-opinion-system.md) (trait changes), [TODO.md](../TODO.md) idea 3 (`pretend`)

## 1. The question
How does **stress** work? What raises it, what lowers it, how do others see it, and what happens when it is too
high for too long?

## 2. What we already know
- **PLAN.md §6.2 (TBD):** acting against your own personality (e.g. a Kind character executing prisoners) builds
  stress; too much causes breakdowns and new negative traits. **PLAN.md open question 8:** should the game have
  stress?
- **Emotions** (TRAITS.md §2.2–2.5) have 3 levels, a target and a reason, and fade with time.
- **Memories never change; they only lose details** (MEMORIES.md decision 10). Good Memory and Forgetful change
  how fast they fade (decision 5).
- **Satisfaction** (A12 §3) and **daily needs** (A12 §4) are the "life degrees" that feed stress.
- **The new action `pretend`** shows a false emotion or opinion (TODO idea 3); `express` shows only the real one.

## 3. The owner's design (2026-12-10)
1. **Two parts:**
   - a hidden **Stress degree** (0–100), like Satisfaction;
   - a visible **Stress emotion** (a temporary trait, labelled Emotion, TRAITS.md §2.2).
2. **When the degree is high**, there is a **high chance** to get the **Stress emotion**. Then the character
   **shows** others that he is stressed (they can see it, like other emotions).
3. **Hiding it costs more:** if he **pretends** not to be stressed (`pretend`), the **degree goes up further**.
4. **Insanity:** if the degree stays **at the top for a very long time**, he may gain **Insanity** (a lasting
   trait).
5. **Any life degree** that stays **low for a while** pushes the Stress degree up: low **Satisfaction**, and needs
   at a bad level (Hungry, Thirsty, Tired) for long.
6. **Fading:** Stress fades **like a memory, but much slower**.
7. **No strain per mask.** Lies and pretending raise the **one** Stress degree. Example:
   - Mira lies to Aldric → her Stress **rises** (only **a little** if she is a person who likes to lie, e.g.
     Deceitful).
   - Later, both may **forget** the lie (memories fade).
   - When Aldric **brings up** the thing she lied about, Mira's Stress **rises again** (she is reminded).
   - If she **lies again**, it rises **higher again**.
8. **Work** adds stress, **but not much**.
9. **Sleep** lowers stress.
10. **Being sick or wounded** adds stress.

## 4. Details

### 4.1 What raises the Stress degree

| Cause | Change | Status |
|---|---|---|
| **Low Satisfaction** (A12 §3.2) | **Frustrated** (below 25): **+2 a day**; **Desperate** (below 10): **+4 a day** | proposal |
| **Daily needs** at a bad level (A12 §4) | A need at **level 2** for over 12 game hours: **+1**; at **level 3**: **+3** | proposal |
| **Acting against one's nature** (PLAN.md §6.2) | **+3 to +10** (e.g. a Kind man beats a prisoner). Lies and `pretend` count here | proposal |
| **Lies** | Each lie **+3**; Honest ×2, Deceitful or Schemer ×0.3. The lie is kept as a **memory** ("I lied to Aldric about the coins"), which fades like other memories | proposal |
| **Reminded of a lie** (§4.5) | **+2** if she remembers, **+1** if not; the memory gets stronger again. Lying again: **+3** more | **accepted**, 2026-12-10 |
| **Pretending not to be stressed** | **+2** each time someone would have seen the Stress emotion | proposal |
| **Work** | **+0.5 per full work day** (about 8 game hours). Hard or dangerous work (battle, mine, long march) ×2. **Diligent** ×0.5, **Lazy** ×1.5. Work he likes (his lifestyle skill, or a step towards his aim) ×0.5 | **accepted**, 2026-12-10 |
| **Sick or wounded** | While **Ill** or **Wounded** (TRAITS.md §3, candidates): **+1 a day** if light, **+2 a day** if serious. Getting **Maimed**: **+10 once**, then +0.5 a day for about 2 game weeks while he gets used to it. **Strong** ×0.7, **Sickly** ×1.3 | owner's rule; numbers proposal |

### 4.2 What lowers it

| Cause | Change | Status |
|---|---|---|
| **Sleep** | A full night (6+ hours): **−1**. A short sleep (3–6 hours): **−0.5**. No sleep: 0. **Pain** (sick or wounded) makes sleep short | owner's rule; numbers proposal |
| **Fading** | **−0.5 a day** (much slower than emotions) | proposal |
| **Calming actions** | `relax`, `pray`, kind words (Comforted), confessing (`hear_confession`, [A10](A10-jobs.md)), telling the truth | proposal; sizes to decide |

### 4.3 Balance: a normal day (proposal)

| Who | Raises | Sleep + fading | Change each day |
|---|---|---|---|
| Normal job, sleeps well | +0.5 | −1.5 | **−1**: Stress slowly goes down |
| Hard job, sleeps well | +1 | −1.5 | **−0.5** |
| Lazy man in a hard job | +1.5 | −1.5 | **0**: needs rest days, `relax` or `pray` |
| Hard job, **skips sleep** | +1 | −0.5 | **+0.5**, and he gets Tired (A12 §4) |
| Wounded (light), resting, sleeps badly from pain | +1 (wound) | −1 (short sleep + fading) | **0** |

So work alone never breaks a normal person; **skipping sleep** (A12 §4.3) has a second price (Stress stops going
down); real trouble comes from **several pressures together** (low Satisfaction, lies, wounds, hard work).

### 4.4 From degree to emotion, and its effects (proposal)

| Degree | Each night | Stress emotion (level) |
|---|---|---|
| 40–59 | 10% chance | up to level 1, **Strained** |
| 60–79 | 25% chance | up to level 2, **Stressed** |
| 80+ | 50% chance | up to level 3, **Breaking** |

The emotion goes down when the degree falls below its range.

| Level | Effects |
|---|---|
| 1 **Strained** | A little worse at work and talk |
| 2 **Stressed** | Coping actions (A12 §3.6: drinking, brawls, gambling, …) more likely; Angry and Sad come more easily |
| 3 **Breaking** | A **breakdown**: a coping action **at once**; a chance of a lasting bad trait (e.g. Drunkard, Paranoid, Cruel) through the A09 §4.11 rules |

**Others see it** like other emotions. The character can `pretend` not to be stressed, which hides it but costs
**+2** (§4.1).

### 4.5 Lies and being reminded (the owner's rules, 2026-12-10)
1. **Memories never change; they only lose details.** *"I forgot when I forged this sword, but I remember that I
   made it."* So **if Aldric remembers the lie, it really happened**: a memory is never false, only incomplete.
2. **Being reminded does not always bring it back.** If Mira is **Forgetful**, she has a **high chance** to still
   not remember, even when Aldric reminds her.
3. **Then she gets a new memory instead:** *"Aldric told me that I told him something, but I am not sure."* (Her
   old memory stays faded; the new one is about **being told**.)

**Follow-up rules** (accepted by the owner, 2026-12-10):
- **If Mira does not remember**, her Stress still rises **a little (+1)**, from the unease of "not being sure".
  The full **+2** only if she does remember.
- **What she answers depends on her traits.** An Honest Mira says *"I don't remember that"*; a Deceitful one may
  deny it or `pretend` to remember.
- **The chance to remember when reminded:** **normal 60%**, **Forgetful 25%**, **Good Memory 90%**; lower when
  the memory is more faded.

### 4.6 Insanity (proposal)
- Degree **90+** for **10 game days** in a row → each night a **5%** chance to gain **Insanity** (a lasting trait).
- **Still to design:** what an insane character does (see question 5). It needs a definition in TRAITS.md.

### 4.7 Worked example: a man who cannot eat (asked by the owner, 2026-12-10)
**The question:** Stress fades, and hunger raises it. If a character goes on **not eating**, does his Stress still
rise all the time? How many days can he bear the hunger before he can go **insane**?

**Assumptions** (today's numbers, all still proposals):
- He has **no food** (a siege, or no money). At hunger level 3 he is "forced" to eat (A12 §4.3), but he can't find
  any, so he **stays Starving**. He drinks water.
- Hunger rises +3 per game hour (A12 §4.2): **level 2 after ~22 hours**, **level 3 after ~28 hours**.
- "A need at level 3 → **+3**" (§4.1) is read as **+3 per game day**. (The report did not say per what; this needs
  to be decided, question 8.)
- He does **not work**, and **sleeps a full night**: sleep −1 and fading −0.5 = **−1.5 a day**.
- He starts at **Stress 10** and **Satisfaction 50**.
- Hunger also lowers **Satisfaction** (A12 §4.3: −1 per 6 hours at level 2–3 = **−4 a day**), on top of its normal
  fading of −3 a day. Low Satisfaction then adds Stress (§4.1: Frustrated +2, Desperate +4 a day).

**Answer to "does it still rise?": yes.** Starving adds +3 a day, but sleep and fading take away only 1.5. So the
Stress degree rises **+1.5 a day from hunger alone**. Then Satisfaction falls, and the rise gets faster:

| Days without food | Satisfaction | Stress gain per day | Stress degree | What he feels |
|---|---|---|---|---|
| 1 | 43 | ≈ 0 | 10 | Hungry |
| 2–3 | 36 → 29 | +1.5 (hunger) | 11 → 13 | Starving |
| 4–5 | 22 → 15 (**Frustrated**) | +3.5 (hunger + Frustrated) | 16 → 20 | |
| 6–9 | 8 → 0 (**Desperate**) | +5.5 (hunger + Desperate) | 25 → 42 | **Strained** possible (40+) |
| 10–13 | 0 | +5.5 | 47 → 64 | **Stressed** possible (60+) |
| 14–17 | 0 | +5.5 | 69 → 86 | **Breaking** possible (80+): breakdowns |
| **18** | 0 | +5.5 | **≈ 91** | Insanity clock starts (90+) |
| **28** | 0 | | 100 (top) | **10 days at 90+**: from now, **5% each night** |
| ≈ **41** | | | | **Half** of such men would be insane by now |

**Answer to "how many days?":**
- **With the Satisfaction link:** Stress reaches 90 on **day ~18**; Insanity becomes **possible from day ~28**; half
  are insane by **day ~41**.
- **Without the Satisfaction link** (hunger only, +1.5 a day): Stress reaches 90 only on **day ~55**; Insanity
  possible from **day ~65**.
- **For comparison, in real life** a person with water but no food usually dies in about **4 to 8 weeks**. So with
  these numbers, a starving man would often **die or fall ill before he goes insane**. Breakdowns (Breaking, from
  about day 16) come much earlier, which feels right: desperate people steal, beg, riot or flee long before
  madness.

**Things this example shows (proposals for the owner to check):**
1. **Level 2 hunger does not stress at all.** "+1 a day" at level 2 is less than sleep and fading (−1.5). So a poor
   man who eats too little (always Hungry, never Starving) **never** gains Stress from it. Is that wanted? If not,
   level 2 could give +2 a day.
2. **Sleep.** If hunger makes sleep **short** (like pain), sleep gives only −0.5, and Stress rises 1 a day faster:
   Insanity possible from about **day 24** instead of 28.
3. **Death by hunger** needs a rule (TRAITS.md §2.4 says a long level 3 "can cause illness or death", with no
   numbers). It decides which comes first: madness or death.
4. **"Per day"** must be written into every Stress number in §4.1, so they can't be read two ways.

## 5. Cost and performance
All of this is **rules only**: numbers going up and down, and one roll each night. Tiny work for the computer
(A04). AI characters see their Stress emotion in the prompt, like other emotions; a level going up can be an AI
trigger, as in A12 §6. No new AI calls of its own.

## 6. Recommendation (proposal)
Keep the owner's design as it is. Use the numbers above as a first try, and **check them in the small demo**
(when the owner says to build it): watch whether ordinary people stay calm and whether a hard week can really
break someone.

## 7. Questions for the owner
1. **What raises it** (§4.1): the numbers for low Satisfaction, bad needs, acting against one's nature, lies,
   pretending, and sickness or wounds (Maimed +10)?
2. **What lowers it** (§4.2): sleep −1 / −0.5, fading −0.5 a day? How much do `relax`, `pray`, kind words and
   confessing take away?
3. **Degree to emotion** (§4.4): the ranges and the nightly chances (10% / 25% / 50%)?
4. **Emotion effects** (§4.4): the effects of Strained, Stressed and Breaking?
5. **Insanity** (§4.6): 90+ for 10 days, 5% a night? **What does an insane character do?**
6. **The player:** does the player character have Stress too, with the same rules (A12 question 10)?
7. When this report is Final: does Stress go into **TRAITS.md** (the emotion, Insanity) and **PLAN.md §6.2**, or
   does it get **its own plan document** (e.g. `STRESS.md`)?
8. **The starving example** (§4.7): are needs counted **per game day**? Should **level 2** hunger give Stress
   (+2)? Does hunger make sleep **short**? (The **death-by-hunger** rule goes to the new **body health system**,
   [TODO.md](../TODO.md) idea 1c, owner 2026-12-10.)

## 8. The owner's decision
*(to be filled in when Final)*

## 9. Changes made to the plan documents
*(to be filled in when Final)*
