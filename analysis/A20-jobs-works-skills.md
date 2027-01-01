# A20 — Jobs, works and skills: the job system re-designed

> **Status:** Draft
> **Date:** 2026-12-14
> **Asked by the owner** (while answering A19 question 1): "I want to re-design the job system." The owner's 12
> points are in §3.
> **Related:** [A10](A10-jobs.md) (the job list stays; its experience system is removed), [A19](A19-skill-system.md)
> (skills), [A08](A08-plan-goals-and-responses.md) (plans and intents), [A18](A18-trade-and-prices.md) §5.4 (who
> knows a price), [ACTIONS.md](../ACTIONS.md) (`patrol`, `work`), [MEMORIES.md](../MEMORIES.md) (knowledge in
> memory), [IDEAS.md](../IDEAS.md) (ideas written by AI, checked by rules)

## 1. The question
The owner re-designs how jobs work. A job no longer **limits** what a character does, and the A10 experience system
(fields and numbered skills) is **removed**. In its place come three clear things: **jobs**, **works** and **skills**.

## 2. The three words (owner, 2026-12-14; decided 2026-12-16)
These three words now have one meaning each, in every document:

| Word | What it is | Example | Has a number? |
|---|---|---|---|
| **Job** | A **name that people recognize**: *"he makes tables, so he might be a carpenter"*. A label, not a limit | Carpenter, soldier, scout, farmer | No |
| **Work** | A **set of actions**, like a plan, that a character knows how to do | **Patrol**: walk from the town gate to the armoury, look around, walk from the armoury to the barracks door, look around | **Yes: work experience**, which grows each time he does it |
| **Skill** | A **thing he has learned** (A19): know-how, a strategy or a perk | *How to organize a patrol team*; *Familiar with the area* | **Yes: skill experience**, which grows when he uses it (owner's point 10). It makes the skill work better and can open an **advanced skill** (decided 2026-12-16, A19 §4.9) |

And two more words, already in use:
- **Action:** one step a character does (`walk`, `observe`, `make`, `trade`), as in ACTIONS.md. A work is made of
  actions.
- **Experience:** now always **of a work** or **of a skill**. There is **no job experience** and no field
  experience any more.

## 3. The owner's rules (2026-12-14)
1. **Keep the jobs already discussed** (the list in A10 §4.2).
2. **New types of job can be created**, and there are **initial jobs** (the ones the game starts with).
3. **A job is not a limit.** It does not stop a person from having other work, and does not force him to do only
   the job's work. The initial job list is a **recognition system**.
4. **Recognition:** when a rule-run (non-AI) character knows that someone is good at some work, he **looks it up**
   in this system: *"someone who makes a good wooden table might be a **carpenter**."*
5. **Recognition depends on the character.** Each character's **background** is designed at the start. Everyone
   knows that a person who makes tables might be a carpenter. But only a character with a **soldier-related**
   background knows that a person who is good at **tracking** might be a **scout**. People can **learn** this as
   the story goes on.
6. **A character can do any work he wants, but he must know the work first.**
7. **A work is not a skill. A work is a set of actions, like a plan.** Example: **patrol** is one work of the job
   soldier. **`patrol` is no longer an action**: it is a set of actions: walk from the town gate to the armoury,
   look around; walk from the armoury to the barracks door, look around.
8. **Doing a work gives experience of that work.** When the experience passes a **threshold**, he has a **chance to
   learn a skill.** Examples from patrol:
   - *"How to organize a patrol team"*: a skill **required to become a captain**;
   - *"Familiar with the area"*: when he is in that area, he gets a trait-like benefit, like **Hawk Eye**.
9. **A job is linked to several works.** A qualified **junior carpenter** must know how to **craft wood**; a
   **master engineer** must also know **iron craft**, so that he can build a **ballista**. A good **farmer** grows
   wheat well, but also knows how to raise chickens and ducks.
10. **A character gains experience of a skill by using it.**
11. **The player or an AI-played character can name a new job or a new work**, and define its works, skills and
    actions. **It is not a real thing until he lets some people know about it.**
12. **Remove the job experience system** designed in A10 (fields, numbered skills, the working level).

## 4. How it could work (proposal)
### 4.1 A work (proposal)
A work is one entry in a data file, like a recipe (ITEMS.md §5) or a plan (A08). The rules run it step by step; no
AI is needed.

| Part | Example: **Patrol the walls** | Example: **Craft wood** (here making a table, one of its recipes) |
|---|---|---|
| **Steps** (actions) | `walk` gate → armoury, `observe`; `walk` armoury → barracks door, `observe` | get timber, `walk` to the workshop, `make` (the table recipe), `rest` |
| **Needs** | — (anyone who knows it) | tools (saw, plane), a workshop, timber; know-how skill *Joinery* (A19) |
| **Time** | about 2 game hours | about 1 game day |
| **Gives** | patrol experience; may spot people and events (`observe`) | a table; **Craft wood** experience |
| **Quality / success** | how much he notices: by his work experience, traits (Observant), skills (*Familiar with the area*) | the table's quality: by his work experience, skills, tools, materials, traits (ITEMS.md §4.2) |
| **Skills it can teach** (A19) | *Familiar with the area* (at experience 20), *Organize a patrol team* (at 50) | *Fine joinery* (at 40), *Building a cart* (at 60, needs *Joinery*) |

- **Works are broad** (decided 2026-12-16, question 3): a few **broad works** per job, each with **many recipes
  inside**. *Craft wood* is one work; making a table, a door or a cart are recipes in it (ITEMS.md §5), opened by
  know-how skills (A19). Work experience is for the whole work (*Craft wood* 60), not for each item.
- **A work can be done for oneself, for a master, or for pay.** That is the job's business, not the work's.
- **Nothing is locked to one place (owner):** a **work** is not limited to one job (point 3, 6), and a **skill** is
  not limited to one work (2026-12-16): it can be learned from several works and used in any work where it fits
  (A19 §3).

### 4.2 Work experience (decided by the owner, 2026-12-16 and 2026-12-17)
**The owner's rules (2026-12-16):**
- **The whole game covers about 20 game years.** Time **between chapters is not continuous**: the game jumps
  forward from one chapter to the next.
- **Becoming a master takes the whole game time** (about 20 years) for a **rule-run** character.
- **AI-played characters and the player** go faster only through **story events** (a master takes him on, a
  battle, a rare book). The rules stay the same for everyone; the owner will plan events that make the story
  astonishing.
- **Chapter 1 lasts about one game month.** In it, **most people learn about 2 skills**: one from their **main
  work**, and one from **side work or daily life** (cooking, mending, a second job) (owner, changed 2026-12-16;
  before: "most 1, a few 2", because in real life a person can learn more than one thing in a month).
  **Traits change it:** some traits let a character learn **3 or more** in the month; other traits make him learn
  **only 1, or none** (owner). Trait names, for example **Quick Learner** and **Slow Learner** or **Lazy**, are
  **approved** (owner, 2026-12-17). (The learning chances in A19 §4.6, about 1 in 30 per working day for a common skill, must be
  checked against this: A19 Q4.)
- **Skill experience grows faster than work experience** (A19 §4.9). So the player sees short-term progress in his
  skills (a better lyre each week), while the work (*Craft wood*) grows slowly over years.
- **Exact numbers are hidden.** There are **no level names** (decided below); the player sees only a
  description. Only with the trait **Chosen One** can the player see the **exact number** of every value (work
  experience, skill experience, and others).

**No fixed levels (owner, 2026-12-16):** work experience has **no shared levels** (no apprentice / journeyman /
master steps at 20 / 50 / 80 for every work). Instead:
- **Each skill sets its own work level** to open its learning chance (for example 35 for one skill, 70
  for another). This is how **most works** open their skills.
- **A few works** (not often) open some skills by **another situation** instead. What situations is a
  **approved 2026-12-17**: a story event, a teacher, owning a certain tool or place.
- **The number itself is used for success chance and quality** of the work (owner). It works quietly in the
  background.
- **The number is linked to recognition** (§4.4): high experience shows in how he works (owner).

**Work levels and experience points (owner, 2026-12-16):**
- **The problem (owner):** the game lasts many years, and a character acts every few real seconds (one time unit is
  10 game minutes). On a plain 0–100 scale, each step of work would add a **very, very tiny** amount.
- **So work experience is shown as a level** (owner): a character has a **work level** for each work, and
  **experience points** under it. To **level up**, he must do **enough work** to gain enough experience points.
- **Each next level needs more experience than the last** (owner agreed): a beginner goes up fast; from 80 to 90 is
  slow, like real mastery.
- **The gain is not the same for every work** (owner): an hour of a simple work (*Grow wheat*) gives more points
  than an hour of a hard work (*Iron craft*).
- These levels are **numbers only**. They are **not** the shared named steps removed above (apprentice /
  journeyman / master): each skill still sets its **own** level to open (§4.2 above), and the exact level is still
  hidden (Chosen One).
- **Levels 0 to 100** (owner, 2026-12-16). 0 = he knows the work but has no practice yet.
- **Fading only drains points inside the level** (owner, 2026-12-16): a character **never loses a level**. Unused
  work loses experience points, but never below the **start of his current level**. (This also removes the weak
  point "losing a level feels harsh", below.)
- **Points per time unit (owner, 2026-12-16):** the base is **1 experience point for each time unit** (10 game
  minutes) of work. A work's **rate** gives more or fewer points per unit (some works are faster or slower).
  Experience points are a **whole number**, so nothing is lost to rounding.
- **The model to set the numbers (owner, 2026-12-16):** a craftsman in the Middle Ages works about **10 hours a
  day**, and should reach **level 20 in 2 years**.
  - 10 hours = **60 time units a day**. With about **300 working days a year** (approved 2026-12-17), that is **18,000 points a
    year**.
  - So the **total** points needed (approved 2026-12-17, from the model): level **20 = 36,000**, level **50 = 144,000**, level
    **80 = 360,000**.
  - These are **totals**, not points per level. **Each next level still needs more points than the last** (owner):
    early levels take a few hundred points each, later ones thousands. The points for each level come from **one
    curve** through these totals, so they are not set one by one (approved 2026-12-17).
- **When points are added (approved 2026-12-17):** not every 10 minutes. They are added **once, when he finishes a stretch of
  work** (the end of a shift, or of a finished piece). The total is the same, and the game does far fewer updates.
- **Fading starts after one game year** without doing the work (owner, 2026-12-16: "a year is natural"). Then it
  drains the points inside his current level **to zero in half a year** (owner, 2026-12-16). So after **18 months**
  without the work, he is back at the **start of his level**; he keeps the level. (The owner may still tune this by
  testing in play.)
- **Weak points (told to the owner):** many curves and rates to tune by testing; after many years, older people may
  all reach high levels and look alike. (A third one, "losing a level by fading feels harsh", is solved: levels are
  never lost.)

**The default pace (owner, 2026-12-16):** **most works** follow about **level 20 after 2 years**, **50 after 8
years** and **80 after 20 years** of steady work (why: about 2 years makes a decent apprentice, about 8 a solid
journeyman, and 20 years is the whole game; 100 stays rare). **Some works are different** (faster or slower); the
owner will find them, and set each work's rate, **as the works are designed**.

**Numbers, set by game years (decided):**
- **Levels 0 to 100** per work (above). The gain per finished work is **small** and **shrinks near the top**. It is set so that
  steady work (most days) gives about: **20 after 2 years**, **50 after 8 years**,
  **80 after 20 years** (no level names; "master" here means only "very high"). Hard or important work gives more; story events give jumps.
- So for an adult in the middle levels, **one month of work adds only about +0.5–1 level**: in Chapter 1, rule-run people do **not** reach a new skill's number by
  work alone. The people who learn a skill in Chapter 1 are those whose **background** already put them past the
  skill's number (most adults). **Masters exist from the start**, set in their backgrounds (Tobin is already a master
  smith).
