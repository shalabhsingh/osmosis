# Osmosis

**Let your YouTube feed teach you what you actually want to learn.**

We spend hours a day on YouTube. But the thing that knows what we really care about isn't
YouTube, it's our AI. Over hundreds of conversations you've told Claude what you're trying to
understand, build and get better at.

Osmosis connects the two. It's a Claude plugin that turns the learning goals in your
conversations with Claude into signals for your YouTube account, so your feed starts recommending
what you want to learn. You still open YouTube to switch off. You just end up somewhere worth
being.

## How it works

Every 3 days Osmosis runs a short cycle in your own logged-in browser:

1. **Refreshes your interests.** It checks what you've been talking to Claude about. New
   learning interests get added; ones you've dropped get paused.
2. **Moves you up a level.** It reads your YouTube watch history. Once you've watched videos
   covering a stage of a topic, it moves you on to the next stage, so you get what builds on what
   you know instead of more of the same.
3. **Seeds your feed.** It searches for the current stage of each topic, subscribes to the best
   channels for it, and fills a private **Osmosis: Up next** playlist with 3–5 videos to watch.
4. **Clears the noise.** It marks clear junk on your home feed as *Not interested*. Your music,
   sports and friends stay.
5. **Audits the feed.** It scores what share of your home feed matches your plan, so you can see
   the change over time.

The changes are made to your Google account, so your YouTube phone app changes too.

Osmosis never fakes watching. Real watch time is YouTube's strongest signal, so Osmosis sets up
the playlist and you do the watching.

## Install

You need Claude with browser access: **Claude in Chrome** (recommended) or computer use. Be
signed in to YouTube in that browser.

In Claude Code, add this repo as a plugin marketplace and install the plugin:

```
/plugin marketplace add shalabhsingh/osmosis
```

```
/plugin install osmosis@osmosis
```

In the Claude desktop app, add the marketplace `shalabhsingh/osmosis` from the plugins settings
and install **osmosis**.

## Use

| Command | What it does |
|---|---|
| `/osmosis:setup` | Builds your learning plan from your conversations with Claude, asks you to confirm it, and does a first run |
| `/osmosis:run` | One full cycle: refresh interests, level up, seed, clear noise, audit |
| `/osmosis:audit` | Scores your feed against the plan without changing anything |
| `/osmosis:status` | Shows your plan, stages, score trend and everything Osmosis did for you |

After setup, schedule `/osmosis:run` every 3 days as a scheduled task in your Claude app.

Osmosis works best where Claude has memory or past-chat search turned on, since that's how it
learns your interests. Without it, setup interviews you instead.

## Your data

Osmosis keeps two plain files in `~/.osmosis/`:

- `plan.md`: your topics, the stages of each, channels, topics to avoid and settings. Edit it
  freely.
- `log.md`: every run, with every action Osmosis took on YouTube (searches, subscriptions,
  playlist, items marked not interested), so you can see and undo anything.

Only topic names go into these files, never your conversations. Osmosis never asks for your
password, never comments or posts, and never unsubscribes you from channels you chose. Watch
history cleanup is off unless you turn it on.

## Cost

Each run drives a real browser, which uses a fair number of tokens. A run every 3 days keeps
that reasonable. If you want to spend fewer tokens, a YouTube Data API connector is on the
roadmap. It will handle searches, subscriptions and playlists directly, with browser
sessions kept only for what the API can't do (reading your home feed, *Not interested*,
watch history).

## Roadmap

- [x] v0: YouTube plugin (setup, run, audit, status) using Claude in Chrome
- [ ] YouTube Data API connector to cut token use
- [ ] Shareable "seed packs": ready-made learning plans for common goals
- [ ] More platforms

## License

MIT
