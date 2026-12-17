# Crowns of Ashvale — Traits

> Plan document for **traits**: the qualities that make up every character's personality, body and history.
> **Status: started. Traits are developed one by one in discussion.**
> Only traits the owner has agreed are in the main table (§2). Traits that other documents mention but that are
> not defined yet are listed as **candidates** (§3).
> Related: [PLAN.md §6.2](PLAN.md) (overview), [AI_CHARACTERS.md §3](AI_CHARACTERS.md) (character data),
> [EVENTS.md §1.6](EVENTS.md) (traits and daily-life events), [ACTIONS.md §2.4](ACTIONS.md) (traits and dialogue
> chances), [analysis/A02](analysis/A02-who-is-affected.md) Part 2 (seeing and hearing).

## 0. Decisions so far

| # | Decision | Source | Date |
|---|----------|--------|------|
| 1 | Traits get **their own plan document** (this one), with a **table of all traits** | Owner | 2026-11-27 |
| 2 | **Chapter 1 traits are developed one by one** in discussion | Owner | 2026-11-27 |
| 3 | **Observant** means a character has **more chance to understand** the information about things, or **the logic behind them**. Its opposite is **Oblivious** | [A02 §10.1](analysis/A02-who-is-affected.md), [EVENTS.md](EVENTS.md) decision 18 | 2026-11-27 |
| 4 | **Hawk Eye** (see further and in more detail) and **Fox Ear** (hear further and in more detail), with opposites **Poor Sight** and **Hard of Hearing** | [A02 §10.1](analysis/A02-who-is-affected.md) | 2026-11-27 |
| 5 | **Good Memory** (memories fade **more slowly**) and its opposite **Forgetful** (memories fade **faster**) | Owner | 2026-11-27 |
| 6 | **Temporary traits, labelled "Emotion":** some traits can be **removed after a short time**. Examples from the owner: **angry, afraid / fear** (§2.2) | Owner | 2026-11-27 |
| 7 | **A second group of temporary traits, labelled "Body status":** **Hot, Cold, Hungry, Thirsty** (§2.3). Cold and Hot moved here from Emotion | Owner | 2026-11-27 |
| 8 | **Emotions and body status have strength levels,** and the levels are **linked to each other** (e.g. Starving makes Angry come more easily) (§2.4) | Owner | 2026-11-27 |
| 9 | **More emotions:** **Ashamed** (shame), **Sad**, **Comforted** (comfort), **Envious** (envy), **Jealous** (jealousy) and **Joyful** (joy) (§2.2) | Owner | 2026-11-27 |
| 10 | **Envious and Jealous are merged into one emotion, Jealous.** It covers both wanting what another person has (envy) and fearing to lose what you have (jealousy); its **reason** tells which (§2.2) | Owner | 2026-11-27 |
| 11 | **Every emotion has a target and a reason:** **who** it is about and **what** it is about, e.g. *Angry at Edric, because he insulted me* (§2.5) | Owner | 2026-11-27 |
| 12 | **The proposals for emotions are accepted** (§2.2, §2.4, §2.5): causes, effects, how they go away, the 3 levels, how levels go up and down, the links between emotions, body status and lasting traits, and target and reason. **Afraid and Fear are one emotion.** **No moral emotions:** *Proud* and *Guilty* are **not** added | Owner | 2026-11-27 |
| 13 | **Proud is a lasting (permanent) trait,** not an emotion. It is a personality trait, listed as a candidate (§3). The short **feeling of pride** is covered by **Joyful** with a reason, e.g. *Joyful, because I won the duel*. A Proud character feels **stronger Joy about his own successes** and is **hurt more by shame** (§2.4) | Owner | 2026-11-27 |
| 14 | **Taciturn** is added as a personality candidate (§3): a character who **says little** and often **does not respond** when spoken to. It differs from **Shy**: a shy person is uneasy with people; a taciturn one is at ease but simply speaks little | Owner; [A08 §4.2](analysis/A08-plan-goals-and-responses.md) | 2026-12-09 |
| 15 | **Impulsive / Cautious** is a personality pair (§3). An **Impulsive** character acts on feeling without stopping to think: rough or sudden actions (e.g. `brawl`) get a **higher** chance, most of all when an emotion is strong. A **Cautious** character thinks first: rough or risky actions get a **lower** chance | Owner; [A08 §4.5.3](analysis/A08-plan-goals-and-responses.md) | 2026-12-09 |
| 16 | **A third group of temporary traits, "Event state":** traits that exist **only because of an event**, like **Battle-eager**, gained by a character's traits when he believes the event is real and **removed when he learns it ended**. Everyday feelings like **Afraid** stay in **Emotion** (§2.6) | [A21](analysis/A21-default-knowledge-and-known-events.md) | 2026-12-17 |

