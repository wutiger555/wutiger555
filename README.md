<div align="center">
  <img src="assets/header.svg" width="100%" alt="Max Wu — technical PM by day, product builder by night"/>
</div>

<div align="center">

<a href="https://nextcup.tw"><img src="https://img.shields.io/badge/NextCup-nextcup.tw-C4622D?style=for-the-badge&logo=buymeacoffee&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/%E8%87%AA%E5%9B%9E-%E5%90%B3-532109151/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://medium.com/wuthmax"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"/></a>
<a href="mailto:wuthmax@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=wutiger555&label=views&color=5646ff&style=for-the-badge"/>

</div>

<br/>

I'm a backend engineer turned PMP-certified technical PM. By day I coordinate vendors, test cycles and go-lives on a large core-banking transformation in Taiwan. By night I build products end to end: design, code, infra, launch, support.

These days most of that happens with AI coding agents beside me, which is how one person keeps three products moving.

<br/>

## ☕ Now shipping

<a href="https://nextcup.tw"><img src="assets/nextcup.png" width="100%" alt="NextCup — invite-only coffee chat community"/></a>

> [!NOTE]
> **NextCup** is my main project. It's an invite-only, completely free Coffee Chat platform that matches people at a career crossroads (job search, career switch, going abroad, grad school, MBA or PhD) with industry seniors who've been there, one real 1:1 conversation at a time. Public since May 2026 and **600+ releases** in.

<table>
<tr>
<td width="34%" valign="top"><img src="assets/nc-match.gif" width="100%" alt="NextCup 推薦: from 316 mentors down to 4"/><br/><sub>Prototype of the v2 wait animation · fictional demo profiles</sub></td>
<td valign="top">

### ✨ New: 推薦 · AI match

Describe the senior you're looking for in one sentence, e.g. *"I do semiconductor process work in Hsinchu and want to become a PM abroad"*, and NextCup comes back with **4 mentors you can book**. That's 3 close matches plus 1 deliberate wildcard from an under-seen field, and each comes with a one-line reason built from their real profile.

The wait animation tracks the real backend stages:

1. **讀你寫的**: intent extraction underlines what it understood, and the tags drop out
2. **翻檔案**: hybrid vector + rule retrieval, then conditional filters, narrow 316 profiles down to the top 20
3. **細讀挑人**: an LLM re-ranks those 20 (the lens keeps moving for as long as the server needs)
4. **找到了**: the 4 picks surface as real faces and fly into their result cards

<sub>MongoDB Atlas vector search ↔ on-prem EmbeddingGemma · LLM re-rank · conditions for company, city, school, language, seniority and "not…" · 78/78 eval</sub>

</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">

**What's inside**
- Fit-based explore page tuned from 4.8 s to 0.17 s
- Booking, rescheduling and auto-expiry with **Google Meet** spaces created automatically
- A non-transferable "coffee bean" credit system that keeps bookings meaningful
- AI résumé reading, shareable mentor cards with QR and OG images, and an admin console with 15 tabs
- Bilingual (zh / en), SEO plus GEO (`llms.txt`), with a **drilled disaster-recovery failover**

</td>
<td width="50%" valign="top">

**Stack**

<img src="https://skillicons.dev/icons?i=react,ts,vite,tailwind,cloudflare,nginx,linux&perline=7" height="40"/>

React 19 · TypeScript · Vite · Tailwind v4 · TanStack Query · PocketBase hooks · Caddy + Cloudflare Tunnel · PostHog

<br/>

<a href="https://nextcup.tw"><img src="https://img.shields.io/badge/Visit-nextcup.tw-2B1E16?style=flat-square"/></a>
<a href="https://nextcup.tw/en"><img src="https://img.shields.io/badge/English-nextcup.tw%2Fen-C4622D?style=flat-square"/></a>

</td>
</tr>
</table>

<br/>

<img src="assets/hairloop.png" width="100%" alt="HAIRLOOP — iPhone tool for hair stylists"/>

<table>
<tr>
<td width="34%" valign="top"><img src="assets/hl-360.gif" width="100%" alt="guided 360° capture"/></td>
<td valign="top">

**髮續 HAIRLOOP**: *為髮型設計師做的 iPhone 工具。從客人約進來，到下一次回來。*

It's built for stylists who live on regulars, and it follows a stylist's whole day:

- **接預約**: clients book from your public page with LINE login, and you confirm, decline or offer another time
- **到店開工**: the moment she sits down you see last time's photos, services, formula and allergies
- **服務與計時**: colour and perm countdowns run side by side while you take the next client
- **剪完交付**: guided 5-angle capture (back → right → front-right → front → left); the formula stays private, and the client card goes to her LINE with no app install needed
- **回訪提醒**: "due back, not booked yet", with messages pre-written in your own voice

<img src="https://skillicons.dev/icons?i=swift,ts,cloudflare,supabase,postgres&perline=5" height="32"/><br/>
<sub>SwiftUI (Swift 6, iOS 26) · Vision · Hono on Cloudflare Workers · Supabase Tokyo · in TestFlight with partner stylists</sub>

</td>
</tr>
</table>

<br/>

<img src="assets/picklegang.png" width="100%" alt="Pickleball Gang — iOS pickleball game"/>

