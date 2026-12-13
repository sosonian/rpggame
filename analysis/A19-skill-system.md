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
> **Related:** [A10](A10-jobs.md) (fields and numbered skills, §4.5), [A18](A18-trade-and-prices.md) §4.3 (how much a
> seller stocks), [ITEMS.md](../ITEMS.md) §5 (recipes), [ACTIONS.md](../ACTIONS.md) (`make`, `ask_to_teach`, `study`,
> `read`), [TRAITS.md](../TRAITS.md) (lifestyle traits), [MEMORIES.md](../MEMORIES.md) (knowledge in memory)

## 1. The question
The owner introduces a new **skill system**:
1. **Every type of work has its own skills.** A character who keeps doing the work learns **more and more** skills of
   that field.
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
| A10 §4.5 (Draft) | **Fields** (Craft, Trade, …, 12 in all) and **skills** under them (Smithing, Bargaining, …), each a **number 0–100** that grows by doing the work. **Working level = skill + field × 0.5** |
| A10 §4.5.6 | **Lifestyle traits** (Blacksmith, Hunter, …) gained when a skill number reaches 70 |
| A10 §4.5.4 | A **teacher** doubles the gain for a while; Diligent learns faster, Lazy slower |
| ITEMS.md §5 | Production chains are **recipes**: inputs, tools, workplace, skill, time, outputs |
| ACTIONS.md | `make` (from a recipe), `ask_to_teach`, `study` (books and literacy; later), `read` (literacy) |
| A18 §4.3 | How much a seller stocks is **his own choice**, not a rule (owner, 2026-12-14). This report makes the good way to choose a **strategy skill** |

**The word "skill" is now used twice.** A10 uses it for a **number** (Smithing 70). The owner's new system uses it
for a **thing you know or don't know** (the know-how to make a crossbow; the market-day strategy). Both are useful,
and they work together (§4.1), but they need **two different names** so the documents stay clear. See §4.1 and
question 1.

## 3. The owner's rules (2026-12-14)
- **Each field (type of work) has its own list of skills.**
- **Doing the work** gives a **chance to learn** more skills of that field, over time.
- **Some skills need another skill first** (a skill tree: a chart of which skill leads to which).
- **Learning from others:** from **another character**, or from a **book**.
- **Three kinds:** **know-how** (to create something), **strategy** (a better way to decide), **perk** (like a
  trait: a benefit). *(The names "know-how", "strategy" and "perk" are a proposal; "perk" is a game word for a
  small, always-on benefit.)*
- **Common and rare skills:** the market-day strategy is a **common** skill: most people who trade will learn it
  sooner or later.

## 4. How it could work (proposal)
### 4.1 Two things, two names (proposal)

