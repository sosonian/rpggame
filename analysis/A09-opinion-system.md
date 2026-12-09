# A09 — A richer opinion system: opinions about anything

> **Status:** Draft
> **Date:** 2026-12-09
> **Asked by the owner:** "I want more [complicated] system, like: what Mira's opinion to the sword of Aldric given
> by his father? Please open a new analyse file." (From A08 question 9: opinion aspects.)
> **Related plan documents:** [PLAN.md §6.3](../PLAN.md) (opinion), [AI_CHARACTERS.md](../AI_CHARACTERS.md)
> (opinions with reasons), [MEMORIES.md §1](../MEMORIES.md), [ITEMS.md §4, §9](../ITEMS.md), [TRAITS.md](../TRAITS.md),
> [EVENTS.md §8](../EVENTS.md) (perception), [A08 §4.5.1](A08-plan-goals-and-responses.md) (the starting point)

## 1. The question
Today an opinion is **one number from one person about another person** (PLAN.md §6.3: −100 to +100). In A08 the
owner made it three parts: **who**, **what** (the aspect) and **value**, e.g. *Mira's opinion of Aldric's combat
skill is 75*.

Now the owner wants more: opinions about **anything**, and about things that **carry a story**, e.g.:
> *What is Mira's opinion of **the sword Aldric's father gave him**?*

Questions:
1. What can an opinion be **about**? (People, parts of people, items, places, groups…)
2. How does a thing get a **story** (e.g. "given by his father")?
3. How do opinions about **things** and opinions about **people** affect each other?
4. What do opinions **do** in the game?
5. Can the game (and the AI prompt) carry so many opinions?

## 2. What we already know
- **PLAN.md §6.3:** opinion of every other character, −100 to +100, from traits, deeds, rank, gifts, grudges and
  favours; the breakdown is visible; temporary modifiers fade.
- **AI_CHARACTERS.md:** opinions **with reasons**, e.g. *−35 toward the player: "Stole my promotion"*.
- **A08 (owner, 2026-12-09):** an opinion has **who, what, value**; five bands; the words depend on the aspect.
- **MEMORIES.md decision 9:** one storage holds everything a character knows, including **beliefs about others**
  (perception). Memories fade; details first.
- **ITEMS.md §4:** an item has type, value, quality, durability, owner… but **no story** (who made it, who gave
  it, where it has been).
- **The prototype** stores one opinion number per pair of people, with a list of reasons.

## 3. Options
### 3.1 What an opinion is made of (the same for all options)
**Proposal:** one opinion record:

| Part | Meaning | Example |
|---|---|---|
| **Holder** | Who has the opinion | Mira |
| **Subject** | What it is about: a person, an item, a place, a group… (§3.2) | Aldric's sword |
| **Aspect** | Which side of the subject (optional; empty = overall) | its worth |
| **Value** | −100 to +100 | +40 |
| **Reasons** | Links to the **memories** behind it | *"Aldric told me his father gave it to him"*, *"I saw it: old but fine steel"* |

The **value** is what the holder **feels**; the **reasons** are what they **know or believe** (perception). So
Mira can know the sword is an heirloom and still not care for it.

### 3.2 What an opinion can be about (subjects)

| Subject | Examples | Typical aspects |
|---|---|---|
| **A person** | Aldric | overall, combat skill, work skill, looks, honesty, kindness, courage, faith, wealth and standing (A08 §4.5.1) |
| **An item** (one real item) | Aldric's sword; Hedda's stall scales | worth, look, use, **meaning** (§3.3) |
| **A kind of item** | northern swords; ale from the Tilted Cup | quality, price |
| **A place** | the Tilted Cup; the old mill | comfort, safety, meaning |
| **A group** | the village watch; the lord's soldiers; the Ashby family | overall, trust, strength |
| **A concept** (owner, 2026-12-09; §4.6) | faith, loyalty, love, courage, wealth; every trait | (none) |
| **A belief or rumour** (proposal) | "Brann deserted his unit" | (none: this is `believe` / `disbelieve`, A08 §4.5.2, not an opinion) |

Rumours are **not** opinions: whether you believe something is a mark on a memory (A08). But a rumour can
**change** opinions (believing that Brann deserted lowers your opinion of his courage).

