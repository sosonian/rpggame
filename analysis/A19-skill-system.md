# A19 — The skill system: know-how, strategies and perks learned by work

> **Status:** Draft
> **Date:** 2026-12-14
> **Asked by the owner:** "This is a kind of skill. Only people who have done business could learn that. So let me
> introduce another system: Skill system. Every type of work has its own skill system. Character who continue to do
> this work would learn more & more skills of this field. And some skills need another skill. And people could learn
> skills from other character or book. Some skills is know how to create something, some skills is a better
> strategy, some skills like a trait, just add some benefits to the character. This: 'Buy enough material to sell
> until the next market day that we could buy again, we could make more money' is a kind of strategy skill, people
> who have done some trades has a chance to learn that, is a kind of common skill."
> **Related:** [A20](A20-jobs-works-skills.md) (jobs, works and skills: the re-design; **read it first**),
> [A10](A10-jobs.md) (the job list; its experience system is removed), [A18](A18-trade-and-prices.md) §4.3 (how much a
> seller stocks), [ITEMS.md](../ITEMS.md) §5 (recipes), [ACTIONS.md](../ACTIONS.md) (`make`, `ask_to_teach`, `study`,
> `read`), [TRAITS.md](../TRAITS.md) (lifestyle traits), [MEMORIES.md](../MEMORIES.md) (knowledge in memory)

## 1. The question
The owner introduces a new **skill system**:
1. **Every type of work has its own skills.** A character who keeps doing the work learns **more and more** skills of
   that work.
2. **Some skills need another skill** first.
3. Skills can be learned from **another character** or from a **book**.
4. There are **three kinds** of skill:
   - **know-how to create something** (to make an item);
   - **a better strategy** (a better way to decide);
   - **like a trait**: it just adds some benefit.
5. **Example (a strategy, a common skill):** *"Buy enough goods to sell until the next market day, when we can buy
   again; then we make more money."* People who have done some trading have a chance to learn it.

This report records the owner's rules and proposes how the system works, by rules, without AI.

## 2. What we already have

| Where | What it says |
|---|---|
| A20 (owner, 2026-12-14) | **Job** = a name people recognize; **work** = a set of actions with **work experience** (0–100); **skill** = this report. Past a work-experience **threshold**, a work gives a **chance to learn** its skills. A10's fields and numbered skills are **removed** |
| A10 §4.5.4 | A **teacher** helps learning; Diligent learns faster, Lazy slower (kept as ideas) |
| ITEMS.md §5 | Production chains are **recipes**: inputs, tools, workplace, skill, time, outputs |
| ACTIONS.md | `make` (from a recipe), `ask_to_teach`, `study` (books and literacy; later), `read` (literacy) |
| A18 §4.3 | How much a seller stocks is **his own choice**, not a rule (owner, 2026-12-14). This report makes the good way to choose a **strategy skill** |

**The word "skill" was used twice.** A10 used it for a **number** (Smithing 70). The owner removed that system
(A20, 2026-12-14), so now **"skill" means only the thing in this report**: something a character has learned. The
number for how practised he is belongs to the **work**: **work experience** (A20 §4.2).

## 3. The owner's rules (2026-12-14)
- **Each type of work has its own list of skills.** (A20: each **work** lists the skills it can teach.)
- **Doing the work** gives a **chance to learn** more skills of that work, over time (A20: once his **work
  experience** passes a threshold).
- **Some skills need another skill first** (a skill tree: a chart of which skill leads to which).
- **Learning from others:** from **another character**, or from a **book**.
- **Three kinds:** **know-how** (to create something), **strategy** (a better way to decide), **perk** (like a
  trait: a benefit). *(The names "know-how", "strategy" and "perk" are a proposal; "perk" is a game word for a
  small, always-on benefit.)*
- **Common and rare skills:** the market-day strategy is a **common** skill: most people who trade will learn it
  sooner or later.
