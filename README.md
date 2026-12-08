## Sai Dixit Naidu

Data pipelines, automation and monitoring.

I work on the parts of a data stack nobody watches until they break: feeds that go stale overnight, schema errors that quietly pull listings out of search, reports someone rebuilds by hand every morning. I replace them with small, supervised services that run on schedule and only speak up when something has actually changed.

Most of what I build sits between a database and the people who depend on it. Data comes in from partner feeds and APIs, gets cleaned and checked in MongoDB, moves into BigQuery and Google Sheets for reporting, and is watched by monitors that know the difference between a real problem and normal noise. Every piece runs as a supervised process on Linux, so failures restart themselves and leave a log behind.

[Website](https://saidixit.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/sai-dixit) &nbsp;·&nbsp; [X](https://x.com/SaiDixitNaidu)

---

### Projects

**[Free Dev Tools](https://github.com/saidixitn/free-dev-tools)** &nbsp;·&nbsp; [Website](https://saidixitn.github.io/free-dev-tools/)\
A list of free developer tools (hosting, databases, auth, email, AI APIs and more) that checks itself. A GitHub Actions bot visits every tool several times a day, reads its plans page and confirms the free plan still matches the list. AI answers only count when they quote the page word for word, and a tool moves to the Free Tier Graveyard only after two checks on different days agree. The whole thing runs on free tiers and publishes a searchable site, an RSS feed and a JSON API.\
![tools](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsaidixitn.github.io%2Ffree-dev-tools%2Fapi%2Fstats.json&query=%24.tools&label=tools%20tracked&color=2ea44f) ![verified](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsaidixitn.github.io%2Ffree-dev-tools%2Fapi%2Fstats.json&query=%24.verified&label=free%20plans%20verified&color=2ea44f) ![changes](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fsaidixitn.github.io%2Ffree-dev-tools%2Fapi%2Fstats.json&query=%24.changes_7d&label=changes%20this%20week&color=0969da)

**[skills](https://github.com/saidixitn/skills)**\
A library of reusable skills for AI coding agents such as Claude Code, Cursor and Gemini CLI. Each skill is written from a system I actually run in production, not from documentation: MongoDB aggregation and cursor streaming, BigQuery ingestion, two-way Google Sheets sync, PM2 server setup, Cloudflare Workers, Postman and Newman API testing, scraping and uptime monitoring. Skills install one at a time or as a full set with a single command, so an agent picks up working patterns instead of guessing.

**[Job-Posting-Alerts](https://github.com/saidixitn/Job-Posting-Alerts)**\
A monitor for structured job postings across many domains. When a feed fails or a JobPosting schema breaks, listings can drop out of Google for Jobs for weeks before anyone notices. This bot checks feeds with lightweight `HEAD` requests instead of downloading them, takes a lock in MongoDB so two scheduled runs never overlap, and compares every run with the one before it. It sends a Telegram message only when a count falls or a schema error appears, so the alerts stay rare enough that people still read them.

**[antigravity-nodejs](https://github.com/saidixitn/antigravity-nodejs)**\
An Express API and a set of focused scripts for working with very large MongoDB collections. It handles schema validation, same-city duplicate clustering with Union-Find, indexing audits that sort listings by whether they are crawled and getting views, and partner revenue reconciliation. Small jobs run against a local database by default, while production clusters are resolved at runtime so no connection string is ever committed. Heavy queries stream through cursors with index hints, which keeps memory flat no matter how big the collection gets.

**[vps-automations](https://github.com/saidixitn/vps-automations)** / **[pm2-vps](https://github.com/saidixitn/pm2-vps)**\
The server layer that keeps everything else running. Instead of loose crontab entries that fail silently, every job is declared in a PM2 ecosystem file with automatic restarts, memory limits and rotated logs. The fleet loads click and view events into BigQuery, syncs daily metrics to Google Sheets, watches domain, SSL and proxy expiry dates, sends email and Telegram digests, exposes a small FastAPI endpoint for health checks, and takes nightly `mongodump` backups for recovery.

**[Python](https://github.com/saidixitn/Python)**\
The everyday toolbox: daily stats pipelines, unique-click analysis, revenue syncs for syndication partners, Sheets-to-BigQuery transfers, expiry audits and generated FAQ content. Each script does one job and takes its configuration from environment variables, so the same code runs locally and on the server, and credentials never end up in Git.

**[daybook](https://github.com/saidixitn/daybook)**\
A daily planner that puts what is happening right now at the top of the screen, with schedule, tasks, check-ins and insights one glance away. It is built with plain HTML, CSS and JavaScript, with no framework and no build step. All data stays in the browser, so it opens instantly, works offline as a PWA, costs nothing to host, and also ships as an Android app through Capacitor. [Live demo](https://daybook-test.vercel.app)

---

### Stack

- **Languages** — Python, JavaScript, SQL, Bash
- **Data** — MongoDB, BigQuery, pandas, Google Sheets API, Search Console API
- **Backend** — Node.js, Express, FastAPI, REST APIs
- **Ops** — Linux, PM2, cron, GitHub Actions, Cloudflare Workers, Postman, Newman
- **Domain** — Google for Jobs, JobPosting structured data, indexing diagnostics, technical SEO

---

### Principles

- **Alert on change, not on state.** A message that repeats every day gets ignored. A message that says something changed gets read.
- **Fix problems at the source.** Clean the data or correct the query instead of adding another layer on top.
- **If it runs every day, a process should run it.** Routine work belongs to a supervised job, not to someone's memory.
- **Stream data, don't load it all.** Cursors and batches keep memory steady as the data grows.
- **Fewer dependencies, less to break.** Plain tools start fast, are easy to debug and stay boring to operate.