### 3.3 Things with a story (provenance)
To answer *"the sword Aldric's father gave him"*, an item must remember its **story**. **Proposal:** a
**notable item** gets a short **history** list (ordinary items, like a loaf of bread, don't):

| Event in the item's history | Example: Aldric's sword |
|---|---|
| Made | By a smith in the north, 40 years ago |
| Given | By Aldric's father, to Aldric, when he joined the watch |
| Used | At the battle of the ford, where Aldric became a "Hero of a battle" |
| Damaged / repaired | Notched; repaired by Tobin last spring |

- **Who knows the story?** Not everyone. The history is the **truth**; each character only knows the parts they
  **saw or were told** (memories). Mira knows "his father gave it" only if Aldric told her, or she heard it.
- **Meaning** is an aspect only for items with a story. It is personal: to Aldric the sword means his father
  (+95); to Mira it means little (+10), or it means **leverage**.

### 3.4 The Mira example, worked through
**What Mira knows (memories):** "Aldric's sword: old, fine steel" (seen); "His father gave it to him" (Aldric told
her, at the Tilted Cup).

**Mira's opinions (Greedy, Schemer, Observant):**

| Subject | Aspect | Value | Reason |
|---|---|---|---|
| Aldric's sword | worth | +40 | Fine old steel; could sell for 3 silver |
| Aldric's sword | meaning | +5 | His father's, not mine |
| Aldric | overall | +25 | A good customer |

**What Mira also perceives:** *"The sword means a lot **to Aldric**."* This is **perception** (her belief about
Aldric's opinion), not her own opinion. Proposal: a character can hold beliefs about **other people's
opinions**: *"I think Aldric loves that sword (~+90)."*

**Why this matters:** a Schemer can use it. Mira's AI could plan: *take the sword as security for Aldric's tab*
(`ask_for` the sword, grounds: a debt), knowing he will pay anything to get it back.

**Other people's opinions of the same sword:**

| Holder | Aspect | Value | Reason |
|---|---|---|---|
| Aldric | meaning | +95 | My father's sword |
| Tobin (Blacksmith) | worth | +60 | Good northern steel; he repaired it |
| Brann (Brawler, hates Aldric) | overall | −40 | Aldric's pride; he struck me with it once |
| Corin (Swindler, Deceitful) | worth | +45 | Worth stealing |

### 3.5 How opinions of things and people affect each other (spill)
The owner's example shows **links**: a thing is tied to people (owner, maker, giver). **Options:**

- **Option A: No links.** Each opinion stands alone. Simple; but then insulting Aldric's sword means nothing to
  Aldric.
- **Option B: Fixed spill rules (proposal).** When something happens to a thing, part of it **spills** onto the
  people linked to it, in the eyes of those who care:
  - *Brann mocks the sword* → Aldric's opinion of Brann drops, **scaled by Aldric's opinion of the sword's
    meaning** (+95 → a big drop).
  - *Tobin repairs the sword well* → Aldric's opinion of Tobin's work skill rises.
  - *Mira takes the sword as security* → Aldric's opinion of Mira drops a lot; Mira's opinion of Aldric hardly
    changes.
- **Option C: The overall opinion is built from everything.** A person's overall opinion = a weighted mix of all
  aspects and linked things, worked out each time. Rich, but hard to explain ("why does Mira dislike me?") and
  costly to compute for many characters.

### 3.6 The overall opinion of a person (A08 question 9)
- **(a) Separate number,** changed by events and by spill (Option B). Easy to show: *"Mira: +25 (good
  customer; repaid his tab)"*.
- **(b) Made from aspects,** weighted by what the holder cares about (an Ambitious man weighs standing; a Zealous
  one faith; a Greedy one wealth).
- **(c) Both (proposal):** a separate number, but when an **aspect** changes, the overall moves too, **weighted by
  what the holder cares about**. E.g. Greedy Mira: Aldric's wealth rises +20 → overall +8. Zealous Osric: the
  same news → overall +2.

### 3.7 The owner's answers (2026-12-09)
1. **Subjects:** keep all of §3.2, and **add concepts**: faith, loyalty, love… **Every trait can be a subject.**
   (§4.6)
2. **History:** **every item** (an animal too) can have a history, and the history lives in **characters'
   memories**. E.g. a smith remembers that he made a sword; days pass, he forgets, and **nobody knows** that
   history any more. The owner is unsure: **rely on the memory system, or give important items their own history
   table?** Claude to analyse (§4.7).
3. **Beliefs about others' opinions:** yes, the memory system records them. If the opinion **matters** (the person
   is important to the holder), and the holder has a trait that keeps memories longer (**Good Memory**), it is
   remembered longer (§4.8).
4. **Spill:** **Option B** (fixed spill rules).
5. **Overall opinion of a person:** **(c) both**: a separate number that also moves when aspects change, weighted
   by what the holder cares about.
6. **The AI prompt:** Claude to explain in detail **how the top 8 opinions are chosen** (§4.9).

**Second round (2026-12-09):**
- **Item history: Option 3** (§4.7).
- **What makes a belief last longer** (§4.8): yes.
- **Top 8 scoring** (§4.9): OK.
- **Concepts start from traits**; Claude to give a **candidate list** of concepts (§4.6.1).
- **Spill rules:** Claude to write the full table (§4.10).

**More rules from the owner (2026-12-09):**
1. **Opinions can change traits.** When a concept opinion turns, the character may **lose or gain** the related
   trait. E.g. Aldric's opinion of **courage** falls from 85 to 0: he may **lose Brave**.
2. **Outcomes can spill too.** E.g. Aldric is **maimed** in a battle; the bad outcome came **because** he is brave,
   so there is a **high chance** that his opinion of courage changes to **−50** or so.

Both are analysed in §4.11.

**Answer to question 9 (2026-12-09):** yes. And **more traits than Proud** can lower the chance that an opinion
changes. E.g. a person **devout in faith**, even when he suffers (is maimed), has a **high chance to keep Brave**.
(§4.11.1, point 3.) **And age:** young people have a higher chance to change **any** opinion than older people
(§4.11.1, point 3b). **And experience:** years of combat lower the chance to change related opinions, e.g. after
seeing someone (or himself) maimed or killed in battle (§4.11.1, point 3c).

## 4. Analysis
### 4.1 What opinions do in the game

| Use | Example |
|---|---|
| **Chances of actions** (dialogue by chance, ACTIONS.md §2.4) | High opinion of a person → `chat`, `give` more likely; of an item's worth → `ask_for`, `trade`, `steal` more likely |
| **Words in `express`** (A08 §4.5.1) | Five bands, words by subject and aspect: *"Best blade in the county"* |
| **Prices** (ITEMS.md §4.1) | Tobin values the sword +60 → offers more for it; Aldric (+95 meaning) won't sell at any normal price |
| **Goals** (A08 §4.1.1) | `opinion` goals can target an aspect: *"make Elsbeth think well of my courage"* |
| **Ideas** (IDEAS.md) | Perceiving that someone loves a thing gives ideas: leverage, gifts, theft, revenge |
| **Emotions** (TRAITS.md §2) | Losing a thing with high meaning → Sad; someone mocking it → Angry at them |

### 4.2 Size and cost
- **Store only what matters (proposal: sparse).** An opinion record exists only when something **created** it (a
  memory). Most characters have no opinion of most things.
- **Rough count, prototype:** 10 characters × (9 people × ~3 aspects + ~5 items/places/groups) ≈ **320 records**.
  Tiny for a computer.
- **Chapter 1 (estimate):** ~100 characters with full rules, ~30 records each ≈ 3,000 records. Still small.
- **The AI prompt is the real limit.** It cannot list everything. Proposal: give the AI only the opinions that
  matter **now**: about the people present, the things in the scene, and the strongest few (top 8 by size). About
  10 lines (≈ 600 characters).
- **Fading:** like memories (MEMORIES.md §3). An opinion whose reasons are all forgotten drifts back toward 0.
  Opinions with strong reasons (an heirloom, a betrayal) last.

### 4.3 Good and bad of the options

| | Option A (no links) | Option B (spill rules) | Option C (built from everything) |
|---|---|---|---|
| Rich story | Low | **High** | High |
| Easy to explain ("why?") | High | **High** (each change has a reason) | Low |
| Work to design | Low | Medium (a spill table) | High (weights for everything) |
| Cost to run | Lowest | Low (only on events) | Higher (recomputed) |

