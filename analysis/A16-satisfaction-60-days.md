# A16 — Satisfaction of 50 rule-run characters over 60 days, with and without a resting value

> **Status:** Draft
> **Date:** 2026-12-13
> **Asked by the owner:** "Let's continue to the A12 Q3, I want more detail, about by the current rule, how
> satisfaction change of 50 non AI played character in 60 days. I want a fully analyse report, and have charts and
> tables for each character for the change of satisfaction during 60 days. ... And fully summary like how many
> intents they have made, how many would be done, and failed."
> Then (2026-12-13): "I want you to do that report again, but this time, we don't use resting rule." (Version B, §5.)
> **Related:** [A12](A12-desire-and-daily-needs.md) (Satisfaction, intents, life goals; question 3), [A13](A13-stress-system.md)
> (Stress)
> **Charts:** [A16-satisfaction-60-days.html](A16-satisfaction-60-days.html), a page with a chart for each of the 50
> characters and a switch between **version A** (with a resting value) and **version B** (without). Download it and
> open it in a browser; GitHub shows only its source.

## 1. The question
With the **current rules** of A12 and A13, how does Satisfaction change for 50 rule-run (non-AI) characters over
**60 game days** (about two chapters)? How many intents do they make, achieve and fail?

## 2. How it was tested
A throwaway script (not game code) simulated **200 towns of 50 people** for 60 game days. The tables below are the
**average of the 200 towns**. The charts show **one town** (chosen because its totals are close to the average).
The data is **simulated**, not taken from the game.

**The rules used** (A12 and A13 as they are today; some numbers there are still proposals):
- **Start:** Satisfaction 50, Stress about 10. Ages and traits by A12 §3.9.5 (accepted); Lazy 10%, Diligent 10%,
  Greedy 5%.
- **Fading, R2 (decided):** −3 a day × traits (Content ×0.5, Lazy ×0.6, Diligent ×1.2, Greedy ×1.3, Ambitious ×1.5),
  down to the resting value (Normal 30, Content 40, Lazy 35, Greedy 25, Ambitious 20). **No recovery**: below the
  resting value, Satisfaction does not come back by itself.
- **Work intents (decided, A12 §3.5.3):** habit chance Normal 80%, Content 85%, Diligent 95%, Lazy 50%, Ambitious and
  Greedy 0%. A good work day = +4 × strength (Lazy ×0.6, Diligent ×1.3); 6 work days a week; 75% of them good. The
  next one starts by a daily chance (40%; Diligent 60%, Lazy 25%). Work intents are Easy (60%) or Normal (40%).
- **Other intents (A12 §3.7, §3.7.1):** only below 40 with no intent; a chance of +10% a day (Lazy 5%, Diligent
  15%), doubled with a life goal. Difficulty by the trait table of §3.7.1. Success: Easy 85%, Normal 65%, Hard 35%,
  Very hard 12%. Steps +1 to +3 × strength on half the days.
- **Gains and losses:** achieved = +40 × strength × difficulty (Easy ×0.7 … Very hard ×2); sometimes a life-goal
  milestone +10 to +20. Failed = −20 to −40. A setback (15% of intents) −5 to −20. Small plan failures 5% a day (7.5%
  Frustrated, 10% Desperate), −2 to −10.
- **Life goals:** Ambitious 80%, others 5% (A12 §3.9.2).
- **Stress (A13):** Frustrated +2 a day, Desperate +4; a work day +0.5 (Diligent ×0.5, Lazy ×1.5); sleep −1, fading
  −0.5. Strained (40+) and Stressed (60+): fewer good work days (65%, 50%); Breaking (80+): 35%, and a 30% chance a
  day to miss work.
- **Version B** (§5) changes only one rule: no resting value (fading towards 0).
- **Not included** (not decided): the fun bonus, recovery (only in the comparison, §3.6), the new-intent bonus, daily
  needs, turning points, war and other events.

## 3. Version A, the current rules: results (average of 200 towns)

### 3.1 Key figures
| | |
|---|---|
| **People pursuing an intent on a typical day** (days 11–60) | **40 of 50** (80%) |
| **Intents made in 60 days** | **326** (6.5 a person) |
| **Achieved** | **199 (61%)** |
| **Failed** | **86 (26%)** |
| Still running on day 60 | 41 (13%) |
| **People reaching Breaking stress** (80+) by day 60 | **5.6** |
| People Desperate on day 60 | 7.7 |

