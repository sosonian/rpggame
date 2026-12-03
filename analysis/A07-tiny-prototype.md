# A07 — A tiny prototype: 10 characters reacting to each other

> **Status:** Final
> **Date:** 2026-12-03 (Final 2026-12-03: the owner approved the plan)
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

There are five choices to make. Choice 5 was added after the owner asked the prototype to **test the map too**.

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

### Choice 5: The 45-degree map (added 2026-12-03)

The owner wants a **45-degree map**, so that we can see the **front and the back** of a character. The prototype
should also test this view. It is a first step towards the 2.5D look of the final game
([PLAN.md §7](../PLAN.md): "the final game is 2.5D, style TBD").

"45 degrees" can mean two different camera angles:

| Option | What it is | Games that look like this |
|---|---|---|
| **5A. Isometric (diamond) view** | The camera is turned 45° around the map **and** looks down at an angle. The ground squares look like **diamonds**. Streets run diagonally across the screen | Age of Empires II, Diablo II, Ragnarok Online |
| **5B. Tilted top-down view** (also called "three-quarter view") | The camera looks **straight north**, tilted down about 45°. The ground squares stay **squares**. You see the roofs and the **front walls** of houses | Stardew Valley, the old 2D Zelda games, Pokémon |

And there are two ways to draw it:

| Option | What it is |
|---|---|
| **5X. 2D pictures (sprites)** | Each character is a flat picture. To show front and back, each character needs **a picture for each facing direction**: 4 directions (front, back, left, right) or 8 |
| **5Y. Simple 3D** | The village and the characters are very simple 3D shapes (low-poly, i.e. made of few flat faces), shown by a fixed 45° camera. The front and the back show **by themselves**, from any direction. The camera can also be **turned** |

**Can a web page do this? Yes.** Both views and both ways of drawing work in a normal browser, also on a phone.
For 5Y, a free, well-known 3D library for the web (three.js) is used.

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

**Choice 5: the map view**

| | Good | Bad |
|---|---|---|
| **5A. Isometric** | Classic look for strategy and life games. Good for seeing many people at once, and later for battles | Moving with keys or clicking feels a little strange at first, because "up" on the screen is diagonal. Walls hide characters behind them, so the game must make walls see-through |
| **5B. Tilted top-down** | Easy to read: up is north. Buildings show their fronts. Very good for town life and talking | Less depth. The backs of buildings are never seen. Large battles look flatter |
| **5X. 2D sprites** | Looks like a classic 2D game. Very light to run | **Needs art:** every character needs 4–8 pictures, plus walking frames. In the prototype these would be simple drawn shapes (e.g. a face on the front, hair on the back) |
| **5Y. Simple 3D** | Front and back show **for free**. One model fits all directions. The camera angle can be tried and changed in seconds, so **both 5A and 5B can be tested with the same prototype**. Close to how Godot makes 2.5D games | A bit more work to set up. Simple shapes look like toys, not like the final art. A little heavier on old phones |

**Which is quicker and simpler to build? (asked by the owner, 2026-12-03)** For this prototype, **5Y simple 3D**
is quicker:
- **Front and back:** in 3D they come for free. In 2D, every character needs 4–8 drawings, and more for walking.
- **Who is in front of whom:** in an isometric view, a character behind a house must be hidden by it. In 3D the
  computer does this by itself. In 2D the code must sort every picture by its depth, which is a common source of
  bugs.
- **Houses:** in 3D a house is a box with a roof. In 2D each house must be drawn at the right isometric angle.

2D is only simpler if ready-made isometric character pictures are used, and then they must have a free licence.
It is lighter to run, but with 10 characters that does not matter.

**Note:** Godot also supports both ways. So what we learn about the view carries over, even though the code does not.

## 5. Recommendation (proposal)

**1A Web page + 2C rules first, then AI + 3B watch and poke + 4B speed buttons + 5Y simple 3D with a
45° camera that can switch between 5A and 5B.**

> **Changed by the owner's answers (§6):** isometric view only (5A) and **AI from the start (2B)**. See §5.6.

With 5Y, the owner can try both 45-degree views on the same village, and turn the camera, before deciding the look
of the final game.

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

