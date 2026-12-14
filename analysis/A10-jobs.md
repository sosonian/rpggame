# A10 — Jobs, and the experience they give

> **Status:** Draft
> **Note (2026-12-14):** the owner **removed the experience system** in this report (fields, numbered skills, the
> working level, §3–§4.1, §4.3–§4.5) and re-designed jobs in [A20](A20-jobs-works-skills.md): a **job** is a name
> people recognize, a **work** is a set of actions with work experience, a **skill** is learned ([A19](A19-skill-system.md)).
> **The job list (§4.2) is kept.**
> **Date:** 2026-12-09
> **Asked by the owner:** "How many jobs we have designed in this game?" (Answer: none yet, only about 30 names
> mentioned as examples.) Then: "The type of experience should match to the jobs we have, we should have
> religious related job."
> **Related plan documents:** [PLAN.md §4, §6.1, §6.4](../PLAN.md), [STORY.md §2](../STORY.md) (starting
> position), [ACTIONS.md §2.2, §3.2, §3.5](../ACTIONS.md), [ITEMS.md §5](../ITEMS.md) (workplaces),
> [MAP.md §2](../MAP.md) (places), [TRAITS.md](../TRAITS.md), [A09 §4.11.1 point 3c](A09-opinion-system.md)
> (experience)

## 1. The question
1. Which **jobs** does the Chapter 1 frontier town have?
2. How do **experience types** (A09 §4.11.1, point 3c) match the jobs?
3. Which **religious jobs** are there?
4. What does each job give: wage, natural actions, skills, rank? How do you get, lose and rise in a job?
   (Started here; details in a later round.)

## 2. What we already know
- **No job is designed yet.** About **30 names** appear as examples in the plan documents:
  - starting positions: soldier, militia, low officer, the mayor's secretary, the lord's bodyguard;
  - ranks: soldier → sergeant → captain → knight (TBD);
  - crafts in the production chains: farmer, miller, baker, brewer, butcher, tanner, smith…;
  - the prototype cast: watch sergeant, innkeeper, smith, hunter, farmhand, priest, stall keeper, reeve.
- **Positions give actions naturally** ([ACTIONS.md](../ACTIONS.md) decision 5, §2.2): a tax officer collects tax
  as part of the job. Others get the same action only through events, often as a crime.
- **The starting position** decides the player's natural actions and early rivals (ACTIONS.md §2.2,
  AI_CHARACTERS.md decision 13). The Chapter 1 list is **TBD** (STORY.md §2).
- **The world's religion is TBD** ([PLAN.md §2](../PLAN.md)). The documents only mention "the priest", "a
  shrine", and the `pray` action. So the religious jobs below use **general names**; they can be renamed when the
  religion is designed.
- **Experience (A09, owner 2026-12-09):** years of experience lower the chance that related opinions change. The
  owner now says the **experience types should match the jobs**.

## 3. Options: how experience types match jobs

**Option A: one experience type per job.** A smith has *smith* experience, a baker *baker* experience.
- Good: exact. Bad: 40+ types; many jobs share the same hard moments (a smith and a carpenter both see work
  accidents), so the rules repeat.

**Option B: one experience type per job group (proposal).** Jobs are grouped by the **kind of life** they give;
each group is one **experience field**. Each job has one **main field**, and some have a **second** one (a sergeant:
combat and command; a garrison chaplain: faith and combat).
- Good: about 10 fields, matching the jobs, easy to explain. Bad: less exact inside a group.

**Option C: fields, plus a job record.** Option B, plus each character remembers **which jobs** they held and for
how long (for the story, the ending summary and promotions).
- Good: the experience rules stay simple; the job history is still there for stories (*"thirty years a smith"*).
  Bad: a little more data.

### 3.1 The owner's rules (2026-12-09)
1. **One job gives several kinds of experience.** E.g. an **innkeeper**, while doing the job, learns **how to serve
   people**, **how to talk to people**, and gains **trade** experience.
