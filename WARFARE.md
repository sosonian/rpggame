# Crowns of Ashvale — Warfare & Battle System

> Design document for war and battle. **Status: design in progress.**
> The current focus is **Chapter 1** (§4). Later-chapter command (§7) is a direction only.
> Sections marked **TBD** are still to be decided. Items marked **(proposal)** are suggestions waiting for a decision.
> The overview is in [PLAN.md §6.8](PLAN.md).

## 1. Decisions so far

| # | Decision | Date |
|---|----------|------|
| 1 | Battles run in **real time** | 2026-11-22 |
| 2 | **2D map** for the prototype (pure top-down); the final game is **2.5D** | 2026-11-22 |
| 3 | Chapter 1 ends with a **small battle of about 300–400 men** in total: about 100 town soldiers against an enemy force of about 200–300 (changed from "200–300 in total" on 2026-11-27, [MAP.md](MAP.md) decision 7) | 2026-11-22, changed 2026-11-27 |
| 4 | The player is **one person** in battle: a team leader, a warrior, civilian staff, or a civilian | 2026-11-22 |
| 5 | **Melee and ranged** attacks; characters can equip **weapons, armour, machines and other items** | 2026-11-22 |
| 6 | Later, as a lord, the player is still **an individual on the same map**, with staff and guards around them, and commands other units **through messengers** | 2026-11-22 |
| 7 | Later, a lord has a **sand table** for command, but orders still need **messengers, flags or a plan prepared before the battle** | 2026-11-22 |
| 8 | **Chapter 1 only** for now | 2026-11-22 |
| 9 | **War as events** (§4.9; [A21 §9](analysis/A21-default-knowledge-and-known-events.md), [EVENTS.md §1.8](EVENTS.md)): the town lives the war as an **enemy invasion**, the invading empire as a **Campaign**. Each fight is a **defence** (defenders) or a **battle** (attackers); a **siege** can happen too. Each fight is one real-time fight with this battle system. The **result** of a fight (huge victory … rout) changes the Stress of everyone who believes it | 2026-12-18 |
| 10 | **A siege can happen in Chapter 1.** A siege means **surrounding the town** and **blocking everything going in and out**, so **food, water and other resources run short**. It is one of the **plans the enemy general can choose** in Chapter 1 (§4.8) | 2026-12-18 |
| 11 | **Chapter 1: no morale degree; Stress replaces morale** ([A13](analysis/A13-stress-system.md)), because the world is tiny and every soldier is a character. A soldier's Stress is his morale. A **leader** judges his men's morale by **observing** their Stress (an approximate perception, not exact numbers) (§4.4) | 2026-12-18 |
| 12 | **Later chapters: an army is one character, with a morale degree, unless the player is in it.** When a lord, king or general controls **several armies**, not every soldier can be a character. An army **the player is in** (even as king or lord) fights on the local map with the battle system, every soldier a character. An army **without the player** (he is on another field, or stays in the capital) is treated as **one character** with a **morale degree** (§7.4) | 2026-12-18 |
| 13 | **The player can be knocked down or killed** in battle. Knocked down, he may be rescued, captured or finished off; killed is game over (§4.4) | 2026-12-18 |

## 2. Core principles

1. **Real time, same map.** Battles are fought on the map the player walks around on, with no separate battle screen.
2. **You are always one person.** The player controls one character who moves, fights, hides or flees as an
   individual, even as a lord. Death in battle means game over.
3. **Command needs communication.** Nobody controls troops directly. Orders spread by voice, flags, horns,
   messengers, or a plan agreed beforehand. Distance, delay and confusion are part of the game.
4. **Every soldier is simulated (Chapter 1).** Each person on the field is an individual with their own skills, traits,
   equipment, health and **Stress** (which is his morale, decision 11), grouped into squads and units. In later
   chapters, with several armies, **an army is one character** with a morale degree (decision 12, §7.4).
5. **Stress (morale) wins battles.** Most battles end when one side breaks and runs, not when everyone is dead.
6. **Your role decides your battle.** The same battle feels different for a warrior in the line, a squad
   leader, a camp clerk or a villager caught in the middle.

## 3. View: 2D first, 2.5D later

- **Prototype:** pure top-down 2D with simple shapes or sprites, to test the rules, the soldier AI and performance.
- **Final:** 2.5D, e.g. an isometric or angled view with height and depth. The exact style is **TBD**.
- **The rules are kept separate from the drawing.** Battle logic works on positions and numbers only.
  The view just draws them, so moving from 2D to 2.5D does not mean rewriting the rules.