### 4.4 What changes in other documents (when Final)
- **PLAN.md §6.3:** opinions are about people **and** things, with aspects.
- **AI_CHARACTERS.md:** opinions with subject, aspect, value and reasons; only the relevant ones go into prompts.
- **ITEMS.md §4, §9:** **notable items** have a **history** (§3.3).
- **MEMORIES.md:** beliefs about **other people's opinions** (perception), e.g. *"Aldric loves that sword"*.
- **A08 §4.5.1:** the aspect list and bands become part of this system.

### 4.5 The small prototype version (only when the owner says to build it)
- Opinions get an **aspect** (people only at first: overall + the A08 aspects).
- **3 notable items** with a short story: **Aldric's father's sword**, **Hedda's stall scales**, **the poor box**.
- Spill Option B for those items only.
- The AI prompt shows the top 8 relevant opinions.

### 4.6 Concepts as subjects (owner, answer 1)
A **concept** is an idea, not a person or thing: **faith, loyalty, love, courage, honesty, wealth, family…**
**Every trait can be a concept** (Brave → *courage*, Greedy → *greed*, Zealous → *faith*, Scholar → *learning*).

*Father Osric's opinion of **faith** is +90; of **greed**, −60.* *Mira's opinion of **wealth** is +80.*

**What concept opinions do (proposal):**
- **They are the character's values.** They give the **weights** for the overall opinion (answer 5, (c)): Osric
  cares about faith, so when he learns that Lise prays every day (her faith aspect rises), his overall opinion of
  her rises a lot. Mira cares about wealth, so the same news moves her very little.
- **They link people through traits.** PLAN.md §6.2 already says shared traits raise opinion. With concepts this
  becomes clear: Osric (faith +90) **perceives** Lise as Mystic and devout → likes her more. Brann (an
  Oathbreaker, loyalty −20) doesn't care whether Aldric is loyal.
- **Starting values come from traits (proposal):** having a trait gives a positive opinion of its concept (Zealous
  → faith +70); its **opposite** trait gives a negative one (Cynical → faith −50). Life events change them
  (a betrayal lowers *trust*; a saved life raises *courage*).
- **Concepts not tied to a trait** (loyalty, love, family, the lord, the old ways) get a value from the
  character's background and story (proposal; a short list to agree later).
- **Concept opinions change slowly** and fade very slowly: they are part of who the character is.

#### 4.6.1 Candidate concepts (for the owner to check)
**Starting values (owner: start from traits, 2026-12-09; numbers are proposals):**
- The character **has** the trait → its concept starts at **+50** (+70 for a strong one, e.g. Zealous → faith).
- The character has the **opposite** trait → **−40**.
- Neither → **0**, or a small value from background (a soldier's son: courage +15).
- One trait can feed **two** concepts (Greedy → *wealth* +50 and *generosity* −40).

**A. Concepts from personality traits**

| Concept | + from | − from |
|---|---|---|
| **Courage** | Brave | Craven |
| **Honesty** | Honest | Deceitful |
| **Ambition** | Ambitious | Content |
| **Kindness** (mercy) | Kind | Cruel |
| **Generosity** | Generous | Greedy |
| **Wealth** | Greedy | Generous (small, −20) |
| **Hard work** | Diligent | Lazy |
| **Faith** | Zealous | Cynical |
| **Trust** | Trusting | Paranoid |
| **Company** (people, talk) | Gregarious | Shy, Taciturn |
| **Caution** | Cautious | Impulsive |
| **Pride** (honour of the self) | Proud | Humble |
| **Revenge** | Vengeful | (forgiving: no trait yet) |
| **Patience** | Patient | Impulsive (small) |
| **Justice** | Fair | Cruel (small) |

**B. Concepts from education, lifestyle and body traits**

| Concept | + from |
|---|---|
| **Learning** | Scholar |
| **Cunning** | Schemer |
| **Order and good rule** | Administrator |
| **Peace and talk** | Diplomat |
| **War and glory** | Strategist, Commander, Hero of a battle |
| **Swordsmanship** (martial skill) | Blademaster, Duelist |
| **Strength** | Strong, Brawler |
| **Craft** | Blacksmith (and other crafts) |
| **The hunt and the wild** | Hunter |
| **The unseen world** (spirits, the fey) | Mystic, Fey-touched (Cynical −) |
| **Beauty** | Comely |
| **Health** | (Sickly, Ill: they care more, +30) |

**C. Concepts that are not traits** (start from background and story)

| Concept | Meaning | Example start |
|---|---|---|
| **Family** | Kin, children, parents | Tobin (protects his daughter) +80 |
| **Love** | Romance, a lover | Corin +40, Brann +30 (both want Lise) |
| **Friendship** | Friends and their help | Gregarious +20 |
| **Loyalty** | Keeping faith with one's lord, unit, friends | Aldric +60; Brann (Oathbreaker) −20 |
| **Oaths** (one's word) | Keeping promises | Honest +30; Oathbreaker −30 |
| **Duty** | Doing one's job and office | Aldric, Elsbeth +50 |
| **The lord** (authority) | Rulers and their law | Elsbeth +40; Brann −30 |
| **The law** | Rules, punishment | Osric +30; Corin −40 (Bandit-born) |
| **Rank and standing** | Being above others | Ambitious +40 |
| **Tradition** (the old ways) | Customs, old songs, elders | Osric +40; Old Wat +30 |
| **Home** (the village) | Wrenford and its people | Most villagers +30; Corin +5 |
| **Strangers** | Outsiders, travellers, foreigners | Paranoid −40 |
| **Freedom** | Not being bound or ordered | Corin +40 |
| **Mercy** (to enemies, criminals) | Sparing, forgiving | Kind +30; Vengeful −30 |

That is about 40 concepts. **For the small prototype, proposal:** keep only those its 10 characters need, about
15: courage, honesty, wealth, generosity, faith, trust, kindness, ambition, loyalty, family, love, justice, the
unseen world, the law, duty.

### 4.7 The history of items: memory only, or an item table? (owner, answer 2)
**The owner's picture:** the smith makes a sword and **remembers** it. Years later he forgets. If nobody else
knows, **the story is lost**. That is realistic, and it gives good story: a forgotten heirloom, a sword whose
maker no one remembers, a lie that nobody can disprove.

**Option 1: memory only.** The history exists **only** in characters' memories.
- **Good:** realistic; no extra data; stories are lost and found naturally; lies about an item can't be checked
  against anything.
- **Bad:**
  - **There is no truth to check against.** The rules can't tell whether a claim is true. *Corin says "I made this
    bow"*: is it a lie? EVENTS.md §1.6 (seeing through lies) and A08 (goals judged by perception, the truth kept
    in the log) both need a **truth**.
  - **Searching is slow:** to find "who knows where this sword came from", the game must search every
    character's memories.
  - **A story can't come back** once everyone forgets: no maker's mark to find, no old record.

**Option 2: an item table only.** Each important item has its own **history list**, and anyone can see it.
- **Good:** simple; the truth is always there.
- **Bad:** not realistic: every character (and the player) would "know" the story of every item. The owner's idea
  of forgotten stories is lost.

**Option 3: both, kept apart (recommended, proposal).**
- **The item keeps its true history** (a hidden table): made by whom, given to whom, stolen, used where. **Only
  the rules see it** (and our trace log). It is the **truth**, like the true events behind rumours.
- **Characters know only what is in their memories.** The smith's memory *"I made this sword"* fades as normal. When
  every memory is gone, **nobody knows**, but the truth is still in the item.
- **Lost stories can be found again,** through actions and events:
  - **Marks on the item** that can be seen: a maker's mark, an inscription, a family crest, a notch from a battle.
    An **Observant** character or an expert (a Blacksmith looking at a sword) may notice them (`examine`).
  - **Records:** a letter, a deed, a chronicle (`read`).
  - **Recognising:** an old soldier sees the sword and remembers it from the battle of the ford.
- **Lies can be checked:** when Corin claims "I made this bow", the rules know it is false, and an Observant
  listener or a Blacksmith has a chance to see through it.
- **Which items get a history:** **any** item can (the owner: animals too). But an entry is written only when
  something **notable** happens to it: made by a named character, given as a gift, stolen, used in a notable event,
  bought for a high price. Bread and arrows almost never get one. So most items have an empty table.
- **Cost:** small. A history entry is a few fields; most items have none.

| | Option 1: memory only | Option 2: item table only | **Option 3: both** |
|---|---|---|---|
| Stories can be forgotten | Yes | No | **Yes** |
| Truth for checking lies | No | Yes | **Yes** |
| Lost stories can be found again | No | (never lost) | **Yes** (marks, records) |
| Who knows what | Realistic | Everyone knows everything | **Realistic** |
| Work and cost | Low (but slow searches) | Low | Low to medium |

### 4.8 Remembering beliefs about others' opinions (owner, answer 3)
**The rule (proposal):** a belief like *"Aldric loves that sword"* is a memory like any other (MEMORIES.md §3), and
its **importance** decides how fast it fades. Its importance goes **up** when:

| Reason | Example |
|---|---|
| **The person matters** to the holder: strong opinion of them (good or bad), or close relationship | Mira cares about Aldric as a customer (+25): a little. Brann hates Aldric (−80): a lot |
| **It is linked to the holder's intent or goals** | Mira plans to use the sword as leverage: a lot |
| **The opinion is strong** | Aldric's +95 for the sword is more memorable than his +10 for a cup |
| **It was seen, not just heard** | Mira saw Aldric's face when the sword was mocked |

**Then traits change the speed:** **Good Memory** fades more slowly, **Forgetful** faster (TRAITS.md decision 5,
MEMORIES.md decision 5).

### 4.9 How the top 8 opinions are chosen for the AI prompt (owner asked, answer 6)
**Why choose:** Mira could hold 50 or more opinion records. The prompt can't carry all of them (cost, and the AI
gets lost in long lists). So every time we ask her AI, we choose the **8 that matter most now**.

