# To-do: questions not decided yet

The owner's list of open questions from the analysis reports. Updated: **2027-01-03**.

- `[ ]` = still open. `[x] **Solved**` = decided (with the date and the answer).
- When a question is decided, it is marked here **and** recorded in its report.
- The open questions in the plan documents (PLAN.md, AI_CHARACTERS.md, …) are listed at the end of each
  document; they are not copied here, except for the battle system (new idea 4).

## Most urgent
1. **A20 (jobs, works, skills)** now blocks the most: it replaces A10's experience system. A08 becomes Final
   only after A10/A20, and A09 Q9 (experience) now uses **work experience** instead of fields.
2. **A11 test**: measure AI spill in the small demo, but **no code** until the open questions below are checked.

---

## New ideas to analyse (owner, 2026-12-10)
Each idea will get its own analysis report (Draft) when the owner asks.

### 1. Desire / satisfaction system
- [x] **Solved** (2026-12-10): report opened: [A12](analysis/A12-desire-and-daily-needs.md) (Draft). It also
  covers **daily needs** (eat, drink, sleep: skip by chance, forced when very low).
- [ ] Answer A12's questions (§8):
  - [x] **Solved** (2026-12-10) Q1: D3, one number with reasons. (The name: "Satisfaction" for now.)
  - [x] **Solved** (2026-12-10) Q2: what raises and lowers it: yes
  - [x] **Solved** (2026-12-12) Q3a fading: **R2, a resting value** (owner). Ordinary people have **work
    intents** by a **high chance** (Normal 80%, Content 85%, Diligent 95%, Lazy 50%, Ambitious / Greedy 0%); a
    good work day is a step of **+4** × strength; the next work intent by a daily chance (40%, Diligent 60%,
    Lazy 25%); ~35 of 50 pursue intents (A12 §3.5.3)
  - [ ] Q3b the rest of fading: the fun bonus (up to +10), recovery (+1 a day back up; **advised** 2026-12-12
    after the bad-circle test, A12 §3.5.4: without recovery a big failure leaves people stuck low; the resting
    value is still needed: without it ~1 in 3 reach Breaking by day 60), the sizes of "worse at work" from Stress
    (A13 §4.4; the test used good work days 75% / 65% / 50% / 35%), a **new-intent bonus**
    (owner's idea: a new plan is exciting; +10 to +20 × strength?), rename the band 25–49, the trait table
    (Lazy slower: owner; ×0.6?)
    **60-day test of the current rules (2026-12-13): [A16](analysis/A16-satisfaction-60-days.md)** (with a chart
    page). ~40 of 50 pursue intents; 6.5 intents each, 61% achieved, 26% failed. **63% of Ambitious people reach
    Breaking**; Content people very happy (avg 62); recovery halves breakdowns. **Version B, no resting value**
    (2026-12-13): half the town Desperate by day 60, 24 of 50 reach Breaking. Answer A16's questions (§8)
  - [x] **Solved** (2026-12-10) Q4: bands, risky choices, coping actions accepted (Stress: now in A13)
  - [ ] Q5 a new aim below 40: a chance that grows each day without an aim (owner); +10% a day, Lazy +5%,
    Diligent +15%? Only intents are replaced; the life goal stays (§3.9)
  - [x] **Solved** (2026-12-10) Q6: acting against one's values, lies and pretending all raise the one Stress degree
  - [ ] Q7 daily needs: one per need, one degree, or both? Add Tired?
  - [ ] Q8 skip chances; does skipping lower satisfaction?
  - [ ] Q9 the priority order
  - [ ] Q10 the player: same needs? Satisfaction?
  - [ ] Q11 animals use the same needs later?
  - [ ] Q13 life goal and intents (§3.9, the owner's design 2026-12-10: life goal single, few people have one (mostly Ambitious, Q17);
    intents for everyone, several, reasonable, middle term): check the details (how many intents, 3–20 days,
    milestones, losing or gaining Ambitious, progress pays out in parts; the player's life goal?)
  - [x] Q12 the Stress details: **moved to A13** (see the stress system below)
  - [ ] Q14 Tiredness from actions (§4.5, the owner's rule 2026-12-11: each action raises the exhaust degree, by
    how hard it is): check the amounts per action and the trait changes; one number (Tiredness = stamina) or
    two (a short-term stamina plus Tiredness)?
  - [ ] Q15 how long actions take (§4.6, the owner's rule 2026-12-11: each action takes time, by the action):
    check the lengths; can long actions be interrupted and keep part of the result; Quick / Tired / Exhausted
    change the speed?
  - [x] **Solved** (2026-12-12) **The rule for both systems** (owner): desire and Satisfaction drive long-term
    aims (dream, ideal world, better self); daily needs are body-and-mind needs that only compete for time and
    never create Satisfaction (A12 §1)
  - [x] **Solved** (2026-12-11) Q16 a Joy degree? **No**; instead a **fourth need, Fun** (owner)
  - [ ] Q16b Fun details (§4.7): Boredom 0–100 (Restless / Bored / Fed up), how fast it rises, the fun actions
    (new: `gamble`, `dance`, `play`), traits; Fed up = risky choices, not forced; still want R3 (Q3)?
  - [x] **Solved** (2026-12-12) Q17a: life goals have **three kinds**: dream, ideal world, better self (owner)
  - [x] **Solved** (2026-12-12) Q17b who has a life goal: **few people**; most live a normal life with little
    happiness; **Ambitious** has a high chance (owner)
  - [ ] Q17c check the numbers (A12 §3.9.2): ordinary 5%, Ambitious 80%, strong value +15%, a flaw he hates +10%,
    Content / Lazy ×0.3; examples of the three kinds (§3.9.1)
  - [x] **Solved** (2026-12-12) turning points (big events) have a **high chance** to give a life goal (owner).
    Check the numbers: lost or saved 60%, took part 40%, saw it 20%, only heard 0
    Traits do **not** change these chances: a shock can turn even a Lazy man Diligent (owner, 2026-12-12)
  - [x] **Solved** (2026-12-12) **Revenge** on a person, group or country is a fourth kind of life goal, or just an
    intent, by the **shock degree** (owner)
  - [ ] Check the revenge details (A12 §3.9.3): small / serious / huge shock; how close (self and family full,
    friend one step less); target sets the length; Vengeful lasts longer; Kind or Fair may forgive
  - [x] **Solved** (2026-12-12) a life goal is **hard to remove or change**, even after many failures (owner).
    It ends only when achieved, impossible, or given up (at Breaking, or a new turning point at 15% / 10% / 5%);
    losing Ambitious: 10% a week; a revenge life goal is rarely forgiven (accepted, A12 §3.9.4)
  - [x] **Solved** (2026-12-12) Q18a: **age** changes Ambitious / Content: old people more Content and less
    Ambitious, young people the opposite (owner)
  - [x] **Solved** (2026-12-12) Q18b: the numbers are OK; events count more than age (owner)
  - [x] **Solved** (2026-12-12) Q19a: **Content people rarely make a difficult intent**; they always make a
    possible one (owner)
  - [ ] Q19b how the rules make an intent (A12 §3.7.1): templates, weights, difficulty (Easy / Normal / Hard /
    Very hard), the trait table (Content: Easy 55%, Normal 43%, Hard 2%), harder intents pay more?
    The chance of success: gap ratio → base chance, obstacles, perception, trait bias (A12 §3.7.1)
  - [x] **Solved** (2026-12-12) rule-run characters make intents **without AI**; **a rare AI call** writes a life
    goal at a turning point, a few times a chapter (owner)
- [ ] **Daily life without a routine** (owner, 2026-12-13): work, eat, sleep, rest and fun come from intents and
  needs, not from a timetable. **Test: [A17](analysis/A17-life-without-routine.md)** (with a chart page). People
  with a work intent still work 26 of 30 days, about 7 hours, all starting at dawn; people without one work
  1.6 hours a day, only for money. Answer A17's questions (§7): drop the habit timetable (A12 §4.4)? tie the work
  intent to having a job? personal wake times, morning hunger, a night pull to sleep, a holy day as a rest day?
  - [x] **Solved** (2026-12-13) why no-habit people work little: only money for food pulls them, and it stops at
    2 days of food money (the beggar / day-labourer model, A17 §5.1). **Owner's rule:** normal people think about
    **5 days** of necessities (food, money, tools, materials); **"Save for a rainy day"** makes it bigger,
    **Improvident** smaller (keeps the beggar type) (A17 §5.2)
  - [x] **Solved** (2026-12-13) A17 Q8: margins **Improvident 1 / Normal 5 / Thrifty 10 days**; trait chances
    10% each; the name **Thrifty** (owner)
  - [x] **Solved** (2026-12-13) A17 Q9: tools, materials, family, rent, taxes count as daily costs; ITEMS.md balances
    them so normal people must work 6–8 hours; calculated **only by rules, no AI** (A17 §5.3) (owner)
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

### 1b. The stress system
- [x] **Solved** (2026-12-10): its own report: [A13](analysis/A13-stress-system.md) (Draft), moved out of A12.
- Already decided (owner, 2026-12-10): a hidden **Stress degree** plus a visible **Stress emotion**; lies,
  pretending and acting against one's nature raise the one degree (no strain per mask); work adds a little
  (+0.5 a work day; hard ×2; Diligent ×0.5; Lazy ×1.5; liked work ×0.5); sleep and sickness or wounds count;
  being reminded of a forgotten lie (+1 / +2; chance to remember 60% / 25% / 90%).
- [ ] Answer A13's questions (§7):
  - [ ] Q1 what raises it: low Satisfaction, bad needs, acting against one's nature, lies, pretending, sickness
    and wounds (Maimed +10)
  - [ ] Q2 what lowers it: sleep −1 / −0.5, fading −0.5 a day; `relax`, `pray`, kind words, confessing
  - [ ] Q3 degree to emotion: ranges and nightly chances (10% / 25% / 50%)
  - [ ] Q4 the effects of Strained, Stressed, Breaking
  - [ ] Q5 Insanity: 90+ for 10 days, 5% a night; what an insane character does
  - [ ] Q6 the player has Stress too?
  - [ ] Q7 when Final: into TRAITS.md and PLAN.md, or its own plan document?
  - [ ] Q8 the starving example (§4.7): needs counted per game day? Level 2 hunger gives Stress? Hunger makes
    sleep short? (Death by hunger → the body health system, 1c)

### 1c. Body health system (owner, 2026-12-10)
- [ ] Open an analysis report for it.
- **Why:** the starving example in [A13 §4.7](analysis/A13-stress-system.md) showed that we have **no rules** for
  health: when hunger, illness or wounds make a character **ill or kill him**, and which comes first, madness or
  death.
- **To design:**
  - [ ] **Health itself:** one health number, or health per body part, or only health traits?
  - [ ] **Wounds:** light, serious, crippling, deadly ([WARFARE.md §4](WARFARE.md)); how they heal, get worse
    (infection) or become lasting traits (Wounded, Maimed, Scarred)
  - [ ] **Illness:** catching it (Cold + Hungry, plague), getting better or worse, spreading to others
  - [ ] **Needs and health:** how long at Starving, Parched, Freezing, Exhausted before illness or death
    (TRAITS.md §2.4 says only "can cause illness or death")
  - [ ] **Healing:** `rest` / `sleep`, `treat` ([ACTIONS.md](ACTIONS.md)), healers, barber-surgeons, wise
    women, monks ([A10](analysis/A10-jobs.md)), herbs and remedies ([ITEMS.md](ITEMS.md))
  - [ ] **Age:** health falls with age; old age as a cause of death ([PLAN.md §4.2, §6.1](PLAN.md))
  - [ ] **Death:** the chance of death, and for the player: **game over** ([PLAN.md §4.2](PLAN.md))
  - [ ] **Health traits:** Wounded, Maimed, Scarred, Ill, Strong, Sickly ([TRAITS.md §3](TRAITS.md), candidates)
- **Links to check:** Stress from sickness and wounds ([A13 §4.1](analysis/A13-stress-system.md)); pain makes
  sleep short; outcome spill from being maimed ([A09 §4.11](analysis/A09-opinion-system.md)); animals' health
  ([ITEMS.md](ITEMS.md): "animals have health instead of durability").

### 1d. Romance system (owner, 2026-12-11)
- [x] **Solved** (2026-12-11): report opened: [A14](analysis/A14-romance-system.md) (Draft).
- [ ] Answer A14's questions (§7):
  - [x] **Solved** (2026-12-11) Q1: L2, attraction + affection
  - [x] **Solved** (2026-12-11) Q2: preference set at creation; the owner decides it for important AI characters;
    random (based on other attributes) for others
  - [x] **Solved** (2026-12-11) Q3: sources = spark (−5 to +5), looks, shared values, standing and wealth, the
    hidden desire; all through perception (A14 §4.2). Sizes still to check
  - [ ] Q4 the stages and their numbers (30 / 50 / 80)
  - [ ] Q5 intent chances: "win her heart" 5% a night, "marry her" 3%; values and traits
  - [ ] Q6 rejection: its costs, and what happens next by traits
  - [ ] Q7 marriage: who consents; a wedding in Chapter 1? Eloping?
  - [ ] Q8 rivals and secret romance
  - [ ] Q9 the player: no hidden attraction numbers; AI characters may court the player
  - [ ] Q10 move `propose_marriage` to Chapter 1?
  - [ ] Q11 a "loves beauty" trait, and its name (Beauty-lover?)
  - [ ] Q12 the hidden desire: ~~who has it~~ (by age, owner 2026-12-11); size (+40 / −20?), qualities, the
    realisation moment
  - [ ] Q13 deeds work through perception; attraction has no fading of its own?
  - [ ] Q14 a new trait pair (owner, 2026-12-11): loves many / loves one. Names (Amorous / Devoted?) and effects
    (A14 §4.13)
- **The owner's idea:** a system for love and romance. Intents like **"win someone's heart"** and **"want to
  marry her"** come out of this system (they are intents, not a life goal: [A12 §3.9](analysis/A12-desire-and-daily-needs.md)).
- **To design:**
  - [ ] **Attraction:** how love starts: looks (Comely), traits, shared time, kindness, gifts; the **love**
    aspect of opinions ([A09](analysis/A09-opinion-system.md))
  - [ ] **From love to intents:** when a love opinion is high enough, the chance to form "win her heart", then
    "marry her" (steps, each a middle-term intent)
  - [ ] **Courting:** the actions (`invite`, gifts, talk, …) and how the other person answers; love that is
    **not returned**
  - [ ] **Rivals and Jealousy** (e.g. Corin and Brann both want Lise, A09 §4.6.1)
  - [ ] **Marriage:** who must agree (family, lord), status and wealth, weddings; ambitious marriages for power
  - [ ] **Values:** characters who value love or family highly form such intents more often and gain more
    satisfaction from them
  - [ ] **Secret and dangerous romance** (PLAN.md §6.3: lover, soulmate), and what happens after marriage
    (family, children)
  - [ ] **The player:** can the player court and marry? How do AI characters court the player?
- **Links to check:** relationships in [PLAN.md §6.3](PLAN.md); "propose marriage" as an important AI decision
  ([AI_CHARACTERS.md §4](AI_CHARACTERS.md)); Satisfaction and intents ([A12](analysis/A12-desire-and-daily-needs.md));
  Stress from love that is not returned ([A13](analysis/A13-stress-system.md)).

### 1e. Intimacy: sex actions, the prostitute job, and a trait pair (owner, 2026-12-11)
- [x] **Solved** (2026-12-11): report opened: [A15](analysis/A15-intimacy.md) (Draft). The game is **18+** (owner).
  It also covers the owner's story case: a **female player** with a goddess's looks bargains with the enemy
  general for **mercy to the citizens**.
- [ ] Answer A15's questions (§7):
  - [x] **Solved** (2026-12-11) Q1: text only, a few frank words (no pictures)
  - [x] **Solved** (2026-12-11) Q2: sexual content only for characters 18+; the player is asked at creation
    (the rule covers all characters)
  - [x] **Solved** (2026-12-11) Q3: the actions, plus `make_love` and `fondle`; **no `lie_with`**: `make_love`
    is the one action for sex, with or without love
  - [x] **Solved** (2026-12-11) Q4 sexual violence: needed by the story, but never described: only a short report
    in words; never a player action; adults only; consequences played
  - [x] **Solved** (2026-12-11) Q5: Lustful / Chaste OK
  - [x] **Solved** (2026-12-11) Q6: prostitute: shady trades in Chapter 1 (her own house); formal job with a club
    or brothel in a big city later; faith and law: not a good job; **faith and law modelled on the Christian
    Middle Ages of Western Europe**
  - [x] **Solved** (2026-12-11) Q7: looks → the player character creation module (idea 1f)
  - [x] **Solved** (2026-12-11) Q8: hidden desire by age: 16–30 60%, 30–40 30%, 40–50 10%, over 50 none
  - [x] **Solved** (2026-12-11) Q8b: "mercy" depends on the story: go home, no sack, or spare all lives after a
    bloody siege
  - [x] **Solved** (2026-12-11) Q9: effects accepted
  - [x] **Solved** (2026-12-11) Q10: Claude writes the scenes: the manner, feelings and reactions; no anatomy,
    no step-by-step detail
  - [ ] Q11 joy from `make_love` (§4.2.2, the owner's rule 2026-12-11): the Joyful emotion plus a small Stress
    drop? The amounts by situation?
  - [ ] Q12 the **Horny** need (§4.5.1, the owner's decision 2026-12-11: a fifth daily need; young, male and
    Lustful need it more): the name (Horny or Lust), levels, how fast it rises, the new action `relieve_self`
    (masturbation, never shown), the faith calls it a sin, off for a player who said no to sexual content?
    **Keep it small** (owner, 2026-12-11): an ordinary young man about once every 2 days; check the lower
    speeds, the skip chances, and fewer sex-related events
- [ ] **⚠ IMPORTANT, when we build the game:** add the intimacy writing rule to the **AI prompt** (the box in
  [A15 §3.1](analysis/A15-intimacy.md))

### 1f. Player character creation (owner, 2026-12-11)
- [ ] Open an analysis report for it (the owner will design this module).
- **The owner's rules so far:**
  1. A **total number of points** to spend on attributes. Putting **looks** (or anything) at the **top** leaves
     less for the others.
  2. **The total is random**, so a player might sometimes get a character with **all attributes at the top**.
  3. But the heart of the game is the **story** built from the player's choices and other characters'
     reactions: an all-top character may **not** have a great, touching story, and is **not always welcome** to
     other characters (e.g. Jealous, Envious, suspicious).
  4. There are **hidden attributes**, not shown to the player.
  5. **Chosen One** (A20 Q13, 2027-01-01): only if the random total lands at the very top or the very bottom can
     the player get the trait Chosen One.
  6. **The total is rolled once, evenly** (owner, 2027-01-01), from 0 to a maximum **not yet decided** (90 was an
     example). Chosen One aims at **1 in 100 players overall**: bands = the top and bottom **2.5%** of the range,
     **20%** chance inside (owner).
- **Also to decide here:** age at start (16+; sex-related content only if 18+ and chosen, A15), man or woman,
  starting position (STORY.md §2), looks (a top level such as **Beautiful**, A15 §4.5), traits, the attraction
  preference and hidden desire (A14).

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
    it again. Now in [A13](analysis/A13-stress-system.md).
  - [ ] Which traits make pretending easier or harder? (Deceitful, Schemer: easier; Honest: harder.)
  - [ ] How can the discomfort be lowered? (e.g. being alone, telling the truth to a trusted friend,
    `hear_confession`, `pray`, drinking)
  - [ ] What bad effects? (e.g. the true feeling **slips out**, Stress, a breakdown)
  - [ ] When he "won't pretend anymore": for a while, towards one person, or for good?

### 4. Design the battle system
- [ ] Continue the battle design in [WARFARE.md](WARFARE.md) (status: in progress). An analysis report where
  options need comparing.
- [x] **Solved** (2027-01-02): report opened: [A22 — Battle and fighting](analysis/A22-battle-and-fighting.md)
  (Draft). The battle parts of A20 Q14 and the open questions below moved there (owner).
- **A22 decided so far** (moved from A20 Q14):
  - [x] **Solved** (2027-01-02) **in-battle trauma responses** (Fight, Flight, Freeze, Fawn): Stiffness
    50% for the inexperienced (crying = Afraid level 3); Dissociation (flight, reflex fight, surrender); both in the
    **Event state** group; chances by experience and traits, ways out, rout spreading, after-effects (owner)
  - [x] **Solved** (2027-01-02) Sad level 3 also shows crying (grief, after the battle); the player always
    gets a chance (at least 20%) to break free, rewarded as holding (Hero of a battle); builds a hero at creation;
    no Legend / Real setting (owner accepted)
  - [x] **Solved** (2027-01-02) a **strategy skill** (modern PCCC / iCOVER) to recover others from
    Stiffness or Dissociation; untrained yelling, shaking, comforting: low chance to recover, very high chance of
    worse; the steps are **separate actions** (`examine`, `promise`…) used by other works too (owner)
  - [x] **Solved** (2027-01-02) name **Steadying the Shaken**; it **creates a plan** for the steps (pause
    and resume, slip into habit); new actions `examine`, `hold`, `promise`, `yell`, `shake`; questions as talk
    options (owner)
  - [x] **Solved** (2027-01-02) two types of strategy (a better choice, a plan; A19 §4.4.1); Steadying
    the Shaken: **`examine` first** (wounded or Stiff?), then **five steps**; each finished step raises the chance to
    recover, **at most 60%** (owner)
  - [x] **Solved** (2027-01-02) **every step rolls once** with the chance built so far (owner)
  - [x] **Solved** (2027-01-02) 60% is the top for the **whole try**, even with trust: +4.5% per step done
    well; "give your word" +9% with trust or an equal or higher rank (52% / 62% for a perfect try) (owner)
  - [x] **Solved** (2027-01-02) the rest of the skill's numbers (clumsy +1.5%, done well 50% + exp × 0.5,
    under fire ×0.75, untrained 10 / 60 / 30, two tries, then away from the fight) (owner)
  - [x] **Solved** (2027-01-02) **without the skill**: the step actions are open but shown only by chance
    (ACTIONS §2.4); any correct step still gives a chance to recover (half: +2.25%); doing them may teach the skill
    (owner)
- **A22 still open** ([A22 §6](analysis/A22-battle-and-fighting.md)):
  - [ ] Q1 Rest Behind the Line (the advanced strategy): use it (after-fight roll ×0.7, recovery ×2)?
  - [ ] Q2 the break paths (Craven, Cold, violence-hater, rage) and a name for the violence-hater
  - [ ] Q3 the leader's speech `rally`
  - [ ] Q4 Dissociation's chance: 15%?
  - [ ] Q5 who knows Steadying the Shaken in Chapter 1 (a few; opened by Fighting or Healing, or taught)
  - [ ] Q6 the fighting questions below (A22 §4.6)
- [x] **Solved** (2027-01-03): report opened: [A23 — 2.5D or a 3D engine](analysis/A23-2-5d-or-3d.md) (Draft): the
  owner wants fighters to **show** parry, dodge and combat positioning. Proposal: **B**, a 3D engine with a fixed,
  angled camera; rules decide, animation shows; a performance test (400 animated soldiers) first.
  - [ ] A23 Q1 which option: A 2.5D sprites, B 3D fixed camera, C 3D free camera?
  - [ ] A23 Q2 the camera: zoom only, or can the player turn it?
  - [ ] A23 Q3 art style: stylized low-poly or more realistic?
  - [ ] A23 Q4 the player's fights: commands and stances by the rules, or timing on top?
  - [ ] A23 Q5 the performance test before the art?
  - [ ] A23 Q6 the D6 battle prototype: pure 2D, or simple 3D?
- **Already decided** ([WARFARE.md §1](WARFARE.md)):
  - battles run in real time, on the same map;
  - a 2D prototype, 2.5D in the final game;
  - the player is always one person;
  - melee and ranged attacks;
  - Chapter 1 ends with about 300–400 men in total.
- **Open questions** ([WARFARE.md §8](WARFARE.md); analysed in [A22 §4.6](analysis/A22-battle-and-fighting.md)):
  - [ ] Q1 Controls in battle: mouse, keyboard, or both?
  - [ ] Q2 How deadly for the player? (~~knocked down or killed~~: decided, WARFARE decision 13) How often a hit kills?
  - [ ] Q3 How detailed is melee: facing, formations, blocking and dodging, or simpler?
  - [ ] Q4 Equipment, machines and items in the Chapter 1 battle? Horses?
  - [ ] Q5 Pause or slow time in battle?
  - [ ] Q6 How long is the final battle in real minutes?
  - [ ] Q7 Where is the final battle, and what are the two sides' forces?
  - [ ] Q8 Can the player change role during a battle?
  - [ ] Q9 Duels between named characters: same system or a special one?
  - [ ] Q10 Civilian roles: real-time actions, short choice events, or both?
  - [ ] Q11 Fatigue: how running, fighting and heavy armour tire soldiers (WARFARE §4.4, TBD)
- **Links to check:**
  - ~~morale~~: **Stress replaces morale** (owner, 2026-12-18, WARFARE.md decision 11); still to check: the A09
    outcome spill (for example, being maimed in battle);
  - battle effects grouped for AI spill ([A11 §4.4](analysis/A11-ai-spill-cost.md));
  - soldiers' **works** and **skills** ([A20](analysis/A20-jobs-works-skills.md); A10's fields are removed).

### 5. Trade and prices (owner, 2026-12-13)
- [x] **Solved** (2026-12-13): report opened: [A18](analysis/A18-trade-and-prices.md) (Draft). **The owner's idea:**
  a character knows a price from his **memory** of his last deal ("2 loaves from the baker for 1 bronze, 3 days
  ago"); when he learns that a price changed, his **mood** changes, by how much it matters to him
- [ ] Answer A18's questions (§12):
  - [x] **Solved** (2026-12-13) Q1 two prices: yes, the **true price** (the world) and the **known price** (his
    memory), as proposed in A18 §3 (owner)
  - [x] **Solved** (2026-12-13) part of Q2: **no fixed base value**; an **initial value per chapter**; the reference
    price is **announced** by an administrative officer or a guild; Chapter 1 has neither and uses the price
    announced by the guilds of the provincial capital ("Weldly" is only an example name, not formal) (owner,
    A18 §4.1)
  - [ ] Q2 the rest: the seller's price = the announced price × supply, demand, local story, distance, his traits;
    at most 25% a day except big events?
  - [x] **Solved** (2026-12-13) Q2a: the market opens every **7 days** at the start; the interval is dynamic: the
    **mayor** changes it (Chapter 1), the **officer and the guilds** later (several markets by kind of trade); big
    events can make them change it; the announcement reaches the town as **news on market day**; in Chapter 1 it
    changes **only by the story** (owner, A18 §4.3)
  - [x] **Solved** (2026-12-14) Q2b: proposals accepted (a shorter interval brings
    news sooner; a closed market in the siege; Angry at the mayor), **except**: households buy daily goods from the
    **producer** on any day (bread from the baker, coal from the collier), no need to stock for one interval
    (owner, A18 §4.3). A seller's stock is **his own choice**, not a rule (owner, 2026-12-14)
  - [x] **Solved** (2026-12-13) part of Q3: **not everyone knows the initial value**. Only related people know it
    (for cotton: the tailor, the cotton grower or landlord of the field, the guild, the administrative office);
    others learn it by asking, reading, seeing, hearing or trading (owner, A18 §5.4)
  - [ ] Q3 the rest: one price note per item per seller; only for things he buys often or wants; the last
    announced price if he has no note?
  - [ ] Q3a who knows a price at the start: starting notes only for his job, daily life, land or office; "related"
    from each item's list of jobs and places; Appraising gives a rough guess (±30%); reading needs literacy?
  - [ ] Q4 the **bite**: price change × the item's share of his daily cost, plus his money situation; the levels?
  - [ ] Q5 which emotion: Angry (blames the seller), Afraid (nobody to blame), Joyful (a price falls)?
  - [ ] Q6 traits: Greedy / Thrifty ×1.5, Improvident less worry, Paranoid blames more?
  - [ ] Q7 a **market panic** by rules (rumour → fear → hoarding → higher prices)? With a limit?
  - [ ] Q8 the deal: tolerance 10% (Greedy / Thrifty 5%, Improvident / Generous 20%); one haggling roll?
  - [ ] Q9 credit, debt and cheating: in the Chapter 1 demo, or later?
  - [ ] Q10 coins: prices stored in bronze; 1 gold = 10 silver = 100 bronze?


### 6. The skill system (owner, 2026-12-14)
- [x] **Solved** (2026-12-14): report opened: [A19](analysis/A19-skill-system.md) (Draft). **The owner's idea:**
  every type of work has its own skills, learned by doing the work, from another character or from a book; some
  skills need another skill; three kinds: **know-how** (to create), **strategy** (a better way to decide), **perk**
  (like a trait). Example: *"stock until the next market day"* is a common Trade strategy
- [x] **Solved** (2026-12-16): **a skill is not limited to one work**: it can be learned from several works and used
  in any work where it fits (owner, A19 §3)
- [ ] Answer A19's questions (§6):
  - [x] **Solved** (2026-12-14) Q1 names: A10's fields and numbered skills are **removed** (the job re-design,
    [A20](analysis/A20-jobs-works-skills.md)). **Skill** means only the learned thing in A19; how practised he is,
    is **work experience** (owner)
  - [x] **Solved** (2026-12-16) part of Q2: three kinds: **craft-like** (know-how), **bonus-like** (perk), **a new
    strategy** (a new plan); skill experience works for each (owner, A19 §4.9)
  - [ ] Q2 the rest: without know-how, a rough copy or nothing?
  - [ ] Q3 the plain habit without a strategy: buy all he can pay, or the same as last time?
  - [ ] Q4 learning chances: common 1/30 per working day, rare 1/300; teaching 1/3 and 1/10?
  - [ ] Q5 learning by seeing, for common skills only?
  - [ ] Q6 guild secrets: some rare skills taught only inside a guild?
  - [ ] Q7 skills never forgotten, proficiency numbers fade?
  - [ ] Q8 perks vs lifestyle traits (Blacksmith, Hunter)?
  - [ ] Q9 size for Chapter 1: about 60–100 skills?
  - [ ] Q10 skill experience numbers (A19 §4.9): 0–100, +1 per use; know-how success 40% + exp × 0.5; perk extra
    Tiredness +50% → 0 at 60; strategy chosen 20% → 90%, success +2, failure −1?


### 7. Jobs, works and skills: the job system re-designed (owner, 2026-12-14)
- [x] **Solved** (2026-12-14): report opened: [A20](analysis/A20-jobs-works-skills.md) (Draft). **The owner's 12
  rules:** a **job** is a name people recognize, not a limit; a **work** is a set of actions (patrol is no longer an
  action) with **work experience**; past a threshold, a chance to learn **skills** (A19); characters can create new
  jobs and works, real once others know them; A10's experience system is removed, its job list kept
- [ ] Answer A20's questions (§6):
  - [x] **Solved** (2026-12-16) Q1: yes, **job**, **work** and **skill** have one meaning each (A20 §2) (owner)
  - [x] **Solved** (2026-12-16) Q2: **both, by kind**: know-how (lyre: fewer failures, better quality; a harp needs
    lyre experience), perk (Hawk Eye: extra Tiredness at first, falling to nothing), strategy (doubted at first,
    chosen more often after successes); enough experience may teach an advanced skill (owner, A19 §4.9)
  - [x] **Solved** (2026-12-16) Q3: **broad works**, a few per job, many recipes inside (*Craft wood*) (owner)
  - [x] **Solved** (2026-12-16/17) Q4: work **levels 0–100** with points under them; 1 point per 10 game minutes ×
    the work's rate, added at the end of a stretch of work; default pace 20 / 50 / 80 after 2 / 8 / 20 years
    (about 300 working days a year), each level from one curve; no shared levels, each skill sets its own level;
    fading after one unused year, drains the level's points in half a year, never a whole level; about 20 game
    years; story events speed up the player; Chapter 1: about 2 skills each (Quick Learner / Slow Learner, Lazy);
    exact numbers only with **Chosen One** (owner, A20 §4.2)
  - [x] **Solved** (2026-12-16) Q5: **every rank is a post** given by a superior (AI-played) or another authority,
    who judges by what he knows; knowing which posts he can give is a skill (a default skill for the mayor);
    **a job is only a name** for recognition; both **can be faked**; *master carpenter* is a job name in the
    default list: he can claim it, others believe it or not (owner, 2026-12-17, A20 §4.3)
  - [x] **Solved** (2026-12-16/17) Q6: everyone knows **common jobs** (the default list), only a related background
    knows **special jobs**; recognized by seeing what he made or watching him work (it depends on the watcher's
    related traits and own experience in that work, 2026-12-17); job knowledge never fades,
    guesses fade as usual (owner, A20 §4.4)
  - [x] **Solved** (2026-12-16/17) Q7: the player or an AI-played character (**not** rule-run ones) can make a new title or post, real for those who accept it, official
    when power accepts it; he must persuade people; a new **job name** spreads **person by person** only (option D),
    no switch to common knowledge, not even at the next chapter (owner, A20 §4.6)
  - [x] **Solved** (2026-12-17) part of Q8: a hard moment survived **without breaking** gives a **related trait**,
    with a high chance to pass the next related hard moment; it **also gives related work experience** (a survivor
    must learn something) (owner, A20 §4.2)
  - [x] **Solved** (2026-12-31) Q8 the rest: jump by size (~1 week / 1 month / 3 months of work); one trait per
    kind; Blooded → Battle-hardened → Veteran (×0.8 / 0.6 / 0.4); Battle-scarred if he breaks; starting traits from
    background (owner)
  - [x] **Solved** (2026-12-31) part of Q9: option **(a)**: lifestyle traits are **replaced** by job name, work
    experience and skills (mostly perks); Mystic becomes a personality trait (proposal) (owner)
  - [x] **Solved** (2026-12-31) Q9 the rest: no game title; **self-recognition**: memories of praise and great work
    checked against the **master definition** (knowledge system) give a **job-name trait** (*Master smith*), no
    bonus but confidence; **Proud** passes more easily (owner, A20 §4.4a)
  - [x] **Solved** (2026-12-31) Q10 part: **option D**: Trading = common work everyone knows; Bargaining and
    Appraising = perk skills with their own skill experience; selling gains more than buying; bigger deals more;
    both have an advanced version (owner)
  - [x] **Solved** (2026-12-31) Q10: unlock at Trading level 5; experience per deal: selling ×1, buying ×0.5;
    deal size ×1 / ×2 / ×3 (owner)
  - [ ] Q10 later: the details of the advanced Bargaining and Appraising (proposals saved: *Master Bargainer*,
    *Connoisseur*, need 60)
  - [x] **Solved** (2026-12-31) Q11 part: the **social actions** get a work of their own, like *Schmoozing* (owner)
  - [x] **Solved** (2026-12-31) Q11 part: **Socializing** (friendly and hard social actions, incl. threaten,
    blackmail, insult, provoke); common work like Trading; Shy: more Stress, worse results, pushed to change (lose
    Shy, gain a negative trait); skills Silver Tongue, Good Listener, Pleasant Company (owner)
  - [x] **Solved** (2026-12-31) Q11 part: the negative trait **depends on the person**, all by chance (Kind: high
    chance to lose Kind, lower to gain Cold); **some traits can't be together** (Kind & Cold, Kind & Bitter) (owner)
  - [x] **Solved** (2026-12-31) Q11 part: the push to change **by action**: each Socializing action gives a Shy
    person Stress +1 / +2 / +3, Company +0.2, and at Stress 60+ another value −0.2; Taciturn gets no Stress and
    stays (owner)
  - [x] **Solved** (2026-12-31) Q11 part: the chances table (Kind → lose Kind 60%…) and the clash list ("Can't be
    with" column in TRAITS) (owner accepted)
  - [x] **Solved** (2027-01-01) Q11 part: **Dissociative Identity**: all seven proposals (own trait sets, shared
    body and skills; birth or a 5% split at extreme hurt; switching by Stress and stimulus; memories tagged by
    personality; confused perception; AI-played first; tone); the **player** can have it too (owner)
  - [x] **Solved** (2027-01-01) Q11 the rest: the list of works (Soldiering, Crafts, Land, Trade, Social, Care,
    Office, Shadow, Faith); Fighting = one work plus weapon know-how skills (option C) (owner). **Q11 decided**
  - [x] **Solved** (2027-01-01) Q12 part: at the jump the **player** goes on building his character with options,
    like the character creation, limited by what he experienced in Chapter 1; **Chapter 2 starts 1 year after
    Chapter 1** (owner)
  - [ ] Q12 the rest (**later, after Chapter 1 is published**, owner): the jump for rule-run and AI-played
    characters, skills and traits (proposals saved in A20 Q12)
  - [x] **Solved** (2027-01-01) Q13 part: **only the player** can have Chosen One, and only **by chance** (owner)
  - [x] **Solved** (2027-01-01) Q13 part: the chance comes **both** at character creation and, rarely, in play
    (owner)
  - [x] **Solved** (2027-01-01) Q13 part: at creation a chance only if the attribute total lands in the top or
    bottom band (first 1% inside, then corrected to 1 in 100 overall); the total is rolled once, evenly (maximum not decided); aim **1 in 100 players overall**
    (owner)
  - [x] **Solved** (2027-01-01) Q13 part: **narrow bands**: top and bottom 2.5% of the range, 20% chance inside
    (1 in 100 overall) (owner)
  - [x] **Solved** (2027-01-01) Q13 part: Chosen One has a **small story meaning** (owner)
  - [ ] Q13 **later** (an add-on, not the main part, owner 2027-01-01): what the story meaning is (proposal: a
    Mystic or priest may sense it; a few events react; no power); how the player gains it during play (maybe after
    Chapter 1 is published); can he refuse the sight, turn it on and off, or must he keep it?
  - [ ] Q13 the rest: the chance during play; does it do anything else?
  - [ ] Q14 detecting a hard moment by rules: tagged outcomes (kind, size); who lived, saw, heard it; the A09 spill
    roll decides "broken"; one hard moment per person per battle? (proposal, A20 §4.2). The tagging base is
    accepted; known event types moved to [A21](analysis/A21-default-knowledge-and-known-events.md) (owner, 2026-12-17)
    **When** it is rolled is decided in A21 Q11 (one roll per person after each fight) (owner, 2026-12-18)
  - [x] **Solved** (2027-01-01) Q14 part: most young people are changed by their first battle (real); not all become
    Craven: some Craven, some Cold, some a violence-hater (owner)
  - [x] **Solved** (2027-01-01) Q14 part: a large or turning-point break gives a **memory that never fades**, a
    **life goal** (A12), and a **period of vulnerability** (people he looks up to change him more easily; a trusted
    leader's speech can steady the militia) (owner)
  - [x] **Solved** (2027-01-01) Q14 part: life goal certain at a turning point, 60% after a large break (option b)
    (owner)
  - [x] **Solved** (2027-01-01) Q14 part: in the window the character also **seeks help himself** (owner)
  - [x] **Moved** (2027-01-02) the battle parts of Q14 (trauma responses, Steadying the Shaken, Rest Behind the
    Line, break paths, `rally`) → [A22](analysis/A22-battle-and-fighting.md), see section 4 (owner)
  - [ ] Q14 **next:** the two intents *find comfort* and *understand what happened* (owner's idea: "what happened
    to me?"), proposals saved in A20 Q14: use them?
  - [ ] Q14 the details (proposals): window 7 / 30 days; ×2 from people he looks up to
  - [x] **Solved** (2026-12-31) part of Q15: titles **depend on the job**; posts kept in memory **and** as an
    **identification document**, so he knows title from post (owner, A20 §4.4a)
  - [x] **Solved** (2026-12-31) part of Q15: **no fixed maximum**; common knowledge holds **at most 3** titles per
    job, further titles are specific knowledge (owner, A20 §4.4a)
  - [x] **Solved** (2026-12-31) part of Q15: effects follow the step: any title some confidence, the top title the
    most (owner)
  - [x] **Solved** (2026-12-31) part of Q15: he can give himself and recognize **only titles he knows** (owner)
  - [x] **Solved** (2026-12-31) part of Q15: praise counted by the **receiver's traits** (Observant expert ×2 /
    friend ×0.5; Oblivious ×1; Trusting friend ×1.5; Paranoid, Cynical friend ×0.3); **love bias**: people praise
    those they love more (lover +20, friend +10, disliked −10); some traits must **reduce** it, never remove it (owner)
  - [x] **Solved** (2026-12-31) part of Q15: other reasons to praise or run down work (opinion, false praise,
    flattery, courting, Jealous, haggling, Kind…); praise and criticism are **memories with a reason**, judged by
    the receiver's traits; a rival's criticism counts only if believed (owner, A20 §4.4a)
  - [x] **Solved** (2026-12-31) part of Q15: self-recognition is checked **at the moment** of praise, criticism
    (second-hand counts half) or a great piece, **no night check**; one title per scene at most; lost only through
    new failures or criticism; a counter per work (owner, A20 §4.4a)
  - [x] **Solved** (2026-12-31) Q15 the rest: traits that cut love bias (Fair, Observant, expert ×0.5; Honest,
    Cynical ×0.75; floor ×0.25; Trusting, Kind ×1.25); Proud one proof fewer, Humble one more; confidence = claims
    it, higher prices, failures hurt more (owner). **Q15 decided** (proofs in A21 §10)


### 8. Default knowledge and known events (owner, 2026-12-17)
- [x] **Solved** (2026-12-17): report opened: [A21](analysis/A21-default-knowledge-and-known-events.md) (Draft).
  **The owner's rules:** known event types (battle, plague, crop failure, tournament, coronation…) are default
  knowledge; a **declaration** makes people know them; the player's **music** grows more tense and grand with time
  and as more people know; believers make **plans** by traits (AI for AI-played) and gain **temporary traits** until
  they learn it ended; the player and AI-played characters can read **signs** before the declaration
- [x] **Solved** (2026-12-17) Answer A21's questions (§6); A21 is **Final** and copied into the plan documents:
  - [x] **Solved** (2026-12-17) Q1 default knowledge: **two layers** (everyone / background); world knowledge
    never fades, current state fades (owner)
  - [x] **Solved** (2026-12-17) Q2: the **14 event types** accepted (more later, owner); rare ones: everyone knows
    they exist, only a related background knows how they work (owner)
  - [x] **Solved** (2026-12-17) Q3: the **seven parts** accepted, plus an eighth, **base Stress** during events like
    battles (owner)
  - [x] **Solved** (2026-12-17) Q4: rule-run characters **can guess from strong signs** (owner, A21 §4.4)
  - [x] **Solved** (2026-12-17) Q5 plans: **templates per event type**, chosen by traits, job and family (owner)
  - [x] **Solved** (2026-12-17) Q6 temporary traits: **split**: Afraid stays **Emotion**; event-only ones like
    Battle-eager go into a new **Event state** group (owner)
  - [x] **Solved** (2026-12-17) Q7 music: a **mix**: 4 levels for big, long events (battles, siege, plague), 3 for
    small ones (owner)
  - [x] **Solved** (2026-12-17) Q8 base Stress during a battle event (the owner's rule, 2026-12-17): **everyone who knows of it** gets it (owner);
    it works as a **floor** (owner, 2026-12-17): Stress rises up to it, falls as usual but never below it, gone when
    he learns the event ended; **plus a daily rise up to a ceiling** (owner, 2026-12-17);
    floor **15**, **+1 a day**, ceiling **60** for most people (owner); some people have a **high chance
    to skip** the daily rise, **rolled each day** (owner); **veteran 50%, Brave 30%, add up, cap 70%; Craven +2 a
    day; siege** (floor 10, +1 every two days) and **plague** (floor 15 in town, lower far away) too (owner)
- [x] Answer A21 §9's questions (battle events in more detail, reopened as a Draft):
  - [x] **Solved** (2026-12-17) Q9: **Enemy invasion** (the defending side) replaces defence battle: a long event
    made of sub-events (owner)
  - [x] **Solved** (2026-12-18) Q9: the attacking side is named **Campaign** (owner)
  - [x] **Solved** (2026-12-17) Q10 part: only two sub-events, the fight and **siege**; a raid is a kind of fight
    (owner). The fight is called **defence** in an Enemy invasion, **battle** in a Campaign (owner, 2026-12-18)
  - [x] **Solved** (2026-12-18) Q10: **no sub-events**: defence and siege are event types of their own, can happen
    alone; a defence can happen many times in an invasion; the stages in §9.2 accepted; three tense events at once
    (invasion, siege, defence), each adds tension until it ends (owner)
  - [x] **Solved** (2026-12-18) Q11: hard moments rolled once per person **after each fight**, **each night** in a
    siege, **each week** in a plague; lasting traits gained at night (owner)
  - [x] **Solved** (2026-12-18) Q12: Campaign is used **in Chapter 1, on the empire's side**; names by aim accepted;
    its events are battle and siege; Stress for the attacking side is **half** of the defending side (owner)
  - [x] **Solved** (2026-12-18) Q14: the attacking side's daily rise is halved (+1 every two days); a **siege adds
    no Stress** to the attacking side (owner)
  - [x] **Solved** (2026-12-18) Q15 part: a won defence or battle **lowers** Stress by the result (huge victory,
    victory, successful defence); a **Pyrrhic victory** still **adds** Stress (owner, A21 §9.4a)
  - [x] **Solved** (2026-12-18) Q15 the rest: all §9.4a proposals accepted (−20, −10, −5, Pyrrhic +10; retreat
    +10, defeat +20, rout or walls fall +30; who feels it; floors; how the result is decided) (owner)
  - [x] **Solved** (2026-12-18): A21 §9 marked **Final**; EVENTS.md (decisions 44–48, §1.8), PLAN.md §6.11 and
    WARFARE.md (decision 9, §4.1, §4.7) updated (owner)
- [ ] Answer A21 §10's question (job definitions, opened 2026-12-31 as a Draft):
  - [ ] Q16 the proofs for a title: for a master, praised by 5 people, or by 2 who know the work, plus one excellent
    piece; lower titles ask less; other jobs use other proofs (fights won, harvests, patients saved)?
  - [x] **Solved** (2026-12-18) Q13: base Stress **adds up**; floors **enemy invasion 10, siege 15, defence 20**;
    each event's rise stops at its own ceiling (60); the total is limited only by 100 (owner)

---

- [ ] A21 §9 reopened (2026-12-17): battle events in more detail (owner: in A21, not a new report):
  - [x] **Solved** (2026-12-17) Q9: **Enemy invasion** replaces **defence battle** (the defending side): a big,
    long event made of **sub-events**, battle and siege (owner). Open: keep invasion battle (attacking side)?
  - [ ] Q10 sub-events: **only battle and siege** (owner, 2026-12-17); still open: each its own event type,
    only inside the parent; stages?
  - [ ] Q11 hard moments rolled after each fight; each night in a siege; each week in a plague?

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
  - [ ] experience (×1.0 to ×0.4): now by **work experience** ([A20](analysis/A20-jobs-works-skills.md) Q8), not fields.
- [ ] **Q10 Trait changes** (§4.11.2):
  - [ ] the lines (+10, +60, −40, −10) and the nightly chances;
  - [ ] only personality traits?
  - [ ] add a trait pair like **Open-minded / Stubborn**?

## [A10 — Jobs, fields and skills](analysis/A10-jobs.md)
- [x] **Solved** (2026-12-09) Q1: several experiences per job; fields and skills.
- [x] **Solved** (2026-12-14): **the experience system is removed** (owner, re-design in
  [A20](analysis/A20-jobs-works-skills.md)); the **job list is kept**. So **Q2, Q6, Q7, Q8 and Q9 are no longer
  needed**; Q10 (core skills) moves into A20. Q3, Q4 and Q5 (the jobs themselves) stay open.
- [x] ~~Q2 The fields: 10 job groups + People + Learning = 12? Merge Command into Soldiering?~~ (removed)
- [ ] Q3 Religious jobs for Chapter 1? A monastery near the town? The wise woman?
- [ ] Q4 Which 20–25 jobs for the Chapter 1 demo? Which are starting positions?
- [ ] Q5 Design the world's religion first (maybe a new report)? (Owner, 2026-12-11: the faith and law are
  **modelled on the Christian Middle Ages of Western Europe**, A15.)
- [x] ~~Q6 Is the skill list under each field right?~~ (removed)
- [x] ~~Q7 Growth: skill +2 / field +1 per finished piece; less for easy work; teachers ×2?~~ (removed)
- [x] ~~Q8 Working level = skill + field × 0.5; learning ×(1 + field / 100)?~~ (removed)
- [x] ~~Q9 Lifestyle trait at skill 70; unused skills fade (fields don't)?~~ (removed)
- [ ] Q10 The five core skills (PLAN.md §6.1): keep, replace, or work out from work experience? (now part of A20)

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