- **A skill is not limited to one work (owner, 2026-12-16):**
  - **Learning:** the same skill can be learned from **several works** (*Steady hand* from *Smithing* or *Craft
    wood*). So "each work has its own list of skills" means each work lists the skills it **can teach**, and two
    lists can share a skill.
  - **Using:** once he has a skill, it works in **any work where it fits** (*Steady hand* also helps when he mends
    armour, not only in *Craft wood*). Which works it fits is written in the skill entry (§4.2) (proposal).
- **Giving posts is a skill (owner, 2026-12-16):** a superior knows **which posts he can give**, and how many, by a
  skill. Important characters (the mayor) start with it as a **default skill** (A20 §4.3).

## 4. How it could work (proposal)
### 4.1 Skills and work experience (decided 2026-12-14, A20)
Question 1 (names) is answered by the A20 re-design: A10's numbers are **removed**, so there is no clash.

| | **Work experience** (A20) | **Skill** (this report) |
|---|---|---|
| What it is | How **practised** he is at one work | **What he has learned**: one piece of know-how, a strategy or a perk |
| Form | A **work level 0–100** per work, with **experience points** under it that grow while he does the work (A20 §4.2) | He has it or not; it also gains **skill experience** when used (owner, A20 point 10; A20 question 2) |
| Example | *Patrol* 35, *Craft wood* 60 | *Organize a patrol team*, *Stock until the next market day*, *Familiar with the area* |
| How it is gained | Doing the work | A **chance** once work experience passes a threshold; a teacher; a book |

**How they work together:**
- A skill **opens** at a work-experience threshold: *"Forging a crossbow"* opens when *Smithing* work experience
  reaches 50 and he has *Forging a sword*.
- A skill **opens** something (a recipe, a better choice, a bonus); work experience decides **how well** he does
  the work (chance and quality, A20 §4.1).

### 4.2 One skill entry (proposal)
Each skill is a line in a data file, like a recipe (ITEMS.md §5). No AI is needed.

| Part | Example: the market-day strategy |
|---|---|
| **Name** | *Stock until the next market day* |
| **Works that teach it** (one or more, owner 2026-12-16) | Run a market stall (and other trading works) |
| **Works it helps** (any where it fits, owner 2026-12-16) | Every work where he buys stock to sell: a stall, a shop, a pedlar's round |
| **Kind** | Strategy |
| **Rarity** | **Common** (owner) |
| **Needs** | Work experience 20 in a trading work (he has done some trading); no other skill |
| **How learned** | By doing: a chance each time he sells or buys stock; from a person; from a book |
| **What it does** | He stocks what he expects to sell before he can buy again (A18 §4.3). Without it, he uses a simple habit (§4.4) |

### 4.3 The three kinds (owner's rule; details are a proposal)

| Kind | What it does | Examples |
|---|---|---|
| **Know-how** (to create) | **Opens a recipe**: without it, he cannot `make` the item at all, or only a rough copy (chance and quality much lower) | From *Smithing*: *Forging a sword*, *Forging a crossbow* (needs *Forging a sword*), *Making steel*. From *Baking*: *Bread*, *Honey cakes*. From *Treating wounds*: *A salve for burns* |
| **Strategy** (a better way to decide) | **Changes a rule-run choice** into a better one. Without it, he uses a plain habit that works worse (§4.4) | From *Run a market stall*: *Stock until the next market day*; *Buy cheap after the harvest*; *Read the buyer* (ask more from the rich). From *Drill*: *Hold the shield wall*. From *Patrol*: *Organize a patrol team* (needed to become a captain, A20) |
| **Perk** (like a trait) | A **bonus**, always on. At **low skill experience** it can also **cost** something (more Tiredness); the cost falls as experience grows (§4.9) | From *Smithing* or *Craft wood*: *Steady hand* (+5 quality). From *Run a market stall*: *Honest name* (+opinion from customers). From *Hunt*: *Light step* (harder to notice when hunting). From *Patrol*: *Familiar with the area* (like **Hawk Eye** in that area, A20) |