- **Terrain that matters (proposal):** hills (range bonus, and less Stress for those holding them), forests (cover, broken formations),
  rivers and fords (choke points), walls and buildings (cover, defence), roads (faster movement).

## 4. Chapter 1 battle (current focus)

### 4.1 Scale and setting
- **The final battle of Chapter 1:** about **300–400 men in total**: about **100 town soldiers** against about
  **200–300 enemies**, more if townsfolk join as militia ([MAP.md §1.1](MAP.md)).
- **Location TBD:** e.g. a ford, a village, a bridge, or the walls of the keep.
- **Smaller fights before it** use the same system: skirmishes, raids, ambushes, bandit fights. During the enemy
  invasion a **defence** (one fight) can happen **many times**, and a **siege** may come; a raid is a kind of fight
  (decision 9, [EVENTS.md §1.8](EVENTS.md)).
- **Forces TBD:** who is on each side (lord's men, militia, mercenaries, the invaders) and what kinds of troops.

### 4.2 The player's role
The role is set by the player's story and choices earlier in the chapter.

| Role | Example jobs in battle | What the player can do |
|------|------------------------|------------------------|
| Team leader | Leads a squad of about 5–15 men | Fight; give simple orders to their own squad by voice (follow, hold, charge, fall back); carry out orders from above |
| Warrior | A soldier in a squad | Fight; follow, ignore or desert the squad's orders |
| Civilian staff | Clerk, quartermaster, surgeon's helper, messenger, cook | Supply, carry messages, treat the wounded, repair; fight only if needed |
| Civilian | Villager or townsfolk | Hide, flee, protect family, help one side, loot |

- **Consequences:** what you do in battle is seen by others. Holding the line, fleeing, saving a comrade,
  or looting all change fame, opinion and traits.
- **TBD:** the exact list of roles and jobs. Also whether the player can change role during the battle,
  e.g. a warrior taking over when the squad leader falls.

### 4.3 Units and command structure (Chapter 1)
- **Squad:** about 5–15 soldiers with a leader. This is the basic group that moves and fights together.
- **Company / unit (proposal):** a few squads under a captain. The captain is often a story character.
- **Commander:** the lord or captain leading the side. Gives orders before and during the battle.
- **Orders in Chapter 1 (proposal):** mostly **voice** (short range) and a few **horn or flag signals**
  (advance, hold, retreat). The full messenger system is for later chapters, but a player in the messenger
  job already carries orders by hand.

### 4.4 Combat
- **Melee:** swords, spears, axes, clubs, shields.
  - Facing, reach and formation matter. **TBD** how much: from simple ("attack the nearest enemy") to
    detailed (blocking, flanking, shield walls).
- **Ranged:** bows, crossbows, slings, javelins and thrown weapons.
  - Ammunition is limited.
  - Range and accuracy depend on the weapon, skill, and whether the archer is moving.
  - Shots can hit your own side in a crowded melee.
- **Wounds:**
  - Hits cause injuries: light, serious, crippling, deadly.
  - Wounds slow you down and lower your skill.
  - After the battle they can become lasting health traits (Wounded, Maimed, Scarred).
  - Downed soldiers may survive, be captured, or be finished off.
  - **The player too** (decision 13, owner 2026-12-18): a hit can **knock him down** instead of killing him, or
    **kill** him. Knocked down, he may be rescued, captured, or finished off, like anyone else; killed means game
    over.
- **Stress is morale** (decision 11, owner 2026-12-18): in **Chapter 1** there is **no separate morale number**. Each soldier's
  **Stress** ([A13](analysis/A13-stress-system.md)) works as his morale. He comes to the fight with the Stress he
  already has (the war events' base Stress, [EVENTS.md §1.8](EVENTS.md); hunger in a siege; his own life).
  - Things that **raise** Stress in a fight: fear, losses, a leader falling, being flanked, arrows from an enemy
    you can't reach.
  - Things that **lower** it (or stop it rising): a leader nearby, a winning fight, defending your home.
  - Traits matter: Brave holds longer, Craven breaks sooner; Blooded or veteran soldiers are steadier (A20 §4.2).
  - **A soldier with high Stress wavers, then retreats, then routs** (proposal: by A13's levels: **Strained**
    40–59 wavers, **Stressed** 60–79 may fall back, **Breaking** 80+ may run).
  - **The leader observes it:** a captain or sergeant judges his men's morale by **watching** them (faces, voices,
    who hangs back). It is a **perception**, approximate, and better with experience and **Observant**
    ([EVENTS.md §1.7](EVENTS.md), §8). He sees "the men are shaken", not a number.
- **Fatigue (TBD):** running, fighting and heavy armour tire soldiers out. Tired soldiers fight worse.

### 4.5 Equipment and items
- **Weapons:** damage, reach, speed, and whether they are good against armour.
- **Armour:** protection, weight, movement speed, fatigue. **TBD** whether armour comes as pieces
  (helmet, body, shield) or full sets.
- **Machines:** e.g. a small ballista, a battering ram, carts, stakes and barricades.
  Which ones fit a county-scale battle is **TBD**.
- **Other items:** e.g. bandages, torches, horns and flags, food, ropes, horses
  (**TBD** whether mounted combat is in the demo).
- **Where equipment comes from:** the player's gold, their lord, loot, and story events.

### 4.6 Who thinks during battle
- **Soldiers run on rules** (battle AI): move with the squad, pick targets, keep formation,
  react to their Stress. This is cheap and runs every moment.
- **AI-played characters** (see [AI_CHARACTERS.md](AI_CHARACTERS.md)) are **not called every moment**.
  At most, they are called at key moments, such as a story character deciding whether to retreat,
  or a short exchange of words with the player. **TBD.**
- Their traits still matter through the rules, e.g. a Brave captain charges, an Ambitious one seeks glory.

### 4.7 After the battle
- **Result** (decision 9; [A21 §9.4a](analysis/A21-default-knowledge-and-known-events.md), [EVENTS.md](EVENTS.md)
  decision 47). The rules decide it from each side's **losses** (as a share of its army: "huge" is more than about
  40%, "none" under about 5%) and **who left the field**. The story continues differently for each. The result
  also changes the **Stress** of everyone who **believes** it:

| Result | What happened | Stress |
|---|---|---|
| **Huge victory** | No losses for us, huge losses for them, the enemy leaves the field | −20 |
| **Victory** | Some losses for us, huge for them, the enemy leaves | −10 |
| **Successful defence** | About equal losses, the enemy leaves | −5 |
| **Pyrrhic victory** | Huge losses for us, the enemy leaves | **+10** |
| **Retreat** | We lose, but most men escape | +10 |
| **Defeat** | Heavy losses, we flee | +20 |
| **Rout, or the walls fall** | | +30 |

  - **Who feels it:** the fighters at once; the town when the news reaches them; a **rumour** of the result counts
    **half**. Stress never falls below the war events' floors still running ([EVENTS.md §1.8](EVENTS.md)).
  - **Both sides:** the same table works for the empire's soldiers in a Campaign.
- **Hard moments:** one roll per person after the fight, for the worst thing he lived or saw
  ([EVENTS.md §1.8](EVENTS.md) decision 48); lasting traits come at night.
- The dead and wounded, including named and story characters.
- Who saw what the player did, with fame and opinion changes and new traits.
- Loot, prisoners and ransom.
- Memories: characters remember the battle, which can unlock dialogue options later.

### 4.8 Siege (Chapter 1; owner, 2026-12-18)
**The owner's rule:** a siege **can happen in Chapter 1**. A siege means the enemy **surrounds the town** and
**blocks everything going in and out**, so **food, water and other resources run short**. It is a **plan the enemy
general may choose** ([EVENTS.md §7.1](EVENTS.md): the general is an AI-played character who plans how to take the
town).

**How it works (accepted by the owner, 2026-12-18):**