1. ~~**Choice 1:** web page (1A), Godot (1B), or text only (1C)?~~ **Answered: web page** (see §6).
1b. ~~**Choice 5:** which 45-degree view?~~ **Answered: isometric (5A).** **Answered: simple 3D shapes (5Y), for this prototype only.**
2. ~~**Choice 2:** rules first and AI later (2C), or AI from the start (2B)?~~ **Answered: AI from the start (2B).**
2b. ~~All 10 characters AI-played, or only some (§5.6)?~~ **Answered: 2** (§5.9).
3. ~~**Choice 3:** watch and poke (3B), or another option?~~ **Answered: watch and poke (3B).**
4. ~~**Personality traits:** may Claude write simple **prototype-only** rules for about 10 personality traits?~~
   **Answered: yes, try it. Use all 69 traits** (§5.7).
5. ~~**The cast:** should Claude invent the 10 characters?~~ **Answered: Claude invents them** (§5.9).

### 5.6 AI from the start (added 2026-12-03, after the owner chose 2B)

The owner chose **AI from the start**, because AI playing the important characters is **the most important part of
this game**. So the prototype must test it from the first version.

How it works in the web page (facts about the platform):
- The page **asks Claude directly** (the artifact `sample` capability). **No API key** is stored anywhere.
- The **first AI call asks you for permission** (consent). It uses **your own Claude usage**.
- Too many calls in a short time can be **slowed down** (rate limited). The page must then wait, not retry again
  and again.
- Each AI call takes **a few seconds**. The design already allows this: the AI writes a **plan** (2–5 actions), and
  the **rules carry it out** in real time ([AI_CHARACTERS.md §5.3](../AI_CHARACTERS.md)).

What stays the same as the design (proposal):
- **The AI proposes, the rules decide** ([AI_CHARACTERS.md §4.2](../AI_CHARACTERS.md)). The AI chooses only from
  the prototype's ~12 actions, and the rules check each one.
- **The rules still run everything else:** walking, daily routines, emotions rising and fading, memories fading,
  who notices.
- **Without AI it still runs** (e.g. no permission given, or slowed down): those characters fall back to simple
  rules for a while. The story log shows when this happens.
- **When the AI thinks** (the triggers in [AI_CHARACTERS.md §5.4](../AI_CHARACTERS.md)): its plan is finished or
  failed, something important happens to it or near it, or a regular review.

The steps in §5.3 change (proposal):

