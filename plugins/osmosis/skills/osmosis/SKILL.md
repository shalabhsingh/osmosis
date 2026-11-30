---
name: osmosis
description: Steers the user's YouTube recommendations toward what they want to learn. Use when the user types /osmosis, mentions Osmosis, tells Claude how Osmosis should behave, a scheduled task asks for an Osmosis run, or the user asks to train, tune, fix, audit or steer their YouTube feed or recommendations toward learning goals.
---

# Osmosis

Osmosis turns what the user cares about (learned from their conversations with Claude) into a
**learning plan**, then nudges their YouTube account so the home feed starts serving that plan.
Every run it re-plans: interests drift, and topics the user has already watched get replaced by
the next step up.

The changes are made to the user's Google account, so they also show on the YouTube phone app.

`/osmosis` is the only thing the user needs to remember. Everything else is offered as a choice.

## Entry point: what to do when invoked

First, decide which case you are in.

**A. Unattended run.** The request comes from a scheduled task, or says to run Osmosis without
asking questions. Do a [full run](#full-run) without asking anything, then stop.

**B. The user named what they want** (for example "/osmosis run now", "check my feed"). Do that
flow directly.

**C. Otherwise, read the state and offer choices.** Look for `plan.md` in the data folder.

- **No plan yet.** In one or two sentences, say what Osmosis does. Offer:
  - **Start**: build my learning plan and do a first run → [Setup](#setup)
  - **How does it work?**: explain briefly, then offer Start again
- **Plan exists.** Show a three-line status: active topics with their stage, the latest feed score
  and its change, and when the last run was. Then offer, putting the most useful first:
  - **Run now** → [Full run](#full-run). Put this first if the last run was 3 or more days ago.
  - **Check my feed** → [Audit only](#audit-only)
  - **Show my plan and what you did** → [Status](#status) (includes the files)
  - **Change my plan or rules** → [Edit plan](#edit-plan)
  - **Run it every 3 days** → [Schedule](#schedule). Offer this only if no schedule is
    recorded in the plan.

Offer choices with your tool for asking the user questions if you have one; otherwise as a short
numbered list. Never more than five choices.

## The user's rules

The plan has a `My rules` section: instructions the user gave in their own words, such as "never
mark anything Not interested", "don't subscribe to channels, just use the playlist", "no videos
over 30 minutes", "skip cooking on weekdays". These are how the user customizes Osmosis.

- **Read them first.** At the start of every flow, read `My rules` and the settings. They
  override every default in this skill, except [Rules that always apply](#rules-that-always-apply),
  which a user rule can make stricter but never looser.
- **Capture new ones as they come.** Whenever the user says how Osmosis should behave, at any
  point in a chat, save it to `My rules` in their words, with the date, and confirm in one line
  ("Saved: never mark videos Not interested."). If it maps to a setting (for example
  `not_interested: off`), change the setting too. If it conflicts with an existing rule, ask
  which one wins and remove the other.
- **Ask when unclear.** If a rule could mean two things, ask one short question before saving it.
- **Follow them in unattended runs too**, and when a rule stops you from doing a step, write
  "skipped: your rule <rule>" in the log rather than leaving it out silently.
- If a rule asks for something that breaks [Rules that always apply](#rules-that-always-apply),
  explain why Osmosis won't do it and don't save it.

## State files

All state lives in one **data folder** that the user can open themselves and that every later run,
including scheduled ones, can reach:

1. If the plan's settings record a `data_folder` and it is reachable, use it.
2. Otherwise use an `Osmosis/` subfolder of a folder on the user's own computer that this chat
   can write to (for example the folder selected for this chat or task, or `~/Documents`).
3. If the only writable place is a private session workspace the user cannot browse, tell the user
   before saving anything: their plan would be invisible to them and might not be there for the
   next run. Ask them to give this chat access to a folder on their computer (suggest
   `Documents/Osmosis`). If they decline, save to the workspace and
   [share the files](#sharing-the-files) after every change.

Record the folder's path as `data_folder` in the plan's settings, and tell the user where it is.

| File | What it holds | Who edits it |
|---|---|---|
| `plan.md` | Interests, a ladder of stages per interest, the current stage, channels, the avoid list, settings | Osmosis and the user |
| `log.md` | Append-only record of every run: what changed in the plan, every action taken on YouTube, the feed score | Osmosis only (append, never rewrite) |

Start a new `plan.md` from [references/plan-template.md](references/plan-template.md). Each run
appends one entry to `log.md` in the format of [references/log-template.md](references/log-template.md).

### Sharing the files

The user must always be able to see and keep their plan and log. After setup, after every run
the user is present for, and whenever they ask for their files:

- If the files are in a folder on the user's computer, give the full path to each.
- If they are in a private workspace, or the user asks to download them, send `plan.md` and
  `log.md` to the user as files with your tool for sharing files, if you have one. Otherwise show
  `plan.md` in full and the latest `log.md` entry in the chat.

In an unattended run, include the path (or the files, if they are in a private workspace) in the
run's final message so the user finds them in the run's chat.

## Browser access

All YouTube work happens in the user's own logged-in browser. Never ask for or type a password.

1. Prefer **Claude in Chrome** (`mcp__claude-in-chrome__*` tools). Open a **new tab**; do not take
   over the user's existing tabs.
2. Otherwise use the **built-in browser** or **computer use**, whichever is available.
3. If none is available, or YouTube shows a signed-out page, stop. Tell the user what is missing
   and that nothing was changed. Do not fall back to made-up results.

Read pages as text where the tool allows it; take screenshots only when text reading fails.
Browser work is the expensive part of a run, so keep it within the per-run budget in `plan.md`.

## Setup

1. If a plan already exists, show a short summary and ask whether to update it or start over. Do
   not overwrite it without a yes.
2. **Draft interests.** Use whatever conversation memory you have (memory, past-chat search,
   project knowledge, this conversation). Propose 2 to 4 learning topics, each with a one-line
   reason tied to what the user has said. If you have no conversation memory, say so and
   interview the user instead: what they keep wanting to understand, build or get better at.
3. Let the user pick and edit. Then, in one combined question, ask for each topic what "done" looks
   like and roughly what they already know, so the ladder starts at the right stage.
4. Build a ladder of 3 to 6 stages per topic with concepts and search phrases.
5. Settings, with these defaults (show them, change only what the user wants): run every 3 days;
   subscribe to good channels: on; mark junk Not interested: on; watch-history cleanup: off;
   topics to avoid; topics Osmosis must never add. Then ask if they want any rules of their own,
   and mention they can add rules any time just by telling Claude.
6. Choose the [data folder](#state-files), write `plan.md` from the template and create an empty
   `log.md`.
7. **First run:** steps 3 to 5 of the [run cycle](#the-run-cycle). The first audit is the baseline.
8. Summarize, [share the files](#sharing-the-files), then offer [Schedule](#schedule).

## Full run

All five steps of the [run cycle](#the-run-cycle), then [finish the run](#finishing-a-run).

In an unattended run, do not ask anything: apply plan changes, record them in the log, and leave
anything uncertain for the next run the user is present for.

## Audit only

Step 5 of the run cycle only. Do not search, subscribe, mark anything or change the plan. Append a
log entry marked `(audit only)`, and show the score, the change since last time, and a few
examples of on-plan and off-plan items.

## Status

Read `plan.md` and `log.md`; do not open YouTube. Show briefly: active topics with their stage and
the concepts left in it, the feed score over time, what the last run did, when the next run is
due. Then [share the files](#sharing-the-files) so the user can keep, edit or undo things.

## Edit plan

Ask what to change (add, pause or drop a topic, move a stage, avoid list, settings, or a rule in
their own words). Make the change in `plan.md`, following [The user's rules](#the-users-rules)
for anything rule-shaped, and confirm it in one line.

## Schedule

If you can create scheduled tasks, create one that runs every 3 days (or the plan's
`run_every_days`) with this prompt:

> Run Osmosis: do a full unattended run of my YouTube learning plan. My plan is in <data_folder>.

Fill in the real `data_folder` path, and give the task access to that same folder, so the
scheduled run finds the plan. Otherwise tell the user to create a scheduled task with that prompt,
and that folder, in their Claude app. Either
way, record the schedule in the plan's settings (`schedule: every N days, created YYYY-MM-DD`).
Remind the user that scheduled runs need the computer awake, the Claude app open and Chrome
signed in to YouTube.

## The run cycle

Steps 1 and 2 change the plan; steps 3 to 5 touch YouTube.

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

In an unattended run, make these changes and list them in the log. Otherwise, show the proposed
changes and ask before saving.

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
  Watching is not understanding: if the user is present, ask one quick check question before
  advancing; in an unattended run, advance and note it in the log so the user can undo it.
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

Skip this step if `not_interested` is off. Otherwise, only on the home feed
(`https://www.youtube.com/`), within budget:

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
and what to watch next (the up-next playlist). End by [sharing the files](#sharing-the-files).

## Rules that always apply

- Only touch YouTube through the user's own browser session. No passwords, no other accounts.
- Never post comments, never change the user's channel, never delete playlists Osmosis did not create.
- Respect the per-run budget. If YouTube shows a captcha, an unusual-activity warning or a sign-in
  prompt, stop immediately and tell the user.
- If something fails midway, log what was done before the failure so the next run does not repeat it.