### 3.2 Intents by kind
| Kind | Made | Achieved | Failed | Still running | Achieved % | Failed % |
|---|---|---|---|---|---|---|
| Work intents | 235.2 | 156.0 | 50.5 | 28.8 | 66% | 21% |
| Other intents (aims, life-goal steps) | 91.0 | 43.2 | 35.8 | 12.0 | 47% | 39% |
| **All intents** | **326.2** | **199.2** | **86.3** | **40.8** | **61%** | **26%** |

### 3.3 By trait group (per person)
| Group | People (of 50) | Intents made | Achieved | Failed | Average Satisfaction | Day 60 | Days below 25 | Reached Breaking |
|---|---|---|---|---|---|---|---|---|
| Normal | 29.7 | 6.7 | 4.3 | 1.5 | 37.8 | 36.7 | 11.3 | 4% |
| Content | 5.3 | 6.1 | 4.1 | 1.3 | **62.1** | **68.8** | 3.1 | 1% |
| Lazy | 3.5 | 5.1 | 3.3 | 1.1 | 40.6 | 39.1 | 10.1 | 6% |
| Diligent | 3.9 | 7.5 | 4.9 | 1.7 | 41.7 | 42.2 | 8.2 | 1% |
| **Ambitious** | 5.7 | 6.4 | 2.3 | **3.4** | **17.8** | **14.1** | **44.1** | **63%** |
| Greedy | 1.9 | 5.5 | 2.9 | 1.8 | 21.9 | 19.2 | 27.2 | 25% |

### 3.4 By work habit (per person)
| Group | People (of 50) | Intents made | Achieved | Failed | Average Satisfaction | Day 60 | Days below 25 | Reached Breaking |
|---|---|---|---|---|---|---|---|---|
| Ordinary, **work habit** | 33.8 | 7.1 | 4.7 | 1.5 | 44.3 | 45.2 | 8.0 | **1%** |
| Ordinary, **no work habit** | 8.6 | 4.5 | 2.5 | 1.3 | 30.0 | 26.2 | 17.4 | **13%** |
| Ambitious / Greedy | 7.7 | 6.2 | 2.4 | 3.0 | 18.9 | 15.4 | 39.8 | **53%** |

### 3.5 Bands on day 30 and day 60
| Band | Day 30 | Day 60 |
|---|---|---|
| Fulfilled (80+) | 2.7 | 3.7 |
| Satisfied (50–79) | 10.1 | 9.0 |
| Restless (25–49) | 24.0 | 23.4 |
| Frustrated (10–24) | 6.1 | 6.1 |
| Desperate (0–9) | 7.1 | 7.7 |

After the first 10 days the town is **steady**: the band counts barely change between day 30 and day 60, and the
average Satisfaction stays at about **37**.

### 3.6 Comparisons (not the current rules)
Same 200 towns, with one change at a time:

| Measure | Current rules | + recovery (+1 a day back up) | Ambitious resting value 25 | Both |
|---|---|---|---|---|
| People reaching Breaking | 5.6 | 2.8 | 4.9 | 1.9 |
| Breaking: Ambitious | 63% | 42% | 47% | 25% |
| Breaking: everyone else | 4.5% | 1.2% | 5.0% | 1.3% |
| Desperate on day 60 | 7.7 | 4.4 | — | — |

## 4. Version A: one town, character by character
The [chart page](A16-satisfaction-60-days.html) has a line chart for each person (Satisfaction, Stress, the resting
value, and the days when intents were achieved or failed), with filters by trait. This town: 332 intents made, 209
achieved, 86 failed, 37 running on day 60. Five people reached Breaking: **Hedda, Tobin, Corin** (Ambitious),
**Maud** and **Godric** (ordinary, no work habit).

