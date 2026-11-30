---
description: Build your Osmosis learning plan from your conversations with Claude, then do a first run on YouTube
argument-hint: "[optional: topics you already know you want]"
---

Set up Osmosis for the user. Follow the `osmosis` skill.

1. If a plan already exists in the data folder, show a short summary of it and ask whether to
   update it or start over. Do not overwrite it without a yes.
2. Draft interests. Use whatever conversation memory you have (memory, past-chat search, project
   knowledge, this conversation) plus anything in `$ARGUMENTS`. Propose 2 to 4 learning topics,
   each with a one-line reason. If you have no conversation memory, say so and interview the user
   instead: what they keep wanting to understand, build or get better at.
3. Let the user edit the list. Then for each topic ask, in one combined question, what "done"
   looks like and roughly what they already know, so the ladder starts at the right stage.
4. Build a ladder of 3 to 6 stages per topic with concepts and search phrases.
5. Ask about settings, with these defaults: run every 3 days; subscribe to good channels: on;
   watch-history cleanup: off; topics to avoid; topics Osmosis must never add.
6. Write `plan.md` from the template and create an empty `log.md`.
7. Do a first run: steps 3 to 5 of the run cycle (seed, clear noise, audit). The first audit is
   the baseline score.
8. Tell the user how to schedule `/osmosis:run` every 3 days in their Claude app (a scheduled
   task), and that they can run it by hand any time.
