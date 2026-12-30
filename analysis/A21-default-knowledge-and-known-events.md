# A21 — Default knowledge and known events

> **Status:** **Final** for §1–§9 (decided by the owner: §1–§8 on 2026-12-17, §9 on 2026-12-18). Where §9 changed an
> earlier decision (event names, base Stress floors), §9 wins and the text below is marked. **§10 opened as a Draft**
> (2026-12-31): job definitions and the proofs for titles.
> **Date:** 2026-12-17
> **Asked by the owner** (while discussing A20 Q14, how a hard moment is detected): "Some events are default
> knowledge for all people, like 'defend battle', 'invasion battle', 'trial of heresy', 'plague', 'crop failure',
> 'jousting tournament', 'coronation ceremony', so when the authority has declared, and people have heard, read,
> told the declaration, he would know this thing would happen (or happening). […] We have discussed the default
> knowledge system from many aspects, like job name, so we need a separate analysis for the default knowledge
> system." The owner's full rules are in §3.
> **Related:** [A20](A20-jobs-works-skills.md) (the default job list §4.4; hard moments §4.2, Q14),
> [A18](A18-trade-and-prices.md) §5.4 (who knows a price), [MEMORIES.md](../MEMORIES.md) (decision 9: knowledge in
> memory), [EVENTS.md](../EVENTS.md) §1.5 (awareness), [TRAITS.md](../TRAITS.md) §2.2 (temporary traits),
> [IDEAS.md](../IDEAS.md) (plans), [A12](A12-desire-and-daily-needs.md) (intents)

## 1. The question
1. **What is default knowledge?** Things a character knows from the start, without learning them in play. We have
   already decided some pieces (job names, prices, posts); they need **one system**.
2. **Known events:** some kinds of event (a battle, a plague, a coronation) are default knowledge. When an
   authority **declares** one, people who learn of the declaration know it **will happen, or is happening**.
3. What happens when a character **believes** such an event is true: **plans**, **temporary traits**, and for the
   player, **music**.
4. How a character can know **before** the declaration, from **signs**.

## 2. What we already have

| Where | What it says |
|---|---|
| MEMORIES.md decision 9 | One memory storage holds **everything** a character knows, including knowledge |
| A20 §4.4 (owner, 2026-12-16/17) | The **default job list**: common jobs known to everyone; special jobs only by related background. **Job knowledge never fades**, learned later or not; guesses made with it fade as usual |
| A20 §4.3 (owner) | A **default skill** lists the posts a character (the mayor) can give, and how many |
| A20 point 5 (owner) | **Each character's background** is designed at the start, and decides what he recognizes |
| A18 §5.4 (owner, 2026-12-13) | Not everyone knows the initial price of everything; only **related people** do |
| EVENTS.md §1.5, decisions 12 and 14 | A major event starts for a character **only when he is aware of it**: he sees it, does it, or learns of it; a **false rumour** can start it too |
| TRAITS.md decisions 6 and 7 | **Temporary traits**: Emotion (Angry, Afraid…) and Body status (Hungry, Cold…) |
| IDEAS.md, A12 | Plans (ideas) and intents: rule-run characters by rules, AI-played characters by AI, checked by rules |
| A20 Q14 (proposal) | Outcomes are **tagged** with a kind and size, so the rules can detect hard moments |

## 3. The owner's rules (2026-12-17)
1. **Some events are default knowledge for all people.** Examples: **defence battle**, **invasion battle**,
   **trial of heresy**, **plague**, **crop failure**, **jousting tournament**, **coronation ceremony**. When the
   **authority declares** one, and people **hear, read or are told** the declaration, they **know it will happen,
   or is happening**.
2. **Music (the player):** when the player knows of such an event, the **background music changes**. For a battle:
   more **tense** at the beginning; as time goes on, and as **more and more people know it**, the music becomes
   **more tense and grand**.
3. **When a character believes the event is true:**
   - **A. He makes a plan to deal with it.** What plan depends on his **traits and personality**. A rule-run
     (non-AI) character gets it by rules; an **AI-played** character creates it **by AI**, based on his traits and
     personality.
   - **B. Temporary traits:** during the event, some people **gain temporary traits**, which are **removed when they
     learn that the event is finished**. Which temporary traits he gets **depends on the traits he already has**.
4. **Knowing before the declaration:** an **AI-played character or the player** can know before the authority
   declares it, from what he sees and hears: he **sees a foreign army marching** towards the town; he **hears many
   farmers say the wheat is dying**.
5. **Default knowledge needs its own analysis** (this report), because it has come up in many places (job names,
   prices, posts, events).

## 4. How it could work (proposal)
### 4.1 Default knowledge: one system (proposal)
**Default knowledge** = what a character knows **from the start**, set by the game's data and his **background**,
not learned in play. It lives in his memory storage (MEMORIES.md decision 9), like all knowledge.