| Name | Age | Job | Traits | Resting value | Work habit | Life goal | Made | Achieved | Failed | Running | Average | Lowest | Day 60 | Highest Stress | Days below 25 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hedda | 22 | baker | Ambitious | 20 | no | Dream | 6 | 2 | 3 | 1 | 15.3 | 0.0 | 33.6 | 100.0 | 46 |
| Osric | 44 | smith | Ambitious | 20 | no | — | 6 | 3 | 3 | 0 | 25.5 | 0.0 | 0.0 | 37.1 | 38 |
| Brann | 49 | farmer | — | 30 | yes | — | 5 | 3 | 1 | 1 | 35.3 | 27.7 | 41.4 | 10.4 | 0 |
| Mira | 49 | watchman | — | 30 | yes | — | 5 | 5 | 0 | 0 | 42.6 | 21.5 | 80.1 | 13.1 | 3 |
| Tobin | 22 | weaver | Ambitious | 20 | no | Dream | 8 | 2 | 5 | 1 | 18.4 | 0.0 | 0.0 | 96.1 | 41 |
| Elsbet | 34 | carpenter | Content | 40 | yes | — | 7 | 6 | 0 | 1 | 86.4 | 50.6 | 97.0 | 12.5 | 0 |
| Garrick | 42 | miller | Content | 40 | yes | Better self | 6 | 5 | 0 | 1 | 87.7 | 47.8 | 93.0 | 6.5 | 0 |
| Wenna | 55 | tanner | — | 30 | yes | — | 6 | 4 | 1 | 1 | 35.4 | 11.8 | 11.8 | 9.1 | 6 |
| Corin | 26 | brewer | Ambitious | 20 | no | — | 8 | 1 | 6 | 1 | 9.0 | 0.0 | 3.7 | 100.0 | 50 |
| Alda | 27 | soldier | — | 30 | yes | — | 5 | 4 | 1 | 0 | 37.3 | 7.4 | 63.9 | 16.9 | 2 |
| Haldor | 41 | fisher | — | 30 | yes | — | 7 | 3 | 3 | 1 | 25.1 | 0.0 | 29.4 | 33.5 | 22 |
| Ysolde | 41 | butcher | — | 30 | yes | — | 6 | 4 | 1 | 1 | 31.2 | 0.0 | 47.8 | 38.0 | 13 |
| Piet | 48 | herder | — | 30 | yes | — | 7 | 6 | 0 | 1 | 59.7 | 30.0 | 69.4 | 10.7 | 0 |
| Maud | 49 | innkeeper's help | — | 30 | no | — | 5 | 2 | 2 | 1 | 18.8 | 0.0 | 3.5 | 83.0 | 42 |
| Rowan | 49 | potter | Content | 40 | yes | — | 5 | 5 | 0 | 0 | 74.0 | 34.0 | 100.0 | 7.5 | 0 |
| Edda | 56 | laundress | Content | 40 | yes | — | 8 | 4 | 3 | 1 | 73.1 | 45.2 | 53.7 | 6.2 | 0 |
| Fenwick | 26 | woodcutter | — | 30 | yes | — | 8 | 5 | 2 | 1 | 47.8 | 18.7 | 30.0 | 9.6 | 6 |
| Ilse | 16 | stable hand | Diligent | 30 | yes | — | 7 | 5 | 1 | 1 | 52.8 | 26.6 | 62.2 | 15.1 | 0 |
| Joran | 37 | chandler | — | 30 | yes | — | 6 | 4 | 1 | 1 | 35.3 | 23.5 | 31.1 | 4.7 | 1 |
| Katrin | 32 | cooper | Diligent | 30 | yes | — | 7 | 5 | 1 | 1 | 38.4 | 14.1 | 55.3 | 15.8 | 5 |
| Lew | 29 | baker | Lazy | 35 | no | Better self | 6 | 3 | 3 | 0 | 31.6 | 0.0 | 32.9 | 26.2 | 15 |
| Mabyn | 44 | smith | — | 30 | yes | — | 5 | 4 | 0 | 1 | 44.0 | 23.6 | 31.6 | 10.9 | 2 |
| Nils | 54 | farmer | Ambitious | 20 | no | Dream | 5 | 4 | 1 | 0 | 31.2 | 10.6 | 44.8 | 20.6 | 32 |
| Odile | 38 | watchman | — | 30 | yes | — | 9 | 5 | 3 | 1 | 38.0 | 20.7 | 35.4 | 17.4 | 4 |
| Perrin | 52 | weaver | Lazy | 35 | yes | — | 6 | 4 | 1 | 1 | 43.4 | 30.4 | 35.0 | 18.7 | 0 |
| Quenna | 40 | carpenter | — | 30 | no | — | 7 | 3 | 3 | 1 | 22.7 | 0.0 | 30.0 | 52.5 | 24 |
| Ralf | 41 | miller | Content | 40 | yes | — | 7 | 5 | 1 | 1 | 76.6 | 49.8 | 70.3 | 13.9 | 0 |
| Sibyl | 57 | tanner | Lazy | 35 | yes | — | 6 | 6 | 0 | 0 | 55.4 | 42.9 | 79.8 | 14.8 | 0 |
| Tam | 62 | brewer | Content | 40 | yes | — | 5 | 3 | 1 | 1 | 59.0 | 36.2 | 67.8 | 18.5 | 0 |
| Ursel | 68 | soldier | Greedy | 25 | no | — | 5 | 4 | 1 | 0 | 24.2 | 5.8 | 41.5 | 36.9 | 27 |
| Vance | 53 | fisher | — | 30 | yes | Better self | 10 | 7 | 2 | 1 | 57.5 | 27.1 | 76.5 | 7.0 | 0 |
| Wyn | 60 | butcher | — | 30 | yes | — | 6 | 4 | 1 | 1 | 40.0 | 11.4 | 12.6 | 8.6 | 10 |
| Aldo | 59 | herder | Diligent | 30 | yes | — | 7 | 4 | 2 | 1 | 37.9 | 13.0 | 28.0 | 9.5 | 8 |
| Berta | 34 | innkeeper's help | — | 30 | no | — | 7 | 3 | 3 | 1 | 20.4 | 0.0 | 5.4 | 56.7 | 27 |
| Cuthred | 69 | potter | Content | 40 | yes | — | 6 | 3 | 2 | 1 | 30.9 | 0.0 | 15.4 | 44.5 | 26 |
| Dagny | 42 | laundress | — | 30 | yes | — | 7 | 7 | 0 | 0 | 46.9 | 29.5 | 80.4 | 5.4 | 0 |
| Emrys | 34 | woodcutter | — | 30 | yes | — | 5 | 4 | 0 | 1 | 42.6 | 28.6 | 30.0 | 14.3 | 0 |
| Frida | 58 | stable hand | — | 30 | yes | — | 8 | 4 | 3 | 1 | 32.7 | 5.8 | 15.3 | 22.5 | 17 |
| Godric | 59 | chandler | — | 30 | no | — | 6 | 2 | 4 | 0 | 18.1 | 0.0 | 0.0 | 90.5 | 32 |
| Hilde | 39 | cooper | — | 30 | yes | — | 8 | 6 | 1 | 1 | 36.3 | 0.0 | 46.4 | 16.5 | 7 |
| Ivo | 26 | baker | — | 30 | yes | — | 7 | 7 | 0 | 0 | 74.8 | 47.4 | 75.1 | 18.3 | 0 |
| Jutta | 41 | smith | — | 30 | yes | — | 5 | 4 | 0 | 1 | 48.1 | 30.0 | 52.0 | 16.6 | 0 |
| Kell | 38 | farmer | — | 30 | yes | — | 8 | 3 | 4 | 1 | 23.4 | 0.0 | 30.0 | 44.0 | 24 |
| Liesl | 40 | watchman | — | 30 | yes | — | 8 | 4 | 3 | 1 | 24.1 | 0.0 | 31.4 | 38.5 | 25 |
| Merrick | 38 | weaver | — | 30 | no | — | 4 | 2 | 2 | 0 | 30.2 | 10.7 | 10.7 | 9.5 | 17 |
| Nell | 51 | carpenter | — | 30 | yes | — | 9 | 6 | 2 | 1 | 35.7 | 20.7 | 34.2 | 13.9 | 3 |
| Oswin | 17 | miller | — | 30 | yes | — | 7 | 4 | 2 | 1 | 33.8 | 3.8 | 6.6 | 35.5 | 19 |
| Petra | 18 | tanner | Lazy, Greedy | 25 | no | — | 4 | 4 | 0 | 0 | 26.6 | 4.7 | 35.2 | 16.8 | 13 |
| Reinhold | 29 | brewer | — | 30 | yes | Dream | 13 | 7 | 5 | 1 | 42.6 | 5.0 | 65.5 | 20.1 | 18 |
| Saskia | 25 | soldier | Diligent | 30 | yes | — | 8 | 5 | 2 | 1 | 39.2 | 16.3 | 32.8 | 4.7 | 5 |