2. **Two levels:**
   - **Main experience** matches the **job category** (the field), e.g. **Craft**.
   - **Sub-experience** is called a **skill**, e.g. **Smithing** (under Craft).
   - When a smith **finishes a sword**, both his **Craft** experience and his **Smithing** skill go up.
   - If he tries **another craft**, e.g. to **make a bow** like a carpenter, he lacks that skill, but his **Craft**
     experience still **raises his chance** to make the bow.

This is close to Option C, with **skills** added under each field. It is worked out in §4.5.

## 4. Analysis
### 4.1 Job groups = experience fields (proposal)

| # | Field (job group) | Hard moments it hardens you to | Related values (A09 §4.6.1) |
|---|---|---|---|
| 1 | **Soldiering** | Wounds, maiming, killing, death in battle, a lost fight | courage, war and glory, swordsmanship, loyalty, duty |
| 2 | **Command** | Sending men to die, a lost battle, mutiny | duty, loyalty, war and glory, the lord |
| 3 | **Government** (office and law) | Angry crowds, bribes, judging people, unfair orders | the law, order, justice, the lord, honesty |
| 4 | **Faith** (religious) | Deaths and burials, confessions of sin, unanswered prayer, doubt | faith, mercy, the unseen world, kindness |
| 5 | **Healing** | A patient dies, wounds, plague | health, kindness, mercy, faith |
| 6 | **Craft** | A ruined piece, a work accident, a bad debt | craft, hard work, wealth |
| 7 | **Land and food** (farming, milling, baking…) | A bad harvest, a dead animal, hunger | hard work, family, home, faith |
| 8 | **Trade** (selling, inn-keeping) | A loss, a cheat, a theft, a bad debt | wealth, trust, honesty |
| 9 | **The wild** (hunting, woodcutting) | A hunt gone wrong, injury alone, wild beasts | courage, the hunt and the wild, freedom |
| 10 | **The shady trades** (event access only) | Arrest, betrayal by a partner, violence | the law, trust, freedom, honesty |

### 4.2 Jobs for the Chapter 1 frontier town (proposal, for the owner to check)
**Rank** shows where a job sits; **P** = a possible **starting position** for the player (STORY.md: full list TBD).

**1–2. Soldiering and command (the garrison and the watch)**

| Job | Field | Natural actions (examples) | Rank | P |
|---|---|---|---|---|
| Militia member (part-time, a townsman with a spear) | Soldiering | `train`, `patrol` (when called), `guard` | 1 | P |
| Soldier (garrison) | Soldiering | `train`, `patrol`, `guard`, `arrest` (on order) | 1 | P |
| Archer / crossbowman | Soldiering | as soldier; wall defence | 1 | P |
| Scout | Soldiering, the wild | `scout`, `follow`, `report` | 1–2 | P |
| Watchman (town watch) | Soldiering, government | `patrol`, `arrest`, `report` | 1 | P |
| Sergeant (of the watch or a unit) | Soldiering, command | `give_task` to soldiers, `train` others | 2 | P (low officer) |
| Captain | Command, soldiering | lead a unit, `give_task`, `recruit` | 3 | — |
| The lord's bodyguard | Soldiering | `guard` the lord, `follow` | 2 | P |
| Knight (later) | Command | — | 4 | — |