| | **The number** (A10) | **The skill** (A19, owner's new system) |
|---|---|---|
| What it is | How **good** he is at a kind of work | **What he knows**: one piece of know-how, a strategy or a perk |
| Form | 0–100, grows a little each time | Has it or not (yes / no) |
| Example | Smithing 70 | *"Forging a crossbow"*, *"Stock until the next market day"*, *"Steady hand"* |
| How it is gained | Doing the work | A **chance** while doing the work; a teacher; a book |

**Naming options** (question 1):
- **(a)** The new things are **skills** (the owner's word). A10's numbers are renamed **proficiency** (how
  practised he is): "Smithing proficiency 70". *(proposal: the owner's word goes to the new system, which the
  player will see and talk about most.)*
- **(b)** Keep A10's numbers as **skills**; call the new things **techniques** (or **know-how**).
- **(c)** Keep both as "skill" and say "skill level" for the number. Shorter, but easy to mix up.

The rest of this report uses **(a)**: **skill** = the new yes/no thing; **proficiency** = A10's number.

**How they work together:**
- A skill **needs** a proficiency level to be learned: *"Forging a crossbow"* needs Smithing proficiency 40.
- A skill **opens** something (a recipe, a better choice, a bonus); the proficiency decides **how well** he does it
  (chance and quality, A10 §4.5.5).

### 4.2 One skill entry (proposal)
Each skill is a line in a data file, like a recipe (ITEMS.md §5). No AI is needed.

| Part | Example: the market-day strategy |
|---|---|
| **Name** | *Stock until the next market day* |
| **Field** | Trade |
| **Kind** | Strategy |
| **Rarity** | **Common** (owner) |
| **Needs** | Trade proficiency 10 (he has done some trading); no other skill |
| **How learned** | By doing: a chance each time he sells or buys stock; from a person; from a book |
| **What it does** | He stocks what he expects to sell before he can buy again (A18 §4.3). Without it, he uses a simple habit (§4.4) |

### 4.3 The three kinds (owner's rule; details are a proposal)

| Kind | What it does | Examples |
|---|---|---|
| **Know-how** (to create) | **Opens a recipe**: without it, he cannot `make` the item at all, or only a rough copy (A10 §4.5.5 working level, halved) | Smithing: *Forging a sword*, *Forging a crossbow* (needs *Forging a sword*), *Making steel*. Baking: *Bread*, *Honey cakes*. Healing: *A salve for burns* |
| **Strategy** (a better way to decide) | **Changes a rule-run choice** into a better one. Without it, he uses a plain habit that works worse (§4.4) | Trade: *Stock until the next market day*; *Buy cheap after the harvest*; *Read the buyer* (ask more from the rich). Soldiering: *Hold the shield wall*. Command: *Rest the men before battle* |
| **Perk** (like a trait) | A **small, always-on bonus** | Craft: *Steady hand* (+5 quality). Trade: *Honest name* (+opinion from customers). The wild: *Light step* (+Stealth when hunting). Soldiering: *Tough* (+health) |

### 4.4 Strategies: the plain habit and the better way (proposal)
A strategy skill is how the owner's idea in A18 works: **how much to stock is a business choice**, and better
businessmen choose better.

| | **Without the skill** (plain habit) | **With the skill** (strategy) |
|---|---|---|
| How much a stall keeper buys on market day | **As much as he can pay for** (too much: money tied up, food spoils), or **the same as last time** (by his traits: Greedy and Ambitious buy much; Thrifty and Cautious little) | **What he expects to sell before the next market day**, by what he sold in the last interval, plus a little extra |
| Result | Often runs out early, or has goods left that spoil | More money, less waste |

This makes the game **show** that a character is experienced, without AI: an old trader runs his stall better than a
new one. The player sees it too: a skilled seller's stall is full on the last day before the market.

### 4.5 Skill trees: one skill needs another (owner's rule; example is a proposal)
Example in Craft, Smithing:

```
Forging tools ──> Forging a sword ──> Forging a crossbow
     │                  │
     └─> Horseshoes      └─> Making steel (rare) ──> Fine blades (rare)
```

- A skill can need **other skills** and a **proficiency** level.
- Trees are **short** (2–4 steps) in Chapter 1, so they are easy to write and to see.

### 4.6 How a skill is learned (owner's rule; numbers are a proposal)

| Way | Rule (proposal) | Example |
|---|---|---|
| **By doing the work** | Each night (with memory fading, MEMORIES.md decision 12), for each skill he **could** learn (he has what it needs) and **used the work for** that day: a small chance. **Common** skills: about 1 in 30 per working day; **rare**: 1 in 300. Higher proficiency and Diligent / Scholar raise it; Lazy lowers it | A stall keeper learns *Stock until the next market day* after about a month of trading |
| **From a person** | `ask_to_teach` (ACTIONS.md) or a `request` (A08). The teacher must **have** the skill and **want** to teach (opinion, payment, or his job: a master teaches his apprentice). Teaching takes days: each day of teaching gives a big chance (common 1 in 3, rare 1 in 10) | Tobin teaches his apprentice *Forging a sword* |
| **From a book** | A **book** is an item (ITEMS.md) that holds one or a few skills. Needs **Reading** (a skill, A10 Learning field). Reading takes days (`study`); the chance is like teaching, but lower | *A merchant's handbook* holds *Stock until the next market day* and *Buy cheap after the harvest* |
| **By seeing** (proposal) | Watching a skilled person do it for a long time gives a small chance (a common skill only) | A farmhand who helps at the stall learns the market-day strategy |

- **Secret skills:** some skills are **guild secrets** (rare). A master teaches them only to his own people; a
  stranger must steal a book, bribe, or become an apprentice. This gives stories and a reason to join a guild.
- **Forgetting (proposal):** skills are **not forgotten** (a lesson stays), unlike A10's proficiency numbers, which
  fade if unused. Simple, and fewer night checks.

### 4.7 Who knows about a skill (proposal)
- A character **knows** his own skills.
- Others know someone's skills only from **seeing** him use them (he makes a crossbow, his stall is always well
  stocked) or **being told** ("Tobin can make steel"). This is **perception**, stored in memory (MEMORIES.md
  decision 9). So a character can be wrongly believed to know something.
- **The player** sees his own skills, and what he **believes** others know.

### 4.8 Size and cost (proposal)
- **Chapter 1:** about **5 to 10 skills per field** that matters in the town, so about **60 to 100 skills** in all.
  Rare ones only in the jobs that the story needs.
- **Each character** keeps a short list of skill ids (most have 3–15). For 100 townspeople, a few thousand small
  entries.
- **The night check** looks only at skills he could learn **and** used that day: a few chance rolls each.
- **No AI** for learning or using skills. AI-played characters use the same rules; their AI only decides unusual
  choices, as now (AI_CHARACTERS.md).

## 5. Recommendation (proposal)
1. Accept the owner's skill system, with **three kinds**: know-how, strategy, perk (§3, §4.3).
2. Give the two ideas **two names**: **skill** for the new yes/no things, **proficiency** for A10's numbers (§4.1 (a)).
3. Skills are **data entries** with field, kind, rarity, needs and effect (§4.2).
4. Learn by **doing** (a nightly chance), from a **person**, from a **book**, and maybe by **seeing** (§4.6).
5. **Strategies** replace a plain habit with a better rule-run choice; the market-day strategy is the first one
   (§4.4, A18 §4.3).
6. When Final: A10 (rename the numbers), A18 §4.3 (the stocking strategy), ITEMS.md (recipes need know-how; books as
   items), ACTIONS.md (`ask_to_teach`, `study`, maybe `teach`), TRAITS.md (perks and lifestyle traits), PLAN.md
   (a new system in the systems overview).

## 6. Questions for the owner
1. **Names** (§4.1): (a) **skill** for the new system and **proficiency** for A10's numbers, (b) keep A10's
   "skills" and call the new ones **techniques**, or (c) "skill" and "skill level"?
2. **The three kinds** (§4.3): know-how, strategy, perk: are these the right names and the right effects? Without
   the know-how, can he still make a **rough copy** of an item, or **nothing at all**?
3. **Plain habit vs strategy** (§4.4): without the strategy, a seller buys as much as he can pay, or the same as last
   time?
4. **Learning chances** (§4.6): common about 1 in 30 per working day, rare 1 in 300; teaching common 1 in 3, rare
   1 in 10?
5. **Learning by seeing** (§4.6): yes, for common skills only?
6. **Guild secrets** (§4.6): some rare skills taught only inside a guild?
7. **Forgetting** (§4.6): skills are never forgotten, while proficiency numbers fade if unused?
8. **Perks and traits** (§4.3, A10 §4.5.6): how do perks differ from **lifestyle traits** (Blacksmith, Hunter)?
   Should lifestyle traits become **perks**, or stay traits?
9. **Size for Chapter 1** (§4.8): about 60–100 skills in all?

## 7. The owner's decision
**Decided so far (the report stays a Draft until the rest is decided):**
- **2026-12-14:** the owner introduces the **skill system** (§3): every type of work has its own skills; doing the
  work gives a chance to learn more; some skills need other skills; skills can be learned from another character or
  a book; three kinds (know-how to create, a better strategy, a trait-like benefit). The market-day stocking rule is
  a **common strategy skill** of Trade, learned by people who have done some trading (owner).

## 8. Changes made to the plan documents
*(None yet: this report is a Draft.)*