## 5. Version B: no resting value (the owner asked, 2026-12-13)
**The same test, with one change:** Satisfaction fades **towards 0** (option R1) instead of stopping at a resting
value. Everything else is the same as §2. The town in the charts is **the same 50 people** as in version A (in
version B it does a little better than the 200-town average: 18 reach Breaking, against 23.9 on average).

### 5.1 A and B side by side (average of 200 towns)
| Measure | A: with a resting value | **B: no resting value** |
|---|---|---|
| Pursuing an intent on a typical day (days 11–60) | 39.9 | 40.8 |
| Intents made | 326.2 | 330.8 |
| Achieved | 199.2 (61%) | 201.1 (61%) |
| Failed | 86.3 (26%) | 88.0 (27%) |
| Average Satisfaction on day 30 | 37.3 | **24.9** |
| Average Satisfaction on day 60 | 37.4 | **20.0** |
| Desperate on day 60 | 7.7 | **25.6** |
| Frustrated on day 60 | 6.1 | 9.9 |
| **People reaching Breaking stress** | 5.6 | **23.9** |
| Breaking: ordinary, work habit | 1% | **32%** |
| Breaking: ordinary, no work habit | 13% | **70%** |
| Breaking: Ambitious / Greedy | 53% | **92%** |

**Version A is steady** (the average stays at about 37 from day 10 to day 60). **Version B keeps sinking**: about −0.3
a day on average, with no floor; by day 60 **half the town is Desperate**.

