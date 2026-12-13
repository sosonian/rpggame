# A18 — Trade and prices: how characters know prices, and how they trade

> **Status:** Draft
> **Date:** 2026-12-13
> **Asked by the owner:** "How a character to know the price of living material? In this system the price is dynamic?
> I suggest from their last memory: I have a record to buy 1 kilo of wood from timber for 1 silver (not really, just
> an example) yesterday, I brought 2 breads from baker 3 days ago for 1 bronze coin. Like that. If he learns the price
> change, it would change the mood of this character too, and the degree depends. And this part is related to trade,
> so please add a design for the trade system, also add to the TODO list."
> **Related:** [ITEMS.md](../ITEMS.md) (§4.1 value, §6 value and the story, §7.3 trade, §9 market), [MEMORIES.md](../MEMORIES.md)
> (decision 9: knowledge lives in memory), [TRAITS.md](../TRAITS.md) §2.2 (emotions), [ACTIONS.md](../ACTIONS.md)
> (`buy`, `sell`, `barter`; §2.4 dialogue options by chance), [A08](A08-plan-goals-and-responses.md) (`trade` merges
> buy / sell / barter), [A10](A10-jobs.md) (the Trade field: Bargaining, Appraising), [A17](A17-life-without-routine.md)
> §5.3 (the daily cost and the safety margin)

## 1. The question
1. **Are prices dynamic?** Yes: this is already agreed. ITEMS.md decision 5 says value changes as the story goes on,
   and ITEMS.md §6 proposes a daily price update from supply and demand. This report makes that a rule.
2. **How does a character know a price?** **The owner's idea:** from his **memory** of his last deal or what he last
   saw or heard: *"yesterday I bought 1 kilo of wood from the timber yard for 1 silver"*, *"3 days ago I bought 2 loaves
   from the baker for 1 bronze"*.
3. **When he learns that a price has changed, his mood changes**, and how much depends on how much the change matters
   to him.
4. **A design for the trade system** as a whole: who sells, how a deal is made, haggling, barter, debts and cheating.

