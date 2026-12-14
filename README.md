<!-- Hero image: add assets/hero.png (1280×640) and uncomment.
<p align="center">
  <img src="assets/hero.png" alt="Job Compass: an AI job search coach for Claude that finds jobs, scores fit and reviews your LinkedIn" width="100%">
</p>
-->

<h1 align="center">Job Compass</h1>

<p align="center"><b>Your AI job search coach inside Claude.</b><br>
Any profession. Any country. Your language.</p>

<p align="center">
  <a href="https://github.com/gusmagnago/job-compass/releases/latest/download/job-compass.zip"><b>⬇ Download the skill</b></a> ·
  <a href="#install-in-2-minutes">Install</a> ·
  <a href="README.pt-BR.md">Português</a>
</p>

<p align="center"><sub>Also on: <a href="https://clawhub.ai/gusmagnago/skills/job-compass">ClawHub</a> · <a href="https://skills-hub.ai/skills/job-compass">Skills Hub</a></sub></p>

---

Tired of scrolling job boards and getting rejected minutes after applying?
**Job Compass** is a free skill for Claude that asks about you once, then
finds fresh openings that fit, tells you *why* they fit, warns you before
an automatic rejection, and helps you apply well.

## What it does

| | |
|---|---|
| 🔎 **Finds jobs** | Searches job boards, company career pages and public ATS boards (Greenhouse, Lever, Ashby) by job title and location. Paste any job-site link and it screens that too. |
| 🎯 **Scores every job** | **Fit**: will you pass screening? **Coolness**: would you love it? Plus a **knockout warning** for visa, language, licence or seniority filters that reject in minutes. |
| 👀 **One job at a time** | Review each match as a card: apply, skip or later. It learns from your skips. |
| 🧭 **Knows the local market** | New country? It explains where people actually find jobs there, local CV norms (photo or not?) and recruiting habits. |
| ✍️ **Helps you apply** | CV adapted to the country, cover letter, application answers, interview pitch. Never invents anything. |
| 💼 **Reviews your LinkedIn** | Compares your profile with real postings for your target role and city, then rewrites your headline and About, with photo tips. |
| 🔁 **Career change and relocation** | Special modes for career changers, regulated professions (nurses, teachers, lawyers…) and moving abroad. |

## Install in 2 minutes

### Claude app (web, desktop, mobile)

Copy this, paste it into a new Claude chat and send:

```text
Install the Job Compass skill for me. Read https://raw.githubusercontent.com/gusmagnago/job-compass/main/skills/job-compass/SKILL.md and save it as a skill exactly as written, without changing it. Then help me find a job.
```

Claude shows you the skill to review. Click **Save** and you're done.

<details>
<summary>Didn't work? Install it by hand (1 minute)</summary>

1. In Claude, open **Settings → Capabilities** and turn on **Code execution and file creation**.
2. [Download `job-compass.zip`](https://github.com/gusmagnago/job-compass/releases/latest/download/job-compass.zip). Don't unzip it.
3. Go to **Customize → Skills → + → Create skill → Upload a skill** and choose the ZIP.

Then start a new chat and say: **"Help me find a job"**.
</details>

### Claude Code, Cursor, Codex and other agents

```bash
npx skills add gusmagnago/job-compass
```

## Example

> **You:** I'm a nurse from Portugal and want to work in Dublin.
>
> **Job Compass:** Nursing is regulated in Ireland, so let's check your
> registration first. Meanwhile, here's how hospitals there hire…

## Want a visual board?

Use the optional [Job Search Tracker](https://github.com/gusmagnago/job-search-tracker):
a Bauhaus-style board with drag and drop and a triage inbox.
Job Compass exports `jobs.json` for it.

## Tried it? Tell us

Two minutes of feedback makes the next version better: what worked, where you got stuck, your profession and country.

**[Share feedback →](https://github.com/gusmagnago/job-compass/issues/new?template=feedback.yml)**

## Principles

- **You apply, always.** It never submits anything for you.
- **No invented experience.** Tailoring means choosing and rewording what's true.
- **Public sources only.** No logins, no LinkedIn scraping.

## Contributing

Know how hiring works in your country or field? Add it to the source map or
field notes in [`SKILL.md`](skills/job-compass/SKILL.md) and open a pull
request. That's how this gets better for everyone.

## License

MIT © Gustavo Magnago