**Step 1: give each opinion a score.**
> **score = strength × relevance**

- **Strength** = how strong the opinion is: |value| / 100 (so +80 and −80 are both 0.8).
- **Relevance** = multiply the factors that apply (proposal):

| Factor | When | × |
|---|---|---|
| **In the trigger** | The subject is part of what caused this AI call (e.g. *Aldric came in*) | ×4 |
| **Here now** | The subject is present: a person nearby, an item in view, the place she is in | ×3 |
| **Linked to her intent or goals** | E.g. Hedda's stall, for Mira who wants it | ×2 |
| **Changed recently** | The opinion changed in the last 24 game hours | ×1.5 |
| **None of these** | | ×1 |

**Step 2: keep 2 places for values.** Her **2 strongest concept opinions** (§4.6) always go in, because they
define her personality (e.g. Mira: *wealth +80*, *generosity −30*).

**Step 3: fill the other 6 places** with the highest scores. If two are equal, the newer one goes first.

**Step 4: add beliefs about others' opinions** that belong to the chosen subjects, at most 1 line each (e.g.
*"you think Aldric loves his sword (~+90)"*).

**The example:** 18:00, Aldric walks into the Tilted Cup. This triggers Mira's AI. Some of her opinions:

| Opinion | Value | Strength | Factors | Score | Chosen? |
|---|---|---|---|---|---|
| Wealth (concept) | +80 | | value place | | ✔ (value) |
| Generosity (concept) | −30 | | value place | | ✔ (value) |
| Aldric (overall) | +25 | 0.25 | trigger ×4, here ×3 | **3.00** | ✔ |
| The Tilted Cup (place) | +85 | 0.85 | here ×3 | **2.55** | ✔ |
| Hedda's stall (worth) | +70 | 0.70 | intent ×2 | **1.40** | ✔ |
| Aldric's sword (worth) | +40 | 0.40 | here ×3 (he wears it) | **1.20** | ✔ |
| Hedda (overall) | −40 | 0.40 | intent ×2 | **0.80** | ✔ |
| Aldric (wealth) | −20 | 0.20 | trigger ×4, here ×3 | 2.40 | ✔ |
| Corin (overall) | −50 | 0.50 | — | 0.50 | ✘ |
| Brann (overall) | −30 | 0.30 | — | 0.30 | ✘ |
| Tobin (overall) | −10 | 0.10 | — | 0.10 | ✘ |

(In score order the six are: Aldric 3.00, Tilted Cup 2.55, Aldric's wealth 2.40, Hedda's stall 1.40, the sword
1.20, Hedda 0.80.)