| Kind | Known by | Fades? | Where decided |
|---|---|---|---|
| **Common jobs** (carpenter, farmer, soldier…) | Everyone | **Never** | A20 §4.4 (owner) |
| **Special jobs** (scout, fence, engineer…) | Related background | **Never** | A20 §4.4 (owner) |
| **Event types** (battle, plague, coronation…) | Everyone (owner, rule 1); for **rare** ones, everyone knows they **exist**, but only a **related background** knows **how they work** (owner, 2026-12-17, Q2) | **Never** (world knowledge, Q1) | This report |
| **Initial prices** | Related people only | Price notes fade (A18 §5.2) | A18 §5.4 (owner) |
| **Posts he can give** | The holder of an office (the mayor) | **Never** while he holds the office (proposal) | A20 §4.3 (owner) |
| **Works he knows at the start** | His background (a farmer's son knows *Grow wheat*) | Work experience fades only inside a level | A20 §4.5 |
| **The town and people around him** | His background (his family, neighbours, the main places) | Ordinary memories | MEMORIES.md (later) |

**The pattern (decided by the owner, 2026-12-17, question 1):** default knowledge has **two layers**: **everyone**
knows the common layer; a **background** adds a special layer. Knowledge **about how the world works** (what a job
is, what a plague is) **never fades**; knowledge **about the current state** of things (today's price, who is where)
fades as usual.

### 4.2 An event type (proposal)
Each known event type is **one entry in a data file**, like a work or a recipe. Example:

| Part | Example: **Invasion battle** |
|---|---|
| **Name** | Invasion battle (an enemy army attacks the town) |
| **Known by** | Everyone (default knowledge) |
| **Who can declare it** | The lord, the captain, the mayor (Chapter 1) |
| **The declaration** | *"The enemy marches on us. Every able man to the walls."* Spread by the crier, the bell, posted at the market |
| **Signs before it** (§4.4) | A foreign army seen on the road; refugees arriving; scouts not coming back; smoke from the villages |
| **Plans** (§4.5) | Defend, flee, hide valuables, hoard food, pray, profit, betray |
| **Temporary traits** (§4.6) | Afraid, Battle-eager, Defiant, Despairing… by his traits |
| **How it ends** | Declared over (victory, defeat, the enemy leaves); seen (the enemy is gone) |
| **Hard moments** (A20 Q14) | Its outcomes are tagged *battle and death* |
| **Music** (§4.7) | Tense at first; more tense and grand as it goes on and spreads |
| **Base Stress** (§4.6.1, owner 2026-12-17) | While the battle lasts, everyone who knows of it gains a basic Stress degree (A13). Floor 15, +1 a day, ceiling 60 (**changed by §9.4, 2026-12-18:** enemy invasion 10, siege 15, defence 20; attackers half); veterans and Brave people often skip the daily rise, Craven people gain +2 a day (Q8) |

**The parts of an entry (decided by the owner, 2026-12-17, Q3):** the seven parts above (who declares, the
declaration, signs, plans, temporary traits, how it ends, music and the hard-moment tag), **plus an eighth part
added by the owner: base Stress** for events like battles.

**The Chapter 1 list (accepted by the owner, 2026-12-17, Q2; the owner will add more later; names changed by §9,
2026-12-18):** **enemy invasion** and **defence** (the town's side), **Campaign** and **battle** (the empire's
side), siege, plague, crop failure, fire, flood, a trial of heresy, a public execution, a jousting
tournament, a fair or festival, a wedding of the lord's family, a coronation, the death of the lord (14 types).

**Rare event types (owner, 2026-12-17, Q2):** everyone knows that a rare event (a trial of heresy) **exists**; only
a **related background** knows **how it works** (a priest knows its steps and its dangers).

### 4.3 Knowing that an event is happening (proposal)
A character **believes** an event is real when he learns of it, as for any major event (EVENTS.md §1.5):

| How he learns | How sure | Example |
|---|---|---|
| **He hears or reads the declaration** | **Sure** (an authority said it) | The crier at the market |
| **He is told** by someone who heard it | Fairly sure | His wife: *"The bell means the enemy is coming."* |
| **A rumour** | Unsure; he may doubt it | *"They say the plague is in the next village."* It may be **false** |
| **He sees it himself** | Sure | The enemy at the gate |
| **He reads the signs** (before any declaration, §4.4) | A **guess**, unsure | Smoke rising from the villages |

- **Believing** = his memory holds the event as "sure" or "fairly sure" (a doubter with only a rumour may wait).
- The event itself is **real** or **not**: a false rumour of plague can make people believe in a plague that does
  not exist, and they still make plans and gain temporary traits (EVENTS.md decision 14).

### 4.4 Knowing before the declaration: signs (the owner's rule 4; details are a proposal)
- Each event type lists its **signs** (§4.2). A sign is an ordinary thing he can see or hear: an army on the road,
  farmers talking about dead wheat, rats dying in the street.
- **The owner's rule:** the **player** and **AI-played characters** can know before the declaration from signs.
  - **The player** sees the signs himself and decides what they mean; the game does **not** tell him (perhaps a
    hint, with **Observant**).
  - **An AI-played character** notices the sign by rules (A02 who notices), and **the AI decides** whether it means
    an invasion.
  - **Rule-run characters can guess from strong signs** (owner, 2026-12-17, question 4), by rules. How (proposal):
    each sign has a **strength** in the event type's data (smoke far away: weak; the enemy army on the road: strong);
    the chance to guess rises with the sign's strength, a **related background** or work (a soldier reads banners, a
    farmer reads blight) and **Observant** (Oblivious lowers it); **several signs** add up. Only **strong** signs, or
    several weaker ones together, can make a rule-run character guess.
- **A guess is a perception, "unsure"**, and can be wrong: the "army" may be a merchant caravan.
- **Story value:** the player who reads the signs early can act first: warn the captain, hide his savings, buy grain
  before prices rise (A18), or leave town.

### 4.5 Plans for an event (the owner's rule 3A; plan templates per event type decided by the owner, 2026-12-17)
- **Rule-run characters:** each event type lists **plan templates** (A12 intents, IDEAS.md). The rules choose one by
  his **traits and personality**, his **job** and his **family**:

| His traits (examples) | Plan for an invasion |
|---|---|
| Brave, loyal to the lord | Go to the walls; join the defence |
| Craven, has a family | Flee with the family; or hide in the cellar |
| Greedy | Hoard food to sell dear; buy weapons cheap from those who flee |
| Zealous | Pray at the church; preach courage |
| Ambitious | Volunteer to lead; seek the captain's notice |
| Deceitful, disloyal | Offer to open the gate to the enemy (rare) |

- **AI-played characters:** the AI writes the plan from his traits, personality and situation, as for ideas
  (IDEAS.md §3.2); the **rules check** it.
- **The player** makes his own plan.

### 4.6 Temporary traits during an event (the owner's rule 3B; details are a proposal)
- When he **believes** the event is real, the rules give him **temporary traits**, chosen by the **traits he
  already has**. They are **removed when he learns the event is finished** (declared, seen, or told). A man who has
  not heard that the siege ended **keeps** them.
- **Which group (owner, 2026-12-17, Q6): split by kind.** A feeling that can come from many things, like
  **Afraid**, stays in the existing **Emotion** group (TRAITS.md §2.2). A trait that exists only because of the
  event, like **Battle-eager**, goes into a **new group, Event state**, and is removed when he learns the event ended.
  Which group each other example goes into: proposal, to check with the owner.
- **Examples:**

| Event | Has these traits | May gain (temporary) |
|---|---|---|
| Invasion, siege | Craven, Paranoid | **Afraid**, **Panicked** |
| Invasion, siege | Brave, Wrathful | **Battle-eager** |
| Invasion, siege | Stubborn, loyal | **Defiant** |
| Plague | Paranoid, Craven | **Fear of sickness** (avoids people) |
| Plague | Zealous | **Penitent** (prays, fasts) |
| Crop failure | Thrifty, has a family | **Worried** (hoards, works more) |
| Tournament, festival | Gregarious, Lustful | **Festive** (Fun need filled faster, A12) |
| Coronation | Ambitious | **Hopeful** (seeks favour) |

#### 4.6.1 Base Stress during an event (the owner's rule, 2026-12-17)
- **The owner's rule:** during events such as an **invasion battle** or a **defence battle** (now **enemy invasion** and
  **defence**, §9.4; the floors there replace the numbers below), **everyone who knows
  of the event** (believes it, §4.3) gains a **basic Stress degree** (A13) for as long as the event lasts.
