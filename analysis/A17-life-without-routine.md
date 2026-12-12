# A17 — Daily life without a routine: do people still go to work?

> **Status:** Draft
> **Date:** 2026-12-13
> **Asked by the owner:** "My idea system is, character go to work, to eat, to rest, to sleep, to have a little fun
> in daily life, is driven from intent, not a default setting. If we remove the daily routine, and also the work
> behavior, are those characters would still go to work like a daily life? Please simulate for me."
> **Related:** [A12](A12-desire-and-daily-needs.md) (§3.5.3 work intents, §4 daily needs, §4.4 habits),
> [A13](A13-stress-system.md) (Stress), [A16](A16-satisfaction-60-days.md) (the 60-day Satisfaction test)
> **Charts:** [A17-life-without-routine.html](A17-life-without-routine.html), a page with the town's day by hour and
> a 30-day activity strip for each of the 50 characters. Download it and open it in a browser; GitHub shows only its
> source.

## 1. The question
If there is **no daily timetable** (no "work 8 to 18", no "eat at noon", no "sleep at 22") and **no fixed work
behaviour**, do the characters still live a normal daily life? Do they go to work every day, eat, sleep at night and
have a little fun, **only because of their needs and their intents**?

**Short answer: yes, for everyone who has a work intent.** They start work at dawn nearly every day, work about
7 hours, and come home. People **without** a work intent do **not** go to work as a daily life: they work only when
money runs low (about 1.5 hours a day) and spend the rest of the day resting. Details and the design gaps the test
found are below.

## 2. How it was tested
A throwaway script (not game code) simulated **100 towns of 50 people**, **hour by hour**, for **30 game days**.
Tables are the **average of the 100 towns**. The chart page shows **one town** (close to the average). The data is
**simulated**, not taken from the game.

### 2.1 What was removed
- **No timetable at all.** Nobody has a set time to work, eat or sleep.
- **No "work behaviour".** Work is not a default action. A character works only if something pulls him to work.

### 2.2 What is left: three things decide each hour
Each game hour, every character gives a **score** (a "pull") to each action he can do now, and does the strongest
one. A small random part is added to every score (the chance to skip, A12 §4.3), so days are not all the same.

| Action | What pulls to it (score) | Allowed when |
|---|---|---|
| `sleep` | Tiredness level 0/1/2/3 → 0 / 2 / 6 / 100; **+4 at night** if Tiredness is 10 or more | Any time. He sleeps on until rested; at night he stays asleep unless hungry or thirsty |
| `eat` | Hunger level → 0 / 3 / 6 / 100 | He has food at home, or money for an inn meal (0.2 silver) |
| `shop` (buy food) | 4, +5 if no food and hungry | Market open 7:00–18:00, food at home 1 or less |
| `work` | **A work intent: 5 × its strength**, while under 8 hours today. **Money worry**: +4 if money and food last under 2 days, +4 more under 1 day. Greedy +1.5. Lazy ×0.6, Diligent ×1.3 | **Daylight 5:00–21:00** (the watchman can work at night); 10 hours a day at most |
| `fun` | Boredom level → 0 / 2.5 / 5 / 7 | Any time; the tavern (16:00–24:00, 0.1 silver) gives more fun |
| `plan` (steps for a non-work intent) | 3 × strength (Ambitious ×1.5), up to 2 hours a day | Daylight |
| `rest` | 1 (always there) | Any time |

**Needs per hour** (A12 §4, proposals): Hunger +3, Thirst +4 (a quick drink from the well goes with any action),
Boredom +1 (work +0.5 more, rest +1 more). **Tiredness**: awake +2, work +2 more (hard jobs +4 more), shop and plan
+1 more, rest −1 in total, sleep −12 (A12 §4.5).

**Who has a work intent:** the A12 §3.5.3 rule (decided), the same as in A16: the hidden work habit (Normal 80%,
Content 85%, Diligent 95%, Lazy 50%, Ambitious and Greedy 0%), a new work intent by a daily chance (40%; Diligent
60%, Lazy 25%). A day with 6+ work hours is a work day for Satisfaction (A16 rules); 3–5 hours count half.
Satisfaction, other intents and Stress work as in A16 version A.

**The world gives only limits:** daylight 5:00–21:00, the market 7:00–18:00, the tavern 16:00–24:00, prices.

