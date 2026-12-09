# A08 — Goals of a plan, and responses to actions

> **Status:** Draft
> **Date:** 2026-12-09 (updated 2026-12-09 with the owner's first answers)
> **Asked by the owner:** "We should add a goal of this plan? Goal is different from intent, goal is a real outcome
> from action. [For] Aldric's plan, his goal is get any information from Mira first or get good opinion from Mira,
> in other words, by chatting with Mira, update the memory of himself, or add positive opinion from Mira.
> And some action would get respond, like spread rumor to a character, this character normally would respond
> (depending on trait, for people who has 'taciturn', has high chance not to respond). And for the rumor example,
> Mira would respond like: 'I believe you'. And for people who want to hide their intention, might respond false
> intention, for people who not like to be involved in trouble, might respond vague."
> **Related plan documents:** [IDEAS.md](../IDEAS.md), [ACTIONS.md §2, §2.4, §3](../ACTIONS.md),
> [AI_CHARACTERS.md §5.1, §5.3, §5.5](../AI_CHARACTERS.md), [MEMORIES.md](../MEMORIES.md), [TRAITS.md](../TRAITS.md),
> [EVENTS.md §1.6](../EVENTS.md) (hiding and seeing through), [A07](A07-tiny-prototype.md) (the prototype)

## 1. The question
Two connected questions:
- **A. Goals:** should every plan (idea) have **goals**, real outcomes that the actions should produce? How are
  they different from the **intent**, and how does the game check whether they were reached?
- **B. Responses:** should some actions get a **response** from the other person (e.g. "I believe you")? How do
  traits decide the response: silence, a vague answer, a false answer?

## 2. What we already know
- [IDEAS.md §1](../IDEAS.md) already says *"an idea is a goal plus a list of actions"*, but the goal is not defined
  anywhere, and the prototype has none.
- **Intents** ([AI_CHARACTERS.md §5.1](../AI_CHARACTERS.md)): one main ambition and 1–3 current aims, with
  strength, reason, progress and status.
- Every action has **results**, including "progress on intents" ([ACTIONS.md §2](../ACTIONS.md)).
- **Dialogue options by chance** ([ACTIONS.md §2.4](../ACTIONS.md)): options are scored by chance from personality
  and situation; the top 5 above a threshold are offered; the AI picks for AI-played characters.
- **Hiding and seeing through** ([EVENTS.md §1.6](../EVENTS.md)): characters can hide things; Observant ones may see
  through.
- **What the prototype runs showed** (2026-12-08, see the trace files):
  - Aldric chatted with Mira **7 times** by 14:00 and told her the same rumour again and again.
  - His words were **decoration**: "Anything said in the village I should know of?" got no answer.
  - The teller **never learns** whether the listener believed a rumour.
  - The AI had no record of its own actions. Fixed in prototype v6 by **option C** (the owner's choice, 2026-12-08):
    a short recent history goes into every prompt.

## 3. The owner's ideas
### 3.1 A goal is not the intent (2026-12-08)
A goal is a **real outcome** that the plan's actions should produce:

| Level | Question | Aldric's example | How long |
|---|---|---|---|
| **Intent** | *Why?* | Be named captain when the lord's soldiers come | Weeks, months |
| **Goals of the plan** | *What should change?* | **Learn news from Mira**; **raise Mira's opinion of me** | Minutes, hours |
| **Actions** | *How?* | Go to the Tilted Cup, chat with Mira | Minutes |

### 3.2 Some actions get a response (2026-12-08)
When you do some actions to a person, they **respond**, and their traits decide how: *"I believe you"*; no
response (**Taciturn**); a **false** response (people hiding their intentions); a **vague** response (people who
don't want to be involved in trouble).

### 3.3 The owner's answers (2026-12-09)
1. **Goals are limited to what actions can do.** A goal is an outcome that one of the game's actions can produce.
   **Each goal has a value.** **A plan can have several goals**, and may reach all of them or only some.
2. **A goal counts as reached when the character believes it was reached**, even if they were deceived.
3. **The goal type matches the action type:** each kind of action has the kinds of goal it can reach.
4. Claude to **recommend a list of actions that get responses**; the owner will check it (§4.3).
5. **Taciturn is added to [TRAITS.md](../TRAITS.md)** as a personality candidate (TRAITS.md decision 14, done
   2026-12-09). The response ideas in §4.2 are good.
6. Claude to explain the choice for **AI listeners' words** with an example (§4.4).
   **Later answer (2026-12-09):** *"For small Demo, we could use option 2 to test. But please note it: when action
   between two characters both not player, we could consider option 3 when in Demo or other Chapter."*
   So: **option 2 for the small demo (the prototype), as a test.** **Option 3 stays an idea to consider** for
   actions between two non-player characters, in the Chapter 1 demo or later chapters.
7. **No prototype yet.** The owner will say when to build it, once the plan is ready.

**Second round of answers (2026-12-09):**
- **Value = both** worth and amount (§4.1).
- **Ending early depends on the plan:** *"Depends how AI produce the plan, some plan could achieve one goal from
  multiple goals is enough."* The AI that writes the plan says when it counts as done (§4.1).
- **Goal types:** the table in §4.1.1 is right and **enough for the small prototype**; the **Chapter 1 demo will
  need more**.
- **A response is also an action** (§4.5). For small talk, the likely responses are the actions **`express`**
  (show a real or pretended emotion, or a real or false opinion, e.g. *"Hedda is a saint"*) and **`believe`** /
  **`disbelieve`** (the memory is marked as believed or not). Rarely, a rough action such as **`brawl`**: e.g.
  an angry, **Impulsive** man hears a rumour about someone he loves, from a teller who didn't know that.
- **New trait pair: Impulsive / Cautious**, added to [TRAITS.md](../TRAITS.md) (decision 15).

**Third round of answers (2026-12-09):**
- **`done_when` (`any` / `all`):** yes (§4.1).
- **Merge actions that are not so different:** e.g. is `demand_payment` different from `repay`? Could one action
  like *ask for property* cover asking for a house, a shop, money, a debt, an animal, a sword? Analysis in §4.6.
- **Small demo:** use **option 2** also for small talk (`chat`).
- **`believe` is real; what the teller hears is a separate `express`:** yes (§4.5.2).
- **An opinion has three parts: who, what, value.** E.g. *Mira's opinion of **Aldric's combat skill** is 75; of
  **Brann's looks**, −30*. Five bands are enough, but **the words depend on what the opinion is about** (§4.5.1).
- **Impulsive ×2, Cautious ×0.3 for `brawl`:** OK.

**Fourth round of answers (2026-12-09):**
- **Merging (§4.6):** the recommendation is accepted: **`ask_for`** (things) and **`request`** (deeds), with the
  merges for giving (`give`), trading (`trade`) and answering (`agree` / `refuse`).
- **Opinion aspects:** the owner wants a **richer system**, e.g. *what is Mira's opinion of **the sword Aldric's
  father gave him**?* This moves to a new report, [A09](A09-opinion-system.md). §4.5.1 here stays as the starting
  point.
- **When A08 is Final:** update [ACTIONS.md](../ACTIONS.md) and [AI_CHARACTERS.md](../AI_CHARACTERS.md).

## 4. Analysis
### 4.1 Goals
**What a goal is made of (proposal, from answers 1 and 3):**

| Part | Meaning | Aldric's example |
|---|---|---|
| **Type** | What kind of outcome; it must match the action that reaches it (§4.1.1) | `opinion` |
| **Target** | Who or what it is about | Mira |
| **Amount** | How much, for goals that can be counted (optional) | +5 |
| **Value** | How much the goal is worth to the character (see question below) | 3 of 5 |
| **Sentence** | The goal in the AI's own words, for the story log | *"Keep Mira fond of me."* |

**What "value" means (owner: both, 2026-12-09):**
- **Worth:** how much this goal matters to the character, e.g. 1–5. The AI uses it to choose between plans and to
  judge how well a plan went.
- **Amount:** the size of the result wanted, e.g. "+5 opinion", "8 silver". Optional: some goals (e.g. "learn any
  news") have no amount.

**One plan, several goals (answer 1):** Aldric's plan *go to the Tilted Cup, chat with Mira* could have two goals:

| # | Goal | Type | Value | How Aldric sees whether it is reached |
|---|---|---|---|---|
| 1 | Learn any news from Mira | `learn` | 3 | Mira tells him something new (a response with news) |
| 2 | Raise Mira's opinion of me | `opinion` | 2 | Mira responds warmly (a response to the chat) |

If Mira answers warmly but has no news, goal 2 is reached and goal 1 isn't: the plan reached **2 of 5**.

**When a plan is done (owner: it depends on the plan, 2026-12-09).** The AI that writes the plan also says
**when it counts as done** (proposal: one field, `done_when`):

| `done_when` | Meaning | Example |
|---|---|---|
| `any` | **One** goal is enough | *"Get the news from Mira **or** from Tobin"*: two goals, one is enough |
| `all` | **Every** goal must be reached | *"Buy the horse **and** get the smith to shoe it"* |

**When goals are checked (proposal):** after every action. When the plan is done (by its `done_when`), it ends
early as a success; the remaining actions are dropped. When all actions are finished and the plan is not done, it
**failed**. Either way, each goal is marked reached or not, and the result goes into the character's recent
history: *"Goal: learn news from Mira: not reached. Goal: Mira's good opinion: reached. Plan: done (one goal was
enough)."*

**Judged by perception (answer 2):** a goal counts as reached when the character **believes** it was, i.e. from
what they saw, heard or were told, mostly through **responses** (§4.2). The **true** result is kept only in the
trace log for us. This makes deception matter: Mira can make Aldric think his goal worked.

#### 4.1.1 Goal types matched to action types (proposal, answer 3)
Each kind of action can reach only certain kinds of goal. The action names are from [ACTIONS.md §3](../ACTIONS.md).

| Goal type | The outcome | Actions that can reach it | How the character perceives it |
|---|---|---|---|
| `opinion` | A person's opinion of me goes up (or down) | `chat`, `give`, `invite`, `comfort`, `apologise`, `court`, `insult` | The person's response: warm, polite, cold |
| `learn` | I gain a memory: news, a fact, a secret | `ask_about`, `talk_to`, `watch`, `follow`, `eavesdrop`, `search`, `scout`, `read` | I gain the memory (true or false) |
| `believe` | A person believes what I told them | `tell`, `report`, `spread_rumour`, `expose`, `persuade` | Their response: "I believe you" or doubt |
| `standing` | Others' opinion of a third person changes | `spread_rumour`, `expose`, `report` | Rumours coming back; others' responses |
| `agree` | A person agrees to do something | `ask_favour`, `persuade`, `invite`, `recruit`, `hire`, `seek_job`, `ask_to_teach`, `ask_for_task`, `ask_promotion`, `propose_marriage`, `threaten`, `bribe`, `blackmail` | Their response: yes, no, later, a false yes |
| `get` | I gain money or an item | `buy`, `sell`, `barter`, `borrow`, `ask_favour`, asking for a debt, `steal`, `loot`, `gather`, `work` | I have it |
| `feel` | A person's emotion changes (calm them, scare them) | `comfort`, `threaten`, `insult`, `provoke` | Their response and face |
| `be_at` / `meet` | I am at a place, or with a person | `go_to`, `wait`, `follow`, `invite` | I am there |
| `unseen` | I did it without being noticed | `steal`, `sneak`, `hide`, `eavesdrop`, `poison` | Nobody reacted (I may be wrong) |
| `win` | I win a contest or fight | `challenge`, `brawl`, `attack` | The result of the fight |

**Owner (2026-12-09):** this table is right and **enough for the small prototype**. The **Chapter 1 demo will need
more** goal types. This list will grow as actions are designed. A goal whose type does not match any action in the plan is refused
by the rules (the AI can't plan "become captain" as a goal; that is an intent).

### 4.2 Responses: how they work
**Two separate things (proposal):**
1. **What the listener really thinks**: e.g. the belief roll the prototype already has. Hidden.
2. **What the listener shows**: the response. It is chosen **by chance**, with the same method as dialogue options
   ([ACTIONS.md §2.4](../ACTIONS.md)), so traits, opinion and the situation shape it.

**How traits shape the response (proposal, from the owner's examples; owner: "good"):**

| Trait | Effect on the response |
|---|---|
| **Taciturn** | Often **no response** |
| Shy | More silence or vague answers |
| Cautious, Craven | More **vague** answers ("not my business"), when the topic is risky |
| Deceitful, Schemer | More **false** responses: show belief they don't have, or hide their intention |
| Honest | Shows what they really think |
| Paranoid | Openly doubts |
| Gregarious | Answers at length, often adds news of their own |

**What the teller learns:** the **response**, not the truth. Aldric remembers *"Mira said she believed me"*. An
**Observant** teller may see through a false response ([EVENTS.md §1.6](../EVENTS.md)).

### 4.3 Recommended list: which actions get a response (for the owner to check)
**Rule:** an action gets a response when it **says something to a person, asks them for something, offers them
something, or pressures them**, and they know it is happening. Secret actions (`steal`, `eavesdrop`, `poison`…) get
no response, unless someone notices; then it is an event ([EVENTS.md](../EVENTS.md)), not a response.

The responses fall into **six kinds**:

| Kind | Actions (ACTIONS.md §3) | Possible responses |
|---|---|---|
| **Small talk and feelings** | `chat`, `comfort`, `apologise` | warm · polite · cold · no response |
| **Telling** | `tell`, `report`, `spread_rumour`, `expose`, `report_back` | "I believe you" · doubt · vague ("who knows") · no response · false belief |
| **Asking for information** | `ask_about`, `talk_to` (on a topic) | answer with news (true) · answer with a lie · vague · refuse · no response |
| **Asking for something** | `ask_favour`, `persuade`, `invite`, `recruit`, `seek_job`, `ask_to_teach`, `ask_for_task`, `ask_promotion`, `hire`, `borrow`, `lend`, asking for a debt, `court`, `propose_marriage` | yes · no · later / maybe (vague) · a false yes (agrees but won't do it) · no response |
| **Offers** | `give`, `bribe`, `buy`, `sell`, `barter`, `give_task` | accept · refuse · bargain · accept falsely (takes it but won't keep the deal) |
| **Pressure** | `threaten`, `blackmail`, `insult`, `provoke`, `challenge`, `arrest`, `collect_tax` | give in · refuse · fight back · flee · pretend to give in |

**No response:** daily life (`go_to`, `rest`, `eat`, `wait`, `pray`…), work alone (`work`, `gather`, `make`,
`train`…), secret actions (`watch`, `follow`, `eavesdrop`, `hide`, `sneak`, `steal`…), and fighting moves
(fights have their own rules in [WARFARE.md](../WARFARE.md)).

**Asking for a debt** is not in ACTIONS.md yet (the prototype has `ask_debt`). Proposal: add `demand_payment`
under §3.2 Work and economy.

### 4.4 AI listeners: where the words come from (the owner asked for an example)
**The example:** Aldric (AI) tells Mira (AI): *"Brann deserted my unit before a battle."*
In every option, the **rules** first decide what Mira **really** thinks (the belief roll) and which **responses
are possible** and how likely (§4.2). The options differ in **who chooses the response and writes the words**.

**Option 1: the rules choose, stock words (no extra AI call)**
1. The rules roll: Mira (a Schemer) believes it, and the chance picks the response *"I believe you"*.
2. Mira says a ready-made line for that response: *"Is that so? I'll remember that."*
3. Aldric learns the response at once. Mira's AI sees the exchange later, in her recent history:
   *"Aldric told you: Brann deserted his unit. You answered: I believe you."*
- **Good:** free and instant. **Bad:** the response is chosen by the rules, not by Mira's AI, and the words are
  not in her voice.

**Option 2: Mira's AI chooses and writes the reply (one extra small AI call)**
1. The game asks Mira's AI right away: *"Aldric just told you: Brann deserted his unit. You believe it. Possible
   responses: I believe you (60%), vague (25%), pretend to doubt (15%). Choose one and say it in up to 15
   words."*
2. 2–3 real seconds later (about 5 game minutes at ×1) Mira answers, in her own voice and with her own scheme in
   mind: *"A deserter? Then he'll not drink on credit at my hearth."*
3. Aldric learns the response. Meanwhile the two stand together, talking.
- **Good:** the AI character really reacts, in her own voice and plans. **Bad:** one more call per response (for
  two chatty AI characters this can **double** the AI calls), and a short wait.

**Option 3: one AI call plays the whole exchange (AI_CHARACTERS.md §5.5)**
1. When Aldric starts talking to Mira, one call is told about **both** characters and writes the short exchange:
   *Aldric: "Brann deserted my unit before a battle." Mira (believes, answers warmly): "A deserter? Then he'll not
   drink on credit at my hearth."*
2. The rules check each side's choice against the allowed responses.
- **Good:** one call for both sides, so it's natural and cheaper than option 2 for AI-to-AI talk. **Bad:** a bigger
  call, and **one AI sees both minds**: it must be told not to let Aldric "know" Mira's secret plans. Risk of
  leaking secrets.

| | Option 1 | Option 2 | Option 3 |
|---|---|---|---|
| Who chooses the response | Rules | The listener's AI | One AI for both |
| Words | Stock line | The listener's own voice | Both voices |
| Extra AI calls | None | +1 per response | None extra (one bigger call per conversation) |
| Wait | None | 2–3 real s | 2–3 real s at the start |
| Risk | Feels flat | Cost | Secrets may leak between the two |

**For rule-run listeners, it is always option 1** (they have no AI).

**The owner's choice so far (2026-12-09):**
- **The small demo (prototype): option 2**, as a test. We will see how it feels and what it costs.
- **Note for later:** when **both** characters are **not the player** (e.g. Aldric and Mira), consider
  **option 3** in the Chapter 1 demo or later chapters. To decide then: how to keep each side's secrets apart.

### 4.5 A response is also an action (the owner's idea, 2026-12-09)
**The idea:** the listener does not just "respond"; they **do an action**, chosen **by chance** from a list of
response actions, with the dialogue-option method ([ACTIONS.md §2.4](../ACTIONS.md)). So responses use the same
rules as every other action: they have results, others can see them, and they can start ideas.

**Response actions for small talk and feelings (the owner's example):**

| Response action | What it does | Chance | Example |
|---|---|---|---|
| **`express`** | Shows an **emotion** or an **opinion**, **real or pretended** | High | *"Hedda is a saint!"* |
| **`believe`** | Takes the information as true: the memory is **marked believed** | High (when told something) | *"I believe you."* |
| **`disbelieve`** | Takes it as false: the memory is **marked not believed** | High (when told something) | *"I don't believe it."* |
| no response | Says nothing | Taciturn, Shy: higher | (silence) |
| **`brawl`**, `insult`, `leave` | A rough reaction | **Low**, only when angry, raised by **Impulsive** | He hits the teller |

#### 4.5.1 `express`
- **Express an emotion:** one of the emotions in [TRAITS.md §2](../TRAITS.md) (Angry, Sad, Afraid, Joyful,
  Jealous…). It can be **real** (one the character feels now) or **pretended** (one they don't feel).
- **Express an opinion.** An opinion has **three parts** (owner, 2026-12-09):

| Part | Meaning | Example |
|---|---|---|
| **Who** | The person the opinion is about | Aldric |
| **What** | Which side of that person (the **aspect**) | his combat skill |
| **Value** | −100 to +100 | 75 |

  So *Mira's opinion of Aldric's combat skill is 75*, and *her opinion of Brann's looks is −30*. One person can
  have opinions on several aspects of another.

- **Five bands are enough; the words depend on the aspect** (owner). Proposal for the bands and some aspects:

| Band | Value | **The person (overall)** | **Combat skill** | **Looks** | **Honesty** |
|---|---|---|---|---|---|
| Very good | +90 to +100 | *"Hedda is a saint."* | *"Best blade in the county."* | *"Fair as May morning."* | *"Her word is gold."* |
| Good | +40 to +89 | *"Hedda is a good woman."* | *"He knows his sword."* | *"A fine-looking lad."* | *"An honest sort."* |
| Middle | −29 to +39 | *"Hedda? She's all right."* | *"He can hold a spear."* | *"Plain enough."* | *"Honest as most."* |
| Bad | −30 to −69 | *"Hedda is a crook."* | *"He'd lose to a goose."* | *"Face like a turnip."* | *"Count your coins."* |
| Very bad | −70 to −100 | *"Hedda is a snake."* | *"A danger to his own side."* | *"Ugly as sin."* | *"A born liar."* |

- **Which aspects? (proposal)** A short list, taken from what the game can measure or judge:

| Aspect | Linked to (traits, skills) |
|---|---|
| **The person (overall)** | Everything below, plus memories (what they did to me) |
| **Combat skill** | Blademaster, Duelist, Brawler, Commander; seen in fights and training |
| **Work skill** | Blacksmith, Hunter, Administrator…; seen in their work |
| **Looks** | Comely, Scarred, Maimed |
| **Honesty** | Honest, Deceitful, Swindler; seen when they lie or keep their word |
| **Kindness** | Kind, Cruel, Generous, Greedy |
| **Courage** | Brave, Craven |
| **Faith** | Zealous, Cynical, Mystic |
| **Wealth and standing** | Rank, money, house |

  This is linked to **perception** (认知): what one character believes about another's traits. An aspect opinion
  is the **value** a character puts on what they perceive, e.g. Mira **perceives** Aldric as a good swordsman
  and **likes** that (+75).
- **A question:** how does the **overall** opinion relate to the aspects? (Question 9 below.) Options:
  - **(a) Separate:** the overall opinion is its own number, changed by memories (as now in the prototype).
    Aspects only decide the words and some chances.
  - **(b) Made from aspects:** overall = a mix of the aspects, weighted by what **this** character cares about
    (an Ambitious man cares about standing; a Zealous one about faith), plus memories.
  - (a) is simpler and works with the prototype now; (b) is richer but needs more design. Proposal: **(a) for the
    small demo, (b) considered for Chapter 1.**

- **Real or false:** an **Honest** character almost always expresses the real emotion or opinion. **Deceitful**
  or **Schemer** characters often express a false one, e.g. praise Hedda while hating her, to hide their plans.
  **Cautious** or **Craven** characters avoid strong words: they pick the middle band.
- **What others learn:** a listener who sees `express` gains a memory of **what was shown** (*"Mira said Hedda is a
  saint"*), and their **perception** of the speaker's opinion changes. An **Observant** listener may see that it
  was false ([EVENTS.md §1.6](../EVENTS.md)).
- (proposal) `express` can also be done **on its own**, not only as a response, e.g. a sad widow weeping in the
  market. Others who see it gain a memory.

#### 4.5.2 `believe` and `disbelieve`
- They answer **information**: something told by another person, or **read** (a letter, a notice).
- The result is a **mark on the memory**: *believed* or *not believed* ([MEMORIES.md](../MEMORIES.md)). The
  prototype already has a belief roll; this makes it an action.
- **Real, not shown (owner, 2026-12-09):** `believe` / `disbelieve` is what the listener **really** thinks, and
  it sets the mark. What the teller hears is a separate `express` (or the same words, if the listener is honest).
  So Mira can **believe** the rumour but **express** doubt, or the other way round.

#### 4.5.3 Rare rough responses: the `brawl` example
**The example:** Aldric tells Brann a rumour that Lise, Brann's sweetheart, steals from the poor box. Aldric
**did not know** that Brann loves Lise.
1. Brann's opinion of Lise is +85, so the rumour makes him **Angry at Aldric** (level 2).
2. The response options are scored. Normally `brawl` has a very low chance (about 1–2%, like the "out-of-character
   impulse" in [ACTIONS.md §2.4](../ACTIONS.md)). Here it is raised: **Angry** ×3, **Impulsive** ×2, and the rumour
   is about someone he **loves** ×2.
3. If `brawl` is picked, Brann hits Aldric. It is a public **event**: others see it and gain memories, and Aldric
   learns, the hard way, that Brann loves Lise.
4. A **Cautious** Brann would get ×0.3 for `brawl`: more likely `disbelieve` and *"Watch your tongue."*

**Impulsive / Cautious (owner, 2026-12-09, now TRAITS.md decision 15):** an **Impulsive** character acts on
feeling without stopping to think, so rough or sudden actions get a higher chance, most of all when an emotion is
strong. A **Cautious** character thinks first, so rough or risky actions get a lower chance. (The multipliers
above: owner OK, 2026-12-09, as a start.)

#### 4.5.4 The other kinds of response (proposal)
The six kinds in §4.3 become lists of response actions in the same way:

| Kind | Response actions (high chance) | Low chance |
|---|---|---|
| Small talk and feelings | `express`, no response | `insult`, `leave` |
| Telling | `believe`, `disbelieve`, `express` | `brawl` (as above), `report` it to someone else |
| Asking for information | `tell` (true or false), `express` (vague), refuse | `threaten` |
| Asking for something | `agree`, `refuse`, `agree` falsely, `express` (vague: "maybe later") | `insult` |
| Offers | `accept`, `refuse`, `bargain` | `report` it (e.g. a bribe to the reeve) |
| Pressure | `give_in`, `refuse`, `flee` | `brawl`, `threaten` back |

New action names here (`express`, `believe`, `disbelieve`, `agree`, `refuse`, `accept`, `bargain`, `give_in`,
`leave`) are **not in ACTIONS.md yet**. They would be added when this report is Final. §4.6 shows how some of them
can be merged.

### 4.6 Merging actions that are not so different (the owner asked, 2026-12-09)
**Why merge:** ACTIONS.md lists **83 actions**, and §4.5 adds more. ACTIONS.md §4 already says the list is long
for a demo. Fewer actions means shorter menus for the player, a shorter list in every AI prompt (cheaper, and the
AI makes fewer mistakes), and fewer rules to write. **The cost:** one merged action needs a **"what"** part
(what is asked for, and why), and the rules must still treat each case differently where it matters.

**First, `demand_payment` vs `repay`:** they are two sides of one debt.
- `demand_payment`: the person who is **owed** asks for the money (Mira asks Tobin for her 8 silver).
- `repay`: the person who **owes** gives the money back (Tobin pays Mira).

So they are not the same, but each one **can merge** into a bigger action: `demand_payment` into "ask for", and
`repay` into "give".

#### 4.6.1 One "ask for" action (the owner's idea)
The owner's idea: **one action to ask for any property**: a house, a shop, money, a debt, an animal, a sword.
It can go further: almost every "asking" action has the **same responses** (`agree`, `refuse`, a false `agree`,
vague, no response). What differs is **what** is asked for, and **on what grounds**.

**Option A: one `ask_for` for things (the owner's idea)**

| Today | Becomes | What | On what grounds |
|---|---|---|---|
| `ask_favour` (a loan, money) | `ask_for` | money, an item | a favour |
| `borrow` | `ask_for` | money, an item | a loan (to give back) |
| `demand_payment` (asking for a debt) | `ask_for` | money, an item | a **debt**: it is owed to me |
| `collect_tax` | `ask_for` | money, goods | **tax**: my position gives the right |
| `ransom` | `ask_for` | money | a **prisoner** I hold |
| (new) ask for a house, shop, animal, sword | `ask_for` | any property | a favour, a debt, a claim, a price |

**The grounds** change the chance of the answer and what happens after:
- A **debt** or **tax** has a right behind it: refusing makes the asker angry, and can lead to a complaint
  (`report`) or `arrest`.
- A **favour** has no right: refusing is normal, but a "yes" raises the opinion of the giver.
- A **loan** creates a new debt, remembered by both.

**Option B: one `ask` for things and for deeds.** Also merge asking a person **to do something**:
`seek_job`, `ask_to_teach`, `ask_for_task`, `ask_promotion`, `recruit`, `invite`, `ask_favour` (help).
- **Good:** one action for all asking; very short menus.
- **Bad:** asking for a **thing** and asking for a **deed** end differently. A thing **changes hands** at once. A
  deed becomes a **promise**: a new task in the other person's plan, which they may break later. One action with
  two endings is harder to explain to the AI.

**Option C: keep them as they are.** Clear, but long lists.

**Recommendation (proposal): Option A plus a second action for deeds:**
- **`ask_for`** (a thing: money, item, property, a debt, tax, ransom, a loan).
- **`request`** (a deed: help, a job, a task, teaching, a promotion, joining a group). The answer is a promise.
- Keep apart the actions with **strong pressure or their own rules**: `threaten`, `blackmail`, `bribe`,
  `propose_marriage`, `court`, `persuade`.

#### 4.6.2 The same idea for giving, trading and answering (proposal)

| Merged action | Replaces | "What / why" part |
|---|---|---|
| **`give`** | `give` (a gift), `lend`, `repay`, `pay` (wages, tax, fines) | a gift, a loan, a debt paid, a wage, a tax, a fine |
| **`trade`** | `buy`, `sell`, `barter` | what I give and what I get (coin or goods) |
| **`agree`** | `agree`, `accept`, `give_in` (from §4.5.4) | to what, and whether it is real or **false** |
| **`refuse`** | `refuse` | to what; politely or rudely |

Kept apart: **`bribe`** (it is secret and a crime, and others may `report` it) and **`steal`** (no consent).

**What this saves:** the asking, giving and trading actions in ACTIONS.md §3.2–3.8 (about 20) become **5**
(`ask_for`, `request`, `give`, `trade`, plus the kept special ones). The response actions in §4.5.4 go from 9 to 6
(`express`, `believe`, `disbelieve`, `agree`, `refuse`, `bargain`).

**Effect on goals (§4.1.1):** the goal-type table gets simpler: `get` ← `ask_for`, `trade`; `agree` ←
`request`; `opinion` ← `give`, `chat`…

## 5. Recommendation
- **Goals:** each plan has **1–3 goals**; each goal has a **type** matching its action (§4.1.1), a **target**, an
  optional **amount**, a **worth**, and a sentence. The plan says whether **one** goal or **all** goals are needed
  (`done_when`). Checked after every action; judged by **perception**. The results go into the recent history.
- **Responses are actions** (§4.5): `express`, `believe` / `disbelieve`, and rare rough ones like `brawl`, chosen by
  chance with the dialogue-option method. The **real** belief and the **shown** words are kept apart.
- **Opinions** have three parts (who, what aspect, value); five bands, words by aspect (§4.5.1).
- **Merge** asking into `ask_for` (things) and `request` (deeds); giving into `give`; trading into `trade`;
  answers into `agree` / `refuse` (§4.6).
- **AI listeners:** the owner chose **option 2 for the small demo** (a test), also for small talk. **Option 3** is noted for actions
  between two non-player characters, in the Chapter 1 demo or later chapters (§4.4).

## 6. Questions for the owner
1. ~~Value~~: answered 2026-12-09 (both).
2. ~~Ending early~~: answered 2026-12-09 (depends on the plan; `done_when` = `any` / `all`, yes).
3. ~~Goal types~~: answered 2026-12-09 (enough for the prototype; more for the Chapter 1 demo).
4. ~~Merging actions~~: answered 2026-12-09 (`ask_for` + `request`; `give`, `trade`, `agree` / `refuse`).
5. ~~AI listeners' words~~: answered 2026-12-09 (option 2 for the small demo, also for `chat`; option 3 noted
   for later, §4.4).
6. ~~`believe` is real or shown~~: answered 2026-12-09 (real; the teller hears a separate `express`).
7. ~~Opinion words~~: answered 2026-12-09 (who, what, value; five bands; words by aspect).
8. ~~Impulsive / Cautious multipliers~~: answered 2026-12-09 (OK).
9. ~~Opinion aspects~~: moved to [A09](A09-opinion-system.md) (2026-12-09).
10. ~~Update ACTIONS.md and AI_CHARACTERS.md when Final~~: yes (2026-12-09).

**All questions in this report are now answered.** The opinion part continues in A09.
**Final: not yet (owner, 2026-12-09):** A08 waits until **[A10](A10-jobs.md) (jobs) is done**, because the jobs
give new natural actions (A10 §4.6). Then A08 becomes Final, and ACTIONS.md and AI_CHARACTERS.md are updated.

## 7. The owner's decision
*(to be filled in when Final. Answers so far are in §3.3; TRAITS.md decision 14 (Taciturn) was added at the
owner's request on 2026-12-09.)*

## 8. Changes made to the plan documents
- [TRAITS.md](../TRAITS.md): decision 14 and the candidate list (Taciturn), 2026-12-09, at the owner's request.
- [TRAITS.md](../TRAITS.md): decision 15 and the candidate list (the pair Impulsive / Cautious), 2026-12-09, at
  the owner's request.
- *(The rest to be filled in when Final.)*