- **How it works: a floor (owner, 2026-12-17, Q8).** Three options were compared: **once** (one jump), **each day**
  (a little more every day), and a **floor** (a lowest level). On cost, *once* is cheapest, the *floor* nearly as
  cheap (one check when Stress would fall), *each day* costs most (every person, every day). On fitting the real
  world, *once* fits worst (fear does not end after one good night while the enemy is outside), *each day* can pile
  up too high (people get used to danger), and the *floor* fits best. **The owner chose the floor:**
  - when he learns of the battle, his Stress rises **up to the floor** if it is below it; if it is already higher,
    nothing is added;
  - other things can still push it **higher**;
  - his Stress still **falls** each day as usual (sleep, fading, `pray`), but **never below the floor** while the
    event lasts;
  - when he **learns the event is over**, the floor goes away and his Stress fades normally. A man who has not heard
    that it ended **keeps** the floor.
- **Plus a daily rise and a ceiling (owner, 2026-12-17, Q8):** the floor alone was not enough. While the event lasts,
  the event **also adds a little Stress each day**, so a long siege weighs more than a short one. This daily rise
  **stops at a ceiling**. The ceiling limits only what the event itself adds: other causes (hunger, a wound, seeing a
  friend die) can still push Stress above it. (Stress is 0 = no stress, 100 = the worst; Breaking from 80, A13.)
- **The floor is 15** (owner, 2026-12-17; 30 was too high for news alone).
- **The formula for most people (owner, 2026-12-17):** floor **15**, **+1 a day**, ceiling **60** (below Breaking
  at 80).
- **Some people often skip the daily rise (owner, 2026-12-17):** they are **not immune**, but each day they have a
  **high chance** that the battle adds **no** Stress that day.
- **Who skips, and the chance (owner, 2026-12-17, Q8):**
  - a **veteran** (he has fought in a battle before): **50%** chance each day to skip the +1;
  - a **Brave** character: **30%**;
  - both **add up**, but the chance is **capped at 70%**, so even a brave veteran feels the strain in time.
- **Craven characters gain more (owner, 2026-12-17, Q8):** **+2 a day** instead of +1 (same floor and ceiling).
- **A roll each day (owner, 2026-12-17):** the chance to gain the daily +1 is **rolled once a day** for each person
  who knows of the event, not decided once at the start. So the same man may gain Stress one day and not the next.