- **Between chapters** (the time jump): each character gets the experience of the years that passed **at once**,
  by the work he did in that time (one calculation, no day-by-day simulation), plus a few skill chances (question
  12).
- **Thresholds** (owner's point 8, changed 2026-12-16): **each skill entry says at which work level it
  opens** the **chance** to learn it (A19 §4.6). No shared 20 / 50 / 80 levels.
- **Experience helps the work itself** (owner, 2026-12-16): a higher number gives a better chance of success and
  better quality.
- **Fading (owner, 2026-12-16):** work experience **not used slowly fades**; "it is natural" (owner). The details
  are partly decided: it drains only the points **inside the current level**, never a whole level (owner,
  2026-12-16, above); it starts after **one game year** unused and drains to the level's start in **half a year**
  (owner).
- **Hard moments give a trait, and work experience too** (owner, 2026-12-17, question 8). A hard moment is a related
  outcome he lives through or sees (A09 §4.11.1): a battle, a friend killed beside him. If he **survives it and is
  not broken** (his value and trait did not turn), he **gains a related trait**. That trait gives him a **high
  chance to pass through the next related hard moment** (the next battle). This replaces the old **field**
  experience (A09 §4.11.1, 3c).
  - **He also gains related work experience** (owner, 2026-12-17): *"if someone survives a battle, he must learn
    something from it."* The experience goes to the **work he was doing** (the farm boy: *Defend the wall*).
    So the **trait** makes him **steadier**, and the **work experience** makes him a little **better** at the work.
  - **How much (owner accepted, 2026-12-31):** much more than the time alone gives (a few hours = about 100 points). A hard moment
    gives a **jump**, like a story event, by its size (A09 §4.11.1): **small** about 1 week of steady work (about
    350 points), **medium** about 1 month (about 1,500), **large** about 3 months (about 4,500). For a farm boy at
    level 0, one large battle is a big step towards his first levels; for a veteran near level 60 it is small,
    because each next level needs more points.
  - **The owner's example:** a farm boy is sent to defend the wall. He survives the battle and sees his friend
    killed, but does not break. He gains a trait that lets him hold more easily in the next battle.
  - **Details (owner accepted, 2026-12-31):**
    - **One trait per kind of hard moment**, from A09's kinds: battle and death → **Blooded**; a patient dies →
      **Steady-handed** (healers); sins heard and deaths seen → **Unshaken** (priests); a cheat or a big loss →
      **Hard-nosed** (traders). The names are only examples.
    - **It can grow in steps:** surviving more hard moments of the same kind may raise it (**Blooded** →
      **Battle-hardened** → **Veteran**), each step lowering the chance to break (×0.8 → ×0.6 → ×0.4, the old A09
      factors). Gaining a step is a **chance** after each hard moment, not certain.
    - **The other side:** if he **does** break, he may gain a **bad** trait instead (A09 already names
      **Battle-scarred**: nightmares, more Stress), which makes the next hard moment **worse**.
    - **Starting characters** get these traits from their **background** (Aldric and Old Wat start as Veterans).
  - **How a hard moment is detected, by rules only (proposal, not decided yet; question 14):**
    1. **The outcome is tagged in the data.** (More detail, and the **known event types** that carry these tags,
       are in [A21](A21-default-knowledge-and-known-events.md), owner 2026-12-17.) Every action result and event that can be a hard moment carries a
       **kind** (battle and death, work accident, trade loss, a patient's death, sins and faith) and a **size**
       (small, medium, large, turning point, as in A09 §4.11.1). Nothing is judged on the spot.
    2. **The rules find who it touches**, as in A02 and EVENTS.md §1.6: the person it **happened to**; people who
       **saw** it (sight and hearing range; Observant helps them notice); people who **heard of it** later (only
       the small ×0.2 spill to others).
    3. **The rules check whether he broke:** the existing **outcome spill roll** (A09 §4.11.1), with his resisting
       traits, age and hard-moment traits. **"Not broken"** = his value and trait did not turn.
    4. **The rules apply the result:** not broken → a chance to gain or raise the hard-moment trait, and the jump
       in work experience; broken → the value turns, and maybe a bad trait (Battle-scarred).
    - **AI is optional:** only for AI-played characters, in step 3, the AI may say **what he blames** (A09 already
      allows it; the rules check it). Rule-run characters roll for blame.
    - **One battle = one hard moment per person**, using the **worst** thing he lived or saw (his friend killed
      beside him = large). The same for a siege day or a plague week. So a soldier rolls a few times per battle,
      not once for every death.
    - **Cost:** checks run only when a tagged outcome happens: rare on a normal day, a few rolls per person on a
      battle day; small next to the nightly memory check.

### 4.3 Jobs and ranks
**Jobs and ranks are two different things (owner, 2026-12-16):**

| | **Job** | **Rank** (a post) |
|---|---|---|
| What it is | A **name** people use to **recognize** what someone does (§4.4) | A **post** with power: captain, sergeant, guild master, mayor |
| How you get it | By **doing the work**: if you farm, people see a farmer. No one gives it | Only **given from above**, by a **superior** or **another authority** (the lord, the mayor, the guild) |
| Gives power? | **No.** It is only a label | **Yes**: the post's authority |
| Can it be faked? | **Yes**: he can claim a job he does not have | **Yes**: he can claim a rank he was never given |

- **Farmer is not a rank** (owner): it is a job. **Every rank is a post** given from above (owner).
- **Guild master is a post** given from above, **or by another authority** (owner) (for example the guild itself).
- **Faking (owner):** because jobs and ranks are known by **recognition**, a character can **pretend** to be a
  captain or a doctor. **(Proposal):** the lie holds until someone who **knows the truth** checks: the lord who never
  gave that post, a real member of the guild, or a person who sees he cannot do the work. A **forged commission**
  (ITEMS.md §3.9) makes a false rank more believable.

**A job definition (proposal):** says which **works and skills** people expect, and the **signs** others notice. It is
used for recognition, not as a limit. **A rank definition (proposal):** says what the **superior looks for** (a
captain should know *Patrol* well and have *Organize a patrol team*); the superior still **chooses**.

| Name | Job or rank? | Expected works | Expected skills | Signs others notice |
|---|---|---|---|---|
| **Carpenter** | Job | Craft wood (level 20) | *Joinery* | He makes tables, doors, carts |
| **Master carpenter** | Job: a name for a very good carpenter, in the **default job list** for recognition (owner, 2026-12-17). He can **say** he is a master carpenter; others **believe it or not** | Craft wood (50) | *Joinery*, *Fine joinery* | Fine furniture; takes apprentices |
| **Master engineer** | Job (proposal) | Craft wood (60), **iron craft** (40) | *Building siege engines* (to build a **ballista**) | He builds ballistas and cranes |
| **Farmer** | Job | Grow wheat (20), raise poultry (10) | — | He works fields, keeps chickens and ducks |
| **Soldier** | Job | Patrol (10), stand guard (10), drill (10) | — | He wears the lord's colours, patrols |
| **Scout** | Job | Track (30), move quietly (20) | — | He is good at **tracking** |
| **Sergeant** | **Rank** (given by the captain, proposal) | Patrol (30), drill (30) | — | He gives soldiers orders |
| **Captain** | **Rank** (given by the lord) | Patrol (50), command a squad (40) | *Organize a patrol team* | He leads soldiers |
| **Guild master** | **Rank** (given from above or by another authority, owner) | The guild's works, high | — | He leads the guild |
| **Apprentice** | **Rank** (a place given by a master, proposal) | — | — | He works and learns in a master's shop |

- **Anyone can do any work he knows** (owner's point 6). A soldier who knows *Craft wood* can make a table; he is not
  a carpenter by **job**, but people who see it may **think** he could be one.
- **Posts are given by a superior (owner, 2026-12-16):** a rank such as captain is **given by a superior
  character** (the lord, the mayor, the guild master) or another authority. In Chapter 1 and in later chapters, these superiors are
  **AI-played characters** (owner).
  - **He judges by what he knows (owner agreed):** the superior does **not** see the hidden numbers. He chooses by
    what he has **seen** the person do, what he has **heard** about him (his **perceptions**, §4.4), and how much he
    **trusts** him. So he can **misjudge**: promote a favourite, or pass over a quiet talent.
  - **Knowing which posts he can give is a skill (owner):** a superior knows which posts he has the power to fill
    because he has a **skill** for it (A19).
  - **Default skills at the start (owner):** at the start of the game, important characters get these skills
    **written in**. Example: the **mayor's** skill says **which posts** he can fill (guard captain, tax collector, …)
    and **how many** of each. So the AI cannot invent ranks he has no power to give.
  - **Details (proposal):** the skill also sets the **limit**: a captain can name **sergeants**, but not other
    captains. A poor judge of people chooses worse. Because it is a skill, a **new mayor** can also **learn** it in
    the post (by doing the work of a mayor, or being taught).
  - **Example: the new captain (owner, 2026-12-16).** A character is **promoted to captain**. The **previous
    captain does not like him**, so he will not talk to him or teach him how to be a captain. The new captain can
    still learn the captain's skills in other ways (A19 §4.6):
    1. **From a book:** he finds a book in the **library**, something like *"How to be a good captain"*;
    2. **From other people** who know how;
    3. **By watching** how the previous captain does his job.
    So a grudge is a **real obstacle** in the story, but not a wall: the character has to find another way.
- **Being paid** for a work (the A10 job list's wages) comes from a post or from customers: details later.

### 4.4 Recognition: "he might be a carpenter" (owner's points 3–5; decided 2026-12-16 and 2026-12-17)
- **Each character knows some job definitions**, partly or fully. This is **knowledge in his memory**
  (MEMORIES.md decision 9), set by his **background** at the start:
  - **common jobs** (carpenter, farmer, baker, soldier, priest, smith): known to **everyone**; this is the
    **default job list** (owner, 2026-12-17);
  - **special jobs** (scout, engineer, fence, guild master): known only by people with a **related background** (a
    soldier knows scouts; a merchant knows fences) (owner, 2026-12-17).
- **Job knowledge never fades** (owner, 2026-12-17): the job definitions a character knows from the start, **and
  those he learns later** in the story, are a memory that **cannot fade**. The **guesses** made with them (*"Corin
  might be a scout"*) are ordinary memories and **fade as usual** (owner).
- **Cost:** no problem. Job knowledge is limited by the number of jobs in the world (about 30–50 in Chapter 1, plus
  invented ones), so it stops growing; it needs **no nightly fading check**; it can be stored as a list of job ids
  (a few bytes per character).
- **The lookup (no AI):** when he notices that someone is good at a work (he sees it, or is told), he checks the
  **signs** of the jobs he knows: *"Corin tracks well → Corin might be a scout"* (soldier background) or nothing (a
  baker sees only *"Corin is good at following tracks"*).
- **The result is a perception**, "fairly sure" or "unsure", stored in memory. It can be **wrong**: a soldier who
  makes tables is not a carpenter.
- **Learning job definitions:** by being told (*"a man who tracks like that is a scout"*), by seeing a known
  scout at work, by a new job (a soldier's background is added when someone joins the army).
- **What it is used for:**
  - **who to ask:** *"I need a table: who is a carpenter?"* (A08 intents);
  - **hiring and promotion:** the lord looks for someone he believes can organize a patrol;
  - **prices:** the people who know an item's price are those who know its **works** (A18 §5.4: the tailor and the
    cotton grower know the cotton price);
  - **story:** a man hiding his past is recognized by his skills (a deserter who patrols like a soldier).

**Two ways to recognize a skilled worker (owner, 2026-12-16):**
1. **He sees what was made.** A very fine piece (an astonishing violin, a beautiful table) makes him think *"the
   maker might be a carpenter, and a good one"*, even if he never saw the man work.
2. **He watches him work.** Only when the worker has **high work experience**: his skill shows in how he works
   (sure hands, fast and clean). So even without seeing the finished violin, the watcher thinks *"his handwork is so
   skilful, he might be a carpenter"*. A beginner's work looks like ordinary work and tells nothing.
   **It also depends on the watcher** (owner, 2026-12-17): his **related traits** and his own **work experience in
   the same work**. People who are good at this work themselves **know how good the work is**: an old carpenter sees
   at once that a young man planes like a master; a baker watching the same man sees only "a man planing wood".
   How it works (approved by the owner, 2026-12-17): the chance to recognize rises with the watcher's work level in that work (or a close
   one), and with traits such as **Observant** (Oblivious lowers it); a watcher with no experience in the work needs
   the worker to be **very** high before he notices anything. An expert's judgement is also **surer** ("sure" or
   "fairly sure"; a layman's "unsure").
- **Higher experience = easier to recognize**, and more likely to be judged "good". The result is still a
  **perception** and can be wrong (owner). How high "high" is, and the exact chances, are a **(proposal)** for later.

### 4.4a Self-recognition: "I am a good smith" (owner, 2026-12-31)
**The owner's rules:**
- **The definition of a master** (what makes a *good* or *master* smith, tailor, swordsman…) is part of the
  **knowledge system**: each job's definition says what a good and a master worker can do (default knowledge,
  [A21](A21-default-knowledge-and-known-events.md), [MEMORIES.md §1.1](../MEMORIES.md)). This gives the player a
  **clear goal**.
- **Self-recognition** for the player and for characters: **at the moment he receives praise or criticism, or makes a
  great piece** (changed by the owner 2026-12-31; was: every night or at a special moment), the rules check
  his **memories** of two kinds:
  - **what others say about his work** (his reputation): *"Until today, Elsa, Ann and two other girls have told me
    the clothes I made are very comfortable."*
  - **what he has done**: *"Today I finally made a really sharp sword; I tested it, and it cut the spear of the
    guard."*
- The rules compare these memories with the **job definition he knows**. If they **pass**, he says to himself *"I
  am quite a good smith"* (or *"a master smith"*) and gains a **job-name trait**: **Good smith**, **Master smith**…
- **The trait gives no other bonus**, only **confidence about his work**.
- **Proud** people pass the check **more easily**; the opposite (**Humble**, a proposal in TRAITS.md) **less
  easily**.

**How it works (proposal):**

| Part | Rule (proposal) |
|---|---|
| **Levels** | **Depends on the job** (owner, 2026-12-31): each job's definition lists **its own** titles, in order, and what each needs. **No fixed maximum** (owner). Each title must have **clearly different proofs** from the one below it (proposal). Examples: a farmer only *Good farmer*; a smith *Good smith* and *Master smith*; a swordsman *Good fighter*, *Fine swordsman*, *Blademaster*; a messenger none |
| **Common and special knowledge of titles** (owner, 2026-12-31) | In **common knowledge** (what everyone knows, A21 two layers) a job has **at most 3** titles. **Further titles** are **specific knowledge**: only people with a related background know them (a sword master knows the higher ranks of swordsmanship). **Owner accepted (2026-12-31):** a character can **give himself** only a title he **knows**, and others can **recognize** only titles they know |
| **Titles are not posts** (owner, 2026-12-31) | A **post** given by an authority is stored in **memory** **and** as a **real item**: an **identification document** (a letter of office, a guild certificate). So a character **knows the difference** between what he believes he is and what he was given. *Almond may think he is good enough to be a professor, but the authority did not make him one: his document says only assistant teacher.* (A forged document is possible: `forge`, ACTIONS.md.) |
| **What the definition asks** | A few **proofs** from memory. **Moved to the knowledge system** (owner, 2026-12-31): see [A21 §10](A21-default-knowledge-and-known-events.md) (question 16 there) |
| **Who counts: the receiver's traits** (owner accepted, 2026-12-31) | Not everyone judges praise clearly. With **no** related trait, every praise counts **×1**. **Observant**: an expert's praise ×2, a friend's or lover's ×0.5 (he sees that they may only be kind). **Oblivious**: ×1 for all (he can't tell the difference). **Trusting**: a friend's or lover's ×1.5. **Paranoid** or **Cynical**: a friend's or lover's ×0.3 (*"they only say that to please me"*). **Proud**: needs one proof fewer. Several traits **multiply** |
| **Love bias: the giver's side** (owner accepted, 2026-12-31) | People who love or like someone **judge his work better** than it is, so they **praise more**, sometimes undeserved: their opinion of his work gets a bonus: **lover or close family +20**, **friend +10**, **someone they dislike −10**. An **Honest** person still praises only what he believes, but the bias changes what he believes |
| **Traits that cut love bias** (owner, 2026-12-31: some traits must **reduce** it, never remove it; details accepted 2026-12-31) | **Fair** ×0.5 (he tries to judge the work, not the man); **Observant** ×0.5 (he sees the real quality); **Honest** ×0.75 (he wants to speak true); **Cynical** ×0.75; a judge who **knows the work well** (high work level in it) ×0.5. They **multiply**, but the bias never goes below **×0.25** of its size, so love always colours a little. (Traits that **raise** it: **Trusting** and **Kind** ×1.25) |
| **Other reasons to praise or run down work** (owner accepted, 2026-12-31) | Besides love bias, existing rules make people praise or criticize, **truly or falsely**: **opinion** of the person (A09; ACTIONS.md §2.4); **Deceitful / Schemer** false praise to hide plans, **Honest** true words, **Cautious / Craven** mild words (A08 §4.5.1); **flattery** before a request (A08 §4.6); **courting** (A14); **Jealous** runs down a rival's work (TRAITS.md §2.2); **Angry / Vengeful** harsh words; **haggling**: the buyer runs the goods down, the seller praises his own (A18 §7.3); **Kind** praises to comfort |
| **Praise and criticism are memories with a reason** (owner accepted, 2026-12-31) | Each is stored with **who said it and why it seemed to be said** (MEMORIES.md decision 3). The **receiver** judges the reason by his traits, as above: an **Observant** man sees flattery and haggling for what they are and counts them **less**; an **Oblivious** one counts them at face value. **Criticism from a rival or a haggler** counts against his title **only if he believes it** |
| **Proud and Humble** (owner accepted, 2026-12-31) | Proud: needs **one proof fewer**. Humble: needs **one more** |
| **It is a perception** | It is what **he believes** about himself. It can be **wrong**: a Proud man with kind friends may call himself a master while his work is middling. His real work level does not change |
| **Losing it** (owner accepted, 2026-12-31) | Only through **new failures or criticism** he believes (from people who know the work), checked **at that moment**; Humble people lose it more easily. A title is **not** lost just because old praise **fades** from memory, so **no night check** is needed |
| **"Confidence about his work"** (owner accepted, 2026-12-31) | No bonus to the work itself. Effects follow **the step**, not the title's name (owner accepted, 2026-12-31): **any title** gives some confidence, **the job's top title** the most. Its effects: he **tells** others he is a master (a claim, believed or not, §4.3); he asks **higher prices** (A18 §4.2 seller's factor); a **failure** in that work hurts him **more** (Ashamed one level higher) |
| **When it is checked** (owner, 2026-12-31) | **At the moment** of: praise or criticism of his work (heard himself, or **second-hand**: *"Hedda says your bread is the best"*, counting **half**); or finishing an **excellent piece**. **No night check.** At most **one title gained per conversation or scene** (ten praises at a festival add up, but the title comes once) |
| **Cost** (owner accepted, 2026-12-31) | Each character keeps a small **counter per work**: weighted praise points (after the receiver's traits and love bias) and the number of excellent pieces. Each event adds to it, then **one comparison** with the next title's proofs (only the **next** title is checked). About 50–300 events a day in Chapter 1, spread over the day; cheaper than a nightly check of everyone; no AI |

This is the owner's answer to option (a+): instead of a title shown by the game, the **character gives it to
himself** from what he remembers.

### 4.5 Knowing a work (owner's point 6; how he learns it is a proposal)
A character **cannot do a work he does not know.** He knows a work by:

| Way | Example |
|---|---|
| **His background** (at the start) | A farmer's son knows *Grow wheat* and *Raise poultry* |
| **Being taught** (`ask_to_teach`, an apprentice, a sergeant drilling recruits) | The sergeant shows a recruit how to patrol |
| **Watching** someone do it a few times | A farmhand who helps at the stall learns *Run a market stall* |
| **A book or written orders** (needs Reading) | *The garrison's patrol orders* |
| **Being told the steps** (often an **order** from a superior) | *"Walk the walls, check the gate, report to me."* Simple works only. **The owner's example (2026-12-17):** the captain sends a farm boy to **defend the wall** and tells him where and how; now the farm boy **knows** the work *Defend the wall* |
| **Making it up** (point 11) | The player designs a new work (§4.6) |

- A newly learned work starts at **experience 0**; he can do it, but badly.

### 4.6 New jobs and new works (owner's point 11; decided 2026-12-16 and 2026-12-17)
- **The player** names a new work or job in a simple editor: its **steps** (existing actions), the **skills** it
  needs and teaches, and for a job the **works and skills** that make it.
- **An AI-played character** can do the same: the AI writes it, and the **rules check it** (only existing actions,
  in a sensible order), as for ideas (IDEAS.md §3.2–3.3).
- **Only the player and AI-played characters** can create a new job, work, title or post. **Rule-run (non-AI)
  characters cannot** (owner, 2026-12-17). They can still **learn** and use one that others made, and **accept** a
  title or post.
- **It is not real until others know** (owner): at first it lives only in the creator's memory. It **spreads** like
  any knowledge: he tells people, teaches the work, or others see him do it.
  - A new **work** is real for each person who **knows** it (he can do it).
  - **A new job name only spreads person by person** (owner, 2026-12-17; option D): each person who learns it (told,
    taught the work, or sees it done) knows it **forever** (job knowledge never fades). There is **no switch** that
    makes it common knowledge or adds it to the default job list, **not even at the time jump to the next chapter**:
    it lives on in the memory of the people who know it, and they carry it into the next chapter. That is enough
    (owner).
- **New titles and posts (owner, 2026-12-16):** the player or an AI-played character can also make a **new
  title** or a **new post**, **even if he has no authority**.
  - **How this fits "every rank is given from above" (owner, 2026-12-16: "that's my whole idea"):** a post made by
    someone without authority is real
    only for the people who **accept** it. Example: a man forms his own band and names one follower *"captain of the
    band"*: his followers obey, but the lord does not recognize it. If a person with power later **accepts** the
    post, it becomes official in his domain (the same idea as question 7). Claiming such a post outside the group
    is close to **faking** a rank (§4.3).
  - **He must persuade people (owner, 2026-12-16):** making up a new job, title or post is free, but it only matters
    if he **persuades** someone to take it on or follow it. **If he is nobody, no one will be persuaded.** People
    follow him only if they have **a reason**: for example **trust** in him, **money** (he pays them, like hiring
    mercenaries) or **fear**. These are **only examples**: there can be other reasons too (owner).
- **Example:** the player invents *"Night watch on the river ford"* (a work: walk the bank, observe, light the signal
  fire). He teaches it to three militia men. Now they can do it, and it can open a skill, *Reading the river at
  night*.

### 4.7 What is removed from A10 (owner's point 12)
- The **12 fields** (Soldiering, Craft, Trade, …) and their numbers.
- The **numbered skills** under the fields (Smithing 70, Bargaining 40, …): their meaning moves to **works** (with
  experience) and **skills** (A19).
- The **working level** (skill + field × 0.5).
- **Lifestyle traits gained at 70:** replaced by **perk** skills (A19) opened by work experience (question 9).
- **Kept from A10:** the **job list** (§4.2, about 50 jobs in 10 groups; the owner said "about 30": all are kept),
  natural actions as a guide, ranks, starting positions (P), the faith jobs and their special actions.

### 4.8 What changes in other documents when this is Final (proposal)

| Where | Change |
|---|---|
| ACTIONS.md | `patrol` (and maybe `guard`, `hunt`, `work`) stop being single actions and become **works**; `work` becomes *"do a work"* |
| A08, A12, A17 | Work intents point to a **work** (*"patrol the walls"*, *"run my stall"*) |
| A09 §4.11.1 3c, Q9 | Experience that hardens opinions: from **hard-moment traits** (Q8), not fields; hard moments also give related work experience |
| A13 | *"his lifestyle skill"* → a work he likes |
| A18 | **Trading** is a common work; **Bargaining** and **Appraising** are perk skills with their own skill experience (Q10, decided); *related people* = those who know the item's works |
| A19 | Skills open by **work experience thresholds** (done in A19 already) |
| A10 §4.2 | The job list: **sergeant, captain, knight** (and apprentice) move to a separate **list of ranks**; the "Rank" number on jobs is removed (owner 2026-12-16: every rank is a post) |
| A12 §3.7.1 | The chance to get **a rank or post**: from the **superior's perception** of him (his work as seen, trust), not A10's field level |
| PLAN.md §2 (pillar 1), §6.4 | "Rank is earned, never given" → **rank is given by a superior** for merit and favour; the player **starts without** it |
| ITEMS.md §3.9 | A **forged commission** helps a character fake a rank |
| PLAN.md §6.1 | The five **core skills** (Diplomacy, Martial, …): keep, replace or work out from work experience? (A10 Q10, still open) |
| ITEMS.md §5 | Recipes are used inside works; know-how skills unlock them |
| PLAN.md, STORY.md | The game covers **about 20 game years**; time jumps between chapters (PLAN.md open questions 1–2, STORY.md §2); **Chapter 2 starts 1 year after Chapter 1** (Q12; STORY.md open question 4) |
| TRAITS.md | The new trait **Chosen One** (the player can see exact numbers) |

### 4.9 Size and cost (proposal)
- **Chapter 1:** about **30–50 jobs**, **60–100 works** (2–4 per job, many shared), **60–100 skills** (A19).
- **Each character:** knows 5–15 works (with a number each), 3–15 skills, and 10–40 job definitions. For 100
  townspeople: a few thousand small entries.
- **Night checks:** only works he did that day (experience, skill chances). The lookup is a few comparisons. No AI
  except when an AI-played character invents a new work or job.

## 5. Recommendation (proposal)
1. Use the **three words** with one meaning each: **job** (a recognized name), **work** (a set of actions with
   experience), **skill** (learned, A19) (§2).
2. **Works** are data entries with steps, needs, time, results and the skills they can teach (§4.1).
3. **Work experience 0–100**, no shared levels: each skill sets its own number; the number gives success chance,
   quality and recognition (§4.2, decided 2026-12-16).
4. **Jobs** list the works and skills for each rank; posts are given by someone with power (§4.3).
5. **Recognition** is knowledge in each character's memory, set by background, learned in the story (§4.4).
6. **New works and jobs** are real for those who know them; a job is public when enough people know it (§4.6).
7. Remove A10's experience system; keep its job list (§4.7).

## 6. Questions for the owner
1. ~~**The three words** (§2)~~: **Decided 2026-12-16:** yes, **job**, **work** and **skill** each have one
   meaning (owner).
2. ~~**Skill experience** (point 10)~~: **Decided 2026-12-16:** both, by kind: it makes the skill work better
   (know-how: fewer failures, better quality; perk: less extra Tiredness; strategy: chosen more often after
   successes), and enough of it may teach an advanced skill. Details in [A19 §4.9](A19-skill-system.md) (owner).
3. ~~**How big is a work** (§4.1)~~: **Decided 2026-12-16:** a few **broad works** per job (*Craft wood*, with
   many recipes inside), not many small works (owner).
4. ~~**Work experience** (§4.2)~~: **Decided 2026-12-16/17:** work **levels 0–100** with experience points under
   them; **1 point per 10 game minutes** × the work's rate, added at the end of a stretch of work; default pace level
   20 / 50 / 80 after 2 / 8 / 20 years (a craftsman, 10 hours a day, about 300 working days a year), each next level
   from **one curve**; **no shared levels**: each skill sets its own level to open (a few works open skills by a
   story event, a teacher, or owning a tool or place); fading starts after **one unused year** and drains the
   points inside the level to zero in half a year, never a whole level; the game covers about **20 years**; story
   events speed up the player and AI-played characters; Chapter 1: **about 2 skills** per person (Quick Learner
   more; Slow Learner, Lazy fewer); exact numbers seen only with **Chosen One** (owner). Details in §4.2.
5. ~~**Job ranks and posts** (§4.3)~~: **Decided 2026-12-16:** **every rank is a post** given by a superior
   (AI-played) or another authority (a guild master), who judges by what he **knows**, not hidden numbers; knowing
   **which posts he can give** is a skill (a **default skill** for the mayor at the start); **a job is only a name**
   for recognition (farmer is a job, not a rank); both **can be faked** (owner). *Master carpenter* is **a job name**, in the **default job list** for recognition; a character can
   tell others he is one, and they believe it or not (owner, 2026-12-17).
6. ~~**Recognition** (§4.4)~~: **Decided 2026-12-16/17:** **common jobs** are known to everyone (the **default job
   list**); **special jobs** only by people with a related background; a skilled worker is recognized by **seeing
   what he made** or **watching him work** (only with high work experience, and it depends on the watcher's
   related traits and own experience in that work); **job knowledge never fades**, but
   the **guesses** made with it fade as usual and can be wrong (owner).
7. ~~**A new job becomes public** (§4.6)~~: **Decided 2026-12-16/17:** the **player or an AI-played character** (not rule-run characters),
   even **without authority**, can make a
   **new title or post**; it is real **only for those who accept it** and becomes **official** when a **person
   with power** accepts it; he must **persuade** people. A new **job name** only **spreads person by person**
   (option D) and never becomes "common" by a rule, not even at the next chapter: the people who know it carry it
   on (owner).
8. ~~**Hard moments** (§4.2)~~: **Decided 2026-12-17/31:** a hard moment he **survives without breaking** gives a
   **related trait** (a high chance to pass the next one) **and** a jump of **related work experience** (small ~1
   week, medium ~1 month, large ~3 months of steady work); one trait per kind (**Blooded**, Steady-handed, Unshaken,
   Hard-nosed; names are examples), growing in steps (**Blooded → Battle-hardened → Veteran**, ×0.8 / ×0.6 / ×0.4,
   each step a chance); if he **breaks**, maybe a bad trait (**Battle-scarred**); starting characters get them from
   their **background** (owner).
9. ~~**Lifestyle traits** (TRAITS.md)~~: **Decided 2026-12-31:** option **(a)**: replaced by job name, work
   experience and skills (mostly perks); Mystic becomes a personality trait (proposal). Instead of a title shown by
   the game (a+), the character gains a **job-name trait** (*Good smith*, *Master smith*) by **self-recognition**:
   a check of his memories (praise, great work) against the **master definition** in the knowledge system; no
   bonus but confidence; **Proud** passes more easily (owner, §4.4a). The details of §4.4a were decided in Q15 (2026-12-31).
10. **Bargaining and Appraising** (used in A18): are they **works** (with experience) or **skills**?
    **Partly decided 2026-12-31: option D** (owner): **Trading** is a **common work** that **everyone knows**
    (A21 common layer): everyone buys and sells, so everyone gains Trading work experience; a merchant just does
    much more. **Bargaining** and **Appraising** are **perk skills** that grow from Trading, each with its **own
    skill experience** (A19 §4.9), so they can grow apart (a haggling fishwife who cannot judge silver). Bargaining
    gains from haggling; Appraising from judging goods and later learning the true price, only for goods he deals
    with often. A craftsman still judges his own goods by his own work. **Selling gains more than buying**, and a
    **bigger deal** (more money) gains more. Both skills have an **advanced version** (owner).
    **Also decided 2026-12-31** (owner accepted the proposals):
    - **Unlock:** Bargaining and Appraising at Trading level **5**, so a farmer who sells at market can gain them.
    - **Experience per deal:** the time points × **1** for selling or haggling, × **0.5** for buying; × **1** for a
      small deal (under 1 silver), × **2** for a medium one (1–10 silver), × **3** for a large one (over 10 silver).

    **Still open, left for later** (owner): the details of the two advanced versions. Saved proposals:
    - **Advanced Bargaining: *Master Bargainer*** (needs Bargaining 60): may haggle a **second time** after a failed
      haggle, and senses roughly how low the seller can go (his floor, A18 §7.3).
    - **Advanced Appraising: *Connoisseur*** (needs Appraising 60): guesses within **±10%** (not ±30%), judges goods
      **close to** his own (all metalwork, not only swords), and has a good chance to spot **fakes**.
11. ~~**Which actions become works** (§4.8)~~: **Decided 2027-01-01:** the list of works below, with Socializing
    and Trading; **Fighting** is one work plus **weapon skills** (option C) (owner). The details:
    **2026-12-31:** the **social actions** also get a **work** of their own, like *Schmoozing*,
    because many careers live by it (owner's examples: PR, a prostitute; in the game: innkeeper, courtesan, envoy,
    priest, con man). **Decided 2026-12-31** (owner):
    - **Name: Socializing.**
    - **Actions:** `chat`, `persuade`, `invite`, `comfort`, `apologise`, `give`, `ask_favour`, `court`, `bribe`,
      **and** `threaten`, `blackmail`, `insult`, `provoke`.
    - **A common work, like Trading:** everyone knows it; small talk gains a little; talk with a goal and talk
      for a living gain the normal rate.
    - **Traits still matter:** a **Shy** person gets **Stress** from these actions (by action, below) and has a
      **higher chance of a worse result**. If he keeps doing them, the system **pushes him to change**: painful,
      but he may **lose Shy** and **gain a negative trait** (Cynical or similar).
    - **Skills:** *Silver Tongue* (persuading works better), *Good Listener* (people tell him more news and
      secrets), *Pleasant Company* (opinion grows faster from `chat` and `invite`).
    **The push to change, by action (owner, 2026-12-31; replaces "more Stress doing Socializing work"):**
    **every action that belongs to Socializing** adds pressure (Stress) to a **Shy** person, at work or not (a
    feast, a report to the lord); if it goes on, the pressure **clashes** with the trait. Shy people therefore
    choose these actions less, and the ones who keep doing them have a reason (forced, money, love).
    **Taciturn** gets **no Stress** from them: he is at ease, just says little (TRAITS decision 14), so nothing
    pushes him and **Taciturn stays**. Numbers (owner accepted, 2026-12-31):
    - **Stress per action for a Shy person:** small talk (`chat`, `invite`, `comfort`, `give`) **+1**; talk with a
      goal (`persuade`, `ask_favour`, `court`, `apologise`, `bribe`) **+2**; hard talk (`threaten`, `blackmail`,
      `insult`, `provoke`) **+3**. It fades the normal way.
    - **Habit:** each such action raises his **Company** value (A09 §4.6) by **+0.2**; above −10, Shy may be lost
      (20% a night, A09 §4.11.2).
    - **Hurt:** each such action done at **Stress 60+** lowers another value by **−0.2** (Kindness for a Kind
      person, Trust for a Trusting one…); then the chances table below decides what changes.
    **Decided 2026-12-31 (owner): it depends on the person, and all of it is by chance.** His traits set the
    chances: e.g. a **Kind** person has a **high chance to lose Kind** and a **lower chance to gain Cold**. **Some
    traits can't be together**, not only the opposite pairs: nobody is **Kind and Cold**, or **Kind and Bitter**.
    So a trait that clashes with one he has can't be gained until that one is lost.
    The chances (owner accepted, 2026-12-31; when the hurt reaches the line, one roll picks the change):

    | He has | Most likely | Less likely |
    |---|---|---|
    | **Kind** | Lose Kind (60%) | Nothing yet (40%); after Kind is lost: Cold or Bitter |
    | **Trusting** | Lose Trusting (60%) | Nothing yet (40%); after: Paranoid |
    | **Proud** | Cold (50%) | Bitter (30%), nothing (20%) |
    | **Gregarious** (gained from the habit) | Nothing (60%) | Bitter (40%) |
    | **None of these** | Bitter, Cold or Paranoid (30% each) | Nothing (10%) |

    The clash list (owner accepted, 2026-12-31; beyond the opposite pairs): **Cold** clashes with Kind and
    Gregarious; **Bitter** clashes with Kind and Content; **Paranoid** with Trusting (already its opposite). The
    TRAITS table gets a **"Can't be with"** column next to *Opposite*.

    **New trait idea (owner, 2026-12-31): Dissociative Identity.** A person with this trait can have **multiple
    personalities**. **Decided 2027-01-01** (owner accepted all seven proposals; the player can have it):
    1. **What a personality holds:** its own personality traits and concept values; the clash rule holds
       **inside** each personality, not across them. Body traits, work experience and skills are **shared** (one
       body); a personality may refuse to use a skill.
    2. **How it starts:** rarely from birth or background (set for some story characters); or from **extreme hurt**:
       a new line in the chances table: at very deep hurt (Stress near 100 for a long time) a **small chance (5%)**
       that instead of losing Kind she **splits**: the new personality takes Cold or Bitter, the old one keeps Kind.
    3. **Switching:** by chance, raised by **Stress** and by a **stimulus** linked to the hurt (a place, a person, a
       kind of talk).
    4. **Memories:** each memory is tagged with the personality that was present (MEMORIES.md); some are shared,
       some are missing or half there (*"I lost the evening"*).
    5. **Perception:** others see different traits on different days and are confused; an Observant watcher or
       someone close may slowly understand.
    6. **Who:** AI-played characters first (the AI writes both sides); a simple rule-run version (trait sets and
       switching only) is possible. **The player can have it too** (owner, 2027-01-01): during a switch the game
       takes control (the other personality is played for him), and he may lose an evening and learn later what
       "the other one" did.
    7. **Tone:** written with care, as a way a hurt person survives, not as a "madman" or "evil twin" trick.
    **The list of works (owner accepted, 2027-01-01):**

    | Group | Works | Actions inside |
    |---|---|---|
    | **Soldiering** | Patrol, Guard, Scout, Escort, **Fighting** | `patrol`; `guard`, `watch`; `scout`; `escort`; `attack`, `brawl`, `challenge`, `ambush` (`train` also gives Fighting experience) |
    | **Crafts** | One work per craft: Smithing, Carpentry, Baking, Tailoring… | `make`, `repair` with that craft's recipes |
    | **Land** | Farming, Animal keeping, Hunting, Fishing, Gathering | `farm`, `tend_animals`, `hunt`, `fish`, `gather` |
    | **Trade** | **Trading** (Q10) | `buy`, `sell`, `barter` |
    | **Social** | **Socializing** (above) | the social actions listed above |
    | **Care** | Healing | `treat` |
    | **Office** | Tax collecting, Keeping order, Messenger | `collect_tax`; `arrest`; `deliver` |
    | **Shadow** | Thieving, Spying | `steal`, `break_in`, `sneak`, `hide`; `follow`, `eavesdrop`, `search` |
    | **Faith** | Priestly duties | `pray` and the faith actions (A10) |

    - **Not works:** daily life (`eat`, `sleep`, `go_to`, `rest`, `relax`, `recall`).
    - **One action can belong to several works** (`make` in Smithing and Carpentry; `watch` in Guard and Spying);
      the experience goes to the work he is doing at the time.
    - **`work` becomes "do a work"**: he picks which work (*"patrol the walls"*, *"run my stall"*). A narrow work
      given by an order (*defend the wall*, Q8) belongs to its group.
    - **Fighting (option C, owner 2027-01-01):** **one work, Fighting** (general fighting sense), **plus know-how
      skills per weapon** (*Sword*, *Spear*, *Bow*, *Axe*…), each with its own skill experience (A19 §4.9). A veteran
      spearman with a sword is clumsy but not helpless.
12. **The time jump between chapters** (§4.2): experience of the years that passed is added at once, by the work he
    did, plus a few skill chances?
    **Partly decided 2027-01-01 (owner): the player** gets options at the jump, **like the character creation** of
    Chapter 1: he goes on building his character years later, but **limited by and based on what the character
    experienced in Chapter 1**. **Chapter 2 starts 1 year after Chapter 1** (owner, 2027-01-01). **The rest is left for later** (owner): Chapter 1 must be published first, "this
    is the real deal". Saved proposals for then (not decided): rule-run characters take the work of their job or
    post at the end of the chapter; AI-played ones from a short AI summary of their years; experience in one
    calculation (main work at the default pace, side works 20%, unused works fade); one roll per skill whose level
    he passed; skill experience +20 a year for skills used; maybe trait-change rolls too.
13. **The trait Chosen One** (§4.2): what else does it do, besides showing exact numbers? Can only the player have
    it?
    **Partly decided 2027-01-01:** **only the player** can have it, and only **by chance**: he **might** get it, it is
    not sure (owner). **When (owner, 2027-01-01): both**: a small chance at **character creation**, and a rare
    chance **during play** (e.g. surviving a very hard moment, a strange dream at a shrine, meeting a mystic).
    **At creation (owner, 2027-01-01):** only a player whose random **total of attribute points** (TODO §1f) lands
    at the **very top or the very bottom** gets a chance (first said 1%; corrected below). E.g. if the total can be up to 90: the top band
    is **85–90**, the bottom band **5–10**. So both the luckiest and the unluckiest start can be "chosen".
    **Corrected (owner, 2027-01-01):** the aim is **1 in 100 players overall**. The total is **rolled once,
    evenly**, from 0 to the maximum; **the maximum is not decided** (90 was only an example). So the bands and the
    chance inside them must give 1% together (band share × chance inside = 1%). **Narrow bands (owner,
    2027-01-01):** the **top 2.5% and bottom 2.5% of the range** (5% of players), with a **20%** chance inside.
    With a maximum of 90: about 0–2 and 88–90.
    **It has a small story meaning** (owner, 2027-01-01): he is "touched by fate" in the world. Proposal for what
    that means in Chapter 1 (not decided): a **Mystic** or a priest who meets him has a chance to **sense**
    something (*"There is something on you, child"*), which gives them a perception of him, not the truth; a few
    story events (a dream, an omen) may react to it; it gives **no power** besides the sight of numbers.
    **The rest of Q13 is left for later** (owner, 2027-01-01): Chosen One is an **add-on**, not the main part. Left
    open: what the story meaning is exactly, how he gains it in play, and whether he can refuse the sight, turn it
    on and off (a setting), or must keep it.
    **How the player gains it during play is left for later**, maybe after Chapter 1 is published (owner,
    2027-01-01). Saved proposal: rare moments (near breaking, a dream at a shrine, a mystic, near death), about 1%
    each, at most once per chapter, shown by a short scene.
    Still open: the chance during play, and whether it does anything else ((a) nothing, (b) a price, (c) a story
    meaning).
14. **Detecting a hard moment by rules** (§4.2, proposal): outcomes tagged with kind and size in the data; the
    rules find who lived, saw or heard it; the A09 spill roll decides "broken"; **one hard moment per person per
    battle** (the worst thing he saw); AI only for what an AI-played character blames?
    **2026-12-17:** the owner accepted the base of the tagging idea and added **known event types** (default
    knowledge, declarations, plans, temporary traits, music); that part moved to its own report,
    [A21](A21-default-knowledge-and-known-events.md). **2026-12-18:** **when** a hard moment is rolled is decided in
    [A21 §9.3](A21-default-knowledge-and-known-events.md): one roll per person **after each fight** (the worst thing
    he lived or saw), each night in a siege, each week in a plague (owner). Still open here: the four steps.
    **2027-01-01 (owner):** **most young people are changed by their first battle** when they see others die in
    front of them: it matches the real world (so the high chance, e.g. 91% for a 17-year-old, is right). But
    **not all become Craven**: some become **Craven**, some **Cold**, some a **violence-hater**. How the break picks
    the change is open (proposal in chat: one roll by his traits, like the Socializing chances table).
    **The owner's change to the steps (2027-01-01):** when a hard moment **breaks** him at **large** or **turning
    point** size:
    1. **It becomes a memory that never fades** (MEMORIES.md already has "Life-changing: almost never fades").
    2. **It gives him a life goal** (A12 §3.9; the owner's word is *life goal*, not *job*): **revenge** if his lover
       was killed; **become a powerful man** if the lord took his parents' farm; **never be cheated again** if he
       lost all his savings to a cheat.
    3. **A period of vulnerability:** for a while he is **changed more easily by the people he looks up to**.
       After the first battle most of the militia are afraid, but if their leader, **trusted** by his soldiers,
       makes a speech to encourage them, they may pull themselves together again.
    **Life goal (owner, 2027-01-01, option b, the current A12 design):** **certain at a turning point**; A12's
    **60%** after a large break (so life goals stay few); if he already has one, A12's rule to change it applies.
    Proposals (not decided): the window lasts **7 days** (large) or **30 days** (turning point); changes
    from people he looks up to (high opinion and trust) are **×2** in it; a new group action **`rally`**
    (Socializing): each listener's chance by the leader's Socializing level, the listener's trust in him and his
    fame; success = courage +10 (×2 in the window); it works both ways (a Cold sergeant pushes towards Cold, a
    gentle priest towards the violence-hater path). The break's path roll (Craven, Cold, violence-hater, rage) gives
    the first direction; the window can change it.
    **The character seeks help himself (owner, 2027-01-01);** proposals saved (not decided):
    - **Intent "find comfort"** (A12 intent): each day in the window a chance to act on it (50%; Gregarious 70%,
      Shy 30%, Proud 20%). Traits pick where: the person he looks up to or loves (`talk_to`, new action
      **`confide`**, Socializing); Zealous → the priest or shrine; Gregarious → a group at the tavern; Shy → one
      person or alone (`recall`, `pray`); Proud → only in secret; Paranoid → alone. **Bad ways:** drinking (Stress
      down, chance of Drunkard), a `brawl` (towards rage), the wrong person (a Schemer uses him, IDEAS.md). **The
      helper's answer:** kind words → recovery (×2); "toughen up" from a Cold veteran → towards Cold; refused →
      more hurt. Others may come to the **player** for help; a broken player gets options by chance.
    - **Intent "understand what happened"** (the owner's idea: *"what happened to me?"*): more likely for Cautious,
      Patient, Observant, Scholar; less for Impulsive. He uses `recall`, `ask_about` (people who were there), a
      veteran, the priest. **What he learns changes the blame** (A09 step 1), so the path: *"everyone shakes the
      first time"* → courage recovers; *"the captain's order was wrong"* → blames the captain; *"the enemy general
      ordered it"* → rage, maybe a revenge life goal; *"God's test"* → faith rises; *"my fault, I ran"* → the bad
      path, a better-self life goal; *"a traitor opened the gate"* → a story hook. **Answers can be false**
      (rumour, a lie, a Schemer): stored as **perception**. The unfading memory keeps a **reason**, and a new
      reason later **reinterprets** it. Others may ask the player *"Was it my fault?"*.
    **In-battle trauma responses (owner, 2027-01-02; the real-world four responses: Fight, Flight, Freeze,
    Fawn):** when someone **sees a teammate killed** in battle and has **no fighting or battle experience**:
    - **50%** gain **Stiffness** (Freeze): he can't do anything; he may also cry (**crying** = a visible sign of
      **Afraid level 3**, owner).
    - A **smaller chance** (proposal 15%) of **Dissociation**, then a second roll for its form: most **run from the
      battlefield** (Flight, `desert`) and ignore every command; some **fight by conditioned reflex** (Fight) and
      ignore every command; some **surrender** (Fawn).
    - **Stiffness and Dissociation go into the Event state group** (TRAITS §2.6): removed when the battle is over.
    - **Accepted proposals (owner, 2027-01-02):** the roll is **immediate** (not the after-fight roll); chances ×
      Blooded 0.5, Battle-hardened 0.25, Veteran 0.1, Brave 0.5, Craven 1.5, young 1.3; the form: Craven or
      Cautious → Flight, Impulsive, Vengeful or Cruel → Fight, Humble, Trusting or Shy → Fawn. **Ways out:** a
      trusted leader shouting his name or a friend grabbing him may clear Stiffness; a wound or an enemy in front
      of him may turn Freeze into Flight or Fight; **seeing others run raises the chance** for those near (a rout;
      Stress is morale in Chapter 1). **After:** Freeze, Flight or Fawn make the after-fight roll **worse** and give
      the memory a reason (*"I froze while Tom died"*); Flight = desertion (shame, punishment); Fawn = prisoner
      (ransom, questioning, changing sides); Fight by reflex may count as holding (a hero by accident).
    - **Sad level 3 also shows crying** (owner accepted, 2027-01-02), at another time and for another reason: in the
      battle it is fear (Afraid 3: shaking, sobbing, unable to move); after it, grief (Sad 3: quiet tears at the
      grave). The emotion's **reason** tells others which.
    - **The player (owner accepted, 2027-01-02):** the same rules, but a real hero feels fear and acts anyway:
      1. If he freezes, he always gets a **chance to break free**: one or two options by chance (*"Breathe… look at
         the banner"*, *"Grab Tom's spear"*); success by his traits, **never below 20%**, higher with Brave,
         Blooded or a trusted leader near.
      2. **Breaking free** counts as **holding**, with a bonus: courage rises, a better chance of **Hero of a
         battle**, and reputation from those who saw it.
      3. If he fails, the normal rules apply (freeze, flight, surrender); one life, no second try.
      4. He can **build a hero at creation**: background and traits (an old soldier's son, Blooded, Brave) lower
         the chance to freeze.
      A "Legend / Real" setting (the player's fear chances halved) was offered and **not chosen**.
    **A strategy skill for recovering others (owner, 2027-01-02):** the modern *Psychological Combat Casualty
    Care* (references/iCOVER.md), with a name that fits the late Middle Ages (proposal: **Steadying the Shaken**).
    Who learns it knows how to bring others back from **Stiffness** or **Dissociation**. **Untrained help (owner):
    yelling, shaking or comforting** a frozen person gives a **low chance to recover** and a **very high chance to
    make it worse** (proposal: 10% recover, 60% worse, 30% no change); this **replaces** the earlier "a trusted
    leader shouting his name may clear Stiffness". Proposal: six steps, about one minute, from iCOVER: **look him
    over** (not wounded; empty eyes, stiff, no answer) → **reach him** (eye level, grip his arm, say his name) →
    **give your word** (*"I won't leave you"*; stronger if rank is equal or higher, or he trusts the helper) →
    **ask plain things** (*"Who am I? What is in your hand?"*) → **before, now, next** → **give one task**
    (*"Pick up the spear!"*); two failed tries → take him away from the fight. Advanced strategy (proposal): **Rest
    Behind the Line** (BICEPS: short, at once, near his unit, expect recovery, simple needs, watched).
    **The steps are separate actions (owner, 2027-01-02, option b):** new actions such as **`examine`** and
    **`promise`**, which other works will use too (the helper does the steps one by one).
    **Decided 2027-01-02 (owner):** the name is **Steadying the Shaken**. The skill **creates a plan** (A08) for the
    steps: the six steps in order, `done_when` = he is no longer Stiff; **paused, not deleted**, when danger
    interrupts (back to the same step, or to *reach him* if too long passed); it ends early on success (then
    *give one task*); a novice may **slip into the habit** before each step (A19: chosen 20% at first). **New
    actions:** **`examine`** (look a person over), **`hold`** (physical contact, e.g. grip an arm), **`promise`**,
    **`yell`** and **`shake`** (separate, because other works and situations use them too; used without the
    skill they give the bad numbers). The plain questions and "before, now, next" are talk options inside
    `talk_to` and `tell`. Plan strategies are a type of strategy: [A19 §4.4.1](A19-skill-system.md) (owner accepted).
    **Changed (owner, 2027-01-02):** the first step (*look him over*) is **removed from the skill**. Instead, before
    using the skill he **must `examine`** the person first, to tell whether he is **wounded** or **Stiff**. So the
    plan has **five steps**: reach him → give your word → ask plain things → before, now, next → give one task.
    **Each finished step raises the chance to recover**, up to at most **60%**. **Every step rolls once** (owner,
    2027-01-02): after each step, one roll with the chance built so far; if he recovers, the plan ends there.
    **60% is the top for the whole try** (owner, 2027-01-02, option b), **even with trust** (owner, option b):
    each step done well adds **+4.5%**; **"give your word"** adds **double (+9%)** if the person **trusts** the
    helper or the helper's **rank is equal or higher**. A perfect try: about **52%** without trust, about **62%**
    with it. **Also accepted (owner, 2027-01-02):** a clumsy step +1.5%; a step is done well with 50% + skill
    experience × 0.5 (at most 95%); under heavy fire each step ×0.75; untrained `yell` or `shake`: 10% recover, 60%
    worse, 30% no change; a second try starts again at 0; after two failures he is taken away from the fight.
    **Without the skill (owner, 2027-01-02, option b):** the actions are open to everyone, but the player sees them
    only **by chance** (ACTIONS §2.4): the habits (`yell`, `shake`, soft comfort) score high in a panic, the step
    options low (Patient, Cautious, Kind raise it; high Stress lowers it; a **memory of seeing** someone do it raises
    it). A rule-run character without the skill has no plan, so the steps in order happen only by luck. **Anyone
    who does one of the steps correctly still gets a chance to recover the person** (owner): each correct step
    adds **half** (+2.25%; "give your word" with trust or rank +4.5%) and rolls once. Doing the steps gives a
    chance to **learn the skill** (A19: by doing, by seeing).
    New four steps (proposal): tag; find who it touches; roll the break; apply: not broken → trait and work
    experience; broken small or medium → the value turns; broken large or turning point → unfading memory, life
    goal, window, path roll.
15. ~~**Self-recognition details** (§4.4a)~~: **Decided 2026-12-31:** titles **depend on the job**, no fixed maximum,
    at most **3** in common knowledge; posts are memories **and** identification documents; only **known** titles;
    effects follow the step; praise counted by the **receiver's traits**; **love bias** (lover +20, friend +10,
    disliked −10), cut by Fair, Observant, an expert (×0.5), Honest, Cynical (×0.75), never below ×0.25, raised by
    Trusting, Kind (×1.25); other reasons to praise or criticize; praise as **memories with a reason**; checked **at
    the moment** of praise, criticism or a great piece; Proud one proof fewer, Humble one more; confidence: he
    claims the title, asks higher prices, failures hurt more (owner). The **proofs** are in
    [A21 §10](A21-default-knowledge-and-known-events.md).

## 7. The owner's decision
**Decided so far (the report stays a Draft until the rest is decided):**
- **2026-12-14:** the owner's 12 rules in §3: jobs are a **recognition system**, not a limit; a character can do any
  **work** he knows; a work is a **set of actions** (patrol is no longer an action); doing a work gives **work
  experience**, and past a threshold a chance to learn **skills**; a job links several works; skills gain
  experience by use; characters can **create new jobs and works**, which are real only once others know them;
  **the A10 experience system is removed**, its job list is kept (owner).
- **2026-12-16:** **the three words** (Q1): **job**, **work** and **skill** each have **one meaning** in every
  document, as in §2 (owner).
- **2026-12-16:** **skill experience** (Q2): **both**: it makes the skill work better, in a different way for each
  kind, and enough of it may teach an **advanced skill** (owner; written into A19 §4.9).
- **2026-12-16:** **how big is a work** (Q3): **broad works**, a few per job, each with many recipes inside (*Craft
  wood*: tables, doors, carts) (owner). Written into §4.1.
- **2026-12-16:** **the pace of experience** (part of Q4): the game covers about **20 game years**, and time between
  chapters is **not continuous**. Becoming a master takes **the whole game time** for a rule-run character; AI-played
  characters and the player go faster through **story events**. In Chapter 1 (one game month) most people learn
  **1 skill**, a few **2** (changed later the same day, see below). **Skill experience grows faster than work experience.** Exact numbers are hidden; the
  trait **Chosen One** lets the player see them (owner). Written into §4.2.
- **2026-12-16 (changed):** **skills learned in Chapter 1**: most people learn **about 2 skills**, one from their
  main work and one from side work or daily life. Some **traits** let a character learn 3 or more; other traits make
  him learn only 1 or none (owner). This replaces "most 1, a few 2". Written into §4.2.

- **2026-12-16:** **no shared levels** (Q4): work experience has no apprentice / journeyman / master steps. **Each
  skill sets its own work-experience number** to open; **a few works** open skills by another situation. The number
  is used for **success chance and quality** (owner). Written into §4.2.
- **2026-12-16:** **recognition linked to work experience** (part of Q6): two ways to recognize a skilled worker:
  **seeing what he made** (a fine violin), or **watching him work**, which works only when his work experience is
  **high**. It stays a perception that can be wrong (owner). Written into §4.4.

- **2026-12-16:** **fading** (part of Q4): an unused work **slowly fades**, because it is natural (owner). The
  details (after about a year; never below half) are still a proposal. Written into §4.2.
- **2026-12-16:** **work levels** (part of Q4): a 0–100 number grows too little for each step of work over many
  years, so work experience is a **level** with **experience points** under it. To **level up**, a character must do
  enough work; each next level needs more points; the gain is **not the same for every work** (owner). The range,
  the curve and the rates are a proposal. Written into §4.2.
- **2026-12-16:** **a skill is not limited to one work**: learned from several works, used in any work where it
  fits (owner; written into A19 §3 and §4.1 here).
- **2026-12-16:** **level range and fading** (part of Q4): levels go from **0 to 100**. Fading **only drains the
  points inside the current level**: a character never loses a level (owner). Written into §4.2.
- **2026-12-16:** **the default pace** (part of Q4): about level **20 / 50 / 80 after 2 / 8 / 20 years** of steady
  work for **most** works; some works differ, and each work's rate is set when it is designed (owner). Written into
  §4.2.
- **2026-12-16:** **points per time unit** (part of Q4): **1 experience point per 10 game minutes** of work, times
  the work's rate. The model: a craftsman works **10 hours a day** and reaches **level 20 in 2 years**; each next
  level still needs more points (owner). Fading **starts after one game year** unused; its speed is tuned by testing
  (owner). Written into §4.2.
- **2026-12-16:** **fading speed** (the last part of Q4): after the first year unused, the points inside his level
  drain **to zero in half a year**; after 18 months he is at the start of his level, and keeps it (owner). **Q4 is
  now fully decided.** Written into §4.2.
- **2026-12-16:** **posts** (part of Q5): a rank such as captain is **given by a superior character**; superiors are
  **AI-played** in Chapter 1 and later. He chooses by what he knows (seen, heard, trust), not hidden numbers. Knowing
  **which posts he can give** is a **skill**; at the start of the game, important characters (the mayor) get it as a
  **default skill** listing the posts and how many (owner). Written into §4.3.
- **2026-12-16:** **example, the new captain** (owner): the previous captain dislikes him and will not teach him, so
  he learns from a **book in the library**, from **other people**, or by **watching** the previous captain work.
  Written into §4.3.
- **2026-12-16:** **jobs and ranks** (the rest of Q5): **farmer is not a rank**; **every rank is a post** given by a
  superior **or another authority** (a guild master too); **a job is only a name** for recognition, with no power;
  because both are known by recognition, a character **can fake** a job or a rank (owner). **Q5 is now decided.**
  Written into §4.3; other documents to change are listed in §4.8.
- **2026-12-16:** **rule 11 checked**: it stays as written (the player **or** an AI-played character can name a new
  job or work). **Added:** they can also make a **new title or post, even without authority** (owner). Written into
  §4.6.
- **2026-12-16:** **a self-made post** (part of Q7): it is **real only for those who accept it** (a man names a
  follower "captain of the band"; the lord ignores it), and becomes **official** when a **person with power accepts
  it** (owner: "that's my whole idea"). Written into §4.6.
- **2026-12-16:** **he must persuade people**: a new job, title or post only matters if he **persuades** someone to
  accept it; a nobody persuades no one. People need **a reason** to follow him: trust, money, fear, or others (these
  are only examples) (owner). Written into §4.6.
- **2026-12-17:** **the small details of §4.2 approved** (owner): about **300 working days a year**; the points per
  level from **one curve** through the totals (level 20 = 36,000, 50 = 144,000, 80 = 360,000); points added at the
  **end of a stretch of work**; trait names **Quick Learner**, **Slow Learner** (and **Lazy**); the other situations
  that open a skill: a **story event**, a **teacher**, owning a certain **tool or place**.
- **2026-12-17:** **master carpenter** (the last part of Q5): it is a **job name**, and it is in the **default job
  list** for recognition. A character can **tell** others he is a master carpenter; they **believe it or not**
  (owner). Written into §4.3.
- **2026-12-17:** **the default job list never fades** (part of Q6): the job-recognition knowledge a character
  starts with is a memory that **cannot fade** (owner). Written into §4.4.
- **2026-12-17:** **job definitions learned later never fade** either; **guesses** made with the job list (*"Corin
  might be a scout"*) **fade as usual** (owner). Written into §4.4.
- **2026-12-17:** **common and special jobs** (the rest of Q6): everyone knows the **common jobs** (the default job
  list); only people with a **related background** know **special jobs** (owner). **Q6 is now decided.** Written
  into §4.4.
- **2026-12-17:** **the watcher matters** (added to Q6): recognizing a skilled worker by watching him work depends on
  the watcher's **related traits** and his own **experience in that work**: people who are good at this work know
  how good the work is (owner). Written into §4.4.
- **2026-12-17:** **how the watcher's judgement works** approved (owner): the chance rises with his level in that
  work (or a close one) and with **Observant** (Oblivious lowers it); with no experience he notices only a **very**
  high worker; an expert's judgement is surer ("sure" or "fairly sure"), a layman's "unsure". Written into §4.4.
- **2026-12-17:** **a new job name** (the rest of Q7): option **D**: it spreads **person by person** only; no
  switch makes it common knowledge, **even at the time jump to the next chapter**; it lasts in the memory of the
  people who know it, and they bring it into the next chapter (owner). **Q7 is now decided.** Written into §4.6.
- **2026-12-17:** **who can create** (correction to Q7): only the **player** and **AI-played characters** can make a
  new job, work, title or post; **rule-run characters cannot** (they can learn, use and accept them) (owner).
  Written into §4.6.
- **2026-12-17:** **hard moments** (part of Q8): a hard moment does **not** give work experience. If he **survives it
  and is not broken**, he gains a **related trait**, which gives him a **high chance to pass the next related hard
  moment** (the farm boy who survives a battle and sees his friend killed) (owner). Written into §4.2.
- **2026-12-17:** a hard moment **also gives related work experience**: *"if someone survives a battle, he must learn
  something from it"* (owner). It goes to the work he was doing. The amount is a proposal. Written into §4.2.
- **2026-12-31:** **the details of hard moments** (the rest of Q8): the work-experience jump by size (~1 week, ~1
  month, ~3 months of work); one trait per kind; steps Blooded → Battle-hardened → Veteran (×0.8 / ×0.6 / ×0.4, each
  step a chance); Battle-scarred if he breaks; starting traits from background (owner accepted all). **Q8 is now
  decided.** Written into §4.2.
- **2026-12-31:** **lifestyle traits are replaced** (option a, part of Q9): each becomes a job name, work
  experience and skills (mostly perks) (owner). Still open: the title label (a+).
- **2026-12-31:** **self-recognition** (the rest of Q9): the definition of a master lives in the **knowledge
  system**; every night or at a special moment the rules check his memories (praise, great work) against it; if he
  passes he gains a **job-name trait** (*Good smith*, *Master smith*) with no bonus but **confidence**; **Proud**
  passes more easily, the opposite less (owner). Written into §4.4a.
- **2026-12-31:** **titles depend on the job** (part of Q15), not two for every job; **posts** given by an authority
  are kept in memory **and** as a real **identification document**, so a character knows the difference between a
  title he gives himself and a post he was given (Almond: thinks he could be a professor, but his document says
  assistant teacher) (owner). Written into §4.4a.
- **2026-12-31:** **no fixed maximum** of titles per job; in **common knowledge** a job has **at most 3** titles,
  and further titles are **specific knowledge** (owner). Written into §4.4a.
- **2026-12-31:** **effects follow the step** (part of Q15): any title gives some confidence, the job's top title
  the most (owner accepted the proposal). Written into §4.4a.
- **2026-12-31:** **only known titles** (part of Q15): a character can give himself, or recognize in others, only
  titles he knows (owner accepted the proposal). Written into §4.4a.
- **2026-12-31:** **the proofs for titles** move to the **knowledge system**: [A21 §10](A21-default-knowledge-and-known-events.md),
  question 16 there (owner).
- **2026-12-31:** **whose praise counts** (part of Q15): by the **receiver's traits**: no trait ×1; Observant: expert
  ×2, friend or lover ×0.5; Oblivious ×1; Trusting: friend or lover ×1.5; Paranoid or Cynical: friend or lover ×0.3;
  they multiply. **Love bias**: people judge the work of those they love better (lover or family +20, friend +10,
  disliked −10), so they praise more. **Some traits must reduce love bias, never remove it** (owner). Written into
  §4.4a.
- **2026-12-31:** **other reasons to praise or run down work** (part of Q15): opinion, Deceitful / Schemer, Honest,
  Cautious / Craven, flattery, courting, Jealous, Angry / Vengeful, haggling, Kind; praise and criticism are
  **memories with a reason**, judged by the receiver's traits; a rival's or haggler's criticism counts only if he
  believes it (owner accepted the proposals). Written into §4.4a.
- **2026-12-31:** **when self-recognition is checked**: **at the moment** of praise, criticism (also second-hand,
  counting half) or finishing an excellent piece, **not every night**; at most one title per conversation or scene;
  a title is lost only through new failures or criticism, not when old praise fades; a counter per work keeps it
  cheap (owner accepted all). Written into §4.4a.
- **2026-12-31:** the last parts of Q15 accepted: the traits that cut love bias; Proud and Humble; what confidence
  does (owner). **Q15 is now decided** (the proofs are in A21 §10).

- **2026-12-31:** **Q10 option D** (owner): Trading is a common work everyone knows; Bargaining and Appraising are
  perk skills with their own skill experience; selling gains more than buying; bigger deals gain more; both skills
  have an advanced version. Unlock level, numbers and the advanced skills are proposals (Q10).
- **2026-12-31:** Q10: unlock at Trading level 5 and the experience per deal accepted (owner). The details of the
  **advanced versions** are **left for later**; the proposals (*Master Bargainer*, *Connoisseur*) are saved.

- **2026-12-31:** Q11 part: the **social actions** get a work of their own (like *Schmoozing*) (owner).

- **2026-12-31:** Q11 part: the social work is **Socializing**, with the friendly and the hard social actions; a
  common work like Trading; Shy people gain more Stress, do worse, and are pushed to change (lose Shy, gain a
  negative trait); the skills Silver Tongue, Good Listener, Pleasant Company (owner).

- **2026-12-31:** Q11 part: the negative trait from forced Socializing **depends on the person**, all by chance
  (a Kind person: high chance to lose Kind, lower chance to gain Cold); **some traits can't be together** (Kind and
  Cold, Kind and Bitter) (owner). Chances and the clash list are proposals.

- **2026-12-31:** Q11 part: the push to change works **by action**: every Socializing action gives a Shy person
  Stress (+1 / +2 / +3), Company +0.2 (habit), and at Stress 60+ another value −0.2 (hurt); **Taciturn** gets no
  Stress and stays (owner).

- **2026-12-31:** Q11 part: the chances table and the clash list ("Can't be with" column) accepted (owner). New
  trait idea: **Dissociative Identity**, multiple personalities (owner); details open.

- **2027-01-01:** Q11 part: **Dissociative Identity**: all seven proposals accepted; the **player** can have it
  too (the game takes control during a switch) (owner).

- **2027-01-01:** Q11 the rest: the list of works accepted; **Fighting** = one work plus weapon know-how skills
  (option C) (owner). **Q11 is now decided.**

- **2027-01-01:** Q12 part: at the jump the **player** goes on building his character with options, like the
  character creation, limited by what he experienced in Chapter 1; the rest **after Chapter 1 is published**
  (owner).

- **2027-01-01:** **Chapter 2 starts 1 year after Chapter 1** (owner; Q12).

- **2027-01-01:** Q13 part: **only the player** can have Chosen One, and only **by chance** (owner).

- **2027-01-01:** Q13 part: the chance for Chosen One comes **both** at character creation and, rarely, during
  play (owner).

- **2027-01-01:** Q13 part: at creation, a **1% chance** of Chosen One only if the random attribute total lands in
  the **top or bottom band** (e.g. of 90: 85–90 or 5–10) (owner).

- **2027-01-01:** Q13 part: the attribute total is **rolled once, evenly**, from 0 to a maximum **not yet
  decided** (90 was an example); the aim is **1 in 100 players overall** (owner). Bands and the chance inside are a
  proposal (top and bottom 5%, 10% inside).

- **2027-01-01:** Q13 part: how the player gains Chosen One **during play** is left for later, maybe after
  Chapter 1 is published (owner).

- **2027-01-01:** Q13 part: **narrow bands**: top and bottom **2.5%** of the range, **20%** chance inside, 1 in 100
  players overall (owner).

- **2027-01-01:** Q13 part: Chosen One has a **small story meaning** (owner); what it is, is a proposal.

- **2027-01-01:** the rest of Q13 is **left for later**: Chosen One is an add-on, not the main part (owner).

- **2027-01-01:** Q14 part: most young people are changed by their first battle; the change differs: Craven,
  Cold, or a violence-hater (owner).

- **2027-01-01:** Q14 part: a large or turning-point break gives a **memory that never fades**, a **life goal**
  (not "job"), and a **period of vulnerability** in which the people he looks up to change him more easily (a
  trusted leader's speech can steady afraid militia) (owner). Numbers and `rally` are proposals.

- **2027-01-01:** Q14 part: the life goal after a break: certain at a turning point, 60% after a large break
  (option b, A12's design) (owner).

- **2027-01-01:** Q14: in the window the character also **seeks help himself** (owner); the intents *find
  comfort* and *understand what happened* (the owner's idea) are proposals saved in Q14.

- **2027-01-02:** Q14 part: **in-battle trauma responses** (Fight, Flight, Freeze, Fawn): Stiffness 50% for the
  inexperienced, crying = Afraid level 3; Dissociation (flight, reflex fight, surrender); both in the **Event
  state** group; chances, ways out, rout spreading and after-effects accepted (owner).

- **2027-01-02:** Q14 part: Sad level 3 also shows crying (grief, after the battle); the player always gets a
  chance (at least 20%) to break free from a freeze, rewarded as holding; he can build a hero at creation; no
  Legend / Real setting (owner accepted).

- **2027-01-02:** Q14 part: a **strategy skill** to recover others from Stiffness or Dissociation (modern PCCC /
  iCOVER, a medieval name); untrained yelling, shaking or comforting: low chance to recover, very high chance to
  make it worse; the six steps are **separate actions** (`examine`, `promise`, …), used by other works too (owner).

- **2027-01-02:** Q14 part: **Steadying the Shaken** creates a plan for the steps (pause and resume, slip into
  habit); new actions `examine`, `hold`, `promise`, `yell`, `shake`; questions as talk options (owner).

- **2027-01-02:** Q14 part: two types of strategy accepted (A19 §4.4.1); *look him over* removed from Steadying the
  Shaken: he must **`examine`** first (wounded or Stiff?); five steps; each finished step raises the chance to
  recover, **at most 60%** (owner).

- **2027-01-02:** Q14 part: Steadying the Shaken rolls after every step; **60% is the top for the whole try**,
  even with trust: +4.5% per step done well, "give your word" +9% with trust or an equal or higher rank (perfect
  try about 52%, or 62% with trust) (owner).

- **2027-01-02:** Q14 part: the rest of Steadying the Shaken's numbers accepted (clumsy +1.5%, done well 50% +
  exp × 0.5, under fire ×0.75, untrained 10 / 60 / 30, two tries) (owner).

- **2027-01-02:** Q14 part: without the skill, the step actions are open but shown only by chance; **any correct
  step still gives a chance to recover** (half: +2.25%), and doing them may teach the skill (owner, option b).

## 8. Changes made to the plan documents
*(None yet: this report is a Draft.)*