### 4.4 Strategies: the plain habit and the better way (proposal)
A strategy skill is how the owner's idea in A18 works: **how much to stock is a business choice**, and better
businessmen choose better.

| | **Without the skill** (plain habit) | **With the skill** (strategy) |
|---|---|---|
| How much a stall keeper buys on market day | **As much as he can pay for** (too much: money tied up, food spoils), or **the same as last time** (by his traits: Greedy and Ambitious buy much; Thrifty and Cautious little) | **What he expects to sell before the next market day**, by what he sold in the last interval, plus a little extra |
| Result | Often runs out early, or has goods left that spoil | More money, less waste |

This makes the game **show** that a character is experienced, without AI: an old trader runs his stall better than a
new one. The player sees it too: a skilled seller's stall is full on the last day before the market.

#### 4.4.1 Two types of strategy (owner accepted, 2027-01-02)

| Type | What it does | Examples |
|---|---|---|
| **A better choice** | Replaces **one decision** with a better rule | *Stock until the next market day*; *Buy cheap after the harvest*; *Read the buyer* |
| **A plan** | Creates an **A08 plan**: steps in order, with a `done_when` | *Steadying the Shaken* (A20 Q14); *Organize a patrol team* (choose men → set routes and times → send them → hear the reports); *Hold the shield wall* (form the line → lock shields → step together on the order) |

Both follow the same rules: doubt at first (chosen 20%, rising to 90% with successes, §4.9), skill experience and
advanced versions. For a **plan**, the doubt works **per step**: a novice may slip back into the habit halfway.

### 4.5 Skill trees: one skill needs another (owner's rule; example is a proposal)
Example from the work *Smithing*:

```
Forging tools ──> Forging a sword ──> Forging a crossbow
     │                  │
     └─> Horseshoes      └─> Making steel (rare) ──> Fine blades (rare)
```

- A skill can need **other skills** and a **work experience** level (A20 §4.2: each skill sets its own number; no shared levels, owner 2026-12-16).
- Trees are **short** (2–4 steps) in Chapter 1, so they are easy to write and to see.

### 4.6 How a skill is learned (owner's rule; numbers are a proposal)

| Way | Rule (proposal) | Example |
|---|---|---|
| **By doing the work** | Each night (with memory fading, MEMORIES.md decision 12), for each skill he **could** learn (his work experience is past the skill's threshold, and he has the other skills it needs) and whose work he **did** that day: a small chance. **Common** skills: about 1 in 30 per working day; **rare**: 1 in 300. Higher work experience and Diligent / Scholar raise it; Lazy lowers it | A stall keeper learns *Stock until the next market day* after about a month of trading |
| **From a person** | `ask_to_teach` (ACTIONS.md) or a `request` (A08). The teacher must **have** the skill and **want** to teach (opinion, payment, or his job: a master teaches his apprentice). Teaching takes days: each day of teaching gives a big chance (common 1 in 3, rare 1 in 10) | Tobin teaches his apprentice *Forging a sword* |
| **From a book** | A **book** is an item (ITEMS.md) that holds one or a few skills. Needs **Reading** (a skill). Reading takes days (`study`); the chance is like teaching, but lower | *A merchant's handbook* holds *Stock until the next market day* and *Buy cheap after the harvest* |
| **By seeing** (proposal) | Watching a skilled person do it for a long time gives a small chance (a common skill only) | A farmhand who helps at the stall learns the market-day strategy |

- **Secret skills:** some skills are **guild secrets** (rare). A master teaches them only to his own people; a
  stranger must steal a book, bribe, or become an apprentice. This gives stories and a reason to join a guild.
- **Forgetting (proposal):** skills are **not forgotten** (a lesson stays), unlike work experience, which
  fade if unused. Simple, and fewer night checks.

### 4.7 Who knows about a skill (proposal)
- A character **knows** his own skills.
- Others know someone's skills only from **seeing** him use them (he makes a crossbow, his stall is always well
  stocked) or **being told** ("Tobin can make steel"). This is **perception**, stored in memory (MEMORIES.md
  decision 9). So a character can be wrongly believed to know something.
