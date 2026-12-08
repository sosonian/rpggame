# Wrenford: the tiny prototype

A throwaway test, planned in [analysis/A07](../analysis/A07-tiny-prototype.md) and listed as **Phase 0** in
[PLAN.md §8](../PLAN.md). It is **not game code**: the final game is made in Godot. Only the lessons carry over.

- **Open it:** the published page on claude.ai: https://claude.ai/artifact/XXHdi5K5aChLn4traZz6Xv (private to the
  owner until shared). The AI (Claude playing ★ Aldric and ★ Mira) works only there.
- **Or locally:** open `index.html` in a browser. Without claude.ai the AI is not available, so all 10 characters
  run on rules.

## Step P1 (built 2026-12-03)

- The village of **Wrenford** in an **isometric view** with simple 3D shapes. People are "pegs" with a face on
  the front and hair on the back.
- **10 characters** (A07 §5.9), each with traits (all 58 lasting traits are used), emotions with level, target and
  reason, body status (Hungry, Thirsty, Tired, Cold, Hot), opinions with reasons, memories that fade at night, an
  intent and a daily routine.
- **Rules:** about 12 social actions (chat, gossip, praise, insult, quarrel, help, gift, comfort, avoid, ask for a
  debt), chosen by **chance** from traits, emotions and opinion. **Who notices:** seeing and hearing ranges. Secret
  deeds: Corin can cheat at the stall and steal from the poor box; Hedda and Osric may blame the wrong person.
- **AI:** ★ Aldric and ★ Mira ask Claude for a plan of 1–4 actions when something important happens, when a plan
  ends or fails, and every few game hours. **The AI proposes, the rules decide.** If the AI is not available, they
  run on rules.
- **A stimulus:** on day 2 at 09:00 a rider brings news of enemy scouts. It spreads by gossip.
- **Story log** with a **"why"** line (which traits, emotions and opinions changed the chance), filters (All,
  Important, AI), and tap a person to see only their story.
- **Speed:** Pause, ×1 (10 game minutes = 5 real seconds), ×10, ×60.

## Logs (added 2026-12-08)

- **Save log** / **Copy:** the whole story log (every line, not only the last 600 on screen) as a `.txt` file.
- **Save trace:** a full record for the designers, as a `.json` file (a JSON list, one entry per line; claude.ai
  does not allow `.jsonl` downloads). It holds every
  AI call (the full prompt and Claude's answer), every rule choice with its chances, every plan step (start, walk,
  wait, done, fail with the **exact reason**), every change to emotions, opinions, memories and money, and a
  snapshot of everyone every game hour. About 400 KB per game day without AI.
- The trace only records: a test run gives exactly the same story with and without it. The exact failure reason
  is shown in the logs only; the AI is still told the old message.

## Village view (v5, 2026-12-08)

- **Action tag** above each name: what the person is doing now (e.g. "chatting with Tobin", "walking to the
  well", "working", "asleep"). Gold for the AI characters.
- **Trait card:** move the mouse over a person (or tap them on a phone) to see all their traits, grouped as in
  [TRAITS.md](../TRAITS.md): Personality, Education, Lifestyle, Body and health, Senses and mind, Fame and
  infamy. A secret trait is marked "(secret)" until it is revealed.

## AI memory between calls (v6, 2026-12-08, owner chose option C)

- Each AI call is new to the AI: it knows only what the prompt says. Before v6 the prompt had no record of the
  character's own actions, so Aldric chatted with Mira and told her the same rumour again and again.
- Now each AI character keeps a **recent history**: its plans, what it did (and said), what others did to it, what
  it was told, and whether its plan finished or failed. The last 12 entries of the last 24 game hours go into
  every prompt (about 1,000 more characters).

## Next steps (A07 §5.3)

P2: character cards and the relationship web. P3: poke buttons. P4: short spoken lines from the AI characters.