- **Example:** a man at 0 learns of the battle: he jumps to 15, then 16, 17… and stops rising from the battle at 60, about 45 days
  later. Sleep and prayer still lower him, but never under 15 until he learns the battle ended.
- **Other event types with base Stress (owner, 2026-12-17, Q8):** besides the battles, a **siege** and a
  **plague** carry base Stress:
  - **siege:** floor **10**, **+1 every two days** (it drags on longer, so it rises more slowly);
  - **plague:** floor **15** for people **in the town** where it spreads; **lower** for people who only hear of it
    from far away.
- **Ceilings and far-away plague (owner accepted, 2026-12-17):** siege and plague also stop rising at **60**, like a
  battle; a far-away plague has a floor of **5**.

- **Effects:** like Emotions: they change dialogue chances, plans, Stress (A13), work. They also change how the
  **hard moments** of the event hit him (Afraid → more likely to break; Battle-eager → less).

### 4.7 Music for the player (the owner's rule 2; details are a proposal)
- **The music follows the player's knowledge, not the truth.** It changes only when **the player** knows of the
  event (declared, told, or he believes the signs). This way the music never **gives away** a secret he has not
  learned (an invasion he has not noticed stays silent in the music).
- **Intensity** goes up with two things (owner): **time** since the event began, and **how many people know it**
  (the share of the town that believes it). **Number of levels (owner, 2026-12-17, Q7): a mix.** Big, long events
  with a large impact (enemy invasion, defence, Campaign, battle, siege, plague) get **4 levels**; smaller events (festival,
  tournament, coronation…) get **3**. This saves music where a fourth level adds little. For example, an invasion:
  *uneasy* (rumours) → *tense* (declared) → *grand and tense* (most of the town knows; the enemy is near) →
  *battle* (the fight starts).
- **Counting who knows:** the rules keep one **counter** per event: how many characters believe it. It changes
  only when someone learns of it, so it costs almost nothing.
- **Each event type** has its own music set: a tournament grows **festive**, a plague **sad and heavy**, a
  coronation **solemn and grand**.

### 4.8 Size and cost (proposal)
- **Default knowledge** is small and fixed: about 30–50 job types and 10–15 event types, as lists of ids (a few
  bytes per character). It never fades, so it needs **no nightly check**.
- **An active event:** one counter of believers; temporary traits given **once** when he learns it and removed
  **once** when he learns it ended; plans chosen once. No AI except for AI-played characters' plans and readings of
  signs.

## 5. Recommendation (proposal)
1. One **default knowledge** system with two layers (everyone / background); world knowledge never fades, current
   state fades (§4.1).
2. **Event types** as data entries with declaration, signs, plans, temporary traits, ending and music (§4.2).
3. Believing by declaration, telling, rumour, seeing, or signs (§4.3–4.4).
4. Plans by traits (rule-run) or AI (AI-played) (§4.5); temporary traits by traits, removed when he learns it ended
   (§4.6).
5. Music follows **the player's knowledge**, rising with time and the number who know (§4.7).
6. When Final: EVENTS.md (known event types, declaration), MEMORIES.md (default knowledge), TRAITS.md (event
   temporary traits), IDEAS.md (event plans), PLAN.md (music), A20 (job list as part of default knowledge).

## 6. Questions for the owner
1. ~~**Default knowledge** (§4.1)~~: **Decided 2026-12-17:** two layers (everyone / background); world knowledge
   never fades, current state fades (owner).
2. ~~**Event types** (§4.2)~~: **Decided 2026-12-17:** the 14-type list is accepted; the owner will add more later.
   Rare ones: everyone knows they exist, only a related background knows how they work (owner).
3. ~~**Event type entry** (§4.2)~~: **Decided 2026-12-17:** the seven parts accepted, plus an eighth, **base
   Stress** for events like battles (owner).
4. ~~**Rule-run characters and signs** (§4.4)~~: **Decided 2026-12-17:** rule-run characters **can guess from strong
   signs** (owner). (How: sign strength, background or work, Observant, several signs add up: proposal.)
5. ~~**Plans** (§4.5)~~: **Decided 2026-12-17:** each event type has its own **plan templates**, chosen by traits,
   job and family (owner).
6. ~~**Temporary traits** (§4.6)~~: **Decided 2026-12-17:** split: everyday feelings like **Afraid** stay in
   **Emotion**; event-only traits like **Battle-eager** go into a new **Event state** group (owner).
7. ~~**Music** (§4.7)~~: **Decided 2026-12-17:** a mix: **4 levels** for big, long events (battles, siege,
   plague), **3** for small ones (owner). It follows the player's knowledge, not the truth; 3–4 levels per event type; rises with time
   and the share of the town that knows?
8. **Base Stress** (§4.6.1, the owner's rule 2026-12-17; **everyone who knows of the event** gets it; it works as
   a **floor**, plus a **daily rise** up to a **ceiling**, owner 2026-12-17): floor **15**, **+1 a day**, ceiling **60** for most
   people (decided); some people have a **high chance to skip** the daily rise (decided). ~~Who, what chance,
   which traits, which event types~~: **Decided 2026-12-17:** veteran 50%, Brave 30%, they add up, cap 70%; Craven
   +2 a day; siege (floor 10, +1 every two days) and plague (floor 15 in town, lower far away) also carry it (owner).