## 3. Results

### 3.1 Three groups (average of 100 towns)

| | **Work habit** | **No work habit** | **Ambitious / Greedy** | Everyone |
|---|---|---|---|---|
| People (of 50) | 34.0 | 8.8 | 7.3 | 50 |
| **Work hours a day** | **7.0** | 1.6 | 3.3 | 5.5 |
| **Full work days (6+ hours) of 30** | **26.1** | 0.0 | 8.2 | 18.9 |
| Days with no work at all | 3.9 | 6.0 | 4.0 | 4.3 |
| **Work starts at** | **5:05 ± 0:14** (dawn) | 8:33 ± 3:25 | 8:05 ± 2:43 | 6:07 |
| Sleep hours a day | 7.9 | 6.0 | 7.0 | 7.4 |
| Sleep that is at night (21:00–5:00) | 73% | 92% | 87% | 78% |
| Meals a day | 1.4 | 1.7 | 1.5 | 1.5 |
| Fun hours a day | 2.3 | 3.4 | 2.9 | 2.6 |
| Rest (idle) hours a day | 5.1 | 9.4 | 7.3 | 6.2 |
| Plan hours a day | 0 | 1.4 | 1.5 | 0.5 |
| Hours very hungry (65+) | 0.0 | 0 | 0 | 0.0 |
| Money on day 30 (start 1.5–4 silver) | **25.3** | **0.4** | 9.0 | 18.6 |
| Average Satisfaction | 45 | 32 | 20 | 39 |
| Highest Stress | 14 | 18 | 35 | 18 |

### 3.2 The town by hour (how many of 50 do each thing)

| Hour | Sleep | Work | Eat | Shop | Fun | Plan | Rest |
|---|---|---|---|---|---|---|---|
| 2:00 | 37 | 0 | 1 | 0 | 2 | 0 | 10 |
| **5:00** (dawn) | 0 | **31** | 5 | 0 | 2 | 7 | 5 |
| 10:00 | 1 | **28** | 4 | 1 | 5 | 1 | 10 |
| **13:00** | 2 | 18 | **9** | 1 | 9 | 0 | 12 |
| 15:00 | 7 | 5 | 5 | 2 | 13 | 0 | 18 |
| **17:00** | **16** | 3 | 2 | 1 | 8 | 0 | 21 |
| 20:00 | 13 | 2 | 4 | 0 | 6 | 0 | **26** |
| 22:00 | 34 | 0 | 2 | 0 | 2 | 0 | 12 |

The chart page shows all 24 hours for each action.

### 3.3 Example days from the town
`s` sleep, `w` work, `e` eat, `f` shop, `S` fun, `P` plan, `r` rest. One letter = one hour, from 0:00 to 23:00.

| Who | Day 1 | Day 2 |
|---|---|---|
| **Maud**, innkeeper's help, 46, work habit | `ssssswwwwewSwwwrSsssrrrr` | `rerSrwwwwSwwwwSesssrerrS` |
| **Garrick**, miller, 38, Content, work habit | `rrssswwwwwwwwSefSsssssss` | `ssssswwwwwwwwessssSsrrrr` |
| **Godric**, chandler, 22, Greedy, no habit | `sssssPPwwwwewwwrSrwsssss` | `ssssswrPePwrwSwwwwSwssss` |
| **Brann**, farmer, 30, no habit | `rrrrrPPerSrrrSrrsrrSrres` | `sssssPPrrrSrrrrSerrrSrrr` |
| **Hedda**, baker, 19, no habit | `rrerrPPrsrrrrrrrrerrrrSr` | `rrrssPPrefSrrrrSrrrSrrer` |

Maud and Garrick look like ordinary workers. Godric (Greedy) works most of the day because he wants money. Brann and
Hedda rest most of the day, work almost never, and are often **awake at 2:00 in the morning**.

## 4. What this shows

1. **Yes: a work intent alone makes a daily working life.** With no timetable, the 34 people with a work intent
   worked on 26 of 30 days, about 7 hours a day. Nobody told them when; the work pull was simply the strongest pull
   in the morning. **The owner's idea works** for them.