**What the AI sees (about 600 characters):**
```
YOUR VALUES: wealth +80 (you love money); generosity -30 (giving is for fools).
YOUR OPINIONS THAT MATTER NOW:
- Aldric: +25 (a good customer). His wealth: -20 (a sergeant's pay).
  His sword, worth: +40 (old, fine steel). You think it means a lot to him (~+90): his father gave it.
- The Tilted Cup: +85 (your inn, your life).
- Hedda's stall, worth: +70 (you want it). Hedda: -40 (a fearful old miser).
```
So Mira's AI knows enough to think: *"Aldric is short of money, and he loves that sword…"*, without reading 50
lines.

**Settings to tune later:** the number 8, the factor sizes, and the 2 value places.

### 4.10 The spill rules (Option B, owner, 2026-12-09)
**What spill is:** something happens to a subject (a thing, a person, a group, a place), and the opinions of the
**people linked to it** change too. E.g. *Brann mocks Aldric's sword → Aldric likes Brann less.*

**Three general rules (proposal):**
1. **Only what the holder perceives.** Spill happens only if the holder **knows** about the event (saw it, or was
   told) **and** knows the link (e.g. knows the sword was Aldric's father's).
2. **One step only.** Spill does not spill again (A → B, but not B → C). This keeps every change easy to explain.
3. **Every spill writes a reason**, e.g. *Brann: −19 "mocked my father's sword"*. So the player (and the AI) can
   always see **why**.