## 1. What every trait defines

The same properties for every trait, so they can be compared and built the same way:

| Property | Meaning |
|---|---|
| **Name** | e.g. *Hawk Eye* |
| **Group** | Personality, senses and mind, body and health, education, lifestyle, fame (see [PLAN.md §6.2](PLAN.md)), and two groups of **temporary traits**: **Emotion** (§2.2) and **Body status** (§2.3) |
| **Opposite** | The trait it excludes, if any (a character can't have both) |
| **Effects** | What it changes: ranges, chances of events, dialogue option chances, skills, opinions of others |
| **How it is gained** | Born with, learned by practice, given by an event |
| **How it is lost** | Age, wounds, events, acting against it for a long time |
| **Can it be hidden?** | Whether others can be wrong about it ([EVENTS.md §8](EVENTS.md): hiding and seeing through) |

## 2. Defined traits

### 2.1 Senses and mind

| Trait | Opposite | Effects | Gained | Lost |
|---|---|---|---|---|
| **Hawk Eye** | Poor Sight | Sees **further** (about **1.5×** the sight ranges) and in **more detail**. Very useful in battle: archers, scouts, lookouts, spotting ambushes | Mostly **born with**; also by long practice (e.g. hunter, scout) | Old age; wounds |
| **Poor Sight** | Hawk Eye | Sees **less far** and less detail | Born with; old age; wounds | — |
| **Fox Ear** | Hard of Hearing | Hears **further** (about **1.5×** the hearing ranges) and in **more detail**. Very useful in battle: sentries, especially at night; spotting ambushes and sneaking enemies | Mostly **born with**; also by long practice | Old age; wounds (e.g. a blow to the head) |
| **Hard of Hearing** | Fox Ear | Hears **less far** and less detail | Born with; old age; wounds | — |
| **Observant** | Oblivious | More chance to **understand** what is seen and heard: the information about things and **the logic behind them**. Gets daily-life events more often, and helps see through people who hide their true personality. Does **not** make sight or hearing longer | TBD | TBD |
| **Oblivious** | Observant | Rarely understands what is going on; gets fewer daily-life events | TBD | TBD |
| **Good Memory** | Forgetful | Memories **fade more slowly** ([MEMORIES.md §3](MEMORIES.md)) | TBD | TBD |
| **Forgetful** | Good Memory | Memories **fade faster** | TBD (proposal: also old age) | TBD |

The ranges these traits change are in [EVENTS.md §1.7](EVENTS.md) (full analysis in
[analysis/A02 Part 2](analysis/A02-who-is-affected.md)).

### 2.2 Emotions (temporary traits, decision 6)

Most traits last a long time. **Emotions** are traits that come and **go away after a short time**.
They are labelled **Emotion** so the game (and the player) can tell them apart from lasting traits.

**The owner's list:** **Angry**, **Afraid** (fear), **Ashamed** (shame), **Sad**, **Comforted** (comfort),
**Jealous** (envy and jealousy, merged: decision 10), **Joyful** (joy). (Cold and Hot are now **Body status**, §2.3.)

**Accepted by the owner (decision 12):**

| Emotion | Possible causes | Possible effects | Goes away when |
|---|---|---|---|
| **Angry** | Insulted, cheated, hurt; a major event such as betrayal ([EVENTS.md §1.3](EVENTS.md)) | More chance of rough dialogue options (insult, threaten, `attack`, `challenge`); worse at persuading and at hiding feelings | Time passes; revenge; an apology; `relax` |
| **Afraid** | Danger, threats, a battle, wounds, a dark omen | More chance to `flee`, obey, give in or lie; less chance to fight; Brave characters resist it, Craven ones get it more easily | The danger is gone; time passes; comfort from a friend; `pray` |
| **Ashamed** | Shamed in public, caught lying or stealing, failing at something important ([EVENTS.md §1.3](EVENTS.md) no. 15) | Avoids people and their eyes; worse at persuading; more chance to lie or hide; may try to make amends, or take revenge on whoever shamed him | Time passes; making amends; people forget |
| **Sad** | Loss: a death, a lost love, a lost home; bad news | Works worse; talks less; less chance to start new plans; at level 3 (grief) may give up | Slowly with time; comfort from friends or family; `pray` |
| **Comforted** *(a good emotion)* | Kind words from a friend, `pray`, `relax` at the tavern or at home, a warm meal, being safe | Pushes **Afraid**, **Sad** and **Angry** down; better at work and talk; more open to others | Time passes; a new shock |
| **Joyful** *(a good emotion)* | Good news, a success, a gift, praise, a promotion, a wedding, a victory | Better at work and talk; higher opinion of whoever caused it; more generous; at level 3 a little careless (notices less) | Time passes; bad news |
| **Jealous** (envy and jealousy) | **Wants what another has** (rank, money, skill, praise, a lover), or **fears losing what he has** (a lover, a friend, the lord's favour) **to a rival** | **Shared:** lower opinion of the target; more chance to gossip, cheat or sabotage; at level 3 may attack the target. **By reason:** *wants what he has* → more chance to **start an idea** to get it or take it ([IDEAS.md](IDEAS.md)); *fears losing* → `watch` the loved one and the rival, suspicious questions | He gets what he wanted; the target loses it; trust comes back; the rival is gone; the truth comes out; time passes |

**Accepted ideas (decision 12):**
- **Strength:** accepted (decision 8), see §2.4.
- **How long:** e.g. minutes to a few game hours for Angry; until the cause is gone for Cold and Hot.
- **Lasting traits change emotions:** e.g. a Vengeful character stays Angry longer; a Brave one is Afraid less.
- **Emotions can become lasting traits:** e.g. being Afraid very often in battle may turn a character Craven
  (like [EVENTS.md §3](EVENTS.md), where events add or remove traits).
- **Others can see emotions** with seeing and hearing ([EVENTS.md §1.7](EVENTS.md)), and some characters can
  **hide** them (Deceitful), like true personality ([EVENTS.md §8](EVENTS.md)).
- **Envy and jealousy are one emotion (decision 10).** The **reason** (§2.5) keeps the difference:
  > *Jealous of Edric — wants his rank.* (envy)
  > *Jealous of Edric — fears losing Wenna to him.* (jealousy)
- **Comforted and Joyful are different:** *comfort* is feeling **calm and safe**; *joy* is feeling
  **happy** because something good happened.
- **No moral emotions (decision 12):** *Proud* and *Guilty* are **not** emotions in the game. **Proud** is a
  lasting personality trait instead (decision 13, §3); the short feeling of pride is **Joyful** with a reason
  (*Joyful, because I won the duel*).

### 2.3 Body status (temporary traits, decision 7)

**Body status** traits are also temporary. They describe how the **body** feels, not the mind. They are labelled
**Body status**, apart from Emotion.

**The owner's list:** **Hot**, **Cold**, **Hungry**, **Thirsty**.

**Proposals (not decided):**

| Body status | Possible causes | Possible effects | Goes away when |
|---|---|---|---|
| **Hot** | Summer sun, heavy armour, hard work | Tires faster; more chance to make mistakes | Rest in the shade, water, taking off armour |
| **Cold** | Winter, rain, night outside, poor clothing ([ITEMS.md](ITEMS.md)) | Works and fights a little worse; more chance to fall ill if it lasts long | Warm clothes, a fire, going inside |
| **Hungry** | Time without food; a siege; poverty ([ITEMS.md §7](ITEMS.md): needs) | Works worse; easier to make Angry; may steal, beg or leave town ([ITEMS.md](ITEMS.md)) | Eating |
| **Thirsty** | Time without water; heat; hard work or battle | Tires faster; worse than hunger if it lasts long | Drinking water or beer |

**Ideas to decide later (proposals):**
- **Strength:** accepted (decision 8), see §2.4.
- **More body status:** e.g. Tired, Drunk, In Pain.

### 2.4 Strength levels and how they are linked (decision 8)

**The owner's decision:** every emotion and body status has **strength levels**, and the levels are **linked**:
one can make another come more easily, or make it stronger. The details below were **accepted by the owner** (decision 12).

#### Levels

Each one has **3 levels**. Only one level of the same emotion or status at a time.

| Name | Level 1 (weak) | Level 2 | Level 3 (strong) |
|---|---|---|---|
| **Angry** (Emotion) | Annoyed | Angry | Furious |
| **Afraid** (Emotion) | Uneasy | Afraid | Terrified |
| **Ashamed** (Emotion) | Embarrassed | Ashamed | Humiliated |
| **Sad** (Emotion) | Downcast | Sad | Grief-stricken |
| **Comforted** (Emotion) | At ease | Comforted | At peace |
| **Joyful** (Emotion) | Pleased | Joyful | Elated |
| **Jealous** (Emotion) | Begrudging | Jealous | Consumed by jealousy |
| **Hot** (Body status) | Warm | Hot | Overheated |
| **Cold** (Body status) | Chilly | Cold | Freezing |
| **Hungry** (Body status) | Peckish | Hungry | Starving |
| **Thirsty** (Body status) | Dry | Thirsty | Parched |

**What each level means:**
- **Level 1:** a small effect. Mostly flavour, and a small change in dialogue chances.
- **Level 2:** a clear effect on work, fighting and choices (the effects in §2.2 and §2.3).
- **Level 3:** a strong effect. The character may **lose control**: a Furious character may attack, a Terrified
  one may flee or freeze. A **body status at level 3 that lasts long** can cause illness, wounds or death
  (e.g. Starving in a siege, Freezing on a winter night, Parched in a battle in summer).

**How levels go up and down:**
- **Up:** each cause adds one level (an insult → Annoyed; a second insult → Angry). A big cause can add two or
  three levels at once (a lover killed → Furious; an ambush → Terrified).
- **Down:** levels fade **one step at a time** as time passes, or drop at once when the cause is gone
  (eating removes Hungry; going inside removes Cold, step by step).

#### Links between them

| When a character is… | …it makes this come more easily, or stronger |
|---|---|
| **Hungry** (level 2) | **Angry**: insults and bad news add one more level |
| **Starving** (level 3) | **Angry** and **Afraid** (desperation); more chance to steal, beg or leave town |
| **Thirsty** / **Parched** | **Hot** rises faster; tires faster |
| **Hot** (level 2–3) | **Angry**: short tempers in the heat |
| **Cold** (level 2–3) | **Hungry** comes faster (the body burns food to stay warm) |
| **Cold** + **Hungry** together | More chance to fall **ill** |
| **Afraid** (level 2–3) | **Angry** is pushed down (fear wins in the moment); when the danger is gone, anger may come back |
| **Furious** (level 3) | **Afraid** is pushed down: a Furious character may fight when he should flee |
| **Comforted** | **Afraid**, **Sad** and **Angry** each go down **one level** when Comforted comes |
| **Joyful** | **Sad** and **Angry** go down **one level**; at level 3 (Elated), the character notices less (less chance of daily-life events, [EVENTS.md §1.6](EVENTS.md)) |
| **Sad** (level 2–3) | **Joyful** is hard to reach, and fades faster |
| **Hungry**, **Cold**, **Afraid** (level 2–3) | **Comforted** is hard to reach: it is hard to feel at ease while starving, freezing or in danger |
| **Ashamed** | **Angry** at whoever shamed him (if Proud or Vengeful), or **Sad** (if not) |
| **Sad** (level 3, grief) | **Comforted** fades faster; **Angry** may follow if someone is to blame (revenge) |
| **Jealous** (level 2–3) | **Angry** at the rival comes more easily; at level 3, **Furious** |
| Someone else is **Joyful** about what he wanted | **Jealous** comes more easily |
| **Jealous** for a long time | **Angry** at the target comes more easily |

**Links with lasting traits:**

| Lasting trait | Effect on emotions and body status |
|---|---|
| **Brave** / **Craven** | Brave: Afraid is **one level lower**. Craven: Afraid is **one level higher** |
| **Vengeful** | Angry fades **more slowly** |
| **Patient** | Angry comes **more slowly** (needs one more cause per level) |
| **Proud** | **Joyful** about his own successes comes **one level higher**. **Ashamed** comes **one level higher**, and turns into **Angry** at whoever shamed him (decision 13) |
| **Honest** / **Deceitful** | Honest: more **Ashamed** when caught lying. Deceitful: less |
| **Greedy** / **Ambitious** / **Content** | Greedy and Ambitious: **Jealous** (wanting what another has) comes more easily. Content: less |
| **Paranoid** / **Trusting** | Paranoid: **Jealous** (fear of losing) comes more easily. Trusting: less |
| **Strong** / **Sickly** | Strong: body status hurts less at level 3. Sickly: falls ill sooner when Cold or Hungry |

**Emotions can turn into lasting traits:** being Terrified often in battle may turn a character
**Craven**; staying Furious at one person for a long time may make him **Vengeful**; being Jealous for a long
time may make him **Greedy** or **Ambitious** ([EVENTS.md §3](EVENTS.md):
events add or remove traits).

### 2.5 Target and reason (decision 11)

**Every emotion has a target and a reason.**

| Part | Meaning | Example |
|---|---|---|
| **Emotion and level** | Which emotion, how strong (§2.4) | Angry (level 2) |
| **Target** | **Who** (or what) it is about | Edric |
| **Reason** | **What** it is about: the cause | He insulted me at the tavern |

> *Angry at Edric (level 2), because he insulted me at the tavern.*
> *Afraid of the general (level 3), because his army is at the border.*
> *Jealous of Edric (level 1), because he wants Edric's rank.*

**Accepted by the owner (decision 12):**
- **The target changes what he does.** Being Angry at Edric makes rough options more likely **with Edric**, and
  only a little with others.
- **Some emotions may have no person as target:** e.g. *Afraid of the dark*, *Sad about the burned farm*,
  *Joyful about the harvest*. The target can then be a thing, a place or a situation.
- **The same emotion can have more than one target:** e.g. *Angry at Edric* and *Angry at the tax officer* at
  the same time, each with its own level.
- **The reason links to a memory:** the cause is stored as a memory ([MEMORIES.md](MEMORIES.md)), so the
  character can `recall` why he feels this way, and the AI can use it when it writes dialogue or ideas.
- **Others can see the target, not always the reason:** people may see that he is angry **at Edric**, but not
  know **why** ([EVENTS.md §1.7](EVENTS.md), [EVENTS.md §8](EVENTS.md)).
- **Body status has no target** (being Hungry is not *about* anyone), but it can have a reason (*no food
  since yesterday*).

### 2.6 Event state (temporary traits, decision 16)
**Event state** traits come with a known event ([EVENTS.md §1.8](EVENTS.md)) and go when the character **learns** it
is over. A man who has not heard that the siege ended keeps them. Feelings that can come from many things (Afraid)
stay **Emotions** (§2.2).

| Event | Has these traits | May gain |
|---|---|---|
| Invasion, siege | Brave, Wrathful | **Battle-eager** (Event state) |
| Invasion, siege | Craven, Paranoid | **Afraid** (Emotion) |

Other examples from [A21](analysis/A21-default-knowledge-and-known-events.md) §4.6 (Panicked, Defiant, Fear of sickness, Penitent, Worried, Festive, Hopeful) still need
their group decided (proposal: Event state where they exist only because of the event).

**Brave, Craven and veterans and base Stress:** see [EVENTS.md §1.8](EVENTS.md) (decision 44).

## 3. Candidates (mentioned in the documents, not defined yet)

These names appear in the documents as examples. Each still needs its effects, gains and losses decided.

| Group | Candidates | Where mentioned |
|---|---|---|
| **Personality pairs** | Brave / Craven · Honest / Deceitful · Ambitious / Content · Kind / Cruel · Generous / Greedy · Diligent / Lazy · Zealous / Cynical · Paranoid / Trusting · Gregarious / Shy · **Impulsive / Cautious** (owner, decision 15) | [PLAN.md §6.2](PLAN.md), [A08](analysis/A08-plan-goals-and-responses.md) |
| **Other personality** | Vengeful · Patient · Fair · **Proud** (owner, decision 13; opposite e.g. **Humble**, proposal) · **Taciturn** (owner, decision 14: says little, often gives no response; opposite e.g. **Talkative**, proposal) | [EVENTS.md](EVENTS.md) §1.2, §7.3, [A08](analysis/A08-plan-goals-and-responses.md) |
| **Education** | Strategist · Schemer · Administrator · Diplomat · Scholar | [PLAN.md §6.2](PLAN.md) |
| **Lifestyle** | Blademaster · Hunter · Commander · Duelist · Mystic · Brawler · Blacksmith | [PLAN.md §6.2](PLAN.md), [ITEMS.md §5](ITEMS.md) |
| **Body and health** | Wounded · Maimed · Scarred · Ill · Strong · Comely · Quick · Sickly | [PLAN.md §6.2](PLAN.md) |
| **Fame and infamy** | Hero of a battle · Dragonslayer · Kinslayer · Oathbreaker · Bandit-born · Fey-touched · Swindler | [PLAN.md §6.2](PLAN.md), [IDEAS.md](IDEAS.md) |

**A clash to fix:** *Cynical* is used in two ways. [PLAN.md §6.2](PLAN.md) makes it the opposite of *Zealous*
(little faith). [EVENTS.md §1.2](EVENTS.md) uses it for "expects the worst of people". These should become two
different traits (proposal: keep **Cynical** as the opposite of Zealous, and use another name, e.g. **Bitter**, for
expecting the worst).

## 4. Open questions

1. Which candidates from §3 are needed for Chapter 1? Which should be defined first?
2. **Observant / Oblivious:** how are they gained and lost?
3. How should the *Cynical* clash in §3 be solved?
4. Are the groups in §1 right (personality, senses and mind, body and health, education, lifestyle, fame, emotion)?
5. **Body status (§2.3):** are the proposals accepted (causes, effects, how it goes away, more body status such
   as Tired, Drunk, In Pain)? (The emotion proposals were accepted: decision 12.)
6. **Emotions and mood:** [AI_CHARACTERS.md](AI_CHARACTERS.md) mentions **mood** (e.g. a group's mood: angry
   about high taxes) and [PLAN.md](PLAN.md) mentions **stress**. Are emotions the same thing as mood, or
   separate?