<table>
<tr>
<td align="center" width="33%"><img src="assets/pg-xinyi.gif" width="100%" alt="Xinyi rooftop: special shot"/><br/><sub>🏙️ Xinyi rooftop · inferno special</sub></td>
<td align="center" width="33%"><img src="assets/pg-rosegarden.gif" width="100%" alt="Taipei Rose Garden: smash and replay"/><br/><sub>🌹 Taipei Rose Garden · smash + replay</sub></td>
<td align="center" width="33%"><img src="assets/pg-arena.gif" width="100%" alt="Night arena: special FX"/><br/><sub>🏟️ Night arena · FX lab</sub></td>
</tr>
</table>
<p align="center"><sub>Captured straight from the Godot build (bot vs bot)</sub></p>

**匹克球硬邦幫 Pickleball Gang** is a vertical, one-thumb iOS pickleball game. You play on real Taipei courts against a roster of parody pros, with the full rulebook enforced: two-bounce, kitchen volleys, serve diagonals. Matches get broadcast-style SUPER / SMASH / PERFECT callouts, slow-mo replays, a hawk-eye review and a charged **inferno drive** special. Every model and texture (players, paddles, venues) is generated from Blender and Python scripts.

<img src="https://skillicons.dev/icons?i=godot,blender,py,cloudflare&perline=4" height="32"/>

It's part of a small pickleball universe I'm building:
- 🏓 **[Picklemaster Taiwan](https://picklemastertw.com)**: Taiwan's pickleball hub with a 231-court map, the 2026 tournament calendar, a glossary, and a [playable web game](https://picklemastertw.com/game)
- 🤝 **[PIKYOO 匹友](https://pikyoo.vercel.app)**: find a court, a coach or a game, with LINE login and TWQR payments

<br/>

## 🛠️ Tools I built for my own workflow

<table>
<tr>
<td width="96" align="center"><img src="https://raw.githubusercontent.com/wutiger555/quick-dispatch-for-redmine/main/src/assets/icon128.png" width="64"/></td>
<td>

**[Quick Dispatch for Redmine](https://github.com/wutiger555/quick-dispatch-for-redmine)**: a Chrome extension (MV3) that adds what Redmine is missing: bulk dispatch, personal watch lists, a "my issues" overview, pre-dispatch checks and an XML/JSON diff viewer. No server, no analytics, available in English and 繁中.

</td>
</tr>
<tr>
<td width="96" align="center">🤖</td>
<td>

**Agent-driven PM automation**: local meeting-minutes pipelines, issue-tracker dashboards and weekly digests pushed to LINE. The repetitive half of project management, handed to scripts and coding agents.

</td>
</tr>
</table>

<br/>

## ⚡ Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,swift,py,go,nodejs,vite,tailwind&perline=8"/><br/>
  <img src="https://skillicons.dev/icons?i=supabase,firebase,postgres,cloudflare,vercel,docker,githubactions,godot&perline=8"/><br/>
  <img src="https://skillicons.dev/icons?i=figma,blender,linux,git,vscode,notion,obsidian&perline=7"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
  <img src="https://img.shields.io/badge/Codex-000000?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white"/>
  <img src="https://img.shields.io/badge/PMP®_certified-5646ff?style=flat-square"/>
  <img src="https://img.shields.io/badge/Redmine_·_JIRA-B32024?style=flat-square&logo=redmine&logoColor=white"/>
</p>

<br/>

<details>
<summary><b>📦 Earlier projects</b></summary>
<br/>

| | |
|---|---|
| 🫧 **Bubly** | An AI social companion that remembers birthdays, hobbies and gift ideas, and drafts the message for you. React Native (Expo) + Firebase. My first App Store launch. |
| 🌅 **[Aura](https://github.com/wutiger555/Aura-Your-Ambiance-Share-APP)** | Shared ambiance for long-distance couples: live weather, time zone and mood in one view. Built for my own long-distance relationship. |
| 📸 **[Topicture](https://github.com/wutiger555/Topicture)** | Daily themed photo challenges. My first deep dive into native iOS (Swift, SwiftUI, Firebase). |

</details>

<details>
<summary><b>🧭 Path so far</b></summary>
<br/>

```mermaid
timeline
    2019-2021 : Backend engineer : APIs and microservices
    2021-2022 : PMP and first teams : Bridging tech and business
    2022-now  : Technical consultant / PM : Core-banking transformation, vendors, go-lives
    2025-now  : Indie builder : NextCup, HAIRLOOP, Pickleball Gang
```

</details>

<br/>

## 🤝 Let's connect

<a href="https://www.linkedin.com/in/%E8%87%AA%E5%9B%9E-%E5%90%B3-532109151/"><img src="assets/connect.svg" width="100%" alt="Connect with Max Wu on LinkedIn"/></a>

<p align="center">
  <a href="https://www.linkedin.com/in/%E8%87%AA%E5%9B%9E-%E5%90%B3-532109151/"><img src="https://img.shields.io/badge/LinkedIn-Max_Wu-0A66C2?style=for-the-badge"/></a>
  <a href="mailto:wuthmax@gmail.com"><img src="https://img.shields.io/badge/Email-wuthmax@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://medium.com/wuthmax"><img src="https://img.shields.io/badge/Medium-@wuthmax-12100E?style=for-the-badge&logo=medium&logoColor=white"/></a>
  <a href="https://nextcup.tw"><img src="https://img.shields.io/badge/Coffee_chat-nextcup.tw-C4622D?style=for-the-badge&logo=buymeacoffee&logoColor=white"/></a>
</p>

<br/>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wutiger555/wutiger555/output/snake-dark.svg"/>
    <img src="https://raw.githubusercontent.com/wutiger555/wutiger555/output/snake-light.svg" width="100%" alt="contribution snake"/>
  </picture>
</p>

<p align="center"><sub>Coffee chats welcome. The easiest way to find me is on <a href="https://nextcup.tw">NextCup</a> ☕</sub></p>
