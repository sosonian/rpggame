# A15 — Intimacy: sex actions, the prostitute job, Lustful / Chaste, and the general's bargain

> **Status:** Draft
> **Date:** 2026-12-11
> **Asked by the owner:** "New report, please add it. The player could play as a female, and choose to use sex
> to deal with the final invasion of the first chapter (the player has a goddess's looks, and might be the
> hidden secret of the general of the invasion; she deals with the general, to make him show mercy to the
> citizens, using her body). This game would be above age 18." (From [TODO.md](../TODO.md) idea 1e: sex
> actions, the prostitute job, a trait pair.)
> **Related plan documents:** [PLAN.md §1, §4.2](../PLAN.md) (a young man or woman; start at about age 16),
> [STORY.md §2](../STORY.md) and [EVENTS.md §7.2](../EVENTS.md) (the general; persuade or surrender),
> [ACTIONS.md](../ACTIONS.md), [A08 §4.6](A08-plan-goals-and-responses.md) (`request`, promises),
> [A10](A10-jobs.md) (jobs), [A12](A12-desire-and-daily-needs.md) (satisfaction, intents),
> [A13](A13-stress-system.md) (Stress), [A14](A14-romance-system.md) (romance, hidden desire, Amorous / Devoted)

## 1. The question
1. **Actions for sex**, with the same rules for everyone.
2. **A job: prostitute.**
3. **A trait pair** for strong desire and chastity (owner's proposal: Lust / Chastity).
4. **The owner's story case:** a **female player** with a **goddess's looks** may be the **hidden desire** of the
   enemy general, and may **bargain with her body** so that he shows **mercy to the citizens**.
5. **The game is for adults (18+)** (owner, 2026-12-11).

## 2. What we already know
- **The player can already be a man or a woman** (PLAN.md §1: "a young man or woman of common birth").
- **The player starts at about age 16** (PLAN.md §4.2). This matters for §4.1.
- **The plot is fully free; no script forces events, not even the final battle** (PLAN.md decision 2 and 4). The
  battle happens only if the **general** decides to attack; he has the **emperor's order to take the town within
  1 month**. The player may **persuade** him or **surrender** the town (decided); other ways are proposals
  (EVENTS.md §7.2). **Reaching the general is hard** (he is in the enemy camp).
- **`request`** asks for a deed; the answer is a **promise**, which may be **broken** later (A08 §4.6).
- **Attraction** comes from spark, looks, shared values, standing and the **hidden desire**, all through
  **perception** (A14 §4.2). The hidden desire is (proposal) for ages **16–30** only, or **set by the owner** for
  important AI characters (A14 §4.1, §4.2.3).
- **Stress** rises when acting against one's own nature (A13 §4.1).
- **Jobs** come in 10 groups; group 10 is **the shady trades** (A10 §4.1).
- **The AI writes dialogue** for AI-played characters (AI_CHARACTERS.md §4).

## 3. Options: how much is shown?

| Option | What the player sees | Good | Bad |
|---|---|---|---|
| **S1. Off-screen ("fade to black")** *(my first proposal)* | The choice, then a short, non-explicit line (*"She stayed in his tent until dawn."*), then the **consequences** | Keeps the focus on choices and consequences, which is what this game is about; easiest for stores and ratings; the AI can write it | Less "adult" than some players may expect |
| **S2. Suggestive** | A few sentences of mood, still not explicit | A bit more feeling | Harder to keep the AI text within limits |
| **S3. Explicit** (owner: **text only, a few frank words**, §3.1) | Explicit text or pictures | — | Needs special art and writing; **the Claude AI will not write sexually explicit text**, so the AI part would not work for these scenes; much stricter store rules |

**Note on the AI:** the Claude API follows Anthropic's usage policies, which do not allow generating sexually
explicit content. **S1 works with the AI as it is**; S2 must stay mild; S3 would need hand-written content and
no AI in those scenes.

### 3.1 The owner's answers (2026-12-11)
1. **Shown as text only, but not less adult:** a **few** frank words, but they **must** be there (the owner's
   example of the tone: *"when he entered her body, she felt…"*). No pictures.
   - **The AI problem:** Claude (all Claude models) will **not** write sexually explicit text; this is Anthropic's
     usage policy, not a setting we can change. Options (question 10):
     - **(a) Hand-written lines (proposal, recommended).** The writer prepares a **library of short lines** for
       each kind of scene (tender, hurried, paid, a bargain…), with blanks for names and places. The **rules** pick
       a line by the situation (traits, feelings, place). The AI writes everything **before and after** (the
       talk, the feelings, the consequences), non-explicitly. Cheap, fully under the owner's control, and the
       game never depends on an AI's content rules.
     - **(b) Another AI model for these lines only.** Some **open-weight** models (run on our own computer or a
       rented server) can write adult text, and some AI services allow adult content under their own terms.
       This adds a second AI system to build, test and pay for, and its rules can change. Possible, but more work
       and risk.
     - **(c) Both:** hand-written lines first; maybe another model later, if the library feels too repetitive.
   - **Decided (owner, 2026-12-11): Claude writes the whole scene; no library and no second AI.** After seeing
     samples, the owner found this level enough: **the manner** (gentle, slow, rough, hurried), **the feelings**
     and **the reactions**, but **no anatomy and no step-by-step physical detail**. See the box below.

> **⚠ IMPORTANT: add this to the AI prompt when we build the game** (owner, 2026-12-11)
>
> Intimate scenes (18+ characters only, both agreeing) are written by the AI at this level:
> - **Write:** desire and feelings; kissing and undressing; touch in general terms; **the manner** of the act
>   (gentle, slow, rough, hurried, clumsy, cold); the characters' **feelings and reactions**, including the
>   moment of climax shown through a reaction; the mood, the place, and the morning after.
> - **Do not write:** anatomy, or step-by-step physical detail of the act.
> - **Fit the characters and the situation**: tender, passionate, awkward, a cold bargain…
> - **Sexual violence is never described**: only a short report in words (§4.2.1).
>
> Samples of the agreed level (owner, 2026-12-11):
> - *"He was gentle with her, and slow, as if he were afraid she might vanish. She held his face in her hands
>   and watched him, and for once Mira Holt, who weighed every coin and every word, did not think about
>   anything at all."*
> - *"There was nothing slow about it. Three winters of waiting broke at once, and she pulled him closer, and
>   closer still."*
> - *"She did what she had promised. She looked at the tent wall the whole time, and counted the lives of the
>   town like coins."*
2. **Age** (owner): the owner prefers that characters could start at **16**. **But sexual content is only for
   characters 18 and over** (owner, 2026-12-11): when the player creates a character, the game **asks** whether
   they want sex-related content; **if they do, the character must be 18 or over**. A character under 18 gets **no**
   sex-related content.
   - **This rule must cover everyone, not only the player** (proposal, required): **no sexual content with any
     character under 18**, player or AI, in any scene. In the Middle Ages people did marry young, but
     **sexual content involving anyone under 18 is illegal in many countries** and is banned by every store and
     by the AI providers. The game can still show **marriages and courting** of 16- and 17-year-olds (A14),
     without any sexual content.
3. **The actions:** yes, and **add `make_love` and `fondle`** (§4.2).
4. **Sexual violence:** see §4.2.1 (the owner asked whether it breaks the law, and about AI characters).
5. **Lustful / Chaste:** OK (names and effects).
6. **The prostitute job** (§4.4):
   - **Chapter 1** (the frontier town): a **shady trades** job; she works in **her own house**.
   - **Later chapters** (a big city): a **formal job**, with a **club or brothel**.
   - **The faith and the law** see it as **not a good job**. **The faith and the law of this world are modelled
     on the Christian Middle Ages of Western Europe** (owner, 2026-12-11; this also helps A10 question 5).
7. **Looks:** part of the **player character creation** module, a new item in TODO.md (owner, 2026-12-11).
8. **The hidden desire by age** (owner, at creation): **16–30: 60%** (A14 proposal) · **30–40: 30%** ·
   **40–50: 10%** · **over 50: none**. So a general aged 30–50 **may** have one (changes A14 §4.2.3).
9. **Effects** (§4.2): **accepted**.

## 4. Analysis (proposal)

### 4.1 Adults only
- **The game is 18+** (owner, 2026-12-11).
- **Every character in any sexual action must be 18 or over.** A firm rule, checked by the rules like any other
  limit (ACTIONS.md: "the game checks every action").
- **The player** may start at 16 (PLAN.md §4.2), but **only a player character of 18 or over** gets sex-related
  content, and only if the player asked for it at creation (owner, 2026-12-11, §3.1).
- Courting and feelings (A14) stay at 16+, without sexual content.

### 4.2 The actions (proposal)
Names are plain and non-explicit, so they fit dialogue menus.

| Action | What it does | Needs |
|---|---|---|
| `seduce` | Tries to raise someone's **attraction** to you (through looks and `pretend`, A14 §4.2.1). Not intimacy itself | Being able to talk; the result depends on their perception of you |
| `fondle` (owner, 2026-12-11) | Touching, a lesser intimacy | **Both 18+**; the other person **agrees**; fairly private |
| `make_love` (owner, 2026-12-11) | Intimacy **with love**: between partners who feel affection (A14) | **Both 18+**; the other person **agrees**; a private place |
| `lie_with` | Intimacy **without love**: a bargain, paid, or desire only (proposal: this is how it differs from `make_love`) | **Both 18+**; the other person **agrees** (a response, A08); a private place |
| Offering intimacy **as a price** | Uses `request` or `trade` (A08 §4.6): *"Spare the town, and I will stay with you tonight."* The deed asked for becomes a **promise** | As `lie_with` |
| Paying for intimacy | Uses `pay` + `lie_with` with a prostitute (§4.5) | As `lie_with`; money |

**Consent:** the other person always **answers** (`agree` / `refuse`), by their feelings, traits and situation.
Rules forbid these actions without agreement. **Scenes** use short frank lines (§3.1, question 10).

#### 4.2.1 Sexual violence (the owner asked, 2026-12-11)
**Does it break the law?** Showing sexual violence **between adults in fiction** is **not illegal in most
countries**. But:
- **Ratings and stores:** some countries **refuse to rate** (so the game can't be sold there) games where sexual
  violence is shown, or is rewarded or played. Stores set their own limits on top.
- **The AI:** Claude will mention it in a story as a fact, but **will not write it out in detail**.
- **Anything involving anyone under 18 is illegal and never allowed.**

**The owner's example:** an invading soldier rapes Mira; when Aldric learns it, he wants revenge badly.

**The owner's decision (2026-12-11):** the story **needs** such plots, but the act is **never described**. It
appears only as a **short report in words**, e.g. *"Mira told Aldric that she had been raped by the soldier with
one eye."* (Mira is 34, A07.) This is fine: a plain statement in dialogue, between adults, with no description,
is common in adult novels and films and within store and rating rules.

**The rules that go with it** (my proposal, accepted with the decision above):
- **Never a player action**, and **never shown** as a scene.
- **AI and rule characters may commit it only as an off-screen event** (e.g. during a sack or a raid), with **only
  adults** involved. The game **reports** it afterwards (*"Mira was attacked by a soldier during the raid"*), and
  only its **consequences** are played: Mira's emotions (Afraid, Sad, Angry), Stress (A13) and memories;
  Aldric's Furious emotion, his **revenge** intent (AI_CHARACTERS.md §5.1), the town's anger.
- **It is a crime** in the world: a soldier who does it can be judged, punished, or killed in revenge.
- **Use it rarely**, as part of war's cruelty, not as a common event.
- If the owner prefers, it can be **left out completely**; revenge stories can use other wrongs (a killing, a
  beating, a burned home).

**Effects** (proposal):

| On | Effect |
|---|---|
| **Affection and attraction** (A14) | Affection +5 to +15 for both, if both wanted it; little or none in a paid or forced-by-need bargain |
| **Satisfaction** (A12) | A gain if it fits his intents or desires (e.g. Lustful); none or a loss if it goes against his values |
| **Stress** (A13) | **Acting against one's nature**: +3 to +10 for **Chaste**, Zealous or Devoted characters (unless married to the partner); 0 for Lustful |
| **Romance stages** (A14 §4.4) | May move a couple towards Sweethearts; outside marriage it can be a **secret romance** (A14 §4.9) |
| **Secrets and reputation** | Outside marriage: a secret others can learn and use (PLAN.md §6.3); the town's opinion may change (§4.6) |
| **Pregnancy and illness** | Proposal: a chance of pregnancy (a later topic, like children in A14 §4.10); illness from the **body health system** (TODO idea 1c) |

### 4.3 The trait pair: Lustful / Chaste
**Name advice:** **Lustful / Chaste** (plain words, the same form as Brave / Craven). Other options: *Passionate /
Pure* (softer), *Wanton / Chaste* (harsher, judging).

| | **Lustful** | Normal | **Chaste** |
|---|---|---|---|
| Seeking intimacy | More often; `seduce` and `lie_with` chances ×2 | Normal | Rarely; ×0.2, mostly only within marriage |
| Stress from intimacy | None | Small, only against his values | **+3 to +10** outside marriage (A13) |
| Satisfaction from it | A gain | Small | None |
| Being seduced | Easier (×1.5) | Normal | Harder (×0.3) |
| How others see it | The faithful may think less of him; some admire him | — | Respected by the faithful; some call him cold |

**Links:** different from **Amorous / Devoted** (A14 §4.13), which is about **love**, not desire. A Lustful
Devoted man desires many but loves one; a Chaste Amorous woman falls in love easily but waits for marriage.

### 4.4 The prostitute job (proposal)
- **Group:** **the shady trades** (A10 group 10) in **Chapter 1**; a **formal job** in a big city in later
  chapters (owner, 2026-12-11).
- **Where:** in Chapter 1, **her own house** (MAP.md); later, a **club or brothel** in the city (owner).
- **Pay:** by the client; often shared with a keeper.
- **Why someone takes it:** poverty (hunger, debt: A12 §4), no other job, or choice.
- **Risks:** illness (the health system), violence from clients, scorn, the law, the faith.
- **Experience field and skills:** People (A10 §4.5): reading people, persuading. It also gives a lot of
  **information** (clients talk): a source of rumours and secrets for the player.
- **The law and the faith** see it as **not a good job** (owner). This world's faith and law are **modelled on
  the Christian Middle Ages of Western Europe** (owner, 2026-12-11). So: the priest preaches against it, a
  prostitute may be refused at church or in some homes, and the law may fine or drive her out, but many tolerate
  it quietly.
- **Stress:** for a character who takes the job **against her values**, +1 a day (like hard work, A13 §4.1); for a
  Lustful one, little.

### 4.5 The owner's story case: the general's bargain
**The case:** a **female player** with a **goddess's looks**. She **may be the general's hidden desire**. She
bargains: her body, for **mercy to the citizens**.

**It must come from the rules, not a script** (PLAN.md decision 2 and 4). So it is **possible**, but not
guaranteed. What makes it possible:

| Step | What the rules need | Notes |
|---|---|---|
| 1. **Her looks** | Very high **looks** (Comely at its top level; proposal: a top trait level, e.g. **Beautiful**, question 7) | A starting choice for the player |
| 2. **The general's attraction** | His attraction to her (A14 §4.2): looks, and **his hidden desire** | **"The hidden secret of the general"** is read here as: **she matches his hidden desire** (A14 §4.2.3). Please confirm (question 8) |
| 3. **Reaching him** | She must get into the enemy camp (EVENTS.md §7.2): as an envoy, a captive, a messenger, in disguise, or with help | Hard; a plan of several actions |
| 4. **The offer** | A `request`: *"Spare the citizens"*, with the price | Her own choice. AI characters (e.g. the lord's daughter) could do the same under the same rules |
| 5. **His answer** | By his traits and situation: **loyalty to the emperor**, Proud, Honest, Cruel, Lustful / Chaste, his attraction to her | A loyal, proud general may refuse, or accept and still attack; a Lustful one or one who desires her deeply may agree |
| 6. **The promise** | His answer is a **promise** (A08 §4.6) | **Honest** generals keep it; **Deceitful** or Oathbreaker ones may break it |

**What "mercy" means depends on how the story has gone** (owner, 2026-12-11). Nothing is fixed; the bargain
asks for what the situation needs. Examples from the owner, and the ones from my first proposal:

| Situation | What she asks for | How hard for the general (proposal) |
|---|---|---|
| The siege **has not started**, or the general has doubts | **Go home**: lead the army back to his country | **Very hard**: he disobeys the emperor (EVENTS.md §7.3: his perception of the emperor). Easier if he fears the emperor less, loves her deeply, or the war goes badly |
| The town **opens its gates** | **No sack**: no killing, no burning, no looting | **Possible even for a loyal general**: it fits his order to take the town |
| The town **fell after a hard siege**, his army **lost many men**, and they want to **slaughter the people** | **Spare all the lives** in the town | **Hard**: his soldiers want revenge; he must hold them back (his command, their morale and anger). A promise he may **not be able to keep** even if he wants to |

**What changes his answer:** his attraction to her (and his hidden desire), his loyalty to the emperor, his
traits (Kind, Cruel, Honest, Proud), his army's state (losses, anger, hunger), and the deadline.

**Consequences for her** (proposal):
- **Stress** (A13): high if it is against her values (Chaste, Devoted, Zealous), low if not. Possibly a turning
  point (A09 §4.11).
- **Reputation:** if it becomes known, the town is split: **saviour** to some, **traitor** or **"the general's
  woman"** to others. The lord may see it as betrayal (like surrender, PLAN.md decision 11).
- **A secret:** she may hide it; others may learn it (witnesses in the camp, the general's officers).
- **The general's feelings:** if she matches his hidden desire, he may **fall in love** (A14). A **Devoted** general
  may **seek her again** in Chapter 2: a strong story hook.
- **Chapter 2:** a new ending position for Chapter 1 (STORY.md §3: positions in Chapter 2 are TBD).

**The hidden desire and age:** solved by the owner (2026-12-11): **16–30: 60%**, **30–40: 30%**, **40–50: 10%**,
**over 50: none** (at creation). A general aged 30–50 **may** have one; for an important AI general, the owner can
also set it by hand (A14 §4.1).

### 4.6 The AI part
- The AI decides the **general's answer** (an important decision, AI_CHARACTERS.md §4), from his profile, his
  feelings and the offer. The rules check it.
- The AI writes the **dialogue** of the bargain, **non-explicit** (S1). The prompt tells it so.
- Intimate scenes themselves are **one short line** written by the rules or the AI, followed by consequences.

## 5. Cost and performance
- **Rules:** a few new actions and checks; tiny work (A04).
- **AI:** the bargain is one important decision and a conversation, as in other talks. No extra cost of note.

## 6. Recommendation (proposal)
- An **18+** game; intimate scenes **written by the AI** at the agreed level (§3.1, the IMPORTANT box); **every character in
  sexual actions 18 or over**, and the player chooses at creation (§4.1).
- **Actions:** `seduce`, `fondle`, `make_love`, `lie_with`, and bargains through `request` / `trade`; **always with
  consent**; sexual violence **never** a player action and **never shown** (§4.2.1).
- **Lustful / Chaste** as a personality pair, separate from Amorous / Devoted.
- **Prostitute** as a job in the shady trades (or trade), once the law and faith are decided.
- **The general's bargain** as a possible path that the rules allow, not a scripted scene: looks, his attraction
  (maybe his hidden desire), reaching him, his traits, and a promise he may keep or break.

## 7. Questions for the owner
1. ~~How much is shown~~: **text only, a few frank words** (owner, 2026-12-11). How to write them: question 10.
2. ~~Age~~: **sexual content only for characters 18 and over**; the player is asked at creation (owner,
   2026-12-11). Required addition: the rule covers **all** characters, not only the player (§3.1).
3. ~~The actions~~: yes, plus **`make_love`** and **`fondle`** (owner). Check: `make_love` = with love, `lie_with`
   = without love (proposal)?
4. ~~Sexual violence~~: the story needs it, but it is **never described**: only a short report in words
   (*"Mira told Aldric that she had been raped by the soldier with one eye."*). Never a player action; adults
   only; consequences played (owner, 2026-12-11, §4.2.1).
5. ~~Lustful / Chaste~~: **OK** (owner, 2026-12-11).
6. ~~The prostitute job~~: shady trades in Chapter 1 (her own house), a formal job with a club or brothel in a big
   city later; the faith and the law see it as not good; the world's faith and law are **modelled on the
   Christian Middle Ages of Western Europe** (owner, 2026-12-11).
7. ~~Looks~~: moved to the **player character creation** module (TODO.md, owner, 2026-12-11).
8. ~~The hidden desire by age~~: 16–30 60%, 30–40 30%, 40–50 10%, over 50 none (owner). "Mercy" **depends on the story**:
   go home, no sack, or spare all lives after a bloody siege (owner, 2026-12-11, §4.5).
9. ~~Effects~~: **accepted** (owner, 2026-12-11).
10. ~~How to write the scenes~~: **Claude writes them**, at the level in the IMPORTANT box in §3.1 (manner,
    feelings, reactions; no anatomy, no step-by-step detail) (owner, 2026-12-11). **Add it to the AI prompt when
    we build the game.**

## 8. The owner's decision
*(to be filled in when Final)*

## 9. Changes made to the plan documents
*(to be filled in when Final)*