## 7. The owner's decision
**All questions decided; the owner confirmed the report as Final on 2026-12-17.**
- **2026-12-17:** the owner's rules in §3: **known event types** are default knowledge for all; a **declaration**
  by an authority, heard, read or told, makes people know the event will happen or is happening; the player's
  **music** changes, more tense and grand with time and as more people know; a character who **believes** it makes
  a **plan** by his traits (rule-run by rules, AI-played by AI) and may gain **temporary traits** by his traits,
  removed when he learns it is over; the **player and AI-played characters** can know **before** the declaration
  from signs; **default knowledge** gets its own analysis (owner).
- **2026-12-17:** **rule-run characters can guess from strong signs** too (Q4) (owner). Written into §4.4.
- **2026-12-17:** default knowledge has **two layers**, everyone and background; **world knowledge never fades**,
  **current state fades** as usual (Q1) (owner). Written into §4.1.
- **2026-12-17:** the Chapter 1 list of **14 event types** is accepted, more to be added later by the owner; for
  **rare** event types, everyone knows they **exist**, only a **related background** knows **how they work** (Q2)
  (owner). Written into §4.1 and §4.2.
- **2026-12-17:** the **seven parts** of an event type entry are accepted, and the owner **adds an eighth: base
  Stress**: during events like an invasion or defence battle, **everyone who knows of it** gains a basic Stress
  degree (Q3) (owner).
  Written into §4.2 and §4.6.1; the details are the new Q8.
- **2026-12-17:** part of Q8: base Stress works as a **floor**: Stress rises up to it when he learns of the event,
  still falls each day as usual but never below it, and the floor goes away when he learns the event is over
  (owner). Written into §4.6.1.
- **2026-12-17:** more of Q8: the event **also adds Stress each day** while it lasts, up to a **ceiling**; so base
  Stress has a **floor and a ceiling** (owner). The ceiling limits only what the event adds. Written into §4.6.1.
- **2026-12-17:** the **floor is 15** (owner). Written into §4.6.1.
- **2026-12-17:** the chance to gain the daily +1 is **rolled each day** (owner). Written into §4.6.1.
- **2026-12-17:** **+1 a day** up to a ceiling of **60** for most people; **some people** have a **high chance each
  day** that the battle adds nothing (not immune) (owner). Written into §4.6.1.
- **2026-12-17:** the rest of Q8: skip chance **veteran 50%**, **Brave 30%**, they add up, **capped at 70%**;
  **Craven +2 a day**; **siege** (floor 10, +1 every two days) and **plague** (floor 15 in town, lower far away)
  also carry base Stress (owner). Written into §4.2 and §4.6.1.
- **2026-12-17:** siege and plague ceiling **60**; far-away plague floor **5** (owner accepted the proposal). Written into §4.6.1.
- **2026-12-17:** each event type has its own **plan templates**, chosen by traits, job and family (Q5) (owner).
  Written into §4.5.
- **2026-12-17:** temporary traits are **split**: Afraid stays in **Emotion**; event-only traits like
  **Battle-eager** go into a new **Event state** group (Q6) (owner). Written into §4.6.
- **2026-12-17:** music levels are a **mix**: **4** for big, long events (battles, siege, plague), **3** for small ones (Q7) (owner). Written into §4.7.

## 8. Changes made to the plan documents
- [EVENTS.md](../EVENTS.md): decisions 40–44; new §1.8 (known event types, declarations, signs, base Stress)
- [MEMORIES.md](../MEMORIES.md): decision 13; new §1.1 (default knowledge)
- [TRAITS.md](../TRAITS.md): decision 16; new §2.6 (Event state)
- [IDEAS.md](../IDEAS.md): decision 4; new §3.6 (plans for known events)
- [PLAN.md](../PLAN.md): new §6.11 (music for events)
- Not changed: [A20](A20-jobs-works-skills.md) (still a Draft; its job list is shown as default knowledge in MEMORIES.md §1.1)
- **§9 (2026-12-18):** [EVENTS.md](../EVENTS.md): decision 44 changed, new decisions 45–48, §1.8 (event names,
  base Stress table, several events at once, fight results, when hard moments are rolled); [PLAN.md](../PLAN.md)
  §6.11 (event names in the music levels); [WARFARE.md](../WARFARE.md) §4.1, §4.7 (the fight results table) and
  new §4.9 (war events and their stages). **Moved 2026-12-18:** the war details first put in EVENTS.md §1.8 now
  live in WARFARE.md §4.7 and §4.9; EVENTS.md keeps the general rules (base Stress, events at once, hard moments)
  with links.

## 9. Battle events in more detail (reopened 2026-12-17; Final 2026-12-18)
> **Asked by the owner** (while discussing A20 Q14, when a hard moment is rolled): *"We should decide the event
> system in more detail, for example the types of battle like invasion battle and defence battle."* The owner chose
> to do this here in A21, not in a new report.

