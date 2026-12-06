<div align="center">

<h1>Sai Dixit Naidu</h1>

<p>Data pipelines, automation and monitoring.<br>Mostly Python, Node.js, MongoDB and BigQuery, running under PM2 on Linux.</p>

<a href="https://saidixit.vercel.app/"><img src="https://img.shields.io/badge/Website-0D1117?style=flat-square&logo=vercel&logoColor=white" alt="Website" /></a>
<a href="https://www.linkedin.com/in/sai-dixit"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://x.com/SaiDixitNaidu"><img src="https://img.shields.io/badge/X-0D1117?style=flat-square&logo=x&logoColor=white" alt="X" /></a>

</div>

<br>

I work on the parts of a data stack that nobody watches until they break: feeds that go stale overnight, schema errors that quietly pull listings out of Google for Jobs, reports someone rebuilds by hand every morning. I replace those with small, supervised services that run on schedule and only speak up when something has actually changed.

## How the pieces fit

```mermaid
flowchart LR
    A[Partner feeds] -->|HEAD polling| B[(MongoDB)]
    B -->|cursor streams| C[Clean, validate, dedupe]
    C --> D[(BigQuery)]
    C --> E[Google Sheets]
    C --> F[Schema checks]
    F -->|diff vs last run| G{Changed?}
    G -->|yes| H[Telegram / email]
    G -->|no| I[Nothing sent]
```

Every job above runs as a PM2 process with restarts, memory limits and rotated logs. No bare crontabs.

## Projects

<table>
<tr>
<td width="50%" valign="top">

#### [skills](https://github.com/saidixitn/skills)

Reusable skills for AI coding agents (Claude Code, Cursor, Gemini CLI, Antigravity), each written from a system I actually run: MongoDB streaming, BigQuery loads, Sheets sync, PM2, Cloudflare Workers, Newman tests, scraping.

```bash
npx degit saidixitn/skills/skills/mongodb ./mongodb
```

</td>
<td width="50%" valign="top">

#### [Job-Posting-Alerts](https://github.com/saidixitn/Job-Posting-Alerts)

Watches job postings across many domains for indexing and schema problems. Checks feeds with `HEAD` requests, locks runs in MongoDB so schedulers never overlap, and compares each run with the previous one. It messages Telegram only when a count drops or a schema breaks.

<sub>Python · MongoDB · GitHub Actions · Telegram</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [antigravity-nodejs](https://github.com/saidixitn/antigravity-nodejs)

Express API and script set for large MongoDB collections: schema validation, duplicate clustering with Union-Find, indexing audits, revenue reconciliation. Connection strings are resolved at runtime, never committed. Queries stream through cursors with index hints, so memory stays flat.

<sub>Node.js · Express · MongoDB · PM2</sub>

</td>
<td width="50%" valign="top">

#### [vps-automations](https://github.com/saidixitn/vps-automations) / [pm2-vps](https://github.com/saidixitn/pm2-vps)

The server side of everything else. PM2 ecosystem files define each job. They load events into BigQuery, sync Sheets, track domain, SSL and proxy expiry, serve a small FastAPI health check, and run nightly `mongodump` backups.

<sub>Python · PM2 · FastAPI · BigQuery</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [Python](https://github.com/saidixitn/Python)

Day-to-day data scripts: daily stats, unique-click analysis, partner revenue syncs, Sheets to BigQuery transfers, expiry audits. Config comes from environment variables and each script does one thing.

<sub>Python · pandas · MongoDB · BigQuery</sub>

</td>
<td width="50%" valign="top">

#### [daybook](https://github.com/saidixitn/daybook) &nbsp;<sub>[demo](https://daybook-test.vercel.app)</sub>

A daily planner with no backend. Plain HTML, CSS and JavaScript, no build step. Data stays in the browser, it works offline as a PWA, and it ships to Android through Capacitor.

<sub>JavaScript · PWA · Capacitor</sub>

</td>
</tr>
</table>

## Stack

<img src="https://skillicons.dev/icons?i=python,js,nodejs,express,fastapi,mongodb,gcp,linux,bash,githubactions,cloudflare,postman&theme=dark" alt="Python, JavaScript, Node.js, Express, FastAPI, MongoDB, Google Cloud, Linux, Bash, GitHub Actions, Cloudflare, Postman" />

**Data** &nbsp; MongoDB, BigQuery, pandas, Google Sheets API, Search Console API<br>
**Backend** &nbsp; Node.js, Express, FastAPI<br>
**Ops** &nbsp; Linux, PM2, cron, GitHub Actions, Cloudflare Workers, Postman / Newman<br>
**Domain** &nbsp; Google for Jobs, JobPosting structured data, indexing diagnostics

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/saidixitn/saidixitn/output/github-contribution-grid-snake-dark.svg">
  <img alt="Contribution graph" src="https://raw.githubusercontent.com/saidixitn/saidixitn/output/github-contribution-grid-snake.svg">
</picture>
