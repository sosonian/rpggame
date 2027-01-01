# A22 — Battle and fighting: fear in battle, steadying the shaken, and how fights play

> **Status:** Draft
> **Date:** 2027-01-02
> **Asked by the owner:** "Do we have a separate design or analysis document for battle/fight?" Then: "Option B,
> please" (open a new report for battle and fighting, and move the battle parts of A20 Q14 into it).
> **Related plan documents:** [WARFARE.md](../WARFARE.md), [TRAITS.md](../TRAITS.md), [ACTIONS.md](../ACTIONS.md),
> [EVENTS.md §1.8](../EVENTS.md)

## 1. The question
[WARFARE.md](../WARFARE.md) holds the agreed design for war and battle, but until now there was **no analysis report**
just for fighting. The analysis was spread over A09 (outcome spill), A13 (Stress), A20 (hard moments) and A21 §9 (war
events). This report gives battle and fighting **one home**:

1. **Fear in battle:** what happens to a person **during** a fight when he sees a teammate killed (the four trauma
   responses: Fight, Flight, Freeze, Fawn). Moved from A20 Q14 (§4.1).
2. **Steadying the Shaken:** a strategy skill to bring others back from Stiffness or Dissociation. Moved from A20 Q14
   (§4.2), with its advanced strategy **Rest Behind the Line** (§4.3).
3. **After the battle:** which way a broken person changes (the break paths) and the leader's speech (`rally`).
   Moved from A20 Q14 (§4.4, §4.5).
4. **How fights play:** the open questions of [WARFARE.md §8](../WARFARE.md) (controls, melee detail, duels, pausing,
   equipment…), moved here to be analysed (§4.6).

**What stays in A20 Q14:** the general hard-moment rules for **every** kind of hard moment (not only battle): the
tags, who is touched, the break roll, the four steps; a large or turning-point break gives an **unfading memory**,
a **life goal** and a **period of vulnerability**; the character **seeks help himself** (the intents *find comfort*
and *understand what happened*).

## 2. What we already know (facts and earlier decisions)

| Where | Decided |
|---|---|
| WARFARE.md decisions 1–13 | Real time on the same map; 2D first; the player is always one person; melee and ranged; a siege can happen in Chapter 1; **Stress is morale** in Chapter 1 (no morale number); the army the player is in fights soldier by soldier; the player can be **knocked down or killed** |
| A21 §9 (Final) | The war events (Enemy invasion, Campaign, defence, battle, siege); base Stress floors; the fight results table; hard moments rolled **once per person after each fight**, each night in a siege |
| A20 Q8 | Hard moments give a related trait (**Blooded → Battle-hardened → Veteran**, break chance ×0.8 / ×0.6 / ×0.4) and a jump of work experience; if he breaks, maybe **Battle-scarred** |
| A20 Q11 | **Fighting** is one work, plus know-how skills per weapon (*Sword*, *Spear*, *Bow*…) |
| A19 §4.4.1 | Two types of strategy skill: **a better choice** and **a plan** (an A08 plan of steps) |
| TRAITS §2.6 | The **Event state** group: temporary traits that exist only because of an event, removed when it ends |
| ACTIONS §2.4 | The player's dialogue options are shown **by chance** (top 5, by traits, skills, situation, Stress) |

## 3. Options
Most of §4.1–§4.3 was **decided by the owner in A20 Q14** (2027-01-02) and is moved here as it stands. The
remaining options are in §4.3–§4.6 and the questions in §6.

## 4. Analysis

### 4.1 Fear in battle: the four trauma responses (owner, 2027-01-02; decided)
Following the real-world four trauma responses (**Fight, Flight, Freeze, Fawn**). When someone **sees a teammate
killed** in battle and has **no fighting or battle experience**:

- **50%** gain **Stiffness** (Freeze): he can't do anything. He may also cry (**crying** = a visible sign of **Afraid
  level 3**).
- A **smaller chance** (proposal: 15%) of **Dissociation**, then a second roll for its form:
  - most **run from the battlefield** (Flight, `desert`) and ignore every command;
  - some **fight by conditioned reflex** (Fight) and ignore every command;
  - some **surrender** (Fawn).
