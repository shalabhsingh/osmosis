---
name: osmosis
description: Steers the user's YouTube recommendations toward what they want to learn. Use when the user runs an /osmosis command, asks to set up, run, audit or review Osmosis, or asks to train, tune, fix or steer their YouTube feed or recommendations toward learning goals.
---

# Osmosis

Osmosis turns what the user cares about (learned from their conversations with Claude) into a
**learning plan**, then nudges their YouTube account so the home feed starts serving that plan.
Every run it re-plans: interests drift, and topics the user has already watched get replaced by
the next step up.

The changes are made to the user's Google account, so they also show on the YouTube phone app.

## State files

All state lives in one data folder. Use `~/.osmosis/`. If it is not writable (for example in a
sandboxed workspace), use `./osmosis-data/` in the current working folder instead, and say so.

| File | What it holds | Who edits it |
|---|---|---|
| `plan.md` | Interests, a ladder of stages per interest, the current stage, channels, the avoid list, settings | Osmosis and the user |
| `log.md` | Append-only record of every run: what changed in the plan, every action taken on YouTube, the feed score | Osmosis only (append, never rewrite) |

Start a new `plan.md` from [references/plan-template.md](references/plan-template.md). Each run
appends one entry to `log.md` in the format of [references/log-template.md](references/log-template.md).

If `plan.md` does not exist when any command other than setup runs, stop and tell the user to run
`/osmosis:setup` first.

## Browser access

All YouTube work happens in the user's own logged-in browser. Never ask for or type a password.

1. Prefer **Claude in Chrome** (`mcp__claude-in-chrome__*` tools). Open a **new tab**; do not take
   over the user's existing tabs.
2. Otherwise use the **built-in browser** or **computer use**, whichever is available.
3. If none is available, or YouTube shows a signed-out page, stop. Tell the user what is missing
   and that nothing was changed. Do not fall back to made-up results.

Read pages as text where the tool allows it; take screenshots only when text reading fails.
Browser work is the expensive part of a run, so keep it within the per-run budget in `plan.md`.

## The run cycle

A full run (`/osmosis:run`, or a scheduled run) does these five steps in order. Steps 1 and 2
change the plan; steps 3 to 5 touch YouTube.

### 1. Refresh interests from conversations

Goal: notice when what the user cares about has changed.

- Use whatever conversation memory this Claude has: memory, past-chat search, project knowledge,
  or the current conversation. If none is available, skip this step and say so in the log.
- Look for **learning-shaped** interests: things the user is trying to understand, build, get
  better at, or keeps returning to. Ignore one-off lookups and chores.
- **Add** a topic only if it shows up in at least two separate conversations since the last run,
  or the user asked for it directly. New topics start at stage 1 with a short ladder (step 2).
- **Pause** a topic that has not come up for 30 days. Paused topics stop getting new actions but
  keep their progress.
- Never add anything on the plan's `Never add` list. Never add health, finances, relationships,
  politics, religion or other sensitive personal subjects unless the user put them in the plan
  themselves.
- Record only **topic names** and one-line reasons in the plan and log. Never copy conversation
  text into either file.

In a scheduled run there is nobody to ask, so make these changes and list them in the log. In an
interactive run, show the proposed changes and ask before saving.

### 2. Progress along the ladders

Goal: stop recommending what the user already knows; move them to what builds on it.

- Each active topic has a ladder of 3 to 6 stages, from foundations to advanced. Each stage lists
  2 to 5 concepts and search phrases for them.
- Open `https://www.youtube.com/feed/history` and read the videos watched since the last run
  (titles and channels; open a video page for its description only when the title is unclear).
- Match watched videos to the concepts of each topic's **current stage**. A concept counts as
  covered when the user watched at least one substantial video on it (not a Short, not under
  about 4 minutes).
- Advance a topic to its next stage when most of the current stage's concepts are covered.
  Watching is not understanding: in an interactive run, ask one quick check question before
  advancing; in a scheduled run, advance and note it in the log so the user can undo it.
- Also look for watched videos that are **ahead** of the current stage. Two or more advanced
  videos on a topic mean the ladder starts too low: skip ahead.
- When a topic reaches its last stage, extend the ladder with a new stage that builds on it, or
  mark the topic `done` if the user's goal for it is met.
- Write coverage and stage changes into `plan.md`.

### 3. Seed the feed

Goal: send YouTube clear signals for the **current stage** of each active topic. Stay within the
per-run budget in `plan.md`. Act at human pace: one action at a time, never bulk-clicking.

Allowed signals, in this order:

1. **Searches.** Search 1 to 2 phrases per active topic from its current stage. Scroll the results.
2. **Subscriptions** (if `subscribe` is on). Subscribe to channels that keep showing up with
   high-quality videos for the current stage. Add each to the plan's `Channels` list. Never
   unsubscribe from anything the user subscribed to themselves.
3. **Up-next playlist.** Keep one playlist named in the plan (default `Osmosis: Up next`). Replace
   its contents with 3 to 5 videos for the current stages: the best next videos, not the most
   popular. Create the playlist if it does not exist, as **private**.

Do not fake watching. Do not let videos play in hidden or muted tabs, and do not like videos the
user has not watched. The up-next playlist is how real watch time happens: the user watches it.

### 4. Clear the noise

Only on the home feed (`https://www.youtube.com/`), within budget:

- **Not interested** on recommendations that are clearly off-plan junk (rage bait, gossip,
  clickbait compilations, things on the plan's avoid list).
- **Don't recommend channel** only for channels on the avoid list.
- Leave alone anything that might be the user's own non-learning interest (music, a sport they
  follow, friends' channels). Osmosis is not meant to empty their feed of fun, only of junk.
- **Watch-history cleanup** only if `history_cleanup` is on in the plan. Remove at most the
  budgeted number of clearly junk entries from history, never anything on-plan, and list each
  removed title in the log.

### 5. Audit the feed

Goal: measure whether this is working.

- Reload the home feed and read the first 30 recommendations (skip ads and Shorts shelves).
- Classify each as **on-plan** (matches an active topic), **adjacent** (educational and close to
  an active topic) or **off-plan**.
- Feed score = on-plan + half of adjacent, as a percentage of the items read.
- Compare with the previous score in the log. If the score has not moved after three runs, note
  it and change the approach for that topic next run (different phrases, different channels).

### Finishing a run

Append one entry to `log.md`: date, plan changes, every YouTube action (search phrases, channels
subscribed, playlist contents, items marked not interested, history removals), the feed score,
and anything that failed. Then give the user a short summary: score and change, stage changes,
and what to watch next (the up-next playlist).

## Rules that always apply

- Only touch YouTube through the user's own browser session. No passwords, no other accounts.
- Never post comments, never change the user's channel, never delete playlists Osmosis did not create.
- Respect the per-run budget. If YouTube shows a captcha, an unusual-activity warning or a sign-in
  prompt, stop immediately and tell the user.
- If something fails midway, log what was done before the failure so the next run does not repeat it.