### 9.1 The gap: "battle" means two things
| Where | What a "battle" is | How long |
|---|---|---|
| This report (§4.2, §4.6.1) | A **known event**: declared, with base Stress rising +1 a day to 60 | **Weeks** (about 45 days to reach 60) |
| [WARFARE.md](../WARFARE.md) §4, §5 | The **fight itself**: about 300–400 men, real time, on the battle map | **10–20 real minutes** (proposal there) |

A20 Q14 needs to know **when** a hard moment is rolled, so the two must fit together.

### 9.2 A war event moves in stages (accepted by the owner, 2026-12-18)
A **war event** (e.g. an invasion) is the long event. It moves through **stages**; each stage is set by the rules
or declared by an authority:

| Stage | What happens | Music (§4.7, 4 levels) |
|---|---|---|
| 1. **Signs** | Rumours, refugees, smoke (§4.4); not declared yet | Uneasy (only if the player believes it) |
| 2. **Declared** | The lord or captain declares it; people make plans (§4.5); base Stress starts (§4.6.1) | Tense |
| 3. **The enemy is near** | The army is seen close; most of the town knows | Grand and tense |
| 4. **A fight** | One real-time fight on the battle map (WARFARE.md). There can be **several fights** in one war | Battle |
| 5. **Siege** (if it happens) | The enemy surrounds the walls; the **siege** event starts inside the war (its own base Stress, §4.6.1) | Grand and tense, battle during assaults |
| 6. **The end** | Declared over (victory, defeat, the enemy leaves) or seen; temporary traits and the Stress floor go when he learns it | Back to normal |

Between fights (stages 3 and 5) normal life goes on, with fear: people work, hoard, pray, flee.

### 9.3 When a hard moment is rolled (for A20 Q14; accepted by the owner, 2026-12-18)
- **After each fight:** **one roll per person**, for the worst thing he lived or saw in that fight (A20 Q14; how
  extra deaths count is A20's choice A, B or C). It is rolled **when the fight ends for him** (the fight is over, or
  he leaves it).
- **During a siege:** one roll **each night**, for the worst thing that day.
- **During a plague:** one roll **each week**.
- **Lasting traits** from it (Blooded, Battle-scarred) are gained **at night**, like other trait changes (A09 §4.12).

### 9.4 The owner's design: Enemy invasion with sub-events (owner, 2026-12-17, Q9)
- **"Defence battle" is replaced by "Enemy invasion"** (owner, corrected 2026-12-17). It is the **defending
  side**: an enemy invades our land. It is a **bigger event** that **lasts a long period**.
- **No "sub-events"** (owner, 2026-12-18): a **defence** (one fight) and a **siege** are **event types of their
  own**. They can happen **on their own**, without an enemy invasion; during a long enemy invasion, a defence can
  happen **many times**.
- **The fight sub-event has a different name on each side** (owner, 2026-12-18): **defence** in an **Enemy
  invasion** (we defend), **battle** in a **Campaign** (our side attacks). It is the same real-time fight
  (WARFARE.md); only the name, the plans and the temporary traits differ.
- **"Invasion battle" is renamed "Campaign"** (owner, 2026-12-18): the **attacking side**, our army goes out to
  fight another land. It is the mirror of **Enemy invasion**.
  - **The name people hear (owner accepted, 2026-12-18):** the declaration names the target and the aim: *"**Conquest of**
    Harrowford"* (to take and keep it), *"**Campaign against** the Baron of Ostmark"* (to punish him or force a
    treaty), *"**Relief of** Greywall"* (to save an allied town under siege). The aim can be a **lie**: people
    believe the declaration (§4.3), so a lord may declare a relief while he plans a conquest.
  - **Its events:** **battle** (owner, 2026-12-18: the attacking side's fight is called *battle*) and **siege** (we
    surround their walls) (owner accepted, 2026-12-18).
  - **In Chapter 1** (owner, 2026-12-18): Campaign is **used in the first chapter, on the empire's side**: the
    characters of the invading empire live the same war as a **Campaign** (with battles and a siege), while the town
    lives it as an **Enemy invasion** (with defences and a siege). One war, two event types, by side.
  - **Stress for the attacking side is half of the defending side** (owner, 2026-12-18). Floors: **Campaign 5**
    (invasion 10), **battle 10** (defence 20). The **daily rise is halved** too: **+1 every two days** (owner,
    2026-12-18, Q14).
  - **A siege adds no Stress to the attacking side** (owner, 2026-12-18, Q14): only the besieged feel it (floor 15).