2. **Without a work intent there is no working life.** The 9 people without the habit (and the Ambitious) work only
   when money is about to run out: 1.6 hours a day, living hand to mouth (0.4 silver on day 30). A blacksmith without
   a work intent is a man who sits at home. Under today's rule (A12 §3.5.3) **about 1 in 6 ordinary people** has no
   work intent, so this would be visible in every town.
3. **Everyone starts at the same minute.** All workers begin at **5:00**, the first hour of daylight, because nothing
   else pulls in the morning. Real people start at different times. The world limit (daylight) acts like a hidden
   timetable.
4. **No breakfast, few meals.** People eat about 1.5 times a day, mostly at 13:00. Hunger grows too slowly (+3 an
   hour) for a morning meal to win against work.
5. **Afternoon and evening naps.** Hard work makes people tired, so 16 of 50 are asleep at 17:00. Some workers go to
   bed at 17:00 and wake at 2:00 (Garrick). Only 73% of workers' sleep is at night.
6. **Night is not for sleeping unless you are tired.** People who did little all day are not tired, so they sit
   awake at night (`rest`). Nothing in the rules says "it is dark, go to bed".
   *Side test:* when darkness alone pulls to sleep (+4 at night at any Tiredness), the no-habit people sleep 8.5 hours
   (94% at night), but workers sleep **10.2 hours**, which is too much. The sleep rule needs tuning, not just a switch.
7. **Long, empty evenings.** From 15:00 to 21:00 the most common action is `rest` (up to 26 of 50 at 20:00).
   The test had only eat, fun and rest for the evening; the real game will have talk, family, courting, drinking with
   friends (ACTIONS.md), which should fill it.
8. **Money piles up.** Workers end with about 25 silver after 30 days; there is nothing to spend it on except food
   and the tavern. The economy (ITEMS.md) needs things to buy, or wages that fit the prices.
9. **No rest days.** Days off come only from the gap between two work intents (about 4 days in 30), at random. There
   is no "day of rest" unless the world or a need makes one.
10. **Nobody went hungry, and nobody was forced** by a level-3 need. The needs never became an emergency, so a calm
    life worked with no routine at all.
11. **Satisfaction and Stress** came out close to A16 version A (workers 45, Ambitious 20 with the highest Stress).
    Removing the routine does not change the A16 findings.

## 5. Recommendation (proposal)
The owner's idea, **daily life from needs and intents, not from a timetable**, works. To make it look like a real
town, the test points to a few small rules, all still driven by needs and intents:

1. **Tie the work intent to having a job** (the work-habit option 2 from the earlier talk). Everyone with a steady job
   has a lasting work intent "keep my job / earn my living". The hidden habit and the traits change only its
   **strength** (Lazy weaker, Diligent stronger), not whether it exists. Then the no-work group becomes rare and has a
   reason (no job, just lost his job, a rich man). Without this, about 1 in 6 people never works.
2. **Each person's own wake time.** Give every character a small **personal start offset** (rolled once, 0 to 3 hours
   after dawn, by job: baker early, clerk late), so not everyone starts at 5:00. This is a trait of the person, not a
   timetable.
3. **A "morning hunger" and faster hunger.** Hunger +4 an hour, and on waking Hunger +20 (he has not eaten all night),
   so most people eat before work and again at midday: 2–3 meals a day.
4. **A night pull to sleep that grows with the hour.** Darkness +2 at 21:00, +4 at 22:00, +6 after 23:00, and less
   sleep loss per hour after 7 hours of sleep. Tune it so workers sleep about 8 hours and lazy people about 9.
5. **Evening actions.** The evening needs talk, family and friends (ACTIONS.md), which the real game will have.
6. **Money sinks.** Rent, tools, clothes, gifts and taxes (ITEMS.md), so savings do not pile up.
7. **Rest days from the world, not from a timetable.** For example a holy day every 7 days: the work pull is ×0.2 and
   the church and the tavern pull more. This is a **world limit**, like daylight.

## 5.1 Why people without a work intent work so little (owner's question, 2026-12-13)
**The owner asked:** people with no work habit still go to work, but far fewer hours. Why?

**Answer:** they have only one reason to work, **money for food**, and that reason switches off early.

