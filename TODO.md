# To-do: questions not decided yet

The owner's list of open questions from the analysis reports. Updated: **2026-12-10**.

- `[ ]` = still open. `[x] **Solved**` = decided (with the date and the answer).
- When a question is decided, it is marked here **and** recorded in its report.
- The open questions in the plan documents (PLAN.md, AI_CHARACTERS.md, …) are listed at the end of each
  document; they are not copied here, except for the battle system (new idea 4).

## Most urgent
1. **A10 (jobs)** blocks the most: A08 becomes Final only after A10, and A09 Q9 (experience by field) uses its
   fields.
2. **A11 test**: measure AI spill in the small demo, but **no code** until the open questions below are checked.

---

## New ideas to analyse (owner, 2026-12-10)
Each idea will get its own analysis report (Draft) when the owner asks.

### 1. Desire / satisfaction system
- [x] **Solved** (2026-12-10): report opened: [A12](analysis/A12-desire-and-daily-needs.md) (Draft). It also
  covers **daily needs** (eat, drink, sleep: skip by chance, forced when very low).
- [ ] Answer A12's questions (§8):
  - [ ] Q1 one Satisfaction number, one per intent, or one number with reasons? The name?
  - [ ] Q2 what raises and lowers it, and by how much
  - [ ] Q3 fading: −3 a day; towards 0 or a resting value; the trait table
  - [ ] Q4 low bands, risky choices, coping actions (Stress: solved, owner's design §3.6.1)
  - [ ] Q5 a new aim after 3 days below 40; the main ambition stays?
  - [x] **Solved** (2026-12-10) Q6: acting against one's values, lies and pretending all raise the one Stress degree
  - [ ] Q7 daily needs: one per need, one degree, or both? Add Tired?
  - [ ] Q8 skip chances; does skipping lower satisfaction?
  - [ ] Q9 the priority order
  - [ ] Q10 the player: same needs? Satisfaction?
  - [ ] Q11 animals use the same needs later?
  - [ ] Q12 the Stress details (§3.6.1): chances, Insanity, what raises it, fading; what an insane character does
  - [x] **Solved** (2026-12-10) being reminded of a forgotten lie: +1 Stress if she can't remember, +2 if she
    can; her answer by traits; chance to remember 60% / Forgetful 25% / Good Memory 90%
- **The owner's idea:**
  - Each character has a **desire degree**, a measure of how satisfied they are.
  - It goes **up** when the character does something related to what they desire, for example:
    - Aldric wants to be promoted to Captain, and something moves him closer;
    - a goal of a plan towards his intent is done.

    It goes **down** when not.
  - Characters **want to gain** desire degree, and keep pursuing more of it.
  - Like an emotion, it **fades with time**. Some traits make it fade **slower**, some **faster**.
  - When it is **low**, the character may choose **unreasonable behaviour**, and may gain traits like **Stress**.
  - When an **intent is achieved**:
    - the character gains **a lot** of desire degree;
    - the intent is **removed**.
  - If the degree stays **low for a few days**, the character may form a **new intent** (or plan) to gain more.
- **Links to check:**
  - Stress (TBD) in [PLAN.md §6.2](PLAN.md) and open question 8 there;
  - the Stress row in [AI_CHARACTERS.md §3](AI_CHARACTERS.md);
  - emotions vs mood (the open question in [TRAITS.md](TRAITS.md));
  - intents and plans ([A08](analysis/A08-plan-goals-and-responses.md), [IDEAS.md](IDEAS.md)).

### 2. Animal characters
- [ ] Open an analysis report for it.
- **The owner's idea:** animals are characters too. They have **desires** (eat, mate, …) and **behaviour**.
- **Links to check:**
  - animals as items (livestock, working and wild) in [PLAN.md](PLAN.md) and [ITEMS.md](ITEMS.md);
  - item history (A09 Q2: "every item, like an animal, could have a history");
  - the desire system above.

### 3. Re-design `express`, and a new action `pretend` (owner, 2026-12-10)
- [ ] Decide where to design it: in [A08 §4.5.1](analysis/A08-plan-goals-and-responses.md) (still Draft), or a
  new report.
- **The owner's idea:**
  - `express` today shows an emotion or opinion, **real or false**. **New:** `express` shows only the **real** one.
  - **`pretend`** (new action) shows a **false** emotion or opinion.
  - Pretending is **not natural**, so it makes the character **uncomfortable**.
  - If he keeps pretending and finds **no way to lower** the discomfort, he **stops pretending**, and it has
    **bad effects** on him.
- **Open questions:**
  - [x] **Solved** (owner, 2026-12-10): **a Stress degree** (hidden, 0–100) **plus the Stress emotion**
    (visible). Lies and pretending raise the one degree; **no strain per mask**. Being reminded of a lie raises
    it again. Written into [A12 §3.6.1](analysis/A12-desire-and-daily-needs.md).
  - [ ] Which traits make pretending easier or harder? (Deceitful, Schemer: easier; Honest: harder.)
  - [ ] How can the discomfort be lowered? (e.g. being alone, telling the truth to a trusted friend,
    `hear_confession`, `pray`, drinking)
  - [ ] What bad effects? (e.g. the true feeling **slips out**, Stress, a breakdown)
  - [ ] When he "won't pretend anymore": for a while, towards one person, or for good?

### 4. Design the battle system
- [ ] Continue the battle design in [WARFARE.md](WARFARE.md) (status: in progress). An analysis report where
  options need comparing.
- **Already decided** ([WARFARE.md §1](WARFARE.md)):
  - battles run in real time, on the same map;
  - a 2D prototype, 2.5D in the final game;
  - the player is always one person;
  - melee and ranged attacks;
  - Chapter 1 ends with about 300–400 men in total.
- **Open questions** ([WARFARE.md §8](WARFARE.md)):
  - [ ] Q1 Controls in battle: mouse, keyboard, or both?
  - [ ] Q2 How deadly for the player? Knocked down, rescued or captured instead of dying?
  - [ ] Q3 How detailed is melee: facing, formations, blocking and dodging, or simpler?
  - [ ] Q4 Equipment, machines and items in the Chapter 1 battle? Horses?
  - [ ] Q5 Pause or slow time in battle?
  - [ ] Q6 How long is the final battle in real minutes?
  - [ ] Q7 Where is the final battle, and what are the two sides' forces?
  - [ ] Q8 Can the player change role during a battle?
  - [ ] Q9 Duels between named characters: same system or a special one?
  - [ ] Q10 Civilian roles: real-time actions, short choice events, or both?
- **Links to check:**
  - morale, and the A09 outcome spill (for example, being maimed in battle);
  - battle effects grouped for AI spill ([A11 §4.4](analysis/A11-ai-spill-cost.md));
  - the A10 Soldiering and Command fields.

---

## [A08 — Goals and responses](analysis/A08-plan-goals-and-responses.md)
- [x] **Solved** (2026-12-09): all questions answered.
- [ ] Mark A08 **Final** after A10 is done; then update ACTIONS.md and AI_CHARACTERS.md.

## [A09 — Opinion system](analysis/A09-opinion-system.md)
- [x] **Solved** (2026-12-09) Q1 Subjects: all kept; concepts added.
- [x] **Solved** (2026-12-09) Q2 Item history: Option 3.
- [x] **Solved** (2026-12-09) Q3 Beliefs about others' opinions: yes.
- [x] **Solved** (2026-12-09) Q4 Spill: Option B.
- [x] **Solved** (2026-12-09) Q5 Overall opinion: (c) both.
- [x] **Solved** (2026-12-09) Q6 Top 8 in the AI prompt: OK.
- [x] **Solved** (2026-12-09) Q7 Concepts start from traits; the candidate list is OK.
- [ ] **Q8 Spill rules** (§4.10, §4.12). AI spill part solved in A11 (Option D). Still open:
  - [ ] the trigger chances: small 10%, medium 40%, large 90%;
  - [ ] the checks on the AI's changes: up to 3 changes, ±40 limit, values ±5.
- [ ] **Q9 Outcome spill** (§4.11.1):
  - [ ] the table of traits and values that resist change, and the ×0.1 floor;
  - [ ] the age factors (×1.5 to ×0.6), for every opinion change?
  - [ ] experience by field (×1.0 to ×0.4). *Needs A10 fields.*
- [ ] **Q10 Trait changes** (§4.11.2):
  - [ ] the lines (+10, +60, −40, −10) and the nightly chances;
  - [ ] only personality traits?
  - [ ] add a trait pair like **Open-minded / Stubborn**?

## [A10 — Jobs, fields and skills](analysis/A10-jobs.md)
- [x] **Solved** (2026-12-09) Q1: several experiences per job; fields and skills.
- [ ] Q2 The fields: 10 job groups + People + Learning = 12? Merge Command into Soldiering?
- [ ] Q3 Religious jobs for Chapter 1? A monastery near the town? The wise woman?
- [ ] Q4 Which 20–25 jobs for the Chapter 1 demo? Which are starting positions?
- [ ] Q5 Design the world's religion first (maybe a new report)?
- [ ] Q6 Is the skill list under each field right?
- [ ] Q7 Growth: skill +2 / field +1 per finished piece; less for easy work; teachers ×2?
- [ ] Q8 Working level = skill + field × 0.5; learning ×(1 + field / 100)?
- [ ] Q9 Lifestyle trait at skill 70; unused skills fade (fields don't)?
- [ ] Q10 The five core skills (PLAN.md §6.1): (a) keep both, (b) replace with fields, (c) work out from fields?

## [A11 — AI spill cost](analysis/A11-ai-spill-cost.md)
- [x] **Solved** (2026-12-10) Q1: Option D, with the flow for every effect and learning new rules from the log.
  New rules are decided by the owner.
- [x] **Solved** (2026-12-10) Q2: test in the small demo with Sonnet 5.5 (costs no dollars there). Chapter 1
  model decided after the test.
- [x] **Solved** (2026-12-10) Q3: test the night reflection in the small demo.
- [x] **Solved** (2026-12-10) Q4: measure first.
- [ ] Build the measuring test in the prototype — **only when the owner says so**.
- [ ] Choose the model for Chapter 1 (Haiku ≈ $0.35 or Sonnet ≈ $7 per Chapter 1) after the test.
- [ ] Mark A11 **Final**; then change the tier rule in AI_CHARACTERS.md §2.

## [A05 — Memory storage](analysis/A05-memory-storage.md)
- [ ] Q1 Option 3, or option 4 (delete unimportant memories once fully faded)?
- [ ] Q1b If option 4: do small and ordinary memories count as "not important"? Use the softer version?
- [ ] Q2 Can a faded memory come back? How (reminders, places, conversations)?
- [ ] Q3 Calculate fading only when needed (counting nights), instead of a nightly loop?
- [ ] Q4 Background characters store fewer kinds of memory?
- [ ] Q5 Merge small, long-faded memories into summaries at the end of a chapter?

## [A06 — Town size and walking](analysis/A06-town-size-and-walking.md)
- [x] **Solved** Size (see A06 §8).
- [x] **Solved** Walls: a walled core, plus a market area.
- [x] **Solved** One 4 km × 4 km map for Chapter 1.
- [ ] Q2 Which walking option: A, B, C or D? (to be discussed in detail later)
- [ ] Q5 Which necessary parts of the random map (§3.4) are accepted?
