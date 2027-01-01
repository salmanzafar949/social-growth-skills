# Social growth skills for AI agents

[![skills.sh](https://skills.sh/b/salmanzafar949/social-growth-skills)](https://skills.sh/salmanzafar949/social-growth-skills)

Four skills that help you plan, write, check and review posts, without fake numbers, bots or promises.

| Skill | For |
|---|---|
| `grow-on-x` | Posts, hooks, replies, intros and reviews for X |
| `grow-on-youtube` | Ideas, titles, thumbnails, scripts, Shorts and channel reviews |
| `grow-on-instagram` | Reels, carousels, captions, profiles and weekly plans |
| `grow-on-tiktok` | Scripts, series, search captions and diagnosis |

## Before and after

Made-up businesses, real answers from our own tests. Some are shortened.

### X: a launch post

**Before**
> 🚀 Excited to announce InvoiceOwl 2.0 is LIVE! Now with recurring invoices, multi currency and dark mode. Try it 👉 invoiceowl.example #SaaS #buildinpublic #indiehackers

**After** (the founder had told the agent about one early user)
> For a year, someone using my invoicing app copied the same invoice by hand. Every month.
>
> Recurring invoices are live now.
>
> What do you still redo by hand every month?

### YouTube: a title
A bike repair shop shows how a five-minute chain clean stops a grinding noise.

| | Before | After |
|---|---|---|
| **Title** | Bike Maintenance Tips and Tricks \| Episode 4 | Bike Making a Grinding Noise? Try This 5-Minute Chain Clean First |
| **Thumbnail** | | GRINDING? |

### Instagram: the first 3 seconds of a Reel
A plant shop explains why customers bring plants back.

**Before**
> Hi guys, welcome back! Today I want to talk about watering your plants.

**After**
> Most of the plants customers bring back to me weren't watered too little. They were watered too much.

**Who sends it to whom:** someone, to the friend who waters their plants every time they walk past.

### TikTok: an opening and a caption
A trainer cleaner saves a white pair that turned yellow.

| | Before | After |
|---|---|---|
| **Opening** | Hey everyone, here are some tips for cleaning shoes | These white trainers turned yellow drying in the sun. Watch me save them. |
| **Caption** | Shoe tips! #fyp #viral #foryou | How to fix white trainers that turned yellow in the sun. Did yours go yellow after a wash too? #whitetrainers #trainercleaning #shoecleaning |

When a fact is missing, the skills leave a gap, such as `[you: what is the real reason?]`, and do not guess.

## Install

```bash
npx skills add salmanzafar949/social-growth-skills
```

That is all. Pick your agent when it asks. The installer supports 75+ agents, including Claude Code, Codex, Cursor, Grok Build, Gemini CLI and GitHub Copilot.

### Other ways

**Claude Code plugin:**

```text
/plugin marketplace add salmanzafar949/social-growth-skills
/plugin install social-growth@social-growth-skills
```

Or in one step on recent versions: `/plugin install social-growth --marketplace salmanzafar949/social-growth-skills`

**By hand:** copy the folders you want into your agent's skills folder, for example `~/.claude/skills/` for Claude Code, then start a new session.

**Claude app:** download the `.skill` file from [Releases](https://github.com/salmanzafar949/social-growth-skills/releases) and upload it where you manage your skills.

**Any assistant that can add a skill, such as Muse or Grok:** give it the `.skill` file or the folder.

**Any other chatbot:** paste `SKILL.md` and `references/platform.md` into the chat or the project instructions. Saving your profile and log by itself needs an agent that can write files.

## First use
Say, for example, "Make a Reel about my bakery's sourdough". Your agent asks a few questions and, if you agree, saves your answers in one file, `~/.social-skills/social-profile.md`, **outside** the skills. All four skills share it, so you answer once. Each platform keeps its own log beside it, such as `social-log-x.csv`.

These files are private. If you keep them in a project folder, add `social-profile.md` and `social-log-*.csv` to your `.gitignore` so that they are never published by accident.

## What they do not do
Run paid ad campaigns, buy or automate engagement, or write code for bots and schedulers.

## What makes them different
- Each skill has a fact file where platform claims are marked: official, read in code, data from a count, or opinion, with the date they were checked.
- You approve everything. The skills never post or engage by themselves.
- They learn from your own log, and that beats general advice.

## Works with
Any agent that reads the open `SKILL.md` format. We use them with Claude, Codex and Muse. Using another agent? Open an issue and tell us how it went.

Agents still make mistakes, so read every draft before you post it.

## Help keep it true
Platforms change quickly. Facts were last checked on 2027-01-01. If one is out of date, open an issue with a link to the source.

## License
MIT

Not affiliated with X, YouTube, Instagram or TikTok.