- **Several events at once** (owner, 2026-12-18): during an enemy invasion, people can be inside **three tense
  events at the same time**: the **enemy invasion**, a **siege**, and a **defence** (fight). **Each one adds
  tension** (base Stress, §4.6.1) to the related people, **until that event ends**. The defence ends when the fight
  ends; the siege when it is lifted; the invasion last.
  - Raid, sortie and relief were offered as separate kinds of fight and **not** taken: **a raid is a kind of fight**
    (owner, 2026-12-17), covered by defence (or battle, in a Campaign).
  - **How the three combine (owner, 2026-12-18, Q13):** their base Stress **adds up**. *"In the real world, people
    under invasion, besieged, and sometimes made to fight on the wall were under very huge stress; it is normal for
    people to break"* (owner). **New floors** (owner):

    | Event | Floor |
    |---|---|
    | **Enemy invasion** | **10** |
    | **Siege** | **15** |
    | **Defence** (the fight) | **20** |

    So a man who knows of the invasion has at least 10; during a siege at least 25; on the wall in a defence at
    least **45**. With the daily rises and other causes (hunger, a friend killed), he can reach **Breaking (80,
    A13)**: that is intended.
  - **The ceiling (owner accepted, 2026-12-18, Q13):** each event's own daily rise stops at its own ceiling (60), but the
    **total** is **not** held below Breaking: only the Stress scale's top (100) limits it. Each event's floor goes
    away when he learns that event ended (the defence first, the siege next, the invasion last).
  - **Changes a Final decision:** §4.6.1 (and EVENTS.md decision 44) say a battle has floor 15 and a siege floor 10.
    When §9 is Final, these are updated to the new floors.
  - The stages in §9.2 stay: signs → declared → the enemy is near → fights (defences) and maybe a siege → the end.

### 9.4a The result of a fight changes Stress (owner, 2026-12-18)
**The owner's rule:** when our side **wins** a defence (or a battle, in a Campaign), the **Stress of the related
people goes down**; how much depends on the **result**. A **Pyrrhic victory** (won, but at a terrible cost) still
**adds** Stress.

| Result (owner) | What happened | Stress (owner accepted, 2026-12-18) |
|---|---|---|
| 1. **Huge victory** | No casualties on our side, huge casualties on theirs, the enemy retreats from the field | **−20** |
| 2. **Victory** | Some casualties on our side, huge casualties on theirs, the enemy retreats | **−10** |
| 3. **Successful defence** | Casualties about equal, the enemy retreats | **−5** |
| 4. **Pyrrhic victory** | Huge casualties on our side, the enemy retreats | **+10** (still adds Stress) |

**Details (owner accepted, 2026-12-18):**
- **Who:** everyone who **believes** the result, as for any event (§4.3): the fighters at once; the town when the
  news reaches them (a "told" result counts the same; a rumour of victory counts half).
- **The floors:** the fight's own floor (defence 20, battle 10) goes away when the fight ends (§9.4). The drop
  then lowers his Stress, but **never below the floors still running** (the invasion, the siege).
- **The rule decides the result** from the numbers of the fight (WARFARE.md): our losses and theirs as a share of
  each army, and whether the enemy left the field. E.g. huge = more than 40% of an army; none = under 5%.
- **Both sides:** the same table works for the empire's soldiers in a Campaign; their losses are our gains.
- **Defeats:** the owner's list covers victories; for the other results: **we retreat** (lost,
  but most men escaped) **+10**; **defeat** (heavy losses, we flee) **+20**; **rout or the walls fall** **+30**.
- **Hard moments are separate:** this Stress change is for everyone who believes the result; a man who saw his
  friend die still has his own hard-moment roll (§9.3).

### 9.5 Questions for the owner (§9)
9. ~~**Invasion battle and defence battle: what is the difference?**~~ **Decided 2026-12-17:** "defence battle"
   is replaced by **Enemy invasion** (the defending side), a bigger, long event made of **sub-events**: **battle**
   and **siege** (owner, §9.4). "Invasion battle" (the attacking side) is renamed **Campaign** (owner,
   2026-12-18). Earlier options:
   - **A.** *Invasion* is the **war event** (an enemy invades our land); *defence battle* is **one fight** inside it
     (defending the walls, the ford).
   - **B.** *Invasion* = **our side attacks** another land; *defence battle* = **the enemy attacks us**. Two war
     events, seen from two sides.
   - **C.** Merge them into one event, **War**, with the side (attacker / defender) as a part of the entry.
10. ~~**Sub-events** (§9.4)~~: **Decided 2026-12-17/18:** there are **no sub-events**: **defence** (or **battle**
    in a Campaign) and **siege** are event types of their own; they can happen alone, and a defence can happen many
    times during an enemy invasion; a raid is a kind of fight; the stages in §9.2 are accepted (owner).
11. ~~**When hard moments are rolled** (§9.3)~~: **Decided 2026-12-18:** one roll per person **after each fight**
    (the worst thing he lived or saw), when the fight ends for him; **each night** during a siege; **each week**
    during a plague; lasting traits from it are gained **at night** (owner).
12. ~~**Campaign** (§9.4)~~: **Decided 2026-12-18:** used **in Chapter 1, on the empire's side**; the declared name
    by aim (*Conquest of*, *Campaign against*, *Relief of*; the aim can be a lie); its events are **battle** and
    **siege**; Stress for the attacking side is **half** of the defending side (owner).
13. ~~**Several tense events at once** (§9.4)~~: **Decided 2026-12-18:** base Stress **adds up**; floors **enemy
    invasion 10, siege 15, defence 20** (up to 45 together); each event's daily rise stops at its own ceiling (60);
    the **total** is limited only by **100**, so breaking is possible and normal in such times (owner).
14. ~~**Halved Stress details** (§9.4)~~: **Decided 2026-12-18:** the attacking side's daily rise is halved too
    (**+1 every two days**); a **siege adds no Stress** to the attacking side (owner).