### 5.2 Version B: intents by kind
| Kind | Made | Achieved | Failed | Still running | Achieved % | Failed % |
|---|---|---|---|---|---|---|
| Work intents | 231.4 | 153.9 | 49.2 | 28.3 | 67% | 21% |
| Other intents (aims, life-goal steps) | 99.4 | 47.3 | 38.8 | 13.3 | 48% | 39% |
| **All intents** | **330.8** | **201.1** | **88.0** | **41.7** | **61%** | **27%** |

People make **a few more** other intents than in A (99 against 91), because they fall below 40 more often (the
new-aim rule), but the success rate is the same.

### 5.3 Version B: by trait group (per person)
| Group | People (of 50) | Intents made | Achieved | Failed | Average Satisfaction | Day 60 | Days below 25 | Reached Breaking |
|---|---|---|---|---|---|---|---|---|
| Normal | 29.8 | 6.7 | 4.3 | 1.6 | 25.7 | 16.7 | 31.9 | **47%** |
| Content | 5.1 | 6.5 | 4.3 | 1.4 | 55.4 | 59.4 | 10.1 | 9% |
| Lazy | 3.5 | 5.3 | 3.4 | 1.1 | 30.8 | 22.2 | 25.7 | 34% |
| Diligent | 3.9 | 7.6 | 4.9 | 1.7 | 28.4 | 19.3 | 28.9 | 31% |
| Ambitious | 5.7 | 6.6 | 2.3 | 3.5 | 10.8 | 7.2 | 48.0 | **92%** |
| Greedy | 2.0 | 5.7 | 3.1 | 1.9 | 10.7 | 3.9 | 48.8 | **92%** |

### 5.4 Version B: by work habit (per person)
| Group | People (of 50) | Intents made | Achieved | Failed | Average Satisfaction | Day 60 | Days below 25 | Reached Breaking |
|---|---|---|---|---|---|---|---|---|
| Ordinary, work habit | 33.5 | 7.1 | 4.7 | 1.5 | 33.4 | 26.2 | 25.3 | 32% |
| Ordinary, no work habit | 8.8 | 5.1 | 2.8 | 1.5 | 16.8 | 8.4 | 40.6 | 70% |
| Ambitious / Greedy | 7.7 | 6.4 | 2.5 | 3.1 | 10.8 | 6.3 | 48.2 | 92% |

### 5.5 Version B: bands on day 30 and day 60
| Band | Day 30 | Day 60 |
|---|---|---|
| Fulfilled (80+) | 2.4 | 2.7 |
| Satisfied (50–79) | 6.7 | 4.6 |
| Restless (25–49) | 11.4 | 7.2 |
| Frustrated (10–24) | 9.2 | 9.9 |
| Desperate (0–9) | 20.3 | 25.6 |

### 5.6 Version B: the same town, character by character
326 intents made, 214 achieved, 70 failed, 42 running on day 60. **18 people** reached Breaking (in version A: 5),
among them ordinary workers such as **Brann, Alda, Haldor, Frida, Kell and Liesl**. Brann, a calm farmer in version A
(average 35, never below 27), sinks in version B even though his work goes well most days.

