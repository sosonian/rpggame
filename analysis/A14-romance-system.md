# A14 — The romance system

> **Status:** Draft
> **Date:** 2026-12-11
> **Asked by the owner:** "I would like to design another system, a romance system. The emergence of intents
> like 'win someone's heart' and 'want to marry her' would be the result of this system." … "Please write a draft
> for the romance system." (From [TODO.md](../TODO.md) idea 1d.)
> **Related plan documents:** [PLAN.md §6.3](../PLAN.md) (relationships: lover, soulmate, family, secrets),
> [ACTIONS.md](../ACTIONS.md) (`court`, `propose_marriage`, `give`, `invite`, `comfort`, `chat`),
> [AI_CHARACTERS.md §4, §5.1](../AI_CHARACTERS.md) (important decisions, intents), [TRAITS.md](../TRAITS.md)
> (Jealous, Comely, Shy / Gregarious), [A09](A09-opinion-system.md) (opinions, aspects, the concepts love and
> family), [A12 §3.9](A12-desire-and-daily-needs.md) (intents, life goal, values), [A13](A13-stress-system.md)
> (Stress), [A07](A07-tiny-prototype.md) (Corin, Lise, Brann)

## 1. The question
How do characters **fall in love**, and how does love turn into **intents** ("win her heart", "marry her")? How
do courting, rivals, marriage and secret romance work, with the same rules for everyone?

## 2. What we already know
- **Opinions** (A09) have a holder, a subject, an **aspect**, a value (−100 to +100) and **reasons** (memories).
  A person's aspects today: overall, combat skill, work skill, **looks**, honesty, kindness, courage, faith,
  wealth and standing.
- **Concepts as values** (A09 §4.6): **Love** (romance) and **Family** are concepts each character values, e.g.
  Corin +40 and Brann +30 for love (both want Lise); Tobin +80 for family.
- **Love and marriage are intents, not a life goal** (A12 §3.9, owner, 2026-12-11). Values give non-Ambitious
  people their long-term leaning; Ambitious people may marry for power.
- **Intents** are middle term, measurable where possible, and **progress pays out** satisfaction (A12 §3.9).
- **Actions already listed** (ACTIONS.md): `court` (Ch. 1), `propose_marriage` (later, or Ch. 1?), `give`,
  `invite`, `comfort`, `chat`, `apologise`.
- **"Propose marriage"** is one of the **important decisions** the AI makes for AI-played characters
  (AI_CHARACTERS.md §4).
- **Relationships** (PLAN.md §6.3): **Lover / Soulmate** ("romance, possibly secret and dangerous"); **Family**;
  **Secrets** such as affairs (TBD).
- **Emotions:** **Jealous** (wanting what another has, or fearing to lose it), with a target and a reason
  (TRAITS.md §2.2, §2.5).
- **The prototype story** (A07): **Corin courts Lise**; her father **Tobin distrusts Corin**; **Brann also wants
  her**, so Jealous may come.

## 3. Options: how is love stored?

| Option | What it is | Good | Bad |
|---|---|---|---|
| **L1. One aspect: "love"** | One more aspect in the opinion record | Simplest | Can't tell **desire** from **closeness**: "she is beautiful but I hardly know her" and "my oldest friend, but no spark" look the same |
| **L2. Two aspects: attraction and affection** *(**chosen by the owner, 2026-12-11**)* | **Attraction** = the spark (looks, charm, what he admires). **Affection** = the bond (time, kindness, trust). **Love** = both high | Natural stories: love at first sight that fades, or friends who slowly fall in love. Fits A09 (just two aspects) | Two numbers per pair, but **only** for pairs that matter (§6) |
| **L3. Stages only** | Stranger → admirer → courting → lovers → married, with no numbers | Very clear | Stiff; can't show "almost in love" |

**L2 for the feeling (owner, 2026-12-11), plus stages (§4.4, proposal) for what people can see and do.** The numbers move the
stages; the stages decide which actions and intents become possible.

## 4. Analysis (proposal)

### 4.1 Who can fall in love with whom
- **Adults only** (proposal: age 16 and over).
- **Most characters have an attraction preference**, set when they are created (owner, 2026-12-11):
  - for **important AI-played characters**, **the owner decides** it;
  - for others it is **random**, but **based on the character's other attributes** (background, traits, age).
- **Being married** does not stop feelings, but acting on them becomes a **secret romance** (§4.9).
- **Rank and family** don't stop feelings either; they stop **marriage** (§4.7). That is where many stories come
  from.

### 4.2 Attraction (the spark): the owner's design, 2026-12-11