| | With a work intent | Without one |
|---|---|---|
| What pulls him to work | The intent: 5 × strength (about 2.5–4) every daylight hour | Only money worry: +4 under 2 days of food money, +4 more under 1 day |
| When the pull stops | After 8 work hours that day | As soon as he has 2 days of food money |
| What work gives him | Money and Satisfaction | Money only |

A trace of every awake hour (20 towns) showed that no-habit people **never worked with 2 or more days of food money**.
Nearly all their work (8,294 of 8,300 hours) came when they had 1–2 days left. They almost never got below 1 day.
The sums fit: they eat 1.66 meals a day × 0.2 silver = **0.33 silver a day**; they earn 0.16 silver an hour ×
1.6 hours = 0.26 a day, slowly using up their starting money. In the long run they would settle at about
**2 hours a day: exactly what their food costs**.

**This is the model of a beggar or a day labourer**, a man who lives day by day. It is realistic for such people, but
not for normal people.

## 5.2 The owner's idea: a safety margin, and two traits (2026-12-13)
**The owner's idea:**
1. **Normal people think about 5 days of their necessary needs**: food, money, and the **tools and materials**
   they need to earn money. Below that, they feel the pull to work.
2. A trait **"Save for a rainy day"** makes the margin **bigger**.
3. The trait **Improvident** is the opposite: a smaller margin. This **keeps the beggar and the day-by-day man** as
   a type of person in the world, chosen by a trait, not by accident.

**Numbers (proposal):**