| Name | Age | Traits | Work habit | Life goal | Made | Achieved | Failed | Running | Average | Lowest | Day 60 | Highest Stress | Days below 25 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
{tb}

## 6. What this shows
1. **Most people stay busy.** About **40 of 50** pursue an intent on any day, and each makes about **6.5 intents** in
   60 days. Work intents are 72% of all intents. The owner's aim (desire drives people; ordinary people live by their
   work) works.
2. **Ordinary people with a work habit are fine.** Average Satisfaction 44, only **1%** reach Breaking. Their
   Easy and Normal work intents succeed two times in three.
3. **Content people become very happy.** Average 62, many end Fulfilled (Elsbet, Garrick, Rowan: 80–100). Slow
   fading (×0.5), a high resting value (40) and easy wins add up. This may be right ("happy with what he has"), or
   too much (question 2).
4. **Ambitious people break down.** Their resting value (20) is **inside Frustrated** (below 25), so they gain Stress
   **every day** (+2) even when nothing goes wrong. They also pick Hard and Very hard intents, which **fail more often
   than they succeed** (3.4 failed against 2.3 achieved). **63%** reach Breaking within 60 days. Greedy people
   (resting value 25, at the edge) reach it 25% of the time. A12 §3.5.1 wanted Ambitious people to be restless ("can't
   sit still"), but this is probably far more than intended.
5. **Ordinary people without the work habit** (about 1 in 6) do much worse: they only start an aim when below 40, their
   aims are harder than work, and **13%** reach Breaking.
6. **No recovery means people get stuck.** After a big failure, Satisfaction never comes back up by itself (Godric
   and Osric end at 0). **Recovery** halves the breakdowns (5.6 → 2.8) and cuts Desperate on day 60 from 7.7 to 4.4,
   without changing how many intents are achieved.

7. **Without a resting value (version B), the town falls apart.** People stay just as busy (41 of 50 pursue
   intents) and succeed just as often (61%), but a worker's real gain (about +1.7 a day) is less than fading (−3 a
   day), so almost everyone **slowly sinks**. By day 60 half the town is Desperate and **24 people** reach Breaking,
   including **a third of ordinary workers**. Only Content people (slow fading) stay well. This confirms the bad-circle
   test (A12 §3.5.4) and the decision for R2.

## 7. Recommendation (proposal)
- **Keep the resting value** (R2, decided 2026-12-12). Version B shows why: without it, even ordinary workers break
  down within two chapters.
- **Add recovery** (+1 a day back up to the resting value). It was already advised in A12 §3.5.4; this test
  confirms it.
- **Ambitious people need a fix.** Even with recovery and a resting value of 25, about **25%** still reach Breaking in
  60 days. Options:
  - **(a)** raise their resting value to 25, so that resting is not Frustrated (no daily Stress at rest);
  - **(b)** make Ambitious people **better at hard intents** (their skill and drive), e.g. success +10 points;
  - **(c)** a smaller loss when a **Hard** or **Very hard** intent fails (−10 to −20), because a long shot that fails
    is less of a shock;
  - **(d)** accept it as drama: Ambitious people burn out unless they succeed.
  My advice: **(a) + (c) + recovery**, then test again.
- **Content people:** probably fine; check if the owner wants them to reach Fulfilled this often.
- **Ordinary people without a work habit:** recovery is enough (13% → 3.4% Breaking).

## 8. Questions for the owner
1. **Recovery:** add +1 a day back up to the resting value (A12 question 3b)?
2. **Content people** reach Fulfilled often (average 62). Is that right, or should they stay calmer (e.g. fade to 40
   faster)?
3. **Ambitious people:** 63% reach Breaking in 60 days. Which fix: (a) resting value 25, (b) better at hard intents,
   (c) a smaller loss when a long shot fails, (d) accept it, or a mix?
4. Should the next test add **events** (war, turning points) and the **fun bonus**?
5. **Version B** (no resting value) confirms the resting value is needed. Is there anything else you want to test
   without it (e.g. a bigger work step, or recovery towards a fixed floor)?

## 9. The owner's decision
*(to be filled in when Final)*

## 10. Changes made to the plan documents
*(to be filled in when Final)*