- **Stiffness and Dissociation** are in the **Event state** group (TRAITS §2.6): removed when the battle is over.
- **The roll is immediate**, at the moment he sees it (not the after-fight hard-moment roll).
- **Chances** × Blooded 0.5, Battle-hardened 0.25, Veteran 0.1, Brave 0.5, Craven 1.5, young 1.3.
- **The form of Dissociation:** Craven or Cautious → Flight; Impulsive, Vengeful or Cruel → Fight; Humble, Trusting or
  Shy → Fawn.
- **Ways out:** `Steadying the Shaken` (§4.2); a **wound** or an enemy right in front of him may turn Freeze into Flight
  or Fight; **seeing others run raises the chance** for those near (a rout; Stress is morale in Chapter 1).
  *(The earlier "a trusted leader shouting his name or a friend grabbing him may clear Stiffness" is **replaced**:
  shouting and shaking are untrained help, §4.2.)*
- **After the battle:** Freeze, Flight or Fawn make the after-fight roll **worse** and give the memory a reason (*"I
  froze while Tom died"*); Flight = desertion (shame, punishment); Fawn = prisoner (ransom, questioning, changing
  sides); Fight by reflex may count as holding (a hero by accident).
- **Sad level 3 also shows crying**, at another time and for another reason: in the battle it is fear (Afraid 3:
  shaking, sobbing, unable to move); after it, grief (Sad 3: quiet tears at the grave). The emotion's **reason** tells
  others which.
