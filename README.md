# Hi, I'm Nathanuel 👋

**Full-stack engineer in New York.** I build production web and mobile apps with React, TypeScript, Node, and PostgreSQL, and I ship them with tests and CI. NYU Computer Science, 2024.

🟢 **Open to full-time software engineering roles** in NYC or remote.

[Portfolio](https://nathanuel0322.github.io/myportfolio/) · [LinkedIn](https://www.linkedin.com/in/nathanueldixon0322) · [Email](mailto:nathanueldixon@gmail.com)

---

## What I've built

### 🎮 [Prestigious Gaming on Wheels Plus](https://github.com/nathanuel0322/pgowp) · [live site](https://prestigiousgamingonwheelsplus.com)
Booking platform for a Queens party business. I replaced a third-party booking service with an in-house flow: packages, add-ons, open-slot rules in New York time, and Stripe deposits.
- Bookings live in **Cloudflare D1** with versioned SQL migrations and explicit states (pending, confirmed, expired, postponed, cancelled).
- Owner and manager dashboard, magic-link sign-in, confirmation emails, daily reminders, and per-person calendar feeds.
- **120 Vitest tests**, 83 of them for the booking API running in the Workers runtime against a local D1 with Stripe faked. GitHub Actions runs them on every push and PR.

`React` `TypeScript` `Cloudflare Workers + D1` `Stripe` `Vitest` `GitHub Actions`

### 🌱 [A Better Impact](https://github.com/nathanuel0322/betterinfluence-showcase) · [live site](https://abetterinfluence.com)
Creator marketplace that pairs climate-minded creators with sustainable and clean energy brands. Creators pledge to keep fossil fuel ads off their channels, then apply to brands' paid campaigns and submit drafts for review. I wrote most of the web app on a team of about six.
- Creators link TikTok and Instagram, and the app pulls their stats from each platform's API with their own token.
- Talent agencies subscribe through **Stripe** to manage a roster of creators.
- Draft videos go straight from the browser to Backblaze B2 with a SHA-1 checksum, so large files never pass through a server.

`React` `TypeScript` `Supabase` `PostgreSQL` `Stripe` `TikTok API` `Instagram Graph API`

### 🎓 [AceWise](https://github.com/nathanuel0322/acewise-showcase)
Career-readiness platform used by students from over 15 NYC schools. Each student follows one path from their interests to a mentor, interactive modules, an internship, and job applications, while instructors and admins track their progress. I wrote most of the web app.
- In-app surveys with real-time notifications raised survey completion by **73%**.
- A slide-based lesson builder, built with a teammate, with text, image, video, and quiz blocks.
- Admins import rosters from Excel or CSV, drag students into groups, and send every student an email invite on save.

`React` `TypeScript` `Supabase` `PostgreSQL` `Netlify Functions` `Backblaze B2`

### 🖥️ [Homelab and Jarvis voice robot](https://github.com/nathanuel0322/homelab-showcase)
A 5-node Proxmox cluster with nightly backups, administered only over Tailscale and Cloudflare Tunnel. It runs Home Assistant, Frigate, local LLMs, and speech services.
- I operate it through Claude Code under a written rulebook: read-only first, backups before changes, and scheduled rollbacks for remote network edits.
- **Jarvis** is a Raspberry Pi voice robot with a fully local speech pipeline. Sensitive actions like unlocking a door need speaker recognition plus a spoken confirmation.

`Proxmox` `Linux` `Docker` `Home Assistant` `Ollama` `Whisper` `Python`

### ⛪ [Fishers of Men](https://github.com/nathanuel0322/FishersofMen)
Find a church nearby, join it, and stay connected. iOS, Android, and web from one Expo Router codebase, with a church map, per-church feeds and live group chat, friends, and a claim-and-approve flow for church leaders. Supabase backs it, with Postgres row-level security on the data.

`React Native` `Expo` `Supabase` `PostgreSQL` `Express`

### ✍️ [copycheck](https://github.com/nathanuel0322/copycheck)
CLI that spellchecks and grammar-checks a repo's user-facing text (JSX, HTML, Markdown, emails) with cspell and a local LanguageTool server, plus a pre-commit hook.

`Node.js` `cspell` `LanguageTool`

---

## Experience

- **AceWise** · Full Stack Developer (2023–2024): career-exploration platform used at 15+ NYC schools. Supabase auth, real-time notifications, and in-app surveys that raised completion by 73%.
- **Mobu** · Full Stack Developer (2022–2023): cross-platform React Native app on Firebase. Fixed 17 crash bugs and cut load time by 80%.

## How I work

I build with AI coding agents every day. I plan the work, write the guardrails down, review what the agent produces, and verify it against the running system before it ships.

## Tech

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?logo=cloudflare&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?logo=vitest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

<details>
<summary><b>Earlier projects</b></summary>

- [aaa](https://github.com/nathanuel0322/aaa): time-clock app for AAA Maintenance workers, with location on each clock-in and an admin view of shifts (in progress)
- [eatfinder](https://github.com/nathanuel0322/eatfinder): finds restaurants near an address ([live](https://eatfinder.netlify.app/))
- [natesecommerce](https://github.com/nathanuel0322/natesecommerce): e-commerce app for buyers and sellers ([live](https://natesecommerce.netlify.app/))
- [TripleATruck](https://github.com/nathanuel0322/TripleATruck): React site for a mobile gaming business

</details>