| Part | Rule |
|---|---|
| **When it starts** | The general's army **closes the roads and the gates' approaches**; the town is declared under siege (a known event, [EVENTS.md §1.8](EVENTS.md): base Stress floor 15 for the besieged, none for the besiegers) |
| **What is blocked** | People, carts, merchants and messengers can no longer come or go freely. **Market day** brings no outside goods or news ([A18 §4.3](analysis/A18-trade-and-prices.md)). Getting through needs a plan: sneak out at night, bribe a guard, a secret path |
| **Shortages** | The town lives on **what it holds**: stores in houses, the granary, the keep, the wells. Each day people eat and burn fuel; nothing comes in. **Prices rise** by the rules of supply (A18 §4.2), people **hoard**, hunger grows ([A12](analysis/A12-desire-and-daily-needs.md)) |
| **Water and refuge** | The **lord's stronghold** (the keep) stands **near the town**. In a siege, **all citizens flee into the stronghold**, and it has **a well** inside (owner, 2026-12-18; [MAP.md](MAP.md) decision 8). If the general learns of the well, he may send a **spy to poison it** (owner) |
| **Fights during it** | **Assaults** on the walls are **defences** (§4.1; each a real-time fight). The defenders may make **sorties** (a sally out); a raid is a kind of fight |
| **Days between fights** | Normal life goes on inside, with fear, hunger and rising prices; this is where many stories happen (hoarders, thieves, traitors, a secret path) |
| **How it ends** | The town **surrenders**, the walls are **taken** by assault, the enemy **gives up** (losses, sickness in camp, the general's deadline), or **help arrives** |
| **The general's choice** | A siege is slower than an assault but costs fewer men. The general weighs it against his **deadline** (EVENTS.md §7.1, within 1 month): a long siege may not fit, so he may starve the town **and** assault it when it is weak |

**The town's supply (owner, 2026-12-18):** at the start of Chapter 1, the **whole town's supply lasts about 1 month**.
It **depends on what people do**: a player who learns of the invasion early and plays a **grain merchant** may **buy
as much as he can** to help the whole town through the siege (or to sell it dear: his choice). Hoarding, theft and
waste make it shorter.

**Getting through the lines (owner's example, 2026-12-18):** during a siege, a player can **sneak** past the enemy,
or **bribe a guard**, to reach **the general's tent**. For example a **female player with a goddess's looks** may do
this to meet the general (see [A15](analysis/A15-intimacy.md), *the general's bargain*: she may bargain for mercy to the
citizens).

**The general's choice between siege and assault (owner, 2026-12-18):** it depends on his **traits** (Patient and
Cautious prefer a siege; Impulsive and Ambitious an assault) **and on the information he has**. For example, if he
learns that the town's food is very short (only **5–6 days**), he has a **high chance to choose a siege**. Because
the general is **AI-played**, he can find **more options** than these (a spy to poison the well, a traitor to open
a gate, talks).

### 4.9 The war as events (Chapter 1; [A21 §9](analysis/A21-default-knowledge-and-known-events.md), decision 9)
- **One war, two event types by side:** the town lives it as an **enemy invasion** (a long event); the invading
  empire lives it as a **Campaign**, declared by its aim: *Conquest of X*, *Campaign against X*, *Relief of X* (the
  aim can be a lie).
- **Fights and sieges are events of their own** (no "sub-events"): a fight is a **defence** for the defenders and a
  **battle** for the attackers; a **siege** (§4.8) can happen too. Each can also happen **alone**, and a defence can
  happen **many times** in one invasion. A raid is a kind of fight. Each fight is one real-time fight with this
  battle system.
- **Stages of a war event:**

| Stage | What happens | Music ([PLAN.md §6.11](PLAN.md)) |
|---|---|---|
| 1. **Signs** | Rumours, refugees, smoke; not declared yet ([EVENTS.md §1.8](EVENTS.md)) | Uneasy (only if the player believes it) |
| 2. **Declared** | The lord or captain declares it; people make plans; base Stress starts | Tense |
| 3. **The enemy is near** | The army is seen close; most of the town knows | Grand and tense |
| 4. **Fights** | Defences (or battles): real-time fights on this map; there can be several | Battle |
| 5. **Siege** (if it happens) | The enemy surrounds the town (§4.8) | Grand and tense; battle during assaults |
| 6. **The end** | Declared over (victory, defeat, the enemy leaves) or seen; temporary traits and the Stress floors go when he learns it | Back to normal |

  Between fights, normal life goes on, with fear: people work, hoard, pray, flee.
- **Stress during a war** (the rules are in [EVENTS.md §1.8](EVENTS.md), decisions 44 and 46): enemy invasion floor
  10, siege 15, defence 20, and they **add up**; the attacking side gets half (Campaign 5, battle 10) and nothing
  from a siege it lays. Stress is the soldiers' morale (decision 11), so this is how the war wears men down before
  a fight.
- **Hard moments** after each fight and each night of a siege: §4.7.

## 5. Battle time

- In normal life the world clock moves in **10-game-minute steps, each 5 real seconds** ([PLAN.md §7](PLAN.md)). A battle needs a much finer pace,
  so it runs on its own **tactical time**, e.g. close to real time for the fighting itself.
- **TBD:**
  - how long a battle lasts in real minutes (proposal for Chapter 1: about 10–20 minutes)
  - how much world time passes during it
  - whether the player can pause or slow the battle. Pausing may not fit the "one person" feel;
    a short slow-motion moment might.

## 6. Technical notes (proposal)

- **Performance:** 300–400 individual soldiers is easily manageable in Godot 4. Each soldier updates a few
  times per second, not every frame. Squads plan, soldiers follow.
- **Battle logic in plain data:** positions, health, Stress and orders live in data objects. The 2D or 2.5D
  view only reads and draws them.
- **Testable on its own:** a headless test can run a whole battle without drawing, so the balance can be
  tuned quickly. It can also be repeated with the same random seed.
- **Orders as objects:** every order (who sent it, to whom, content, when sent, how it travels) is a data
  object. In Chapter 1 most orders travel by voice. Later, the same objects are carried by messengers or
  signals (§7), so the system grows without being rewritten.
- **Existing draft code:** `scripts/systems/war_system.gd` moves abstract armies between regions of a map.
  It may later serve realm-scale war (§7.4), but the Chapter 1 battle needs new code.

## 7. Later chapters: commanding as a lord (direction only)

### 7.1 The lord on the field
- The player is still one person on the same map, surrounded by their **staff and guards**: bodyguards,
  messengers, a standard-bearer, advisors.
- **Leading from the front:** fighting in person calms his men (lowers their Stress) and brings prestige, but risks injury or death,
  which ends the game.

### 7.2 Ways to command

| Method | Speed | Limits |
|--------|-------|--------|
| Voice | Instant | Only nearby units |
| Flags, banners, horns | Fast | A small set of signals; must be seen or heard; can be misread |
| Messengers | Slow (they must ride or run) | Can be lost, killed or captured; orders may arrive too late |
| Battle plan | Prepared before the battle | Fixed orders and conditions, e.g. "if the left flank breaks, the reserve advances" |

### 7.3 The sand table
- A planning and command view, like a table map in the lord's tent.
- It shows what the lord **knows** from scouts and messengers. That information may be late or wrong.
- Orders given here still travel by messenger or signal. They are not instant.
- Used before the battle to make the plan, and during it to follow reports and send new orders.
- **TBD:** how it is shown (a separate screen or an overlay), what it shows, and how it is used during battle.

### 7.4 Realm-scale war
- Armies move across the world map, with sieges (the Chapter 1 siege is in §4.8), occupation, war score, peace and truces.
- **Two ways an army exists** (decision 12, owner 2026-12-18):
  - **The army the player is in** (even when he is a king or lord): when it meets an enemy, the battle is fought on
    the **local map** with the battle system above, and **every soldier is a character** (with Stress as morale, as
    in Chapter 1).
  - **An army without the player** (he is on another field, or stays in the capital): it is treated as **one
    character** with a **morale degree** (instead of each soldier's Stress), and probably its size, its condition
    and its commander (proposal).
  - **How it works (accepted by the owner, 2026-12-18):** how two army-characters fight each other when the player is not there (a quick
    result by numbers, morale and the commanders' traits); how an army's morale rises and falls (pay, food,
    victories, the commander's traits); what happens when the player **joins** an army-character (it turns into
    individual soldiers, with their Stress set from its morale) or **leaves** it (back to one character).
- **Reasons for war (TBD):** claims, de jure titles (lands a title rightfully includes), independence,
  and outlaw land grabs.

## 8. Open questions

1. How does the player control their character in battle: mouse, keyboard, or both?
2. ~~Can the player be knocked down instead of dying?~~ **Decided 2026-12-18:** yes, he can be knocked down **or**
   killed (decision 13). Still open: how deadly battle is for him (how often a hit kills rather than knocks down).
3. How detailed is melee: facing, formations, blocking and dodging, or simpler?
4. Which equipment, machines and items are in the Chapter 1 battle? Horses or not?
5. Can the player pause or slow time in battle?
6. How long does the final battle last in real minutes?
7. Where is the final battle fought, and what are the two sides' forces?
8. Can the player change role during a battle, e.g. take over a fallen leader's squad?
9. Do duels between named characters use the same system, or a special one?
10. How do civilian roles play: real-time actions, short choice events, or both?
