# 🌱 Osmosis

**Turn the hours you already spend on YouTube into learning, without trying harder.**

![Claude plugin](https://img.shields.io/badge/Claude-plugin-D97757)
![YouTube](https://img.shields.io/badge/works%20with-YouTube-FF0000)
![License: MIT](https://img.shields.io/badge/license-MIT-blue)

Osmosis is a plugin for the Claude app. It learns what you want to learn from your conversations
with Claude, then trains your YouTube account to recommend it. Every 3 days it re-plans: new
interests come in, and topics you've already watched make way for what builds on them.

You still open YouTube to switch off. Your feed just brings you somewhere worth being.

---

## 💡 Why

We spend hours on YouTube every day, and its algorithm decides what fills them. But the one
thing that really knows what you care about isn't YouTube. It's your AI. You've told Claude what
you're trying to understand, build and get better at, across hundreds of conversations.

Osmosis connects the two.

## ⚙️ How it works

```mermaid
flowchart LR
    A["💬 Your chats<br/>with Claude"] --> B["🧭 Learning plan<br/>topics × stages"]
    B --> C["🎯 Steer your<br/>YouTube feed"]
    C --> D["📊 Audit:<br/>% of feed on-plan"]
    D --> E["👀 Your watch<br/>history"]
    E -->|"level up"| B
    A -->|"interests change"| B
```

Every 3 days, in your own browser, Osmosis does two things.

**1. 🎯 Steers your feed (the main job).** YouTube decides what to recommend from the signals
on your account. Osmosis sends it the right ones:

| Signal | What Osmosis does |
|---|---|
| 🔍 Searches | Searches for the stage of each topic you're on now |
| 🔔 Subscriptions | Subscribes to the best channels for it |
| 🚫 Not interested | Marks clear junk on your home feed (rage bait, clickbait). Your music, sports and friends stay. |

**2. 📺 Fills an "Up next" playlist.** A private playlist of 3–5 videos chosen for where you are.
Watching is YouTube's strongest signal, and Osmosis never fakes it, so this is the part you do.
Each video you watch from it steers your feed further.

Because the changes are made to your Google account, **your YouTube phone app changes too**.

## 🚀 Get started

1. **Add the Osmosis marketplace** in the Claude desktop app:
   - Open the **Cowork** tab, then **Customize** → **Plugins**.
   - Click **Add** → **Add marketplace** → **Add from a repository**.
   - Enter `shalabhsingh/osmosis`.
2. **Add the plugin:** in **Plugins**, find **osmosis** and click **Add**. It now shows under
   **Your plugins**. Make sure it's turned on there.
3. **Start:** check [✅ Get the most out of it](#-get-the-most-out-of-it), then type `/osmosis` in
   a Cowork chat and pick **Start**. Claude proposes a learning plan from your chats, you adjust
   it, and it does a first run.
4. **Put it on repeat:** pick **Run it every 3 days** when Osmosis offers it.

## 🕹️ Use

There's one command to remember: **`/osmosis`**. It looks at where you are and offers what makes
sense next.

| When | You'll be offered |
|---|---|
| 🆕 First time | **Start**: build your plan from your chats and do a first run |
| 🔁 Plan in place | **Run now** · **Check my feed** · **Show my plan and what you did** · **Change my plan or rules** · **Run it every 3 days** |

You can also just say what you want, like `/osmosis check my feed`.

## 🛠️ Make it yours

Tell Claude how you want Osmosis to behave, in your own words, any time:

> "Osmosis: never mark anything as Not interested."
>
> "Don't subscribe me to channels, just use the playlist."
>
> "No videos longer than 30 minutes in my playlist."

Osmosis saves each one under **My rules** in your plan, confirms it in one line, and follows it
on every run, scheduled ones included. Your rules win over its defaults. You can also edit them
straight in `plan.md`. The only things a rule can't change are the safety rules below.

## ✅ Get the most out of it

Before your first run, check these:

- [ ] 🧠 **Memory is on.** In Claude's settings, turn on memory and searching past chats. This is
  how Osmosis knows your interests. Without it, setup interviews you instead.
- [ ] 🌐 **Browser use is on.** Install **Claude in Chrome** and allow it in the Claude app.
  Osmosis does everything in your browser.
- [ ] ▶️ **You're signed in to YouTube** in that Chrome, with the Google account whose feed you
  want to change.
- [ ] 🕒 **Watch history is on** for that account. Osmosis reads it to know what you've covered.
- [ ] 📁 **Give Osmosis a folder** on your computer, like `Documents/Osmosis`, so you can open
  your plan and every scheduled run can find it.
- [ ] 💻 **Your computer is awake** with the Claude app open when the scheduled run is due. If it
  was asleep, the run catches up the next time you open it (within 7 days).
- [ ] 📺 **You watch the Up next playlist** now and then. That's where the biggest change comes from.

## 📈 How it grows with you

| | What changes | How |
|---|---|---|
| 💬 **Your interests** | New topics are added, stale ones paused | A topic gets added when it comes up in 2+ separate chats. It's paused after 30 days of silence, with its progress kept. |
| 🪜 **Your level** | You move up within each topic | Each topic is a ladder of 3–6 stages. Once your watch history covers most of a stage, you move to the next. If you're already watching ahead, it skips ahead. |

Osmosis never adds sensitive subjects (health, money, relationships, politics, religion) on its
own, and you can list topics it must never add.

## 🔒 Your data and safety

Osmosis keeps two plain files in an `Osmosis` folder on your computer (it asks where, and
suggests `Documents/Osmosis`). It also sends them to you after setup and after each run you're
there for, so you always have a copy:

- 📝 `plan.md`: your topics, stages, channels and settings. Edit it any time.
- 📒 `log.md`: every run and every action taken on YouTube, so you can see and undo anything.

- ✅ Only topic names are saved, never your conversations.
- ✅ Runs in your own signed-in browser. It never asks for your password.
- ✅ Never comments, posts, likes, or unsubscribes you from channels you chose.
- ✅ Removing videos from your watch history is off unless you turn it on.
- ✅ Stops at once if YouTube shows a captcha or a sign-in prompt.

## 💸 Cost

Each run drives a real browser, which uses a fair number of tokens. Running every 3 days keeps
that reasonable. To cut it further, a YouTube Data API connector is on the roadmap: it handles
searches, subscriptions and playlists directly, and the browser is used only for what the API
can't do (reading your feed, *Not interested*, watch history).

## 🗺️ Roadmap

- [x] YouTube plugin: setup, run, audit, status
- [ ] YouTube Data API connector to cut token use
- [ ] 🎁 Shareable seed packs: ready-made plans for common goals
- [ ] More platforms

## 👋 Contact

Ideas, feedback or bugs? Get in touch with Shalabh:

- 🐦 X: [@shalabh__singh](https://x.com/shalabh__singh)
- ✉️ Email: [shalabhsingh95@gmail.com](mailto:shalabhsingh95@gmail.com)

## 📄 License

[MIT](LICENSE)