**The size:** **change = base × link strength**. The **link strength** is the holder's own opinion that makes it
matter, divided by 100 (e.g. Aldric's *meaning* of the sword, +95 → 0.95).

**The spill table (proposal):**

| # | When… | Whose opinion changes | Of whom / what | Base | Link strength |
|---|---|---|---|---|---|
| 1 | Someone **mocks or insults** a thing, place or group I value | Mine | The doer | −20 | My opinion of that thing (meaning or overall) |
| 2 | Someone **damages, steals or destroys** it | Mine | The doer | −40 | The same |
| 3 | Someone **praises, repairs, returns or protects** it | Mine | The doer | +15 | The same |
| 4 | Someone **insults or harms a person I care about** (the owner's `brawl` example) | Mine | The doer | −30 (insult), −50 (harm) | My opinion of that person |
| 5 | Someone **helps or praises a person I care about** | Mine | The doer | +15 | My opinion of that person |
| 6 | Someone **harms a person I hate** | Mine | The doer | +10 | My opinion of the victim (negative, so the sign flips: the enemy of my enemy) |
| 7 | Someone **gives me a thing** | Mine | The giver | +5 | My opinion of the thing's worth or use |
| 8 | Someone **gives me a thing** (2) | Mine | **The thing**: it gets a *meaning* | — | Meaning = my opinion of the giver × 0.5 (*Aldric's father's sword*) |
| 9 | I judge a **thing's quality** | Mine | **Its maker's** work skill (if I know who) | ×0.3 of the change | — |
| 10 | I judge a **thing's worth** (a fine house, a horse) | Mine | **Its owner's** wealth and standing | ×0.2 of the change | — |
| 11 | A **member** of a group does something good or bad | Mine | **The group** | ×0.2 of the change to the member | Bigger (×0.4) if I am in the group too |
| 12 | Someone **joins** a group I like or hate | Mine | **The new member** | ×0.2 of my opinion of the group | — |

**Limits (proposal):** one spill changes an opinion by at most **±40**. Spills from the same event happen once,
not again each time it is told (but hearing a new **detail** can add more).

**Worked example:** Brann mocks Aldric's sword in the Tilted Cup; Mira sees it.
- **Aldric** (rule 1): −20 × 0.95 (sword meaning +95) = **−19** to his opinion of Brann. Reason: *"mocked my
  father's sword"*. Aldric is Proud: his emotion **Angry at Brann** rises too (TRAITS.md §2), and that may start
  an idea.
- **Mira** (rule 1): her opinion of the sword's meaning is +5 → −20 × 0.05 = **−1**: she hardly cares. But she
  **perceives** Aldric's anger and learns **"Brann and Aldric hate each other"**, useful for a Schemer.
- **Tobin**, if he hears of it (rule 1, his opinion of the sword +60, he repaired it): **−12** to Brann.

**What spill is not (see also §4.11):** a change of an **aspect** that moves the **overall** opinion (answer 5, (c)) is not spill;
it happens inside one opinion (§3.6). And the change to the **values** (concepts) is slow, by life events (§4.6),
not by spill.

### 4.11 Outcomes that change values, and values that change traits (the owner's ideas, 2026-12-09)
Together the owner's two rules make a **chain**:

> **an outcome** (maimed in battle) → **a value changes** (courage 85 → −50) → **a trait changes** (loses Brave,
> later maybe gains Craven)

This is how a character **changes as a person** through the story. It also fills the empty **"Gained" / "Lost"**
columns in [TRAITS.md](../TRAITS.md) for personality traits.

#### 4.11.1 Outcome spill: an outcome changes a value
**The rule (proposal):** when something **good or bad** happens to a character, and they **believe it happened
because of** a concept (often one of their own traits), their opinion of that concept changes.

**1. Blame or credit (the link).** The character must **see** the outcome as caused by the concept:
- **The rules propose the likely link** from what happened: Aldric was maimed **while charging first** (his Brave
  trait made that action more likely) → the link is *courage*.
- **AI-played characters** may decide the link themselves in their thought (*"My courage cost me my hand"*, or
  instead *"The captain's bad orders did this"*, which would lower their opinion of the **captain**, not of
  courage). The AI proposes; the rules check.
- **Rule-run characters** roll by chance: how likely they are to blame the concept depends on traits
  (**Proud**: less likely to blame himself; **Paranoid**: more likely to blame others).

**2. The size, from how big the outcome is (proposal):**

| Outcome | Examples | Change to the value | Chance it happens |
|---|---|---|---|
| **Small** | Lost a bet, a small fine, a bruise | −5 / +5 | 30% |
| **Medium** | Wounded, lost a job, a big win | −20 / +20 | 50% |
| **Large** | Maimed, lost a loved one, ruined; or a great victory, saved a life | −60 to −135 / +40 | **70%** (the owner: "high chance") |
| **Turning point** | Lost everything because of it | **Turns**: the value moves to the other side (e.g. 85 → −50) | 70% |

**Good outcomes** raise the value the same way: Aldric charges first and **wins** → courage up, and he may gain
**Hero of a battle**.

**3. Traits and values that resist (owner: not only Proud, 2026-12-09).** Some traits, and some **strong
values**, give the character **another way to understand** the outcome, so the value is less likely to change.
The owner's example: a man **devout in faith** is maimed, but thinks *"God tested me, and I stood"*, so he has a
high chance to **keep Brave**.

**Proposal: resisting traits and values** (they multiply the chance in point 2):

| Trait or value | Resists changes to… | Why (his thought) | × chance |
|---|---|---|---|
| **Zealous**, or **faith ≥ +60** | courage, kindness, duty, faith itself | *"It was God's will; I stood the test."* | ×0.3 |
| **Proud** | courage, pride, ambition | *"I was not wrong."* | ×0.5 |
| **Hero of a battle** (fame) | courage | *"I am the hero of the ford; I don't run."* | ×0.6 |
| **Loyalty ≥ +60** | courage, duty, loyalty, when he suffered **for his lord or unit** | *"I did it for my lord."* | ×0.4 |
| **Family ≥ +60** | courage, duty, when he suffered **for his family** | *"I did it for my children."* | ×0.4 |
| **Patient** | every value | He takes time before deciding what it meant | ×0.7 |
| **Vengeful** | courage (bad outcomes from an enemy) | Anger instead of fear: *"They'll pay."* The bad outcome may raise **revenge** instead | ×0.5 |
| **Impulsive** | (the opposite: changes **faster**) | He reacts strongly at once | ×1.3 |
| **Cynical**, or **faith ≤ −40** | (no help from faith) | *"There is no meaning in it."* | ×1 |

- **They multiply:** a Zealous, Proud man: ×0.3 × 0.5 = ×0.15. **Floor (proposal):** never below **×0.1**, so a
  big enough blow can still change anyone.
- **Only the matching ones count:** the faith line helps only for the values listed; e.g. faith does not protect
  his opinion of **wealth** when he is robbed.
- **The trait follows the value:** resisting works on the **value** roll. If the value holds, the trait holds
  (§4.11.2), so the devout man keeps Brave.
- **Speed of change in general:** later we might add a trait pair like **Open-minded / Stubborn**. (Question 10.)

**Example:** Brother Garran (Zealous, Brave, faith +80, courage +80) is maimed holding the church door against
raiders.
- Large bad outcome: 70% × 0.3 (faith) = **21%** chance that courage turns.
- Most likely (79%) it holds, and his faith may even **rise** (a good meaning found in the outcome, +10): *"God
  kept me standing."*
- Aldric, maimed the same way (Proud, not devout): 70% × 0.5 = **35%**.

**3b. Age (owner, 2026-12-09):** *young people change any opinion more easily than older people.* Proposal: an
**age factor** for **every** opinion change: it multiplies the **chance** of a roll (outcome spill, §4.11.1;
trait changes, §4.11.2) and the **size** of a direct change (events, spill rules §4.10).

| Age | Factor | In the prototype |
|---|---|---|
| Child (under 16) | ×1.5 | (none) |
| Young (16–25) | ×1.3 | Lise (19), Corin (23) |
| Adult (26–45) | ×1.0 | Aldric (38), Mira (34), Brann (29), Elsbeth (41) |
| Older (46–60) | ×0.8 | Tobin (47), Hedda (52) |
| Old (over 60) | ×0.6 | Father Osric (61), Old Wat (68) |

- It multiplies with the resisting traits and values above. The ×0.1 floor still holds, and a chance is never
  above **95%**.
- **Examples:** Lise (19) sees Aldric maimed: her courage −8 × 1.3 ≈ **−10**. Old Wat (68) sees the same: −8 × 0.6
  ≈ **−5**. Brother Garran at 20 would have 21% × 1.3 ≈ **27%**; at 65, 21% × 0.6 ≈ **13%**.
- **Values (concepts) too:** a young person's values still form; an old person's are set. This fits the
  story: Lise can be changed by what she sees in Chapter 1; Osric will not.

**3c. Experience (owner, 2026-12-09):** *a character with years of experience in combat has a lower chance to
change the related opinions*, e.g. when he sees someone (or himself) maimed or killed in battle. Proposal:

**Experience is counted per field.** Each field has related outcomes and related values. **The owner (2026-12-09): the experience types must match the jobs**, so the fields are the **job groups** in [A10 §4.1](A10-jobs.md) (10 fields, including **Faith**). The short table below is the first sketch:

| Field | Related outcomes | Related values |
|---|---|---|
| **Combat** | Maimed, wounded, killed, lost a battle | courage, war and glory, swordsmanship, the lord |
| **Craft and work** | A ruined piece, an accident at work | craft, hard work |
| **Trade** | A loss, a cheat, a bad deal | wealth, trust, honesty |
| **Healing and care** | A patient dies, sickness | health, the unseen world, faith |
| **Faith (priests)** | Deaths, sins heard, unanswered prayer | faith, mercy |

**How experience is measured (proposal):** from three things, whichever is highest:
- **Lifestyle traits:** Blademaster, Duelist, Commander, Brawler → combat; Blacksmith → craft…
- **Skill level** (the skills in [PLAN.md §6](../PLAN.md)).
- **An experience count:** +1 each time he takes part in or sees a related outcome (a battle, a death). It **does
  not fade** like a memory: a Forgetful veteran may forget the faces, but not the lesson.

| Experience | Example | Factor |
|---|---|---|
| **None** (green) | Lise; a farm boy in his first battle | ×1.0 |
| **Some** (1–2 years, a few times) | Corin (hunter) in a fight | ×0.8 |
| **Seasoned** (several years) | Brann (Brawler, Duelist, deserted a war) | ×0.6 |
| **Veteran** (many years, many battles) | Aldric (Commander, Blademaster, Hero of a battle); Old Wat (old soldier) | ×0.4 |

- It counts only in its **field**: a veteran soldier is hardened to death in battle, **not** to being cheated at
  the market.
- It multiplies with traits, values and age; the **×0.1 floor** still holds, so even a veteran can break.
- **Examples:**
  - **Aldric is maimed:** 70% × 0.5 (Proud) × 0.4 (veteran) = **14%** that his courage turns. Most likely he
    stays Brave: *"I've seen worse at the ford."*
  - **Lise sees a man killed** at the wall: 19 years old, no experience: ×1.3 × 1.0, her courage −20 × 1.3 =
    **−26**, and a large outcome may turn it.
  - **Old Wat sees the same:** ×0.6 (age) × 0.4 (veteran) → −20 × 0.24 ≈ **−5**: *"Another one. Pour me a drink."*
- **Experience can also give traits** (later): many battles → a chance of **Hero of a battle**, or of a new
  trait like **Battle-scarred** (nightmares). A question for later.

**4. Others learn too (small):** people who **see** or hear of the outcome change their value a little (×0.2):
Lise sees Aldric come back maimed → her opinion of courage −5 to −12. The village learns a lesson.

**Note:** outcome spill is **not limited to ±40** (the limit in §4.10 is for spill between subjects). Large
outcomes may **turn** a value. It is still **one step**: the value change does not spill again, but it may change
a trait (§4.11.2).

#### 4.11.2 A value changes a trait
**The rule (proposal):** each personality trait in §4.6.1 A is tied to its concept. If the value stays far from
the trait for a while, the trait may be **lost**; if it stays strong, the trait may be **gained**.

| Change | When | Check |
|---|---|---|
| **Lose the trait** (e.g. Brave) | Its value (courage) falls **below +10** | Every night, **20% chance**, while it stays below |
| **Gain the opposite trait** (e.g. Craven) | The value falls **below −40** and he no longer has the trait | Every night, **10% chance** |
| **Gain the trait** (e.g. Brave) | The value is **above +60** and he has neither trait | Every night, **10% chance** |
| **Lose the opposite trait** (e.g. Craven) | The value rises **above −10** | Every night, **20% chance** |

- **A gap between the lines** (+10 and +60) stops a trait from flipping back and forth every day.
- **Nights, not at once:** a trait changes a few days later, not on the spot. This gives time for an event, a talk,
  or a `recall` to change things back (MEMORIES.md §5).
- **Which traits:** only **personality** traits (§4.6.1 A). Skills (Blademaster, Scholar) need training; body
  traits (Maimed) come from what happens to the body; fame traits come from deeds. A value alone can't give them.
- **The trait change is a story event:** *"Aldric is no longer Brave."* It goes into the log, the character's
  memory and recent history, and the people close to him may **notice** (Observant).
- **No loop:** gaining or losing a trait **does not** reset the value (the value already moved). That stops a loop.

#### 4.11.3 The Aldric example, step by step
1. **Day 5, the battle at the ford.** Aldric (Brave, courage **+85**) charges first. He loses his left hand:
   **Maimed** (a body trait from the event).
2. **The link:** he charged **because** he is brave → *courage*. His AI writes: *"I ran ahead like a fool. My hand
   is gone for it."* The rules accept the link.
3. **Outcome spill:** a **large** bad outcome: 70%. Proud ×0.5, veteran ×0.4 (§4.11.1, 3c), adult ×1.0 → the real chance is **14%**. Say it
   happens: courage **+85 → −50** (a turning point). Reason: *"maimed at the ford, charging first"*.
   - If the roll **fails**, his courage holds (+85): *"I'd do it again."* A different, still true story.
4. **Night 1:** courage −50 is below +10 → 20% roll to lose **Brave**. Fails.
5. **Night 3:** succeeds: **Aldric loses Brave.** Log: *"Aldric is no longer the man who charged first."*
6. **Night 6:** courage still −50 (below −40) → 10% roll to gain **Craven**. Maybe in a week or two.
7. **Effects:** his choices change: fewer `brawl`, `challenge`, `attack`; more `flee`, `hide`. His goal of being
   **captain** may change. The **overall** opinions others hold of him move (Option (c)): Elsbeth (values duty
   and courage) thinks less of him; Lise (values kindness) cares less.
8. **Spill on others** (step 4 of §4.11.1): Lise sees him maimed → her courage −8.

### 4.12 Spill decided by the AI (the owner's idea, 2026-12-10)

> **Status (owner, 2026-12-10): only an idea so far.** Its performance and cost are analysed in
> [A11](A11-ai-spill-cost.md).

**The owner:** *"The 12 rules of spill aren't enough. When an effect lands on a character, there is a **chance
to trigger spill** (change one or more opinions of this character). What about using **AI** to do that?"*

**Why 12 rules are not enough:** life has too many cases. In the Tilted Cup example, the rules see only *"Brann
mocked the sword"*. They can't see that **Mira laughed** at the joke, that Lise looked away, or that Aldric is
now ashamed in front of the woman he likes. An AI reading the scene can.

**What it fits:** [AI_CHARACTERS.md §4.1](../AI_CHARACTERS.md) already says: *opinion maths: rules (AI may suggest
changes)*, and *the AI proposes, the game decides* (§4.2). The owner's idea uses this for spill.

#### 4.12.1 Step 1: does this effect trigger spill? (rules, a chance)
**An effect** is anything that lands on a character: an action done to them, an outcome (wounded, robbed,
praised), or something they **see** that matters to them.

**Chance to trigger (proposal):**
> chance = **base by size** × emotion × age × experience × traits

| Effect size | Examples | Base chance |
|---|---|---|
| Small | A joke, a small gift, a rude word | 10% |
| Medium | An insult in public, a real gift, being cheated | 40% |
| Large | Maimed, robbed of savings, a betrayal, a life saved | 90% |

- **Emotion:** a strong emotion (level 2–3) raises it (×1.5).
- **Age and experience:** A09 §4.11.1, 3b and 3c.
- **Traits:** Impulsive ×1.3, Patient ×0.7.

If the roll fails, nothing more happens (cheap). Most small things do **not** trigger spill.

#### 4.12.2 Step 2: which opinions change? (AI proposes, rules check)
**The AI is asked:** *"This happened to you. Which of your opinions change, and why?"* It gets the event (who did
what, who saw it), the character's traits, emotions, values and the top opinions (§4.9).

**It answers with up to 3 changes** (proposal), each: **subject, aspect, change, reason**. Example:

> **The event:** Brann mocks Aldric's father's sword in the Tilted Cup. Mira laughs. Lise looks away.
> **Aldric's AI answers:**
> - Brann (overall): **−25**, *"he mocked my father's sword"*
> - Mira (overall): **−8**, *"she laughed with him"*
> - Lise (kindness): **+5**, *"she did not laugh"*

**The rules check each change (proposal):**

| Check | Example of a refused change |
|---|---|
| **He must know the subject** (a memory of it) | Changing his opinion of someone he never met |
| **The subject must be linked to the event** (in it, saw it, owns or made the thing…) | "Tobin −10" when Tobin was not there and has no link |
| **Size limit:** ±40 per change (bigger only for large outcomes, A09 §4.11.1); **values (concepts) at most ±5** (they change slowly) | "Courage −60" after a joke |
| **At most 3 changes** per effect | A list of 10 |
| **Age, experience, resisting traits** scale the size (A09 §4.11.1, 3–3c) | (the rules apply them after the AI) |

Accepted changes go into the opinions with the AI's **reason**, so the player can always see **why**.

#### 4.12.3 Who decides, by tier (proposal)
Calling the AI for every effect of every character would be **too many calls** (cost, and the 20-second throttle in
the prototype). So:

| Character | How spill is decided | Extra AI calls |
|---|---|---|
| **AI-played** (tier 1–2: Aldric, Mira) | The triggered spills **wait** and go into the **next AI call** they make anyway (plan, reaction, option 2 reply, A08 §4.4). Their answer gets one more part: *"opinion changes"* | **None** (the prompt is a bit longer) |
| **AI-played, large effect** | Asked **at once** (maimed, betrayed): it matters now | +1 call (rare) |
| **Rule-run, important** (tier 3 in the story's focus) | A **night reflection**: one AI call at night handles the day's triggered spills for **several** characters together | 1 call per night |
| **Background** (tier 3) | The **12 fixed rules** (§4.10) only | None |
| **No AI available** (the page opened locally) | The 12 fixed rules for everyone | None |

So the **12 rules stay**: as the fallback, for background characters, and as **examples** in the AI prompt (so the
AI's changes stay in line with the rules' style).

#### 4.12.4 Good and bad

| | Fixed rules only (§4.10) | AI spill (§4.12) |
|---|---|---|
| Covers every case | No | **Yes**: the AI sees the whole scene |
| Surprising, human reactions | Few | **Many** (Mira laughed → she lost points) |
| Same event → same result | Yes (easy to test) | No (but each change has a reason; the trace logs it) |
| Cost | None | Small for AI characters (no extra calls); 1 call per night for important rule-run ones |
| Risk | Flat | The AI may over-react → the rules' limits stop it |

**Rough count for the small prototype:** about 20 effects per character per game day; with the chances above,
about **4–5 spills** per character per day. For Aldric and Mira these ride on calls they make anyway; for the
other 8, one night reflection call. Cost: about **+1 call per game day**.

## 5. Recommendation
- **Opinion record:** holder, subject, aspect, value, reasons (§3.1).
- **Subjects:** people, items, kinds of items, places, groups, and **concepts** (every trait, plus a few ideas
  like loyalty and love) (§3.2, §4.6). Beliefs and rumours stay outside, as `believe` / `disbelieve`.
- **Concept opinions are the character's values**: they weight the overall opinion (§4.6).
- **Item history: Option 3**: the item keeps a hidden true history; characters know only their memories; lost
  stories can be found through marks, records and recognising (§4.7).
- **Beliefs about others' opinions** are memories; importance and Good Memory / Forgetful decide how long they
  last (§4.8).
- **Spill: Option B** (owner), with the 12 fixed rules in §4.10, **plus AI spill** (owner's idea, §4.12): a
  chance to trigger, the AI proposes up to 3 changes, the rules check them. AI characters: inside calls they make
  anyway; important rule-run characters: a night reflection; background: the 12 rules.
- **Concepts:** start from traits (owner); ~40 candidates, ~15 for the small prototype (§4.6.1).
- **Outcomes change values; values change traits** (owner's idea): outcome spill by size and chance, with resisting
  traits; personality traits lost or gained at night when the value crosses a line (§4.11).
- **Overall opinion of a person: (c) both** (owner) (§3.6).
- **Sparse storage**, fading like memories; the AI prompt gets 2 values + the 6 highest-scoring opinions (§4.9).

## 6. Questions for the owner
1. ~~Subjects~~: answered 2026-12-09 (all kept; concepts added).
2. ~~Item history~~: answered 2026-12-09 (Option 3).
3. ~~Beliefs about others' opinions~~: answered 2026-12-09 (yes; the importance reasons in §4.8 are right).
4. ~~Spill~~: answered 2026-12-09 (Option B).
5. ~~Overall opinion~~: answered 2026-12-09 ((c) both).
6. ~~Top 8 in the AI prompt~~: answered 2026-12-09 (OK).
7. ~~Concepts start from traits~~: answered 2026-12-09 (yes). ~~The candidate list in §4.6.1~~: **the list is
   OK** (owner, 2026-12-09).
8. **Spill rules** (§4.10): **the owner is reviewing them** (2026-12-09). They are **related to
   [A10](A10-jobs.md)** (jobs and experience), but **do not fully depend on it**. **The owner (2026-12-10): the 12
   rules are not enough; use AI** → §4.12. Please check:
   - the trigger chances (10% / 40% / 90%, §4.12.1);
   - up to 3 changes, ±40, values ±5, and the other checks (§4.12.2);
   - who decides, by tier: inside existing calls, a night reflection, rules for background (§4.12.3).
   - **Answered in [A11 §7](A11-ai-spill-cost.md) (owner, 2026-12-10):** Option D (rules first, AI corrects),
     tested in the small demo with Sonnet 5.5 and a night reflection; new rules are decided by the owner from
     the play logs. The chances and checks above are still open.
9. ~~Outcome spill~~: answered 2026-12-09 (yes; more traits resist, e.g. devout faith). **Now: please check the
   table of resisting traits and values in §4.11.1 point 3, and the ×0.1 floor. And the age factors in point 3b
   (×1.5 to ×0.6), for every opinion change? And experience in point 3c (fields, how it is measured, ×1.0 to
   ×0.4)?**
10. **Trait changes** (§4.11.2): the lines (+10, +60, −40, −10) and the nightly chances? Only personality traits?
    Add a trait pair like **Open-minded / Stubborn** for how fast someone changes?

## 7. The owner's decision
*(to be filled in when Final)*

## 8. Changes made to the plan documents
*(to be filled in when Final)*