| Who | Margin: the work pull starts when his necessities last under … | +8 (strong worry) under … |
|---|---|---|
| **Improvident** | 1 day | ½ day |
| **Normal** (the owner's rule) | **5 days** | 1 day |
| **Save for a rainy day** (name: **Thrifty**? proposal) | 10 days | 3 days |

- **Necessities** = food for himself (and later his family), plus the **tools and materials his job uses up** (a
  smith's iron and charcoal, a baker's flour and firewood; ITEMS.md, A10), plus later rent and taxes. "Days" = his
  money and stock ÷ what these cost him a day.
- **Trait chances (proposal):** Thrifty 10%, Improvident 10%; they cannot be together. Improvident may come more often
  with Lazy and with Gluttonous / Lustful spenders; Thrifty more often with Greedy and Diligent. Old people a little
  more Thrifty (proposal).
- These are **perception-free money rules**: rule-run characters need no AI for them.

**Test: the margin alone** (no-habit people, 30 towns, only food counted):

| Margin | Work hours a day | Money on day 30 |
|---|---|---|
| 1 day (Improvident) | 1.5 | 0.1 |
| 2 days (today's test) | 1.6 | 0.4 |
| 5 days (Normal) | 2.4 | 1.4 |
| 10 days (Thrifty) | 2.7 | 3.4 |

**What this shows:** a bigger margin makes a person **keep a reserve** (Thrifty saves about 8 times as much as
Improvident), and he works more **while he builds it**. But once the reserve is full, he again works only to replace
what he spends. So:
- **The margin decides how much he keeps in hand** (the beggar has nothing; the Thrifty man has savings for bad
  times, such as an illness or the war of Chapter 1).
- **The cost of living decides how many hours he works.** With food only (0.33 silver a day) that is about 2 hours.
  This is why the owner's point 1 matters: once **tools, materials, family, rent and taxes** are counted, a normal
  craftsman's daily costs are much higher, and money alone pulls him to work much longer. ITEMS.md (the economy) must
  set wages and costs so that a working day of about 6–8 hours is what a normal family needs.
- A work intent (A12 §3.5.3) still adds work **for its own sake** and the Satisfaction from it. Money and intents work
  together: a man with no work intent but high costs works for need; a man with a work intent works even when he has
  money.

## 5.3 Calculated only by rules, no AI (owner's question, 2026-12-13)
**The owner asked:** can the cost of living and the safety margin be calculated by rules only, without AI?

**Yes.** It is plain arithmetic on numbers the game already keeps. No AI call is needed, for rule-run characters or
for AI-played ones (proposal).

**Step 1. Daily cost** (worked out once, and again only when his job, family, home or prices change):

| Part | How it is counted (proposal) | Example: a smith with a wife and one child |
|---|---|---|
| Food | meals a day × people he feeds × meal price | 2 × 3 × 0.2 = 1.2 |
| Job materials | what his job uses up on a normal work day × price (A10, ITEMS.md) | iron and charcoal: 0.5 |
| Tools | tool price ÷ how many days a tool lasts | a hammer 3 silver ÷ 60 days = 0.05 |
| Home | rent a day (0 if he owns his house) | 0.1 |
| Taxes | the lord's tax ÷ days between tax days | 0.1 |
| **Daily cost** | the sum | **about 2 silver** |

*(The prices are examples only; ITEMS.md will set the real ones.)*

**Step 2. Days he can live** = (money + the value of his food and materials in stock) ÷ daily cost.

**Step 3. The work pull** each hour:
- days < his margin (Improvident 1, Normal 5, Thrifty 10) → **+4**;
- days < the strong-worry line (½ / 1 / 3 days) → **+4 more**;
- plus the work intent, if he has one (A12 §3.5.3).

**Why no AI is needed:**
- Every number is already stored: money, stock, job, family, prices.
- Step 1 runs rarely; steps 2 and 3 are one division and two comparisons per hour. For 50 or even 500 characters
  this is tiny work for a computer (§6).
- The result is a **number that feeds the hourly scores** (§2.2), like hunger or tiredness. It needs no words and
  no judgement.
- **AI is used only for unusual choices** (A12 §3.7.1, AI_CHARACTERS.md): for example an AI-played character who
  decides to steal, beg or borrow when the money runs out. The money worry itself is always a rule.

**A small check for later (proposal):** a man knows his own money exactly, but prices are **perception**, his belief
(MEMORIES.md). If bread prices rise in the war and he has not heard, he thinks he has more days than he has. This is
still a rule (he uses the price he remembers), and it gives free stories.
**Designed in [A18](A18-trade-and-prices.md)** (2026-12-13): the true price and the known price (a price note
in memory), and the mood effect when he learns a change.

## 6. Cost and performance
Hour-by-hour scoring is a few numbers per character per game hour. With 10 game minutes = 5 real seconds, one game
hour is 30 real seconds; 50 characters × 7 actions is tiny work for a computer, even for a few hundred people.
**No AI calls** are needed for daily life.

## 7. Questions for the owner
1. **The principle:** daily life comes only from needs, intents and world limits (daylight, opening hours), with
   **no timetable**. Accept it, and drop the "habits as a timetable" idea of A12 §4.4?
2. **Who has a work intent?** Keep today's rule (a hidden habit, so about 1 in 6 people never works), or tie it to
   having a job (proposal 1)?
3. **Wake times:** a personal start offset (proposal 2)?
4. **Meals:** faster hunger and a morning hunger (proposal 3)?
5. **Sleep at night:** a night pull that grows with the hour (proposal 4)?
6. **Rest days:** a holy day as a world limit (proposal 7), or no rest days at all?
7. **Money:** note for ITEMS.md that wages and prices must be balanced (proposal 6)?
8. ~~The safety margin (§5.2)~~ **Decided 2026-12-13: yes** (Improvident 1 day / Normal 5 / Thrifty 10; 10% each;
   the name **Thrifty**).
9. ~~Cost of living (§5.2)~~ **Decided 2026-12-13: yes**, calculated **only by rules, no AI** (§5.3).

## 8. The owner's decision
**Decided so far (the report stays a Draft until the rest is decided):**
- **2026-12-13:** people without a work intent work only for money; this is the right model for a beggar or a
  day-by-day man, **not** for normal people (owner).
- **2026-12-13:** **a safety margin**: normal people think about **5 days** of their necessary needs (food,
  money, tools and materials to earn money). A trait like **"Save for a rainy day"** makes it bigger; the trait
  **Improvident** makes it smaller, to keep the beggar and the day-by-day type (owner).
- **2026-12-13 (Q8):** margins **Improvident 1 day, Normal 5 days, Thrifty 10 days**; trait chances **10% each**, never
  together; the saving trait is named **Thrifty** (owner accepted the proposal).
- **2026-12-13 (Q9):** tools, materials, family, rent and taxes count as **daily necessities**; ITEMS.md must balance
  wages and costs so that a normal person must work about 6–8 hours a day. The owner asked that this is calculated
  **only by rules, without AI**: yes (§5.3).

## 9. Changes made to the plan documents
*(None yet: this report is a Draft.)*
