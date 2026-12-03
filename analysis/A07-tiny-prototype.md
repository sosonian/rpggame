# A07 — A tiny prototype: 10 characters reacting to each other

> **Status:** Draft
> **Date:** 2026-12-03
> **Asked by the owner:** "I would like to build a small, very small scale prototype. For example, a demo which has
> 10 characters, and I would like to see how they react to each other, to verify (验证) the idea of this project."
> **Related plan documents:** [PLAN.md §6.2, §6.3, §7](../PLAN.md), [TRAITS.md](../TRAITS.md),
> [AI_CHARACTERS.md §3, §5](../AI_CHARACTERS.md), [ACTIONS.md](../ACTIONS.md), [EVENTS.md §1.6, §1.7](../EVENTS.md),
> [MEMORIES.md](../MEMORIES.md), [IDEAS.md](../IDEAS.md)

## 1. The question

Before building the Chapter 1 demo, build a **very small prototype** (a quick test version, made to learn from and
then thrown away). It has about **10 characters** in one small place. We watch how they react to each other.

The question the prototype must answer (proposal):

> **Do characters made of traits, emotions, opinions and memories create believable, interesting little stories
> by themselves, and can we always see *why* they did what they did?**

If the answer is yes, the core idea of the game works. If no, we learn what is missing before building the big
systems.

## 2. What we already know (facts and earlier decisions)

- **Plan before coding** (CLAUDE.md). No code until the owner approves this plan.
- **Final engine: Godot 4.3+ with GDScript** ([PLAN.md §7](../PLAN.md)). Draft code exists on the owner's laptop,
  untested, and it is for the realm layer, not for this kind of test.
- **Already designed and usable in the prototype:**
  - **Emotions** with 3 levels, a **target** and a **reason**: Angry, Afraid, Ashamed, Sad, Comforted, Jealous,
    Joyful ([TRAITS.md §2.2, §2.4, §2.5](../TRAITS.md)).
  - **Body status**: Hungry, Thirsty, Hot, Cold ([TRAITS.md §2.3](../TRAITS.md)).
  - **Senses and mind**: Observant / Oblivious, Hawk Eye, Fox Ear, Good Memory / Forgetful ([TRAITS.md §2.1](../TRAITS.md)).
  - **Opinion** from −100 to +100, with visible reasons ([PLAN.md §6.3](../PLAN.md)).
  - **Memories**: from what was seen, heard and done; they fade, important ones last longer, the fading check is
    at night ([MEMORIES.md](../MEMORIES.md)).
  - **Who notices**: seeing and hearing ([EVENTS.md §1.7](../EVENTS.md)).
  - **Ideas (plans)**: 2–5 actions, sparked by events, written by the AI; **the AI proposes, the rules decide**
    ([IDEAS.md](../IDEAS.md), [AI_CHARACTERS.md §4.2, §5.3](../AI_CHARACTERS.md)).
  - **Time**: 10 game minutes = 5 real seconds ([AI_CHARACTERS.md §7](../AI_CHARACTERS.md)).
- **Not designed yet, but the prototype needs it:** the **personality traits** (Brave, Kind, Greedy, Proud, …)
  are only candidates ([TRAITS.md §3](../TRAITS.md)). The prototype needs simple **temporary** rules for a few of
  them. These are marked **"prototype only"** and do **not** go into TRAITS.md unless the owner agrees later.

## 3. Options

There are four choices to make.

### Choice 1: Where to build it

| Option | What it is |
|---|---|
| **1A. Web page** | A page in the browser (HTML + JavaScript), published as a private Claude artifact. Opens on the phone and the laptop |
| **1B. Godot 4 project** | A small Godot project, in the same engine as the final game. Runs on the owner's laptop |
| **1C. Text only** | A small script that runs the 10 characters and prints a **story log** (a list of what happened, with reasons). No pictures |

### Choice 2: Who thinks for the characters

| Option | What it is |
|---|---|
| **2A. Rules only** | Characters choose from a small fixed list of reactions, using chances from traits and emotions |
| **2B. Rules + AI** | Some or all characters also get **ideas written by Claude**. A web page can ask Claude directly (the artifact `sample` capability), so **no API key is stored anywhere** |
| **2C. In steps** | Start with rules only. When that works, add AI for 2–3 characters, and compare |

### Choice 3: What the owner does while it runs

| Option | What it is |
|---|---|
| **3A. Watch only** | Like watching an ant farm. Pause, speed up, click a character to see inside their head |
| **3B. Watch and poke** | Watch, plus buttons to **start a stimulus**: *Edric insults Marta*, *a rumour spreads*, *the food runs out*, *news of the invasion* |
| **3C. Play one of them** | The owner controls one of the 10 characters, like the player in the real game |

### Choice 4: Speed

| Option | What it is |
|---|---|
| **4A. Real game speed** | 10 game minutes = 5 real seconds. One game day ≈ 12 real minutes |
| **4B. Speed buttons** | Pause, ×1 (real game speed), ×10, ×60. A few game days can be watched in a few minutes |

## 4. Analysis (good and bad of each option)

**Choice 1: where to build it**

| | Good | Bad |
|---|---|---|
| **1A. Web page** | Fastest to build and change. Claude can build it, test it, and publish it here. You can open it **on your phone**. It can use AI (2B) without a key | Not Godot. The code will not be reused; only the **lessons and the rules** carry over |
| **1B. Godot** | Same engine as the final game. Some code might be reused | Claude cannot easily run or show it here, so every change needs you to test on the laptop. Slower to change. Not on the phone. AI needs a server or a key |
| **1C. Text only** | Simplest and fastest. Good for testing the rules | Hard to feel the "life" of the characters. You can't see them move or click them |