- **The player:** the same rules, but a real hero feels fear and acts anyway:
  1. If he freezes, he always gets a **chance to break free**: one or two options by chance (*"Breathe… look at the
     banner"*, *"Grab Tom's spear"*); success by his traits, **never below 20%**, higher with Brave, Blooded or a
     trusted leader near.
  2. **Breaking free** counts as **holding**, with a bonus: courage rises, a better chance of **Hero of a battle**,
     and reputation from those who saw it.
  3. If he fails, the normal rules apply (freeze, flight, surrender); one life, no second try.
  4. He can **build a hero at creation**: background and traits (an old soldier's son, Blooded, Brave) lower the
     chance to freeze.
  - A "Legend / Real" setting (the player's fear chances halved) was offered and **not chosen**.

### 4.2 Steadying the Shaken: a strategy skill (owner, 2027-01-02; decided)
The modern *Psychological Combat Casualty Care* ([references/iCOVER.md](../references/iCOVER.md), the iCOVER steps),
with a late-medieval name. Who learns it knows how to bring others back from **Stiffness** or **Dissociation**.

- **A plan strategy** (A19 §4.4.1): the skill **creates an A08 plan** of the steps, `done_when` = he is no longer
  Stiff. The plan is **paused, not deleted**, when danger interrupts (back to the same step, or to *reach him* if too
  long passed). A novice may **slip into the habit** (`yell`, `shake`) before each step (A19: a new strategy is chosen
  only 20% of the time at first).
- **First, `examine`:** before using the skill he must **examine** the person, to tell whether he is **wounded** or
  **Stiff**.
- **The five steps:**

| Step | iCOVER | What the helper does | Example words |
|---|---|---|---|
| 1. **Reach him** | Connect | Crouches at his eye level, grips his arm or strikes his mail (`hold`), says his name | *"Tom. Tom! Look at me."* |
| 2. **Give your word** | Offer commitment | A calm, firm promise (`promise`) | *"I'm here. I won't leave you. We face this together."* |
| 3. **Ask plain things** | Verify facts | 2–3 questions that need no thought (talk options in `talk_to`); never *"are you well?"* | *"Who am I? Who is our captain? What is in your hand?"* |
| 4. **Before, now, next** | Establish order | Three sentences that put time back in order (a talk option in `tell`) | *"The arrows fell on us. Now we are behind the wall. Next we hold the stair."* |
| 5. **Give one task** | Request action | One very simple order he can do at once | *"Pick up the spear!"* *"Hand me the bandage!"* *"Follow me!"* |

- **Every step rolls once**, with the chance built so far; if he recovers, the plan ends there.
- **60% is the top for the whole try**, even with trust:
  - each step done **well** adds **+4.5%**; a **clumsy** step **+1.5%**;
  - **"give your word"** adds **double (+9%)** if the person **trusts** the helper or the helper's **rank is equal or
    higher**;
  - a step is done well with **50% + skill experience × 0.5** (at most 95%);
  - **under heavy fire** each step adds ×0.75;
  - a perfect try: about **52%** without trust, about **62%** with it.
- **Untrained help:** `yell` or `shake` (or soft comfort) gives **10% recover, 60% worse** (Stiffness turns into
  Dissociation, or Afraid rises and the Stiffness lasts longer), **30% no change**.
- **A second try** starts again at 0; **after two failures** the helper takes him away from the fight (§4.3).
- **Without the skill:** the actions are open to everyone, but the player sees them only **by chance** (ACTIONS §2.4):
  in a panic the habits score high and the step options low (Patient, Cautious, Kind raise it; high Stress lowers it;
  a **memory of seeing** someone do it raises it). A rule-run character without the skill has no plan, so the steps in
  order happen only by luck. **Anyone who does one of the steps correctly still gets a chance to recover the person:**
  each correct step adds **half** (+2.25%; "give your word" with trust or rank +4.5%) and rolls once. Doing the steps
  gives a chance to **learn the skill** (A19: by doing, by seeing).
- **New actions** (for ACTIONS.md): **`examine`** (look a person over), **`hold`** (physical contact, e.g. grip an
  arm), **`promise`**, **`yell`**, **`shake`**. They are separate because other works and situations use them too.
- **Examples:** Aldric (high skill experience, trusted): about 60% for one try, about 84% over two. A new learner
  (experience 0, no trust): about 35% per try, less if he slips into yelling.
- **Who knows it in Chapter 1 (proposal):** very few: perhaps one old sergeant (Aldric) and a camp surgeon. It opens
  from **Fighting** or **Healing** work at a fairly high level, or can be **taught** (`ask_to_teach`).

### 4.3 Rest Behind the Line: the advanced strategy (proposal)
From BICEPS / PIE (references/iCOVER.md, part 2). Needs *Steadying the Shaken* skill experience **50**. For the men
pulled out of the fight, or the night after the battle:

- **Short:** 1–3 days; he knows it is only a rest.
- **At once:** cared for as soon as the fight ends.
- **Near his unit:** he stays with his comrades, not sent home (so he does not start to believe "I am broken").
- **Expect recovery:** *"You're just worn out. Eat, sleep, and tomorrow you're back with us."*
- **Simple:** sleep, hot food, water, a wash, a safe place; no deep talk about the trauma.
- **Watched:** the sergeant checks his sleep and mood and brings him back step by step.
- **Effect (proposal):** the after-fight hard-moment roll is **gentler** (×0.7), and his values recover in the
  vulnerability window (A20 Q14) **×2**, as from people he looks up to.

### 4.4 After the battle: the break paths (proposal)
When the after-fight roll **breaks** him (A20 Q14), today only his **courage** can turn (towards **Craven**). The owner
said (2027-01-01): **not all become Craven**; some become **Craven**, some **Cold**, some a **violence-hater**.
Proposal: one roll, weighted by his traits, picks which value turns (like the Socializing chances table, A20 Q11):

| Path | What turns | Trait it can lead to | More likely if he is |
|---|---|---|---|
| **Fear** | courage falls | **Craven** | Shy, Cautious, young |
| **Shutting off** | kindness falls | **Cold** | Proud, already hard |
| **Sickened** | his value for **peace** (or mercy) rises strongly | **violence-hater** (a new trait; names: *Peace-lover*, *Sickened by War*…) | Kind, Zealous |
| **Rage** | revenge rises | **Vengeful** | Impulsive, Vengeful |

- **Battle-scarred** stays a separate, extra chance, with any path.
- **The violence-hater** reuses the Shy rule (A20 Q11): each **Fighting** action gives him Stress. He can still be
  Brave (carrying the wounded under arrows, but not striking).
- **Clashes:** Cold can't be with Kind (decided, A20 Q11); the violence-hater can't be with Cruel.
- The break's path roll gives the **first direction**; the vulnerability window (A20 Q14) can change it.

### 4.5 The leader's speech: `rally` (proposal)
The owner's example (2027-01-01): after the first battle most of the militia are afraid, but if their leader, trusted
by his soldiers, makes a speech to encourage them, they may pull themselves together again.

- **A new group action `rally`** (Socializing): each listener's chance by the leader's **Socializing** level, the
  listener's **trust** in him, and the leader's **fame** (Hero of a battle).
- **Success:** courage +10 (×2 in the vulnerability window).
- **It works both ways:** a Cold sergeant the boy admires pushes him towards Cold; a gentle priest towards the
  violence-hater path.

### 4.6 How fights play: open questions moved from WARFARE.md §8 (not analysed yet)
1. How does the player control his character in battle: mouse, keyboard, or both?
2. How deadly is battle for the player (how often a hit kills rather than knocks down)? (Knocked down **or** killed
   is decided, WARFARE decision 13.)
3. How detailed is melee: facing, formations, blocking and dodging, or simpler?
4. Which equipment, machines and items are in the Chapter 1 battle? Horses or not?
5. Can the player pause or slow time in battle?
6. How long does the final battle last in real minutes?
7. Where is the final battle fought, and what are the two sides' forces?
8. Can the player change role during a battle, e.g. take over a fallen leader's squad?
9. Do duels between named characters use the same system, or a special one?
10. How do civilian roles play: real-time actions, short choice events, or both?
11. **Fatigue** (WARFARE §4.4, TBD): how running, fighting and heavy armour tire soldiers.

## 5. Recommendation (proposal)
1. Keep §4.1 and §4.2 as decided.
2. Accept **Rest Behind the Line** (§4.3), the **break paths** (§4.4) and **`rally`** (§4.5).
3. Analyse §4.6 one question at a time, starting with **melee detail** (Q3), because it shapes controls, duels and
   the weapon skills (A20 Q11).
4. **When Final:** WARFARE.md (§4.4 combat, a new section on fear in battle, §8 open questions), TRAITS.md (Stiffness,
   Dissociation in Event state; the violence-hater; Cold's clashes), ACTIONS.md (`examine`, `hold`, `promise`,
   `yell`, `shake`, `rally`), A19 (the skill *Steadying the Shaken*).

## 6. Questions for the owner
1. **Rest Behind the Line** (§4.3): use it, with the gentler after-fight roll (×0.7) and recovery ×2?
2. **The break paths** (§4.4): use the table? And a **name** for the violence-hater?
3. **`rally`** (§4.5): use it?
4. **Dissociation's chance** (§4.1): 15%?
5. **Who knows Steadying the Shaken in Chapter 1** (§4.2): a few (Aldric, a camp surgeon); opened by Fighting or
   Healing work, or taught?
6. The **fighting questions** in §4.6 (1–11).

## 7. The owner's decision
*(Draft: the parts marked "decided" in §4.1 and §4.2 were decided by the owner in A20 Q14 and moved here.)*
- **2027-01-01:** most young people are changed by their first battle; not all become Craven: some Craven, some
  Cold, some a violence-hater (owner; in A20 Q14).
- **2027-01-02:** the **four trauma responses** in battle: Stiffness 50% for the inexperienced, crying = Afraid
  level 3; Dissociation (flight, reflex fight, surrender); both in the **Event state** group; chances, ways out, rout
  spreading, after-effects; Sad level 3 also shows crying; the player always has a chance (at least 20%) to break
  free, rewarded as holding; he can build a hero at creation; no Legend / Real setting (owner; in A20 Q14).
- **2027-01-02:** **Steadying the Shaken** (modern PCCC / iCOVER): untrained yelling, shaking or comforting gives a
  low chance to recover and a very high chance of worse; a **plan strategy** (A19 §4.4.1); `examine` first, then
  **five steps**; every step rolls once; **60% top for the whole try**, even with trust (+4.5% per step done well,
  "give your word" +9% with trust or rank); clumsy +1.5%, done well 50% + exp × 0.5, under fire ×0.75, untrained
  10 / 60 / 30, two tries; without the skill any correct step still gives half; new actions `examine`, `hold`,
  `promise`, `yell`, `shake` (owner; in A20 Q14).
- **2027-01-02:** this report opened; the battle parts of A20 Q14 and the open questions of WARFARE §8 moved here
  (owner).

## 8. Changes made to the plan documents
*(None yet: this report is a Draft.)*