**3. Government (office and law)**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Reeve / headman (village) | Government | `give_task`, `judge` small cases | 2 | — |
| Mayor (the town) | Government | `give_task`, `collect_tax` (through officers), `judge` | 3 | — |
| Mayor's secretary / clerk | Government | `read`, `write`, `report`; knows secrets | 2 | P |
| Tax officer | Government | `collect_tax` → `ask_for` (grounds: tax, A08 §4.6) | 2 | P |
| Bailiff (keeps order, serves the lord's law) | Government, soldiering | `arrest`, `ask_for` (fines) | 2 | — |
| Messenger / herald | Government | `deliver`, `report` | 1 | P |

**4. Faith (religious jobs, owner, 2026-12-09)**

| Job | Field | What they do | Natural actions (proposal) | Rank | P |
|---|---|---|---|---|---|
| **Village / town priest** (Father Osric) | Faith | Leads services, marries, buries, keeps the poor box, often the only one who reads | `lead_service`, `bless`, `hear_confession`, `bury`, `marry`, `give` alms, `teach` letters | 2 | — |
| **Acolyte / novice** | Faith | A young helper learning to be a priest | `pray`, help with services, `read` | 1 | **P** (a quiet start: knows many people and secrets, few enemies) |
| **Sexton** (keeps the shrine, rings the bell, digs graves) | Faith, land and food | Hears gossip of every death | `bury`, ring the alarm bell | 1 | — |
| **Garrison chaplain** (a priest for the soldiers) | Faith, soldiering | Prays with soldiers before battle, comforts the dying | `bless`, `hear_confession`, `comfort`; on the walls in battle | 2 | P |
| **Wandering friar / preacher** | Faith | Travels, preaches, carries **news** from other places | `preach` (raises or lowers a value in many listeners), `tell` news | 1–2 | — |
| **Monk / nun** (a small house of the faith near the town, if the map has one) | Faith, healing | Prays, copies books, heals | `pray`, `heal`, `read`, `write` | 1–2 | — |
| **Wise woman / hedge witch** (folk faith, outside the church) | Faith (the unseen world), healing | Herbs, charms, births; both needed and **feared**: can be accused | `heal`, `bless` (folk), give charms | 1 | — |

**What makes faith jobs special (proposal):**
- **`hear_confession`:** the priest **learns secrets** (a memory, sure, from the sinner). The **seal of
  confession**: an Honest or Zealous priest never tells; a Deceitful or Greedy one may use it (blackmail). A great
  source of story, and of hard choices for a player priest.
- **`preach`:** one action that reaches **many** listeners at once and can change a **value** a little (A09 §4.6):
  *"Courage is a gift of God"* → courage +3 in those who believe. In wartime, preaching can hold a town together,
  or break it.
- **`bury`:** sees every death, so faith experience grows fast. **Deaths harden** a priest's courage and mercy.
- **In a siege** people go to the priest when they are afraid, so the faith jobs matter a lot in Chapter 1.
- **Tension (a story seed):** the priest and the wise woman. The church may call her a witch; the poor trust her
  more. Lise (Mystic, Fey-touched, wants to learn healing) stands between them.
- **The names change when the religion is designed** (PLAN.md §2, TBD).

**5. Healing**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Healer / herbalist | Healing | `heal`, `gather` herbs, `make` remedies | 1–2 | P |
| Barber-surgeon (cuts hair, pulls teeth, treats wounds; very busy in war) | Healing, craft | `heal` wounds, `cut off` a limb | 1–2 | P |
| Midwife | Healing | births; knows every family's secrets | 1 | — |

**6. Craft**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Blacksmith (Tobin) | Craft | `make`, `repair` weapons and tools | 2 | — |
| Carpenter | Craft | `make`, `repair`, build defences | 1–2 | — |
| Mason (repairs the walls: important in a siege) | Craft | `make`, `repair` walls | 1–2 | — |
| Bowyer / fletcher | Craft | `make` bows and arrows | 1–2 | — |
| Tanner, leatherworker | Craft | `make` leather, leather armour | 1 | — |
| Weaver, tailor | Craft | `make` cloth and clothes | 1 | — |
| Apprentice (to any craft) | Craft | help; learn | 0–1 | P |

**7. Land and food**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Farmer (owns or rents land) | Land and food | `work` the land, `sell` produce | 1–2 | — |
| Farmhand (Brann) | Land and food | `work` for wages | 0–1 | P |
| Shepherd / herder | Land and food, the wild | `work`, guard animals | 0–1 | — |
| Miller | Land and food, craft | `work` the mill | 2 | — |
| Baker, brewer, butcher | Land and food, craft | `make`, `sell` | 1–2 | — |

**8. Trade**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Innkeeper / tavern keeper (Mira) | Trade | `sell` food and drink, rooms; hears all gossip | 1–2 | — |
| Market stall keeper (Hedda) | Trade | `trade` | 1 | — |
| Merchant (travels, buys and sells; may be a spy) | Trade | `trade`, `tell` news, `lend` | 2 | P |
| Pedlar | Trade | `trade`, carries news | 0–1 | — |
| Servant (in the keep or an inn) | (the field of the house) | `work`, overhears much | 0 | P |

**9. The wild**

| Job | Field | Natural actions | Rank | P |
|---|---|---|---|---|
| Hunter (Corin) | The wild | `hunt`, `scout`, `gather` | 1 | P |
| Woodcutter | The wild | `gather` wood | 0–1 | — |
| Miner | The wild, craft | `gather` ore | 0–1 | — |
| Fisherman / ferryman (the river and the ford) | The wild | `work`; knows the ford: important in war | 0–1 | — |

**10. The shady trades (not offered as jobs; only through events, ACTIONS.md §2.2)**
Thief, smuggler, fence (buys stolen goods), bandit, spy for the enemy. They give **shady trades** experience.

**Count:** about **50 jobs** in 10 groups. For the small prototype only its 8 jobs matter; for the Chapter 1 demo
we probably want **20–25** (proposal: question 4).

### 4.3 How experience grows (proposal; first sketch, now worked out with skills in §4.5.4)
- **From doing the job:** each game month in a job adds experience in its main field (half in the second field).
- **From hard moments:** every **related outcome** seen or lived adds +1 (A09 §4.11.1, 3c), job or not. A farm boy
  who survives a battle gains soldiering experience.
- **Levels:** none, some, seasoned, veteran (A09: ×1.0, ×0.8, ×0.6, ×0.4).
- **Lifestyle traits** (Blacksmith, Hunter, Commander…) count as at least *seasoned* in their field.
- **The job record** (Option C): which jobs, how long. Used in stories, promotions (*"ten years in the watch"*)
  and the ending summary.

### 4.5 Fields and skills (the owner's rules, 2026-12-09)
#### 4.5.1 Two levels
| Level | What it is | Example | What it does |
|---|---|---|---|
| **Field** (main experience) | A job category (§4.1) | **Craft** | Helps **every** skill in the field; hardens related opinions (A09 §4.11.1, 3c) |
| **Skill** (sub-experience) | One kind of work inside a field | **Smithing** | Decides the chance and quality of **that** work |

**Numbers (proposal):** fields and skills go from **0 to 100**. The field bands give A09's levels: **0–19** none
(×1.0), **20–49** some (×0.8), **50–79** seasoned (×0.6), **80–100** veteran (×0.4).

#### 4.5.2 Skills under each field (proposal, for the owner to check)
The owner's innkeeper example needs skills for **talking to people** and **serving people**, which belong to no
single job. So two **general fields** are added: **People** and **Learning**. Many jobs give some of them.

| Field | Skills |
|---|---|
| 1. Soldiering | Sword · Spear · Bow and crossbow · Shield and wall defence · Riding · Wrestling (brawl) |
| 2. Command | Leading men · Tactics · Drilling |
| 3. Government | Law · Accounts · Judging |
| 4. Faith | Rites (services, weddings, burials) · Preaching · Holy lore · Counselling (confession, comfort) |
| 5. Healing | Wound care · Herbs · Surgery · Midwifery |
| 6. Craft | Smithing · Carpentry · Bowyery and fletching · Masonry · Leatherwork · Tailoring and weaving |
| 7. Land and food | Farming · Animal care · Milling · Baking and brewing · Butchery · Cooking |
| 8. Trade | Bargaining · Appraising (judging what things are worth) · Hospitality (serving guests) |
| 9. The wild | Hunting · Tracking · Woodcraft · Fishing · Mining |
| 10. The shady trades | Stealth · Stealing (pockets, locks) · Fencing goods · Smuggling |
| **11. People** (new) | Talking (chat, persuade) · Listening (picking up gossip and news) · Reading people (seeing through lies) · Comforting |
| **12. Learning** (new) | Reading and writing · Numbers · Languages · History and lore |

#### 4.5.3 One job, several experiences (owner's rule 1)
Each job lists **what it teaches**: one **main field**, its **main skills**, and **other** skills from other fields.

| Job | Main field | Main skills | Also teaches |
|---|---|---|---|
| **Innkeeper** (Mira) | Trade | Hospitality, Bargaining | People: Talking, Listening · Land and food: Cooking, Brewing |
| **Blacksmith** (Tobin) | Craft | Smithing | Trade: Bargaining, Appraising (weapons) |
| **Priest** (Osric) | Faith | Rites, Preaching, Counselling | Learning: Reading, History · People: Comforting · Healing: a little |
| **Sergeant** (Aldric) | Soldiering | Sword, Spear | Command: Leading men, Drilling · People: Talking |
| **Hunter** (Corin) | The wild | Hunting, Tracking | Soldiering: Bow · Trade: Bargaining (furs) |
| **Clerk / secretary** | Government | Accounts, Law | Learning: Reading, Numbers · People: Listening |
| **Wise woman** | Healing | Herbs, Midwifery | Faith: Rites (folk) · People: Comforting, Reading people |

#### 4.5.4 How experience grows (proposal)
**When an action is done**, the skill it uses goes up, and its field goes up **less**:

| Event | Skill | Field |
|---|---|---|
| Tobin finishes a sword | Smithing **+2** | Craft **+1** |
| Mira serves a full hall on market day | Hospitality +2 | Trade +1 |
| Mira chats with guests all evening | Talking +1 | People +0.5 |
| Aldric drills the watch | Drilling +1 | Command +0.5 |

- **Harder work teaches more;** easy work that he has done a hundred times teaches **less** (the gain gets
  smaller as the skill gets higher).
- **Failing also teaches**, a little.
- **A teacher** (`request` to teach, A08 §4.6) doubles the gain for a while.
- **Traits:** Diligent learns faster (×1.2), Lazy slower (×0.8); Scholar faster in Learning.
- **Hard moments** (A09 §4.11.1, 3c) add to the **field**, even outside a job: a farm boy who survives a battle
  gains Soldiering.

#### 4.5.5 How the field helps a skill he lacks (owner's rule 2)
**The working level (proposal):**
> **working level = skill + field × 0.5** (never above 100)

The working level decides the **chance of success** and the **quality** (ITEMS.md §4.2), with tools, materials and
traits.

**The owner's example:** Tobin (Smithing 70, Craft 60, Carpentry 0) tries to **make a bow**, which needs
**Bowyery** (a Craft skill; carpenters do similar work):
- Tobin: Bowyery 0 + Craft 60 × 0.5 = **30**. A rough bow, maybe; it may break.
- Brann the farmhand (Bowyery 0, Craft 5): 0 + 2.5 = **2.5**. Almost sure to fail.
- A real bowyer (Bowyery 70, Craft 60): 70 + 30 = **100**. A fine bow.

**And he learns faster:** a high field also speeds up **learning** a new skill in it: gain × (1 + field / 100).
Tobin learns Bowyery ×1.6 as fast as Brann.

#### 4.5.6 Skills, traits and the core skills
- **Lifestyle traits** (Blacksmith, Hunter, Blademaster…): proposal: a lifestyle trait is **gained** when the
  skill reaches **70** (a nightly chance, like A09 §4.11.2), and gives a small bonus. Characters who start with the
  trait start with the skill at 70.
- **Skills fade if unused (proposal):** a skill not used for a long time (a game year) slowly falls, never below
  half. **Field experience does not fade** (A09 §4.11.1, 3c: the lesson stays).
- **The five core skills** in [PLAN.md §6.1](../PLAN.md) (Diplomacy, Martial, Stewardship, Intrigue, Learning,
  Crusader Kings–style) overlap with these fields (Diplomacy ≈ People, Martial ≈ Soldiering + Command, Stewardship
  ≈ Government + Trade, Intrigue ≈ the shady trades, Learning ≈ Learning). Two systems for the same thing would
  confuse. **Options:**
  - **(a) Keep both:** core skills as broad talents, fields and skills as experience. More numbers to show.
  - **(b) Replace the core skills with the 12 fields** (proposal): one system; the fields **are** the broad
    abilities, and skills are the details.
  - **(c) Core skills worked out from the fields** (e.g. Martial = the average of Soldiering and Command), only for
    showing a short summary.

### 4.6 Still to design (a later round)
- **Wages and living:** what each job pays; ITEMS.md §7 (the player's needs).
- **Getting, losing and leaving a job:** `seek_job`, `request` (A08 §4.6), hiring, being dismissed, `quit_job`.
- **Promotion:** the ranks, merit and favour (PLAN.md §6.4), `ask_promotion` → `request`.
- **Starting positions** for the player in Chapter 1 (marked **P** above), and the rivals each one brings.
- **Natural actions** that are new here: `lead_service`, `bless`, `hear_confession`, `bury`, `marry`, `preach`,
  `heal`, `teach`, `hunt`, `guard`. These go into ACTIONS.md only when decided.

## 5. Recommendation
- **Option C with skills (owner's rules):** experience by **field** (10 job groups + People + Learning), with
  **skills** under each field; one job teaches several fields and skills; **working level = skill + field × 0.5**;
  plus a **job record** for stories (§4.5).
- **Core skills:** replace them with the 12 fields (§4.5.6 (b)).
- **Religious jobs:** priest, acolyte, sexton, garrison chaplain, wandering friar, monk/nun, wise woman, with
  `hear_confession`, `preach` and `bury` as their special actions. General names until the religion is designed.
- **Chapter 1:** choose 20–25 jobs from the ~50 in §4.2.

## 6. Questions for the owner
*Status (2026-12-09): the owner is still thinking about these. A08 waits for this report, and A09 question 8
(spill rules) is decided together with it.*

1. ~~Option A, B or C~~: the owner's rules (2026-12-09): several experiences per job; fields and skills (§3.1,
   §4.5).
2. **The fields** (§4.1, §4.5.2): the 10 job groups **plus People and Learning** = 12. Right? Merge Command into
   Soldiering?
3. **Religious jobs** (§4.2, group 4): which ones for Chapter 1? Is there a monastery (a house of the faith) near
   the town? Should the wise woman be in?
4. **The job list** (§4.2): which 20–25 jobs for the Chapter 1 demo? Which can be **starting positions** (P)?
5. **Religion of the world** (PLAN.md §2, TBD): design it before the faith jobs get real names? (It could be a
   new report.)
6. **Skills** (§4.5.2): is the skill list under each field right?
7. **Growth** (§4.5.4): skill +2 / field +1 per finished piece; less for easy work; teachers ×2. OK?
8. **The working level** (§4.5.5): skill + field × 0.5; and learning ×(1 + field / 100). OK?
9. **Lifestyle traits at skill 70**, and **unused skills fade** (field experience does not) (§4.5.6)?
10. **The five core skills** in PLAN.md §6.1: (a) keep both, (b) replace them with the fields, or (c) work them
    out from the fields (§4.5.6)?

## 7. The owner's decision
**Decided so far:**
- **2026-12-09:** several experiences per job; fields and skills (Q1).
- **2026-12-14:** **the experience system is removed** (fields, numbered skills, working level, lifestyle traits at
  70). Jobs are re-designed in [A20](A20-jobs-works-skills.md). **The job list in §4.2 is kept** (owner). Questions
  2, 6, 7, 8 and 9 are no longer needed; question 10 moves into A20.

## 8. Changes made to the plan documents
*(to be filled in when Final)*