- **The player** sees his own skills, and what he **believes** others know.

### 4.8 Size and cost (proposal)
- **Chapter 1:** about **1 to 3 skills per work** that matters in the town, so about **60 to 100 skills** in all.
  Rare ones only in the jobs that the story needs.
- **Each character** keeps a short list of skill ids (most have 3–15). For 100 townspeople, a few thousand small
  entries.
- **The night check** looks only at skills he could learn **and** used that day: a few chance rolls each.
- **No AI** for learning or using skills. AI-played characters use the same rules; their AI only decides unusual
  choices, as now (AI_CHARACTERS.md).

### 4.9 Skill experience: how a skill gets better (the owner's rule, 2026-12-16)
A skill gains **skill experience** when he **uses** it (A20 point 10). Skill experience does **two things** for
every kind (owner): it makes the skill **work better**, and when it is high enough he **might learn an advanced
skill**. How it works better depends on the kind:

| Kind | Low skill experience | High skill experience | Advanced skill (owner's example) |
|---|---|---|---|
| **Know-how** (craft-like) | He **might fail**, or has a **low chance of good quality**. *He has just learned to craft a **lyre**: many lyres break or sound poor* | More success, better quality | To learn **crafting a harp**, he must have **enough experience in crafting a lyre** |
| **Perk** (bonus-like) | The bonus works, but **costs more Tiredness** at first. *He has just gained **Hawk Eye**: a patrol (which raises Tiredness by itself) now tires him **more** than before* | The extra cost falls, at best to **nothing extra**: only the patrol's own Tiredness | With more experience, he **might learn an advanced skill** |
| **Strategy** (a new plan he can choose) | He **doubts** it: the rules give it only a **low chance of being chosen**, so he often keeps his plain habit (§4.4). *He has learned "stock until the next market day", but does not trust it yet* | Each time he uses it **and it succeeds**, the rules **raise the chance** that he chooses it | When the experience is enough, he **might learn an advanced strategy skill** |

**Skill experience grows faster than work experience** (owner, 2026-12-16; A20 §4.2): a work takes years, a skill
gets better in weeks. So the player sees short-term progress in his skills.

**Numbers (proposal):**
- **Skill experience 0–100.** Each use: **+1** (a hard use more; a use that **succeeds** more than one that fails).
- **Know-how:** the chance of success and the quality grow with skill experience together with the **work
  experience** of the work it belongs to (A20 §4.2). E.g. success chance = 40% + skill experience × 0.5 (at most 95%).
- **Perk cost:** at skill experience 0, the work's Tiredness **+50%**; the extra falls in a straight line and is
  **0 at skill experience 60**.
- **Strategy choice:** at skill experience 0, chosen **20%** of the time (otherwise the plain habit); at 80 or more,
  **90%**. **A success** (more money, no spoiling) gives +2; **a failure** (it went badly) gives **−1** and makes him
  doubt it a little (question 10).
- **Advanced skills:** each advanced skill says which skill it needs and **how much** skill experience (e.g. *Crafting
  a harp* needs *Crafting a lyre* 50). Then the nightly chance of §4.6 applies.

## 5. Recommendation (proposal)
1. Accept the owner's skill system, with **three kinds**: know-how, strategy, perk (§3, §4.3).
2. ~~Two names~~: decided by A20: **skill** (this report) and **work experience** (A20) (§4.1).
3. Skills are **data entries** with the work that teaches them, kind, rarity, needs and effect (§4.2).
4. Learn by **doing** (a nightly chance), from a **person**, from a **book**, and maybe by **seeing** (§4.6).
5. **Strategies** replace a plain habit with a better rule-run choice; the market-day strategy is the first one
   (§4.4, A18 §4.3).
6. When Final (together with A20): A18 §4.3 (the stocking strategy), ITEMS.md (recipes need know-how; books as
   items), ACTIONS.md (`ask_to_teach`, `study`, maybe `teach`), TRAITS.md (perks and lifestyle traits), PLAN.md
   (a new system in the systems overview).

## 6. Questions for the owner
1. ~~**Names** (§4.1)~~: **Decided 2026-12-14:** A10's numbered skills and fields are removed (A20). **Skill**
   means only the thing in this report; how practised he is, is **work experience** (A20 §4.2) (owner).
2. **The three kinds** (§4.3): know-how, strategy, perk: are these the right names and the right effects? Without
   the know-how, can he still make a **rough copy** of an item, or **nothing at all**?
   **Partly decided 2026-12-16:** the three kinds are **craft-like** (know-how), **bonus-like** (perk) and **a new
   strategy** (a new plan he can choose), and skill experience works for each as in §4.9 (owner). Still open: the
   rough copy.
3. **Plain habit vs strategy** (§4.4): without the strategy, a seller buys as much as he can pay, or the same as last
   time?
4. **Learning chances** (§4.6): common about 1 in 30 per working day, rare 1 in 300; teaching common 1 in 3, rare
   1 in 10?
5. **Learning by seeing** (§4.6): yes, for common skills only?
6. **Guild secrets** (§4.6): some rare skills taught only inside a guild?
7. **Forgetting** (§4.6): skills are never forgotten, while work experience fades if unused?
8. **Perks and traits** (§4.3; also A20 question 9): how do perks differ from **lifestyle traits** (Blacksmith, Hunter)?
   Should lifestyle traits become **perks**, or stay traits?
9. **Size for Chapter 1** (§4.8): about 60–100 skills in all?
10. **Skill experience numbers** (§4.9): 0–100, +1 per use (more for success); know-how success 40% + experience ×
    0.5; perk extra Tiredness +50% falling to 0 at 60; strategy chosen 20% → 90%, success +2, failure −1?

## 7. The owner's decision
**Decided so far (the report stays a Draft until the rest is decided):**
- **2026-12-14:** the owner introduces the **skill system** (§3): every type of work has its own skills; doing the
  work gives a chance to learn more; some skills need other skills; skills can be learned from another character or
  a book; three kinds (know-how to create, a better strategy, a trait-like benefit). The market-day stocking rule is
  a **common strategy skill** of Trade, learned by people who have done some trading (owner).
- **2026-12-14:** **Q1 names**: the owner re-designed the job system (A20). A10's fields and numbered skills are
  **removed**; **skill** means only the learned thing in this report; skills open when **work experience** passes a
  threshold; a skill also gains experience when used (owner).
- **2026-12-16:** **skill experience** (A20 Q2: both levels and advanced skills, by kind). **Know-how:** low
  experience, he may fail or make poor quality (a lyre); a **harp** needs enough lyre experience. **Perk:** at first
  it costs **more Tiredness** (Hawk Eye on patrol); with experience the extra cost falls to nothing. **Strategy:** at
  first he **doubts** it (a low chance to choose it); using it with success raises the chance. For all three, enough
  experience may teach an **advanced skill** (owner). Written into §4.3 and §4.9.
- **2026-12-16:** **a skill is not limited to one work**, in **both** ways: it can be **learned** from several works,
  and once learned it can be **used** in any work where it fits (owner). Written into §3 and §4.2.

- **2027-01-02:** **two types of strategy**: a **better choice** (one decision) and a **plan** (an A08 plan of steps;
  the doubt works per step) (owner accepted; from A20 Q14, *Steadying the Shaken*). Written into §4.4.1.

## 8. Changes made to the plan documents
*(None yet: this report is a Draft.)*