15. ~~**The result of a fight** (§9.4a)~~: **Decided 2026-12-18:** huge victory −20, victory −10, successful
    defence −5, Pyrrhic victory +10; defeats: retreat +10, defeat +20, rout or the walls fall +30; felt by everyone
    who believes the result (a rumour counts half); never below the floors still running; the rules decide the
    result from losses and who left the field; the same for both sides; hard moments stay separate (owner).

### 9.6 The owner's decisions (§9)
- **2026-12-17:** **Enemy invasion** replaces **defence battle** (owner corrected: it is the defending side, not invasion battle): a bigger event lasting a long period, made of **sub-events** such as **defence battle** and **siege** (Q9) (owner). Written into §9.4.
- **2026-12-17:** the sub-events of an enemy invasion are **only battle and siege**; raid, sortie and relief are not added (Q10) (owner). Written into §9.4.
- **2026-12-18:** the attacking side ("invasion battle") is named **Campaign**, the mirror of Enemy invasion (owner). Written into §9.4.
- **2026-12-18:** the fight sub-event is named **defence** in an Enemy invasion and **battle** in a Campaign (owner). Written into §9.4.
- **2026-12-18:** **no sub-events**: defence and siege are **event types of their own** and can happen alone; a
  defence can happen **many times** in one enemy invasion; the **stages in §9.2** are accepted; during an invasion
  people can be in **three tense events at once** (enemy invasion, siege, defence), and **each adds tension** to the
  related people until it ends (Q10) (owner). Written into §9.2 and §9.4.
- **2026-12-18:** **several tense events at once** (part of Q13): their base Stress **adds up**; new floors:
  **enemy invasion 10**, **siege 15**, **defence 20**; under invasion, siege and a fight on the wall, huge Stress
  and breaking are normal (owner). Written into §9.4.
- **2026-12-18:** **the ceiling** (the rest of Q13): each event's daily rise stops at its own ceiling (60); the
  **total** is limited only by **100** (owner accepted the proposal). **Q13 is now decided.** Written into §9.4.
- **2026-12-18:** **when hard moments are rolled** (Q11): one roll per person after each fight, when it ends for
  him; each night in a siege; each week in a plague; lasting traits gained at night (owner accepted the proposal).
  Written into §9.3.
- **2026-12-18:** **Campaign** (Q12): used **in Chapter 1, on the empire's side**; the declared names by aim are
  accepted; its events are **battle** and **siege**; **Stress for the attacking side is half** of the defending
  side (owner). Written into §9.4.
- **2026-12-18:** **halved Stress details** (Q14): the attacking side's daily rise is **+1 every two days**; a
  **siege adds no Stress** to the attacking side (owner). Written into §9.4.
- **2026-12-18:** **the result of a fight changes Stress** (new rule): a won defence or battle **lowers** the
  Stress of related people, by the result: **huge victory**, **victory**, **successful defence**; a **Pyrrhic
  victory** still **adds** Stress (owner). Written into §9.4a.
- **2026-12-18:** **all the §9.4a proposals accepted** (Q15): the amounts, defeats, who feels it, the floors, how
  the result is decided, both sides (owner). **All §9 questions are now decided.**

## 10. Job definitions: what each title needs (opened 2026-12-31, Draft)
> **Asked by the owner** (while discussing [A20](A20-jobs-works-skills.md) Q15, self-recognition): *"Proofs for a
> master … would be discussed at the knowledge system, please put this question into the knowledge system."*

### 10.1 What is already decided (A20 §4.4a, owner 2026-12-31)
- Each job's **definition** (default knowledge, §4.1) lists its **titles** in order (*Good smith*, *Master smith*…)
  and **what each needs**. This gives the player a clear goal.
- **No fixed maximum** of titles; in **common knowledge** a job has **at most 3**; further titles are **specific
  knowledge** (a related background).
- A character can **give himself**, or **recognize in others**, only titles he **knows**.
- **Self-recognition:** **at the moment** of praise, criticism or a great piece (no night check; A20 §4.4a), the rules check his **memories** (what others said
  about his work, what he has made or done) against the definition; if he passes, he gains the **job-name trait**
  (confidence, no other bonus).

### 10.2 The proofs (proposal)
A title's definition lists **proofs**: kinds of memory he must have. Example for *Master smith*:

| Proof | Example | Notes (proposal) |
|---|---|---|
| **Praise from many** | Praised by **at least 5 people** for his work | Memories of being told, "sure" |
| **or praise from those who know** | Praised by **2 people who know the work** (other smiths, soldiers who use swords) | Experts count more (A20 §4.4: the watcher rule) |
| **plus a great piece** | **At least 1 excellent piece** he made himself (quality "excellent", ITEMS.md §4.2) | A memory of what he did |

- **Lower titles** ask less (*Good smith*: praised by 3 people, or 1 expert; one good piece).
- **Other jobs use other kinds of proof:** a swordsman: fights won, a duel won against a known fighter; a farmer:
  good harvests; a healer: patients saved.
- The proofs are written **per title**, as data, so new jobs can have their own.

### 10.3 Questions for the owner (§10)
16. **The proofs** (§10.2): for a master, praised by 5 people, or by 2 people who know the work, **plus** one
    excellent piece he made himself? Lower titles ask less? Other jobs use other kinds of proof (fights won,
    harvests, patients saved)?

### 10.4 The owner's decisions (§10)
*(None yet.)*