All of it must work **by rules, without AI** for rule-run characters (the owner's wish in A17 §5.3).

## 2. What we already have

| Where | What it says |
|---|---|
| ITEMS.md decision 5, §6 | Value changes with the story (war, siege, harvest). Proposal: prices update once a game day; big story events cause jumps |
| ITEMS.md §3.8 | Coins: **1 gold = 10 silver = 100 bronze** (proposal). Bronze for daily life, silver for trade, gold for lords. Barter is common in a poor town (proposal) |
| ITEMS.md §4.1 | Each item type has a **base value**. The price depends on quality, durability, place, story, and who you deal with |
| ITEMS.md §7.3, §9 | Buy and sell at shops, the market, merchants; barter with anyone; haggling by traits, skills, opinion (proposal). A simple supply-and-demand price per item type per place |
| MEMORIES.md decision 9 | One memory storage holds **knowledge** too: *"the smith sells swords for 3 silver"*. It can fade |
| ACTIONS.md, A08 | `buy`, `sell`, `barter`; A08 merges them into one action, **`trade`** (what I give, what I get) |
| A10 | The **Trade** field: skills **Bargaining** and **Appraising** (judging what things are worth). Jobs: innkeeper, stall keeper, merchant, pedlar |
| A17 §5.3 | Each character's **daily cost** and **days he can live**, from the prices he knows; the safety margin (Improvident 1, Normal 5, Thrifty 10 days) |

## 3. The main idea: two prices (decided 2026-12-13)
There are **two kinds of price**, and the game keeps them apart:

| | **The true price** | **The known price** |
|---|---|---|
| What it is | What a seller asks **today** | What a character **believes** the price is |
| Where it lives | In the world: each seller's price list | In each character's **memory** (a price note, §5) |
| How it changes | Once a day, by supply and demand and the story (§4) | Only when he **learns** something: he buys, sees, or is told (§5) |
| Who uses it | The seller, when a deal is made | The buyer, to plan: his daily cost (A17 §5.3), where to buy, whether a price is fair |

The gap between the two is where the stories come from: a man who has not heard that bread doubled in the siege, a
merchant who cheats a stranger, a rumour that makes the whole town rush to buy grain. This matches the rule for
traits: what one character believes about the world is **perception**, not the truth (CLAUDE.md words, EVENTS.md §8).

## 4. The true price: how prices move (proposal)
### 4.1 No fixed base value: the announced price (the owner's rule, 2026-12-13)
**The owner's rule:**
- There is **no fixed base value** for an item. Instead, **every chapter has an initial value** for each item type
  (set in the chapter's data).
- During play, the **reference price** (the "dynamic base value") is **calculated and announced** by people whose job
  this is: an **administrative officer** (a job), or a **guild** for each kind of trade (the cotton guild, the
  bakers' guild, …). *(Note: the English spelling is **guild**.)*
- **Chapter 1 is a small town:** it has **no such officer and no guild**. The town uses the price announced in the
  **provincial capital** (called **Weldly** here; this is **only an example name, not a formal name**: the real
  name is not chosen yet). The game describes it like this: *"Based on the price announced by the cotton guild
  of Weldly, the capital of our province, 1 pound of cotton is …"*
- **Not everyone knows the initial value of everything** (owner, 2026-12-13). Only **related people** know it: for
  cotton, the **tailor**, the **cotton grower** (or the **landlord** of the cotton field), the related **guild**, the
  **administrative office**, and others whose work touches cotton. A **soldier** does not know the price of a
  kilogram of cotton; he learns it from others: he **asks**, **reads**, **sees**, **hears** or **trades** (§5.4).

**How it works (proposal):**

| Part | Rule (proposal) |
|---|---|
| **Start of a chapter** | The announced price of each item = the chapter's **initial value**. Only **related people** know it (§5.4) |
| **Who announces** | Chapter 1: the guilds and officers of **Weldly** (off the map; not simulated characters). Later chapters (a city): a real **officer** or **guild master** in town, a job (A10) that a character, even the player, can hold |
| **How often** | The new price reaches the town on **market day**, and market day comes every **7 days** at the start; this interval can change (§4.3, owner, 2026-12-13). Plus a special announcement after a big story event (the invasion) |
| **How it changes** | Chapter 1: **only by the story** (the chapter's data and events: *"the enemy is on the border: Weldly's iron price +40%"*), because Weldly is not simulated (owner, 2026-12-13). Later chapters: the officer's or guild's rule, from what was sold in town and the story (proposal; to design later) |
| **How it reaches the town** | As **news** on **market day** (owner, 2026-12-13): a merchant, a messenger or the lord's crier brings it; it is posted at the market. People who hear it store it as a price note "told, fairly sure" (§5). So news from Weldly arrives **late**, and not everyone hears it |
| **Stories (later chapters)** | A corrupt officer or a greedy guild can **set a false price** for their own profit; a guild can forbid outsiders to sell; this is a lever for the player's rise to power |

### 4.2 The price a seller asks
Every **seller** (a shop, a stall, a merchant, a craftsman who sells his own work) keeps a price for each item type he
sells. Once a game day (at night, together with memory fading, MEMORIES.md decision 12):

**Price today = the announced price × supply × demand × story × the seller's own factor**

| Factor | Rule (proposal) | Range |
|---|---|---|
| **The announced price** | The **latest announcement the seller knows** (§4.1). A seller who has not heard the new announcement still uses the old one | — |
| **Supply** | His stock compared with his normal stock: (normal ÷ stock)^0.5. Little stock → higher price | ×0.6 to ×2.5 |
| **Demand** | How much he sold yesterday compared with a normal day: (sold ÷ normal)^0.3 | ×0.8 to ×1.5 |
| **Story (local)** | Local events that the announcement does not cover yet, as in ITEMS.md §6 (a siege of this town: food ×2–3; the road to Weldly closed) | set by events |
| **Distance** | Goods made far away cost more here (carrying, risk); goods made here cost a little less than in Weldly (proposal) | ×0.9 to ×1.3 |
| **The seller's factor** | His traits: Greedy ×1.15, Generous ×0.95, Thrifty ×1.05; and his **own cost** (what he paid for materials, by his own known prices) as a floor | — |

- **A price moves at most 25% a day**, unless a big story event says otherwise (a siege, the enemy at the gate).
  Prices move in steps, so people notice them (proposal).
- **The craftsman's chain:** a baker's price follows the price of **flour** and **firewood** that he knows (§5). So a
  bad harvest raises flour, then bread, and the whole town feels it through rules alone (ITEMS.md §5 production chains).
- **Prices in coins:** stored in **bronze** (the smallest coin, ITEMS.md §3.8). Shown as gold / silver / bronze.
  Very cheap things are sold in bundles: *"2 loaves for 1 bronze"*.
- **Market day** (MAP.md): more sellers and more buyers, so prices are closer to the announced price; outside goods and
  **the news from Weldly** arrive (proposal).

### 4.3 Market day and its interval (the owner's rule, 2026-12-13)
**The owner's rule:**
- **Chapter 1:** the town's market opens every **7 days** at the start. The **interval** (the number of days between
  two market days) is **dynamic**: the **town mayor** can change it.
- A change of the interval **affects everybody's life**. For example, if the interval is **shorter**, shop owners
  prepare their goods for a **shorter period**.
- **Big events** can make the mayor change the interval (Chapter 1).
- **Later chapters (a big city, such as the provincial capital):** there are **several markets**, each for one kind
  of trade: a cotton market, a horse and cow market, and so on. Each market's interval is decided by the
  **administrative officer** and **the guilds**. Big events can make them change it too.

**How it works (decided 2026-12-14, Q2b):**

| Part | Rule |
|---|---|
| **Who changes it** | The mayor (Chapter 1), or the officer and the guild of that market (later). It is an ordinary decision of an AI-played or rule-run character, so **the player could change it** if he holds that job one day |
| **Why it changes** | A big event (the invasion: the mayor closes the market or makes it every 3 days so people can stock up), a request from the merchants, a bad harvest, a festival. Each reason is in the event's data |
| **Sellers** | **Not a fixed rule: each seller decides how much to stock**, as a real businessman does (owner, 2026-12-14). A stall keeper may buy for 3 days of selling and rest for the other 3 days. The interval only sets **when he can restock** goods that come on market day. **Choosing well is a skill** (owner, 2026-12-14): *"stock until the next market day"* is a common **strategy skill** of Trade, learned by people who have done some trading ([A19](A19-skill-system.md) §4.4). With it, he stocks what he expects to sell before he can restock; without it, he uses a plain habit that works worse. His money, traits and plans (an intent like *"rest for 3 days"*) still change the amount. A big stock ties up money and food can spoil |
| **Buyers** | A household does **not** need to stock for one interval: it can buy daily goods **from the producer** on any day (bread from the baker, coal from the collier) (owner, 2026-12-14). Market day matters for goods that **only** come to the market (outside goods, travelling merchants, stalls); for those, a longer interval means bigger shopping and more coins needed at once |
| **Outside goods and news** | Travelling merchants and the news from Weldly come on market day, so a **shorter interval brings news sooner**; a closed market cuts the town off (a good story for the siege) |
| **Mood** | People learn of a change as **news**; a change that hurts them gives an emotion with the mayor as target (Angry), as in §6.2 |
| **Shops between market days** | Shops (the baker, the smith) still sell every day; market day adds stalls, outside sellers and more buyers (§4.2) |

## 5. The known price: the price note (the owner's idea)
When a character **learns** a price, he stores a **price note** in his memory storage (MEMORIES.md decision 9). This
is the owner's example made into a memory:

| Field | Example 1 | Example 2 |
|---|---|---|
| **Item** | firewood, 1 kilo | bread, 2 loaves |
| **Price** | 1 silver | 1 bronze |
| **Where / who** | the timber yard (Hobb) | the baker (Hedda) |
| **When** | yesterday (day 12) | 3 days ago (day 10) |
| **How learned** (MEMORIES.md decision 3) | **did**: he bought it | **did**: he bought it |
| **How sure** | sure | sure |

### 5.1 Where price notes come from

| How he learns | How sure | Example |
|---|---|---|
| **He buys or sells** (did) | Sure | *"I paid 3 bronze for flour today."* |
| **He sees** the price (a stall, someone else buying) | Sure, or fairly sure if far away | He stands at the market and hears the baker call his price |
| **He is told** (a friend, gossip, his wife) | Fairly sure | *"Bread is 2 bronze now, Hedda says."* |
| **He asks** someone (owner, 2026-12-13) | Sure if he asks the seller; fairly sure if he asks someone else | *"What does a pound of cotton cost?" "4 bronze," says the tailor.* |
| **He reads** it (the announcement posted at the market; owner, 2026-12-13) | Fairly sure (it may be old news) | Only if he can read (proposal: most commoners cannot; see question 3a) |
| **A rumour** | Unsure | *"They say grain will double when the enemy comes."* This can be false (MEMORIES.md §2) |
| **His job** (a seller knows his own prices and his suppliers') | Sure | The baker always knows his flour price |

### 5.2 Keeping the memory small (proposal)
- **One note per item type per seller.** A new note **replaces** the old one, but first the game compares them (§6).
- A character keeps notes only for things he **buys or sells often** (his food, his job's materials and tools) and
  for things he **wants** (an intent: *"buy a sword"*). Other prices he hears are **small memories** and fade in a day
  or two (MEMORIES.md §3).
- **Price notes are ordinary memories:** they fade over days to weeks. An old note becomes **"fairly sure"**, then
  **"unsure"**. Good Memory keeps them longer; Forgetful loses them faster (MEMORIES.md decision 5).
- **The usual price:** if he has **no note** (or it has faded), he uses **the announced price he last heard** (§4.1),
  "unsure". If he **never heard one, he does not know the price** (§5.4); he does **not** get the chapter's initial
  value for free. A newcomer to town knows only the announced price, not the local one, so he is easier to cheat (§8.3).

### 5.3 Which price he uses to plan
For his **daily cost** (A17 §5.3) he uses the **cheapest seller he knows**, by his newest notes. If two notes disagree,
the newer and surer one wins. This is a few comparisons and no AI.

### 5.4 Who knows a price at the start (the owner's rule, 2026-12-13)
**The owner's rule:** not everyone knows the initial value of everything. A soldier does not know what a kilogram of
cotton costs. He learns it from others: he **asks**, **reads**, **sees**, **hears** or **trades** (§5.1). Only
**related people** know the initial value: for cotton, the tailor, the cotton grower (or the landlord of the cotton
field), the related guild, the administrative office, and other people whose work touches cotton.

**How the game does it (proposal):**

| Part | Rule (proposal) |
|---|---|
| **Starting price notes** | At the start of a chapter, each character gets price notes ("sure") **only** for: the items of **his job** (what he makes, sells or uses; A10), the items of **his daily life** (his food, firewood, rent; A17 §5.3), and items tied to **his land or office** (a landlord knows the crops of his fields; an officer knows the items he taxes) |
| **Everything else** | **No note.** He does not know the price, and he knows that he does not know it |
| **Who counts as related** | Read from the item's data: each item type lists the **jobs** and **places** linked to it (cotton: tailor, weaver, cotton grower, cloth merchant, the cotton guild). No AI is needed |
| **A merchant** | Knows many prices, but only of goods he **trades** in; a pedlar knows a little of everything, "fairly sure" |
| **Appraising skill** (A10) | When he has no note, a good Appraising skill gives a **rough guess** ("unsure", within ±30%; better skill, closer). With no skill, no guess |

**When he wants to buy something whose price he does not know (proposal):**
- First, if there is time, he **asks** someone he thinks may know (a related person he knows, or the seller's
  neighbour). This is an ordinary `talk` and gives a "fairly sure" note.
- If he must buy now, he has **nothing to compare** in the deal (§7.2): he accepts the asking price if he can pay it
  and it is not far above his Appraising guess. So **not knowing a price makes him easy to cheat** (§8.3). This is good
  for stories: a soldier who buys cloth for the first time pays too much, and learns later that he was cheated
  (Angry, §6.2).
- **The player** sees a price only as *"you don't know what cotton costs"* until he learns it. The UI shows his
  known prices, never the true ones (the same rule as perception).

## 6. Learning a price change: the mood effect (the owner's idea)
When a new note **replaces** an old one, the game compares the two prices. A **big enough change** gives an
**emotion** (TRAITS.md §2.2), with a **target** and a **reason** (TRAITS.md decision 11).

### 6.1 How much it matters: the "bite" (proposal)
A rise in the price of salt matters little; a rise in the price of bread matters a lot to a poor family. So the
degree depends on **how much the change hurts his life**, not only on the percent:

**Bite = the price change (%) × the item's share of his daily cost**

Then the bite is made bigger or smaller by his **situation**:
- his **days he can live** (A17 §5.3) **fall below his margin** because of this change: **+1 level**;
- they fall below **1 day**: **+2 levels** (he is afraid for his next meal);
- he is **rich** (more than 30 days): **−1 level**.

| Bite | Level | Example |
|---|---|---|
| Under 3% | nothing (he just updates the note) | salt up a little; or a rich man's bread |
| 3–10% | **level 1** | bread +20%, and bread is a third of his costs |
| 10–25% | **level 2** | bread doubles for a poor man |
| over 25% | **level 3** | food triples in a siege, and he has 1 day of money left |

### 6.2 Which emotion (proposal)

| What he learns | Emotion | Target and reason |
|---|---|---|
| **A price rose, and he blames the seller** (other sellers are cheaper, or his opinion of the seller is low, or the seller is Greedy by his perception) | **Angry** | *Angry at Hedda, because she raised the bread price* |
| **A price rose, and nobody is to blame** (all sellers rose; a story reason he knows: siege, bad harvest) | **Afraid** (worry) | *Afraid, because bread is dear and I may not feed my family* |
| **A price fell** (something he buys) | **Joyful** (one level lower than a rise would give) | *Joyful, because firewood is cheap again* |
| **A price he sells at rose** (a seller's own goods) | **Joyful** | *Joyful, because my bread sells well* |
| **A price he sells at fell** | **Afraid** or **Sad** | *Afraid, because flour is dear and no one buys my bread* |
| **He finds out he was cheated** (§8.3) | **Angry** + opinion of the seller down (A09) | *Angry at the pedlar, because he sold me a cracked pot as new* |

### 6.3 Traits change the degree (proposal)

| Trait | Effect |
|---|---|
| **Greedy**, **Thrifty** | The bite counts ×1.5: money matters more to them |
| **Improvident** | Worry about the future ×0.5 (Afraid comes less), but Angry at the counter the same |
| **Content** | ×0.7 |
| **Paranoid** | Blames the seller more often: Angry instead of Afraid |
| **Trusting** | Blames the seller less often |
| **Generous** | Angry at a seller only from level 2 |

### 6.4 What follows from the emotion (all existing rules)
- **Angry** at a seller: his **opinion** of her falls (A09); he may go to another seller next time; at level 2+ he may
  say something (`insult`, gossip).
- **Afraid** about prices: **Stress** +1 to +3 once (A13); the **work pull** already rises by itself, because his days
  fall (A17 §5.3); a **Thrifty** man may **hoard**: buy more while he can (§7.1).
- **Price news spreads** as gossip (EVENTS.md, MEMORIES.md §2). When many people become Afraid at once, many hoard, the
  sellers' stocks fall, and the price rises further. **A panic at the market can happen by rules alone.** In Chapter 1
  this is good: rumours of the invasion → fear → hoarding → shortages → anger at the sellers (proposal: the story
  director can use it).

## 7. A deal, step by step: the `trade` action (proposal)
A08 merged `buy`, `sell` and `barter` into **`trade`**: what I give and what I get. This is how a rule-run character
makes a deal; it needs **no AI**.

### 7.1 Why and where he buys
- **Need:** his food or materials will run out, or his days fall below his margin (A17 §5.3). The `shop` pull of A17.
- **An intent:** *"buy a sword"*, *"buy a cow"*.
- **Hoarding:** Afraid about prices + Thrifty: he buys more than he needs (up to his margin × 2).
- **Where:** the cheapest seller **he knows** (§5.3), if the walk is not too long (A06). If he knows no seller, he goes
  to the market.

### 7.2 The deal
1. **The seller asks** his true price (§4), changed by his **opinion** of the buyer (A09): a friend −5 to −10%, a
   disliked person +10%, a stranger +5%.
2. **The buyer compares** it with his **known price**. He accepts if the asking price is not more than his known price
   × **(1 + his tolerance)**:
   - tolerance 10% (Normal); Greedy and Thrifty 5%; Improvident and Generous 20%;
   - if he is **in need** (food runs out today), tolerance ×2.
   - if he has **no known price** (§5.4), he uses his Appraising guess, or, with no guess, he accepts any price he can
     pay (or asks someone first, if there is time).
3. **If it is too high:** he **haggles** once (§7.3), or **walks away** to another seller he knows, or buys **less**.
4. **He pays** and stores a new **price note** (§5), and the mood check (§6) runs if the price changed.
5. **Both sides** learn: the seller notes what the buyer paid; both may gain Trade experience (A10: Bargaining).

### 7.3 Haggling, by rules (proposal)
One roll, not a long talk, for rule-run characters:

- **Each side's strength** = Bargaining skill + traits (Deceitful +1, Gregarious +1, Shy −1) + opinion of the other
  side (a little).
- **The result:** the price moves from the asking price towards the buyer's offer (his known price) by a share set by
  the difference in strength and a small chance roll. Equal strength: they meet in the middle.
- **The seller never goes below his floor** (his own cost + a small margin; Greedy higher).
- **Each side's feeling after:** a good deal can give Joyful level 1; a bad one, nothing (he chose it), unless he
  learns later that it was a cheat (§8.3).
- **The player** haggles through the **dialogue options by chance** (ACTIONS.md §2.4): options like *"Too dear. Hedda
  sells it for less"*, *"I'll take three, for a better price"*, *"I'm a soldier of the lord"*. His skills and traits
  change their chances. **AI-played characters** use the same options (ACTIONS.md §2.4 proposal), so even they need
  no AI call for an ordinary deal.

### 7.4 Barter (goods for goods)
- Each side values the goods by **his own known prices** (§5). He accepts if what he gets is worth at least what he
  gives × (1 + 10%); in need, less.
- Two people can each think they won: that is fine.
- Barter is common in the poor frontier town (ITEMS.md §3.8 proposal), for example eggs for firewood.

## 8. Other parts of trade (proposal)

### 8.1 Who sells
| Seller | What | Notes |
|---|---|---|
| **Craftsmen** (baker, smith, potter, …) | Their own work, at their workshop | Their price follows their materials (§4) |
| **Market stall keepers** | Food, small goods | Open market hours (A17: 7:00–18:00) |
| **The innkeeper** | Meals, drink, rooms | Hears all the price gossip (A10) |
| **Travelling merchants and pedlars** | Goods from outside, news | Come on market days; may be spies (A10); their prices are **unknown** to the town, so they have the most chance to cheat (§8.3) |
| **Anyone** | Second-hand goods, barter | With `trade` from person to person |

### 8.2 Credit and debt
- A seller may **sell on credit** to someone he trusts (opinion good): a memory on both sides, *"Hobb owes me 2
  silver"* (MEMORIES.md §3 uses this example).
- A debt not paid by the day agreed: the seller becomes **Angry**, opinion falls; he may refuse to sell, ask the
  lord, or (Cruel) send someone. Good for stories.
- `lend` exists in A10 for merchants.

### 8.3 Cheating and appraising
- A **Deceitful** seller may ask **more than the true price** from a buyer who **does not know** the price (no note, an
  old note, a stranger), or sell **worse quality** as good.
- The buyer's **Appraising** skill (A10) gives a chance to see bad quality; his **known price** shows an asking price
  that is too high.
- **Found out later** (he learns the real price, the item breaks, someone tells him): **Angry** at the seller, his
  opinion falls, and he may tell others (the seller's fame suffers).
- The player can cheat too, with the same rules and the same risks.

### 8.4 Wages
- Work pays **wages** (A17): each job has a wage in bronze, paid by the master, the lord or the buyers of his work.
- A craftsman's **income** is what he sells; his **cost** is his materials (A17 §5.3). Both use the same prices, so
  a bad harvest can make a baker poor and a farmer rich.
- **Balance:** wages and costs must be set so a normal family must work about 6–8 hours a day (A17 Q9, decided).

## 9. Rules or AI?
| Part | How |
|---|---|
| The true price (§4) | Rules, once a day |
| Price notes and fading (§5) | Rules (the memory storage) |
| The mood effect (§6) | Rules: the bite, the levels, the emotion table |
| A deal and haggling (§7) | Rules for rule-run characters; dialogue options by chance for the player and AI-played characters |
| Unusual choices (steal when bread is too dear, start a riot, cheat a stranger, a big deal) | Rules give the chance; an **AI-played** character may choose by AI, as for any unusual choice (AI_CHARACTERS.md) |

**No AI call is needed for daily trade.**

## 10. Cost and performance
- **Prices:** about 20–25 sellers × 10–20 item types = a few hundred numbers, updated once a game day (about every
  12 real minutes). Nothing.
- **Price notes:** about 10–30 notes per character (his food, his materials, his tools, a few wishes). For 100
  townspeople, about 3,000 small records. They live in the memory storage and fade in the same night check
  (A05, MEMORIES.md decision 12).
- **Deals:** a few comparisons and one roll each.

## 11. Recommendation (proposal)
1. Accept **two prices**: the true price in the world, and the known price in each character's memory (§3).
2. Accept the **price note** (the owner's idea) as an ordinary memory, one per item per seller, which fades (§5).
3. Accept the **bite** rule for the mood effect, with Angry / Afraid / Joyful by who is to blame (§6).
4. Accept the **`trade` deal by rules**, with one haggling roll (§7).
5. When this report is Final, move the agreed parts into **ITEMS.md** (§4.1, §6, §7.3, §9) and **MEMORIES.md**
   (price notes as knowledge). Also: **the provincial capital** is a new place for STORY.md / MAP.md (its name is not chosen; "Weldly" is only
   an example),
   and the **administrative officer** and **guild master** are new jobs for A10.

## 12. Questions for the owner
1. **Two prices** (true and known, §3): accept? **Decided 2026-12-13: yes** (owner).
2. **How prices move** (§4.2): the announced price × supply, demand, local story, distance, the seller's traits; at
   most 25% a day except big events?
   **Partly decided 2026-12-13:** no fixed base value; an **initial value per chapter**; the reference price is
   **announced** by an officer or a guild; in Chapter 1, by the guilds of **Weldly** (§4.1). Still open: 2a.
2a. **The announcement** (§4.1): every 7 days plus after big events? It reaches the town as news on market day?
   In Chapter 1 it changes only by the story (Weldly is not simulated)?
   **Decided 2026-12-13:** the market opens every **7 days** at the start; the interval is dynamic: the **mayor**
   changes it (Chapter 1), the **officer and the guilds** in later chapters (several markets, one per kind of
   trade); big events can make them change it; the announcement reaches the town as **news on market day**; in
   Chapter 1 it changes **only by the story** (owner, §4.3). Still open: 2b.
2b. **Market interval details** (§4.3): sellers and households stock for one interval; a shorter interval brings
   news sooner; a closed market in the siege; a change that hurts people makes them Angry at the mayor?
   **Decided 2026-12-14:** yes, except households: they buy daily goods from the producer on any day, so they do
   not stock for one interval (owner, §4.3). And a seller's stock is **his own choice**, not a rule (owner).
3. **The price note** (§5): one per item per seller, the newest replaces the old; only for things he buys often or
   wants; the last announced price when he has no note?
   **Partly decided 2026-12-13:** not everyone knows the initial value; only related people do (§5.4). Still open: 3a.
3a. **Who knows a price at the start** (§5.4): starting notes only for his job, his daily life, his land or office;
   "related" read from each item's list of jobs and places; Appraising gives a rough guess (±30%); reading the posted
   announcement needs the skill of reading (most commoners cannot)?
4. **The bite** (§6.1): the change × the item's share of his costs, plus his money situation. The levels?
5. **Which emotion** (§6.2): Angry if he blames the seller, Afraid if nobody is to blame, Joyful when a price falls?
6. **Traits** (§6.3): Greedy and Thrifty ×1.5, Improvident less worry, Paranoid blames more?
7. **The market panic** (§6.4): should rumours, fear and hoarding be able to raise prices by themselves? (Strong for
   Chapter 1, but it could also run away; we may need a limit.)
8. **The deal** (§7.2): tolerance 10% (Greedy / Thrifty 5%, Improvident / Generous 20%)? One haggling roll?
9. **Credit, debt and cheating** (§8.2, §8.3): in the Chapter 1 demo, or later?
10. **Coins** (ITEMS.md §3.8): prices stored in bronze; 1 gold = 10 silver = 100 bronze?

## 13. The owner's decision
**Decided so far (the report stays a Draft until the rest is decided):**
- **2026-12-13:** **no fixed base value.** Every chapter has an **initial value** for each item. The dynamic reference
  price is calculated and announced by an **administrative officer** (a job) or a **guild** for each kind of trade.
  **Chapter 1** (a small town) has neither; it uses the price **announced in Weldly, the capital of the province**:
  *"Based on the price announced by the cotton guild of Weldly, the capital of our province, 1 pound of cotton is …"*
  (owner). **"Weldly" is only an example name, not a formal name** (owner, 2026-12-13). When Final, ITEMS.md §4.1 ("base value") must change to match.
- **2026-12-13:** **two prices** (Q1): the **true price** in the world (each seller's price list) and the
  **known price** in each character's memory, as proposed in §3 (owner: "your proposal is good, use them").
- **2026-12-13:** **not everyone knows the initial value of everything** (part of Q3). A soldier does not know the
  initial value of a kilogram of cotton; he learns it from others: asked, read, seen, heard, traded. Only the
  **tailor**, the **cotton grower** (or the **landlord** of the cotton field), the related **guild**, the
  **administrative office**, or other related people know the initial value (owner). Written into §4.1 and §5.4.
- **2026-12-13:** **market day and its interval** (Q2a). The market opens every **7 days** at the start of Chapter 1.
  The interval is **dynamic**: the **town mayor** can change it, and big events can make him do it. It affects
  everybody's life: with a shorter interval, shop owners prepare their goods for a shorter period. In later chapters
  a big city (the provincial capital) has **several markets** by kind of trade (cotton market, horse and cow market,
  …); the **administrative officer** and **every guild** decide their intervals. The announced price reaches the town
  as **news on market day**; in Chapter 1 it changes **only by the story** (Weldly is not simulated) (owner).
  Written into §4.1 and §4.3.
- **2026-12-14:** **market interval details** (Q2b). The proposals in §4.3 are accepted (who changes it, why, news and outside goods come sooner with a shorter interval, a closed market cuts the town
  off, Angry at the mayor, shops sell every day), **except** one: **households do not need to stock for one
  interval**; they can buy from the **producer** on any day (bread from the baker, coal from the collier) (owner).
- **2026-12-14:** **how much a seller stocks is not a rule**: it is his own business choice. He may buy for 3 days of
  selling and rest for the other 3 days (owner). §4.3 now gives only a default choice for rule-run sellers (proposal).
- **2026-12-14:** **stocking well is a skill**: *"buy enough to sell until the next market day, when we can buy
  again"* is a **common strategy skill**; people who have done some trading have a chance to learn it (owner). This
  started the **skill system**, in a new report: [A19](A19-skill-system.md).

## 14. Changes made to the plan documents
*(None yet: this report is a Draft.)*