A prototype is meant to **teach**, not to become the game. So reusing its code matters less than how fast we can
try ideas and change them.

**Choice 2: who thinks**

| | Good | Bad |
|---|---|---|
| **2A. Rules only** | Free, fast, and **repeatable**: the same start gives the same story, so a problem can be found and fixed | Reactions come from a fixed list. It does not test the most special part of the design: ideas written by AI |
| **2B. Rules + AI** | Tests the full idea, including surprising plans. Characters can speak in their own voice | Each AI "think" takes a few seconds and uses **your Claude usage**. Every run is different, so problems are harder to repeat. More to build at once |
| **2C. In steps** | First we learn whether the rules alone make stories. Then we see **how much the AI adds**, which also helps decide open question 10 of PLAN.md (is AI core, or an option?) | Takes a little longer to reach the AI part |

**Choice 3: what the owner does**

| | Good | Bad |
|---|---|---|
| **3A. Watch only** | Simplest. Shows if the world lives by itself (pillar 5: *the world moves without you*) | With only 10 people in a quiet village, it may be dull. Not much happens |
| **3B. Watch and poke** | You can **test reactions on purpose**: insult a Proud man, start a rumour about a Jealous woman, and see what follows. This is the best way to check the design | Needs a few extra buttons |
| **3C. Play one** | Feels most like the real game | Much more work: player controls, dialogue screens. That is the job of the Chapter 1 demo, not this test |

**Choice 4: speed.** Only 4B is practical: at real game speed, one day takes 12 minutes to watch.

## 5. Recommendation (proposal)

**1A Web page + 2C rules first, then AI + 3B watch and poke + 4B speed buttons.**

### 5.1 What is inside (proposal)

- **The place:** one tiny village square, drawn from above with simple shapes. About 6 places: the inn, the well,
  the market stall, the smithy, the chapel, and the homes.
- **10 characters**, each with:
  - a name, a job, a home, and a **daily routine** (work, eat, rest, sleep)
  - **2–3 personality traits** (prototype only), e.g. Kind, Cruel, Proud, Greedy, Honest, Deceitful, Brave, Craven,
    Gregarious, Shy, Vengeful, Jealous-natured
  - one **sense or mind trait** for some of them (Observant, Fox Ear, Forgetful, …)
  - **emotions** with level, target and reason
  - **body status**: only **Hungry** and **Tired** at first
  - an **opinion of each other character**, with the reasons listed
  - **memories**, which fade each night
  - **one intent**, e.g. *marry Lise*, *become the richest*, *get revenge on Hobb*
- **About 12 actions** (a small part of [ACTIONS.md](../ACTIONS.md)): walk, work, eat, sleep, chat, gossip
  (pass on a rumour), praise, insult, help, give a gift, avoid someone, and quarrel. The quarrel is the only
  conflict: no weapons, no death.
- **Who notices:** characters near enough to **see or hear** an action get a memory of it, so news and rumours
  spread.
- **Seeds:** the cast starts with a few tensions written in, e.g. two men who want the same woman, a debt, an old
  grudge, so something happens early.

### 5.2 What you see

- **The map**, with the characters moving. A small icon shows a strong emotion (e.g. red for Angry).
- **The story log:** every important thing, with its reason. Example: *Day 2, 14:20. Edric insulted Hobb at the
  inn (Edric: Angry at Hobb, level 2, because Hobb laughed at him yesterday). Marta saw it. Her opinion of Edric:
  −10.*
- **A character card** when you click someone: traits, emotions and their reasons, opinions with reasons, memories
  (bright = fresh, grey = fading), intent, and current plan.
- **A relationship web:** lines between the 10 people, green for liking and red for disliking.
- **Speed buttons:** pause, ×1, ×10, ×60.
- **Poke buttons:** insult, gift, start a rumour, food runs out, news of the invasion.

### 5.3 Steps (each step ends with something you can open)

| Step | What is built | What it tests |
|---|---|---|
| **P1** | The 10 characters, rules only, the story log, speed buttons. Simple map | Do the rules alone make stories? Can we see why each thing happened? |
| **P2** | Character cards and the relationship web | Can you read a character's mind easily? |
| **P3** | Poke buttons | Do reactions match the traits? (A Proud man insulted, a Kind woman who sees someone hungry, …) |
| **P4** | AI ideas for 2–3 characters, through Claude. Rules still decide | What does the AI add? Is it worth its cost and speed? |

After each step, you look, and we write down **what we learned**. The lessons go into the plan documents only
when you decide (like any analysis).

### 5.4 Not in the prototype

Items and the economy, battle, a real map, the player character, dialogue screens, chapters and story, art,
save/load. Those belong to the Chapter 1 demo.

### 5.5 Questions for the owner

1. **Choice 1:** web page (1A), Godot (1B), or text only (1C)?
2. **Choice 2:** rules first and AI later (2C), or AI from the start (2B)?
3. **Choice 3:** watch and poke (3B), or another option?
4. **Personality traits:** may Claude write simple **prototype-only** rules for about 10 personality traits?
   Or do you want to define some of them first?
5. **The cast:** should Claude invent the 10 characters and their starting tensions, or do you want to give
   some of them yourself?

## 6. The owner's decision (filled in when Final)

## 7. Changes made to the plan documents (filled in when Final)