#### 4.2.1 Rule: only what the character **perceives** counts
Every source below uses what the character **believes** about the other person (perception, A09), **not** the
truth. *Example (owner):* Aldric is Cruel, but when he meets Mira he **pretends** to be kind (`pretend`). Mira
perceives him as kind, so her attraction to him **rises**. If she later learns the truth, her perception changes,
and the attraction falls with it (and her affection is hurt: a lie found out, §4.3).

#### 4.2.2 The sources

| # | Source | How it works | Size (proposal unless marked) |
|---|---|---|---|
| 1 | **Spark** (chemistry) | A hidden number per pair, rolled once at the first meeting, never changes | **−5 to +5** (owner) |
| 2 | **Looks** | What she perceives of his looks (Comely, Scarred, age, clothes). A character with a trait that **loves beauty** gives this source **more weight** (owner) | −10 to +15; ×2 for a lover of beauty. The trait needs a name (proposal: **Beauty-lover**, question 11) |
| 3 | **Shared values** | Her **values** (A09 concepts) compared with what she perceives of **his**. *Example (owner):* Mira values **animals** highly; she finds Aldric **doesn't** care for them, so her attraction drops **a little** | Each value that matches: +2 to +5; each that clashes: −2 to −5 (only her strong values, ±50 or more) |
| 4 | **Standing and wealth** | **Normal people:** a little more. **Ambitious** and **Greedy:** more. People who **dislike nobles or the rich** (a low opinion of the concept "nobles" or "the rich", or a trait like that): **less** (owner) | Normal +0 to +5; Ambitious / Greedy +0 to +15; dislike −5 to −15 |
| 5 | **Hidden desire** (the real heart's wish) | §4.2.3 (owner) | **Large**: up to ±40 |

**Total attraction** = the sum of the sources, kept between −100 and +100.

#### 4.2.3 The hidden desire (the owner's design, 2026-12-11)
- **What it is:** the kind of person a character **really** wants, deep down. It is **hidden**, even **from the
  character himself**. He does not know it, so his **conscious** choices (looks, standing, values) may point
  elsewhere.
- **Who has it:** **not everyone**. **Older people don't** have it; **some young people don't** either.
  **By age, at creation** (owner, 2026-12-11, from A15): **16–30: 60%** · **30–40: 30%** · **40–50: 10%** ·
  **over 50: none**. (The owner decides it for important AI-played characters, like the preference in §4.1.)
- **It plays the big part** of attraction **when the character has it**: proposal **up to +40** when the other
  person matches it, and **up to −20** when he clearly shows the opposite.
- **What it is made of** (proposal): **one or two qualities**, from traits or deeds, e.g. *Brave and Honest*;
  *Kind*; *Free-spirited (not bound by rank)*.
- **It works through perception too** (§4.2.1). As long as she has **not seen** the quality, it gives nothing.
  That is why it stays hidden: it shows only when life puts it in front of her.

**The owner's example: Christin, Charles and Tarik.**

| Moment | What Christin perceives | Her attraction |
|---|---|---|
| Before the war | **Charles**, the Count's son: noble, good-looking. She values nobility highly (shared values, standing) | Charles: high (e.g. +45). Her hidden desire (**Brave, Honest**) gives **nothing**: she has never seen him tested |
| The siege | Charles **can't handle it**: she sees him afraid and making excuses (perceived **Craven**, dishonest) | Charles: hidden desire **−20** → falls to about +25 |
| The escape | **Tarik**, a young soldier, saves her and her maid and brings them to her family: she sees him **brave** and **honest** | Tarik: hidden desire **+40**, plus affection from **shared danger** (+10 to +20, §4.3) → attraction about +45, rising |
| Afterwards | She realises **Tarik is the one she loves** | (below) |

**The moment she realises** (proposal): when attraction from the hidden desire becomes **stronger than** her
conscious sources for someone, she has a **realisation**:
- a memory: *"It's Tarik I love, not Charles."*
- her **values** may shift (A09 §4.11: outcomes change values): nobility matters less to her, courage more;
- from now on the hidden desire is **known to her** (it becomes one of her values).

#### 4.2.4 How "deeds seen" and "fading" work (explained for the owner)
In my first draft these were two extra sources. With the owner's perception rule (§4.2.1), they are simpler
(proposal):
- **Deeds seen are not a source of their own.** A deed she sees (he saves a child; he beats a dog) changes her
  **perception** of his traits (brave, cruel). The **sources** then use the new perception: shared values (#3) and
  the hidden desire (#5). So deeds work **through** perception.
- **No separate fading.** Attraction is **worked out from the sources** each time it is needed. It goes down only
  when a source goes down: her perception of him changes, or the **memories** behind it fade (MEMORIES.md). If she
  forgets the brave deed, her perception of his courage weakens, and the attraction with it. Only **affection**
  fades by itself (neglect, §4.3).

### 4.3 Affection (the bond)

| Source | Change | Example |
|---|---|---|
| **Time together** (`chat`, `invite`, working side by side) | **+1 to +3** per good meeting | |
| **Kindness** (`give`, `comfort`, help in trouble) | **+3 to +10** | Corin brings Lise rare herbs: +6 |
| **Shared danger** (a fire, a raid) | **+10 to +20** | |
| **Hurt** (insult, lie found out, broken promise) | **−5 to −30** | Lise learns Corin lied about his past: −25 |
| **Neglect** | Fades slowly when they don't meet (proposal −1 a week) | |

Affection is also what friends and family have. **Romance needs both**: affection alone is friendship.

### 4.4 Stages: what can be seen and done

| Stage | Needs (one side's feelings) | What changes |
|---|---|---|
| **Noticed** | Attraction **30+** | Thinks of her; more chance to `chat` with her; **Jealous** of rivals at level 1 |
| **Fond** | Attraction **50+** and affection **30+** | A **chance to form the intent "win her heart"** (§4.5) |
| **Courting** | He has the intent and starts `court` | Others may **see** it (gossip, rivals, her father) |
| **Sweethearts** (Lover, PLAN.md §6.3) | **Both** sides Fond or more, and she **accepts** (§4.6) | Seen as a couple; a chance to form **"marry her"** |
| **Betrothed** | `propose_marriage` accepted, **and** the needed consent (§4.7) | A wedding is planned |
| **Married** | The wedding (an event) | Family (spouse); new intents (a home, children) |
| **Soulmates** (PLAN.md §6.3) | Married or sweethearts, both attraction and affection **80+** for a long time | A deep bond: a strong comfort, a terrible loss |

Stages are **one-sided** until the last step: Brann can be "Fond" of Lise while she only "Noticed" him.

### 4.5 From love to intents
The owner's goal for this system: **intents come out of it.**
- **"Win her heart":** each night while **Fond** and not already courting someone: a chance of **5%** (proposal).
  - Changed by values: the **love** concept (A09) ×(1 + love / 100): Corin (love +40) → 7%.
  - Changed by traits: **Gregarious** ×1.5, **Shy** ×0.5, **Impulsive** ×1.3, **Cautious** ×0.7.
- **"Marry her":** each night while **Sweethearts**: **3%**, × the **family** value the same way.
- **Intent strength** = (attraction + affection) ÷ 2.
- **Courting is split into steps**, each a middle-term intent that **pays out** satisfaction (A12 §3.9):
  "win her heart" → "ask her father" → "marry her".
- **Ambitious marriages** (A12 §3.9) start from a **life goal**, not from love. Attraction may be low. They use
  the same actions and stages.

### 4.6 Courting and the answer
**Actions:** `court` (compliments, a walk, a song, a flower), `give` (gifts), `invite` (a meal, a dance at the
festival), `chat`, `comfort`, and help in her troubles.

**Each courting action**, the other person **answers** (A08: responses are actions):

| Her feelings for him | Likely answer | Result |
|---|---|---|
| Attraction 50+, affection 30+ | Warm (`express` joy; accepts the gift) | His affection +, her affection +, **his progress** (satisfaction) |
| Attraction 30–49 | Polite, unsure | Small gains; "try again" |
| Attraction below 30 | Cool or `refuse` | His affection unchanged; **rejection** (below) |
| Attraction below 0, or she fears him | `refuse`, may tell her father, may avoid him | Possible trouble |

Her **traits** change the answer: **Shy** answers slowly and softly; **Trusting** gives chances; **Paranoid**
suspects motives; **Proud** dislikes clumsy courting.

**Asking her to be his sweetheart** (a `court` with the question): accepted if **she is Fond** of him (or by
chance near the line).

**Rejection** (proposal):
- **He feels:** Sad (level 1–2), satisfaction −5 to −15 (intent setback, A12 §3.4), Stress +2 to +5 (A13).
- **What he does next** (by traits): a **Patient** man waits and tries later; a **Proud** man becomes Angry at her
  or at a rival; a **Vengeful** one may hold a grudge; a **Content** one lets go.
- **Love not returned fades:** if she refuses again and again, his attraction falls slowly (−2 a week) and the
  intent may be **abandoned** (A12 §3.4: intent failed). Some keep loving anyway (a chance, raised by Vengeful
  or Zealous devotion).

### 4.7 Marriage
- **`propose_marriage`**: he asks her; she answers by her feelings **and** by her situation.
- **Consent** (proposal): in this world, a marriage also needs:
  - for young people: **the family head** (e.g. Tobin for Lise);
  - for soldiers in service: **the captain or lord** (maybe);
  - for nobles: **the lord**, and families with land or titles.
- **What the family looks at:** standing, wealth, reputation, their opinion of him (A09). Tobin distrusts Corin, so
  Corin needs a **plan** to win Tobin over, or the couple may think of **eloping** (a dangerous choice).
- **The wedding** is an event: the town comes, gifts, the priest (A10). Joy, satisfaction **+30 to +40**, the
  intent achieved and removed (A12 §3.7).
- **Chapter 1** is about 30 game days. Proposal: courting and a betrothal can happen in Chapter 1; the wedding may
  or may not (question 7).

### 4.8 Rivals and Jealousy
- When two people court the same person, each gets **Jealous** of the other (TRAITS.md §2.2), with a target and
  a reason: *"Jealous of Corin, because he courts Lise."*
- **Rival** relationship (PLAN.md §6.3) if it lasts.
- **What rivals may do** (by traits): try harder (gifts, deeds), `spread_rumour` about the other, `insult`,
  `brawl`, `challenge`. Cruel or Vengeful rivals go further.
- **The beloved notices:** a brawl over her may **lower** her opinion of both (Kind) or raise it for the winner
  (if she values courage).

**Example (prototype, A07):** Corin (Lazy, Deceitful, Bandit-born secret) courts Lise. Brann (Cruel, Vengeful)
also wants her. Lise (Kind, Shy, Trusting) is warm to Corin's herbs but saw Brann beat a dog. Tobin distrusts
Corin. Brann gets Jealous and spreads a rumour about Corin's past; if Lise learns the truth, her affection falls
(−25) and Corin's lies come back as Stress (A13 §4.5).

### 4.9 Secret romance
- A married character (or one whose family forbids it) may still love someone. Acting on it is **secret**.
- **Lies and pretending** to hide it raise **Stress** (A13 §4.1).
- **Discovery** (seen, told, a rumour): a scandal. The spouse: Angry, Sad, affection crash; Jealous; maybe
  revenge. The town's opinion of both falls. A **secret** that others can use (PLAN.md §6.3: leverage).
- Honest characters rarely start one (they feel the Stress more); Deceitful ones more often.

### 4.10 After marriage
- **Affection must be kept**: time together and kindness keep it up; neglect and hurt bring it down (§4.3).
- **The family value** (A09) grows over time in a happy marriage.
- **Children** are a later topic (Chapter 1 is only about 30 days).
- **Loss of a spouse** (death, leaving): Sad (grief) level 3, satisfaction large loss, Stress (A13), maybe a
  turning point (A09 §4.11).

### 4.11 The player
- **The same rules** apply: the player can `court`, `give`, `propose_marriage`, and suffer rejection.
- **AI characters may court the player**, using the same stages: *"Lise has been finding reasons to visit
  you."* The player answers with dialogue choices (PLAN.md §6.3).
- **Does the player character have hidden attraction numbers?** Proposal: **no**; the player decides whom to
  love. But the **other** character's feelings for the player follow these rules (question 9).

### 4.12 Rules and AI
- **The rules** keep the numbers, the stages and the chances, for everyone.
- **AI-played characters:** the AI writes the courting **words**, chooses **plans** to win someone (A08), and makes
  the **important decisions**: whether to propose, accept, elope, or start a secret romance (AI_CHARACTERS.md §4).
  The rules check them.
- **The AI prompt** shows only the strong romance feelings (the top-8 rule, A09 §4.9).

### 4.13 A trait pair: loving many, or loving one (the owner's idea, 2026-12-11)
**The owner:** add a pair of personality traits: people who **can't help loving several people**, and people who
**love only one person**.

**Names (proposal, question 14):** **Amorous** / **Devoted**. (Other ideas: *Wandering Heart* / *Steadfast*;
*Fickle* / *Constant*.)

| | **Amorous** (loves many) | Normal (neither) | **Devoted** (loves one) |
|---|---|---|---|
| **Feelings for several people** | Can be **Fond** of several people at the same time | Can have feelings for several, but **courts one** at a time (§4.5) | Once Sweethearts or married, **attraction to others is capped** at +20 (never Fond) |
| **"Win her heart" for someone new** | Possible **even while courting or married**; chance ×2 | Only when not already courting | Only when **free** (no partner), and **even then a low chance** (owner, 2026-12-11; proposal ×0.3) |
| **Secret romance** (§4.9) | **Much more likely**: chance ×3; Stress from hiding it as usual (A13), but Deceitful ones feel it less | As in §4.9 | Very rare (×0.1) |
| **Affection for the partner** | Fades **faster** with neglect (×1.5) | As in §4.3 | Fades **very slowly** (×0.3) |
| **After rejection** (§4.6) | Lets go quickly; turns to someone else | As in §4.6 | **Keeps loving** for a long time; slower to fade |
| **After losing a partner** (§4.10) | Grief passes sooner; may love again soon | As in §4.10 | Grief lasts long; **may never love again** (a chance) |
| **Jealousy** | Others are often Jealous **of him**; he is rarely Jealous himself | Normal | Jealous more easily when the partner is Amorous |

**Links:**
- It is a **personality** pair (TRAITS.md §3), so the A09 §4.11 rules can change it over a life (e.g. a betrayed
  Devoted man may turn bitter, not Amorous; a proposal, not a rule).
- It fits the **hidden desire** (§4.2.3): a Devoted girl like Christin, once she realises she loves Tarik, would
  hold to him even if Charles came back.

## 5. Cost and performance
- **Data:** attraction and affection only for pairs who have **met** and have feelings above 0. Proposal: each
  character keeps at most **~10** such pairs. For the prototype: tiny.
- **Rules:** a few rolls each night; tiny work (A04).
- **AI calls:** a few more decisions (accept, propose) and courting talk, which is part of talks the AI makes
  anyway. Small.

## 6. Recommendation (proposal)
- **L2:** two aspects, **attraction** (spark) and **affection** (bond), plus the **stages** of §4.4.
- **Intents come from the stages:** Fond → a chance of "win her heart"; Sweethearts → a chance of "marry her";
  each step pays out satisfaction.
- **Courting gets answers by her feelings and traits**; rejection hurts (Sad, satisfaction, Stress) and unreturned
  love fades.
- **Marriage needs consent** from family (and maybe the lord), which makes stories.
- **Rivals, Jealousy and secret romance** use systems we already have (emotions, rumours, lies and Stress).
- Test the **Corin–Lise–Brann** story in the small demo first (when the owner says to build it).

## 7. Questions for the owner
1. ~~How love is stored~~: **L2** (attraction + affection) (owner, 2026-12-11).
2. ~~Who can be attracted to whom~~: most characters have a preference set at creation; **the owner decides** it
   for important AI-played characters; for others it is random, based on their other attributes (owner,
   2026-12-11).
3. ~~Attraction sources~~: the owner's design (2026-12-11): spark −5 to +5, looks (more weight for a lover of
   beauty), shared values, standing and wealth, the **hidden desire**; everything through **perception**
   (§4.2). Still to check: the sizes in §4.2.2, and the explanation of deeds and fading in §4.2.4.
4. **Stages** (§4.4): the list and the numbers (30 / 50 / 80)? Add or remove a stage?
5. **Intent chances** (§4.5): "win her heart" 5% a night when Fond; "marry her" 3% when Sweethearts; changed by the
   love and family values and by traits?
6. **Rejection** (§4.6): the costs (Sad, satisfaction −5 to −15, Stress +2 to +5) and what happens next by traits?
7. **Marriage** (§4.7): who must consent? Can a wedding happen in Chapter 1? Is **eloping** possible?
8. **Rivals and secret romance** (§4.8, §4.9): OK as described?
9. **The player** (§4.11): the player has no hidden attraction numbers and chooses freely; AI characters may court
   the player. OK?
10. **`propose_marriage`** is marked "Later (or Ch. 1?)" in ACTIONS.md. Move it to **Chapter 1**?
11. **The beauty trait** (§4.2.2): a new trait for "loves beauty"? Name (proposal: **Beauty-lover**)?
12. **The hidden desire** (§4.2.3): ~~who has it~~: by age (owner, 2026-12-11). Up to +40 / −20? Made of one or two
    qualities? The **realisation** moment, with a value shift?
13. **Deeds and fading** (§4.2.4): deeds work only **through perception**, and attraction has **no fading** of its
    own (only through perception and memories)?

14. **The trait pair** (§4.13, the owner's idea): names **Amorous / Devoted** (or others)? Are the effects right?

## 8. The owner's decision
*(to be filled in when Final)*

## 9. Changes made to the plan documents
*(to be filled in when Final)*