| Step | What is built | What it tests |
|---|---|---|
| **P1** | The isometric village with 3D shapes, the 10 characters, the rules (routines, emotions, opinions, memories, who notices), **AI plans for the AI-played characters**, the story log, speed buttons | Does the AI make believable plans from traits, emotions and memories? Do the rules carry them out? Can we see why? |
| **P2** | Character cards (including the AI's current plan and its reason) and the relationship web | Can you read a character's mind easily? |
| **P3** | Poke buttons | Do AI and rule reactions match the traits? |
| **P4** | Short spoken lines in each AI character's own voice, shown above their heads when they talk | Do the AI characters feel alive? |

**A new question:** are **all 10** characters AI-played, or only some?
- **All 10:** the most AI interaction, but about 10× more calls, so more waiting and more usage.
- **Some (e.g. 4 AI-played, 6 rules only):** the same mix as the real game (story characters with AI, background
  characters with rules, [PLAN.md §6.3](../PLAN.md)). Fewer calls. It also tests whether you can **feel the
  difference** between AI and rule characters. (Claude's recommendation.)

### 5.7 Traits in the prototype (updated 2026-12-03: the owner wants all 69)

**The owner's answer:** use **all 69 traits** that the documents mention: the **19 defined** ones
([TRAITS.md §2](../TRAITS.md)) and the **50 candidates** ([TRAITS.md §3](../TRAITS.md)).

- The **19 defined traits** use their rules from TRAITS.md (emotions with level, target and reason; body status;
  senses and mind).
- The **50 candidates** have no rules yet. Claude writes a simple rule for each, **for the prototype only**. They go
  into TRAITS.md only if the owner agrees after seeing them work.
- The prototype has no jobs with skills, no fighting, no long story. So the traits that belong to those systems
  (education, lifestyle, health, fame) work **through what the prototype has** (proposal):

| Group | How it works in the prototype (proposal) |
|---|---|
| **Personality (23)** | Changes the **chance of each action** and of each **emotion** (e.g. Vengeful stays Angry longer) |
| **Education (5)** | Changes **how others see him** and **what he talks about** (a Scholar is asked for advice; a Schemer is better at spreading rumours) |
| **Lifestyle (7)** | Gives a **job or habit** in the daily routine (a Blacksmith works at the smithy, a Hunter leaves town by day) and **respect** from others |
| **Body and health (8)** | Changes the **body status** and emotions (Ill and Wounded get Tired and Sad faster; Comely gets a better first opinion) |
| **Fame and infamy (7)** | Changes **first opinions** and **gossip**: people talk about a Kinslayer or a Hero of a battle, and fear or admire him |
| **Senses and mind (8)** | As defined: how far he sees and hears, how well he understands, how fast he forgets |
| **Emotions (7)** | As defined, with 3 levels, a target and a reason |
| **Body status (4)** | As proposed in TRAITS.md §2.3. Hot, Cold and Thirsty need **weather and water**, so the prototype gets a simple **day and night temperature** and **the well** |

- **The AI-played characters** get all their traits in the text sent to Claude, so the AI can use every trait,
  even one with only a simple rule.
- **10 characters × 69 traits:** not every character has every trait. Each character gets about **4–8 lasting
  traits**, and the cast is chosen so that **every one of the 69 appears at least once** (proposal).
- **Two things the prototype must pick (proposal, prototype only):** *Cynical* is used as the **opposite of
  Zealous** (little faith), as [TRAITS.md §3](../TRAITS.md) proposes; *Proud* has the opposite **Humble**.

**Good and bad of using all 69:**
- Good: tests the **whole trait idea at once**; more variety among only 10 people; more surprising stories.
- Bad: much more to build and to check. When something strange happens, it is **harder to see which trait caused
  it**. So the story log and the character cards must always show **which traits changed a chance**.

The rule for each of the 50 candidates is in §5.8, for the owner to check before building.

### 5.8 Rules for the 50 candidate traits (proposal, prototype only)

"Chance" means the chance that a character chooses an action or gets an emotion. **+** = more chance, **−** = less.
Each rule is short on purpose. The owner can change any of them.

**Personality (23)**

| Trait | Prototype rule |
|---|---|
| **Brave** | Afraid: − and lower level. Stands up in a quarrel: + |
| **Craven** | Afraid: + and higher level. Gives in, avoids, flees: + |
| **Honest** | Lies: rare. His gossip is believed more |
| **Deceitful** | Lies and false rumours: +. Hides his emotions and true traits better |
| **Ambitious** | Wants rank or wealth: starts ideas more often. Jealous of people above him: + |
| **Content** | Starts fewer ideas. Jealous: −. Comforted more easily |
| **Kind** | Help, comfort: +. Sad when he sees someone hurt |
| **Cruel** | Insult, mock: +. Ashamed after hurting someone: − |
| **Generous** | Gift, help with money: +. Joyful when giving |
| **Greedy** | Wants money: haggles, asks for debts, cheats a little. Jealous of the rich: + |
| **Diligent** | Works longer. Joyful after a good day's work |
| **Lazy** | Works shorter, rests and drinks more |
| **Zealous** | Prays often. Lower opinion of Cynical and Fey-touched people |
| **Cynical** | Little faith (opposite of Zealous). Rarely prays. Mocks the priest |
| **Paranoid** | Believes bad rumours easily. Watches people. Afraid of strangers: + |
| **Trusting** | Believes what he is told, even lies. Easily cheated |
| **Gregarious** | Chats much more. Sad when alone for long |
| **Shy** | Chats less. Ashamed more easily. Prefers 1 friend to a crowd |
| **Vengeful** | Angry lasts longer. Starts a revenge idea after an insult: + |
| **Cautious** | Thinks before acting: fewer quarrels, fewer risky ideas. Afraid: a little + |
| **Patient** | Angry rises more slowly. Waits for the right moment |
| **Fair** | Takes the side of whoever is right in a quarrel. Lower opinion of cheats |
| **Proud** | Stronger Joyful at his own success. Ashamed and Angry: + when insulted. Slow to forgive (TRAITS.md decision 13) |

**Education (5)**

| Trait | Prototype rule |
|---|---|
| **Strategist** | Plans further ahead: his ideas have more steps. Others ask him what to do in danger |
| **Schemer** | Gossip and false rumours work better; better at getting what he wants by talk |
| **Administrator** | Keeps accounts: notices missing money or goods |
| **Diplomat** | Calms quarrels: other people's Angry goes down when he talks |
| **Scholar** | Others ask him for advice. Can read letters and books |

**Lifestyle (7)**

| Trait | Prototype rule |
|---|---|
| **Blademaster** | Respected by fighters. Others are Afraid to quarrel with him |
| **Hunter** | Goes out to hunt by day. Hawk Eye-like sense for animals. Brings meat to sell |
| **Commander** | Gives orders well: others obey him more |
| **Duelist** | Likes to challenge. A quarrel may become a challenge to fight (no real fight in the prototype: the other side gives in or refuses) |
| **Mystic** | Goes to quiet places, "sees signs". Others call her strange: first opinion − for Zealous people |
| **Brawler** | Quarrels turn rough more often. Others are Afraid of him |
| **Blacksmith** | Works at the smithy. Hot more often (forge) |

**Body and health (8)**

| Trait | Prototype rule |
|---|---|
| **Wounded** | Tired faster. In Pain-like: Angry a little + |
| **Maimed** | Cannot do hard work. Sad: a little + |
| **Scarred** | Others see him as tough: some fear, some respect |
| **Ill** | Tired and Cold faster. May get better or worse (prototype: gets better slowly) |
| **Strong** | Works harder, tires slower. Wins pushing in a brawl |
| **Comely** | Better first opinion from others. Draws attention: Jealous of her: + |
| **Quick** | Walks faster. Gets away from trouble |
| **Sickly** | Ill more easily. Tired faster |

**Fame and infamy (7)**

| Trait | Prototype rule |
|---|---|
| **Hero of a battle** | People admire him: first opinion +. Gossip about his deeds |
| **Dragonslayer** | A famous claim: some believe it (+), Cynical people mock it |
| **Kinslayer** | People whisper about him: first opinion −, Zealous people avoid him |
| **Oathbreaker** | Not trusted: opinion −, especially from soldiers |
| **Bandit-born** | Hidden past (a secret): if found out, opinion − and Paranoid people avoid him |
| **Fey-touched** | Strange luck, strange words: Zealous and Paranoid people are Afraid of her; Mystics like her |
| **Swindler** | Cheats in trade: + chance to cheat; if caught, Ashamed and opinion − from the victim |

### 5.9 The cast: 10 characters (proposal)

**The place:** **Wrenford**, a small frontier village of the county. News of soldiers across the border is just
starting. About 6 places: **the Tilted Cup** (inn), the **well**, the **market stall**, the **smithy**, the
**chapel**, the **homes**, and the **forest edge** outside the village.

Each character has **4–8 lasting traits**. Together they use **all 58 lasting traits**: the 50 candidates and
the 8 senses and mind traits. The 11 emotions and body status come and go during play.
⭐ = **AI-played**. Ages are at the start.

| # | Name | Who | Traits | Intent |
|---|---|---|---|---|
| 1 | ⭐ **Aldric Vane** (M, 38) | Sergeant of the village watch | Brave, Proud, Ambitious, Commander, Blademaster, Hero of a battle, Scarred, Hawk Eye | Be named **captain** when the lord's soldiers come |
| 2 | ⭐ **Mira Holt** (F, 34) | Widow, keeper of the Tilted Cup | Greedy, Diligent, Gregarious, Schemer, Comely, Observant, Fox Ear | Get rich: **take over the market stall** too |
| 3 | **Tobin Ashby** (M, 47) | Blacksmith | Blacksmith, Strong, Honest, Content, Patient, Hard of Hearing | **Pay his debt** and keep his daughter safe |
| 4 | **Lise Ashby** (F, 19) | Tobin's daughter | Kind, Shy, Trusting, Mystic, Fey-touched, Good Memory | **Learn healing** and see the world |
| 5 | **Corin Reeve** (M, 23) | Hunter | Hunter, Quick, Deceitful, Swindler, Lazy, Cynical, Bandit-born (secret) | **Marry Lise**; keep his past hidden |
| 6 | **Brann Cole** (M, 29) | Farmhand | Brawler, Duelist, Cruel, Vengeful, Oathbreaker, Wounded | **Revenge on Aldric** |
| 7 | **Father Osric** (M, 61) | Village priest | Zealous, Scholar, Fair, Generous, Sickly, Poor Sight | **Find who steals** from the poor box |
| 8 | **Hedda Marsh** (F, 52) | Keeps the market stall | Paranoid, Cautious, Craven, Administrator, Oblivious | **Keep her stall**; catch the thief she believes exists |
| 9 | **Old Wat** (M, 68) | Old drunk, once a soldier | Dragonslayer, Kinslayer, Maimed, Ill, Gregarious, Forgetful | **Be believed**, and drink for free |
| 10 | **Elsbeth Grey** (F, 41) | The village reeve (headwoman) | Strategist, Diplomat, Ambitious, Cautious, Observant | **Lead the village** in the coming danger, trusted by the lord |

**Starting tensions (seeds):**
1. **Brann and Aldric:** two years ago Aldric reported Brann as a **deserter** (Oathbreaker). Brann has hated him
   since.
2. **Tobin owes Mira 8 silver**, due in 3 days. Greedy Mira wants it; Honest Tobin is ashamed he can't pay yet.
3. **Lise:** Corin courts her. Her father distrusts Corin. Brann also wants her, so **Jealous** may come.
4. **Aldric likes Mira.** Mira (Schemer) wants him to bring the watch to drink at her inn.
5. **Hedda believes someone steals from her stall.** In fact Corin (Swindler) cheats her a little now and then.
6. **The poor box is short of coins.** Osric wants to know who. (Corin? Wat? Nobody? The rules decide.)
7. **Aldric and Elsbeth** both want to lead the village when the danger comes.
8. **Lise is Fey-touched.** Zealous Osric watches her; Paranoid Hedda is afraid of her.
9. **Old Wat says he killed a dragon.** Cynical Corin mocks him; Trusting Lise believes him. Everyone whispers
   that he killed his brother long ago (Kinslayer).

**The 2 AI-played characters** are Aldric and Mira. They are in many tensions, and they meet often at the inn, so
we can see **two AI characters dealing with each other** too ([AI_CHARACTERS.md §5.5](../AI_CHARACTERS.md)).

## 6. The owner's decision (filled in when Final)

**The owner approved A07 on 2026-12-03** and asked Claude to start step **P1**.

The owner's answers:

| # | Answer | Date |
|---|---|---|
| 1 | **Choice 1: a web page** (1A) | 2026-12-03 |
| 2 | The prototype should **also test the map**, with a **45-degree view**, so the **front and back** of characters can be seen. Details are Choice 5 | 2026-12-03 |
| 3 | **Choice 5: the isometric (diamond) view** (5A) | 2026-12-03 |
| 4 | **Choice 5: simple 3D shapes** (5Y), seen through a fixed isometric camera. **Only for this tiny prototype.** It does not decide how the final game is drawn; that stays open ([PLAN.md §7](../PLAN.md): 2.5D, style TBD) | 2026-12-03 |
| 5 | **Choice 2: AI from the start** (2B). Reason: AI playing important characters is the core of the game, the most important part to test | 2026-12-03 |
| 6 | **Only 1 or 2 of the 10 characters are AI-played**; the others run on rules only. This is enough to verify the concept | 2026-12-03 |
| 7 | **Choice 3: watch and poke** (3B), to start with | 2026-12-03 |
| 8 | **Claude writes prototype-only rules** for traits that have none ("try it") (§5.7) | 2026-12-03 |
| 9 | **Use all 69 traits** in the prototype: the 19 defined and the 50 candidates (§5.7) | 2026-12-03 |
| 10 | **Claude invents the 10 characters**, their intents and starting tensions (§5.9) | 2026-12-03 |
| 11 | **2 AI-played characters** (§5.9) | 2026-12-03 |

## 7. Changes made to the plan documents (filled in when Final)

- [PLAN.md §8](../PLAN.md): a new **Phase 0: tiny prototype** before Phase 1, with a link to this report.
- [PLAN.md §9](../PLAN.md): current status mentions the prototype.
- [CLAUDE.md](../CLAUDE.md): the `prototype/` folder is listed (prototype code is kept in the repository, apart
  from the plan documents).
- **Not changed:** [TRAITS.md](../TRAITS.md). The trait rules in §5.8 are **prototype only**; they go into
  TRAITS.md only if the owner agrees later.
