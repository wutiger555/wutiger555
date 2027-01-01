<div align="center">
  <img src="assets/header.svg" width="100%" alt="Max Wu — technical PM by day, product builder by night"/>
</div>

<div align="center">

<a href="https://nextcup.tw"><img src="https://img.shields.io/badge/NextCup-nextcup.tw-C4622D?style=for-the-badge&logo=buymeacoffee&logoColor=white"/></a>
<a href="https://hairloop.app"><img src="https://img.shields.io/badge/HAIRLOOP-hairloop.app-8A5A38?style=for-the-badge&logo=apple&logoColor=white"/></a>
<a href="https://picklemastertw.com"><img src="https://img.shields.io/badge/Picklemaster-picklemastertw.com-2A7A52?style=for-the-badge"/></a>
<br/>
<a href="https://www.linkedin.com/in/%E8%87%AA%E5%9B%9E-%E5%90%B3-532109151/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://medium.com/wuthmax"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white"/></a>
<a href="mailto:wuthmax@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<img src="https://komarev.com/ghpvc/?username=wutiger555&label=views&color=5646ff&style=for-the-badge"/>

</div>

<br/>

I'm a backend engineer turned PMP-certified technical PM. By day I keep complex software projects on track. By night I build products end to end: design, code, infra, launch, support.

The night work happens with AI coding agents beside me, which is how one person keeps three products moving.

| | What it is | Where it stands · Jan 2027 |
|---|---|---|
| ☕ **[NextCup](#-nextcup)** | Free 1:1 coffee chats with people who've walked your path | **Live** · 2,100+ members · iOS app heading to App Store review |
| 💇 **[HAIRLOOP](#-hairloop-髮續)** | An iPhone studio for hair stylists | **TestFlight** (internal) · backend and site in production |
| 🏓 **[Pickleball Gang](#-pickleball-gang-匹克球硬邦幫)** | One-thumb pickleball with online doubles | **TestFlight** (internal) · public beta in Apple review |
| 📐 **[Modelling lab](#-3d-modelling-and-building-analysis)** | Drawings and open data turned into 3D you can question | **In development** · private build |

<br/>

## ☕ NextCup

<a href="https://nextcup.tw"><img src="assets/nextcup.webp" width="100%" alt="NextCup — invite-only coffee chat community"/></a>

An invite-only, completely free platform that matches people at a career crossroads (job search, career switch, going abroad, grad school, MBA or PhD) with seniors who've been there, one real conversation at a time.

<table>
<tr>
<td align="center" width="25%"><b>2,148</b><br/><sub>members</sub></td>
<td align="center" width="25%"><b>229</b><br/><sub>coffee chats completed</sub></td>
<td align="center" width="25%"><b>195 days</b><br/><sub>from member #1 to #2,000</sub></td>
<td align="center" width="25%"><b>600+</b><br/><sub>releases shipped</sub></td>
</tr>
</table>
<p align="center"><sub>As of 1 Jan 2027, from the public <a href="https://nextcup.tw/2000">milestone page</a></sub></p>

<table>
<tr>
<td width="34%" valign="top"><img src="assets/nc-match.gif" width="100%" alt="AI match narrowing 316 mentors down to 4"/><br/><sub>Design prototype of the wait animation · fictional profiles</sub></td>
<td valign="top">

### AI match, in the iOS app

Say who you're looking for in one sentence, e.g. *"I do semiconductor process work in Hsinchu and want to become a PM abroad"*. You get **4 mentors you can book**: 3 close matches and 1 deliberate pick from an under-seen field.

- **The model chooses, it doesn't write.** Each reason quotes a sentence from the mentor's own profile, so nothing about a person is made up.
- **Retrieval is self-hosted.** EmbeddingGemma-300m on my own server replaced a hosted embedding API and vector database. I ran both side by side on 36 blind-scored queries first: same match quality, one less outside dependency.
- **Measured before it shipped.** 78/78 on the eval set, 9.6 s median end to end.
- **Consent first.** The app asks before any text goes to an AI provider, and you can revoke it.

</td>
</tr>
</table>

```mermaid
flowchart LR
    A["One sentence"] --> B["Input check"]
    B --> C["LLM extracts intent<br/>role · place · school · 'not…'"]
    C --> D["Vector search<br/>EmbeddingGemma"]
    C --> E["Rules<br/>hard conditions + fit score"]
    D --> F["Top 20"]
    E --> F
    F --> G["LLM re-rank"]
    G --> H["3 close + 1 wildcard<br/>quoted reasons"]
```

### Pro window · a page worth sharing

<img src="assets/nc-window.webp" width="100%" alt="Four Pro window templates: badge, card, cover and poster"/>

Every mentor gets a public page with live open slots, in four templates. The badge is a real 3D lanyard: drag it or tilt the phone and it swings. <sub>(fictional profile shown)</sub>

<details>
<summary><b>🔧 Under the hood</b></summary>
<br/>

- **Booking engine**: slots, rescheduling and expiry, with Google Meet rooms created automatically. If nobody answers, it suggests other mentors on the same topic instead of leaving you waiting.
- **Coffee beans**: a non-transferable credit that keeps requests meaningful without charging anyone.
- **Resilience**: continuous off-site backups and a standby site, with the failover actually rehearsed.
- **Trust and safety**: report, block, content filtering, and account deletion that also revokes the Apple sign-in token.
- **Speed and reach**: explore page tuned from 4.8 s to 0.17 s, fully bilingual (zh / en), SEO plus GEO (`llms.txt`).

**Web** React 19 · TypeScript · Vite · Tailwind v4 · TanStack Query<br/>
**iOS** Expo SDK 58 · React Native 0.88 · expo-router<br/>
**Backend** PocketBase · Cloudflare · PostHog

</details>

<p>
<a href="https://nextcup.tw"><img src="https://img.shields.io/badge/Visit-nextcup.tw-2B1E16?style=flat-square"/></a>
<a href="https://nextcup.tw/en"><img src="https://img.shields.io/badge/English-nextcup.tw%2Fen-C4622D?style=flat-square"/></a>
</p>

<br/>

## 💇 HAIRLOOP 髮續

<a href="https://hairloop.app"><img src="assets/hairloop.webp" width="100%" alt="HAIRLOOP — iPhone studio for hair stylists"/></a>

*為髮型設計師做的 iPhone 工具。從客人約進來，到下一次回來。* Built for stylists who live on regulars, it follows a client from booking to the next visit.

<img src="assets/hl-day.webp" width="100%" alt="A client's visit in five screens: book, time, capture, hand over, return"/>

<table>
<tr>
<td width="34%" valign="top"><img src="assets/hl-360.gif" width="100%" alt="guided five-angle capture"/></td>
<td valign="top">

### A camera that knows how to photograph hair

Before-and-after photos only help if the angle matches, so the app does the matching.

- Five guided angles, and the shutter fires by itself once **angle, light and steadiness** all hold for 0.6 s
- Last visit's silhouette is overlaid so this one lines up
- Background removal and alignment run **on the iPhone** with Vision and CoreMotion

</td>
</tr>
</table>

### The rest of the chair

- **Safety**: client allergies are checked against dye ingredients such as PPD, and bleach history is asked before colour
- **Product shelf**: 271 professional products from 61 brands, ready to log in a formula
- **Timers**: colour and perm countdowns run side by side, on the Lock Screen and in the Dynamic Island
- **Client card**: opens from a QR code or LINE, no install needed; the formula stays private to the stylist

<details>
<summary><b>🔧 Under the hood</b></summary>
<br/>

- **Swift packages with a hard boundary**: `HairCore` (image geometry) and `HairKit` (business rules) depend only on Foundation, so they're tested on Linux without a Mac. The app layer stays thin.
- **Works offline**: capture and notes are saved on the phone first and resent when the network is back.
- **One API contract**: OpenAPI generates the server types, and local tests run on PGlite, a real Postgres in-process.
- **Around 900 automated tests**, and daily backups whose restore has been rehearsed.
- **Almost no third-party code** in the iOS app: Vision, ActivityKit, AlarmKit and Liquid Glass come from the system.

SwiftUI · Swift 6 · iOS 26 · Hono on Cloudflare Workers · Supabase Postgres (Tokyo) · LINE Login and messaging

</details>

<p>
<a href="https://hairloop.app"><img src="https://img.shields.io/badge/Visit-hairloop.app-2A211B?style=flat-square"/></a>
<a href="https://hairloop.app/guide"><img src="https://img.shields.io/badge/Handbook-hairloop.app%2Fguide-A5633A?style=flat-square"/></a>
</p>

<br/>

## 🏓 Pickleball Gang 匹克球硬邦幫

<a href="https://picklemastertw.com/pickle-gang/"><img src="assets/picklegang.webp" width="100%" alt="Pickleball Gang — iOS pickleball game"/></a>

A vertical, one-thumb iOS game with the real rulebook: two-bounce, kitchen volleys, serve diagonals, and the shots people actually argue about, like the Erne and the around-the-post.

<table>
<tr>
<td align="center" width="33%"><img src="assets/pg-fire.webp" width="100%" alt="Charged fire special in the night arena"/><br/><sub>🔥 Night arena · charged special</sub></td>
<td align="center" width="33%"><img src="assets/pg-atp.webp" width="100%" alt="Around-the-post shot at the riverside courts"/><br/><sub>↪️ Riverside · around-the-post</sub></td>
<td align="center" width="33%"><img src="assets/pg-duo.webp" width="100%" alt="Doubles at Taichung Station"/><br/><sub>👥 Taichung Station · doubles at the net</sub></td>
</tr>
</table>
<p align="center"><sub>Rendered straight from the Godot build, bot vs bot</sub></p>

### Seven venues, six of them real

<img src="assets/pg-courts.webp" width="100%" alt="Tour of the in-game courts"/>

Taipei's Rose Garden, a Xinyi rooftop and Youth Park; the riverside courts at Metropolitan Park; the solar-roofed courts in Lukang; the second floor of Taichung Station; and one night arena I made up. Blender and Python scripts generate every one of them.

### Swings without motion capture

<img src="assets/pg-motion.webp" width="100%" alt="Two-handed backhand broken down: hips, then chest, then paddle head"/>

I wrote the motion tool myself. This two-handed backhand fires in the order a coach would ask for: **髖 hips** peak 0.083 s before contact, **胸 chest** at 0.033 s, **拍頭 paddle head** at 0.013 s. All 196 clips are checked frame by frame for clothing that clips through the body and feet that slide.

<details>
<summary><b>🔧 Under the hood</b></summary>
<br/>

```mermaid
flowchart LR
    P["iPhones<br/>no account needed"] --> W["Cloudflare Worker<br/>matchmaking"]
    W --> G["Headless Godot<br/>authoritative match"]
    B["Bots<br/>fill empty seats"] --> G
    G -->|"state, with reconnect"| P
```

- **Deterministic simulation**: the same seed always plays the same match, which makes physics bugs reproducible.
- **Server-authoritative doubles**: the server runs the same game code as the phone, and you play a bot while you queue.
- **Around-the-post physics** verified over 1,632 contact points.
- **Modes**: singles, doubles, an 8-player knockout world tour, skill drills, and rated matches with Game Center.
- **Gear nerdery**: 14 paddles with adjustable core thickness and weight, plus first-person paddle cleaning and grip wrapping.
- **Replays**: TV-style landing review, and slow-motion highlights you can export as vertical video.

Godot 4.7 · GDScript · Blender · Python · Cloudflare Workers · Game Center · iCloud

</details>

<br/>

## 🌏 The pickleball universe around it

<a href="https://picklemastertw.com"><img src="assets/picklemaster.webp" width="100%" alt="Picklemaster Taiwan home page and court map"/></a>

- 🗺️ **[Picklemaster Taiwan](https://picklemastertw.com)** · [source](https://github.com/wutiger555/picklemaster-tw): rebuilt in January 2027 as one 3D court world. 231 courts with open-now and weather, walk-in 3D venues, technique breakdowns, scoring and bracket tools, and a [web game](https://picklemastertw.com/game). Selected court and player models are free to download under CC BY 4.0.
- 🤝 **[PIKYOO 匹友](https://pikyoo.vercel.app)**: find a court, a coach or a game. A working demo on sample data for now.

<br/>

## 📐 3D modelling and building analysis

My other deep end, done with a Taiwanese maker of entrance flooring: turn a flat drawing and a street address into something you can walk around, cut open and question.

<img src="assets/bim-film.webp" width="100%" alt="A 2D profile drawing becomes an aluminium extrusion, then carpet fibres, falling grit, and the mat rolling up"/>

**One drawing in, everything out.** The part is rebuilt in Python from the vector lines of its 2D drawing. That single parametric model exports to engineering CAD (STEP), the browser (GLB) and this film. Tests lay the model back over the original drawing and check that no two parts collide.

**No scene was placed by hand.** Every carpet fibre is a real curve, the grit is simulated against the true cross-section, and the edit, score and voice-over are scripts too.

<img src="assets/bim-steps.webp" width="100%" alt="Three views: a 3D map of Taiwan, a generated building entrance, and a cross-section"/>

**Reading a building from open data.** For each site it pulls 30-year rainfall, distance to the sea, nearby roads, green space and construction, then rates water, grit and foot traffic. The rules are fixed and every rating shows its reasons, so you can argue with it. It then draws an entrance to match: trees where there's a park, cones where there's a building site.

**Green-building thinking, early.** Entrance design earns attention in LEED, WELL and Fitwel because dirt stopped at the door never becomes indoor dust. The tools check things like the common 3 m walk-off length while the layout is still easy to change.

**Where it's heading**: swapping assumptions for on-site measurements, so a model keeps learning from the real building, and producing the drawings and evidence a green-building submission asks for.

<sub>Ratings are estimates from public data, not site surveys or certification results. Map data © OpenStreetMap contributors (ODbL) · Sentinel-2 cloudless 2016 by EOX (CC BY 4.0) · shoe scan from Google Scanned Objects (CC BY 4.0, modified)</sub>

<br/>

## 🗂️ AI for project management, with the evidence attached

A language model will happily write a confident status update from a misheard number. So I designed a project-management workflow around one question: **how do you know that's true?** AI does the listening, searching and drafting. Every claim keeps its source, and a person makes the call.

### The whole system on one page

<img src="assets/pm-arch.webp" width="100%" alt="Animated architecture: speech, documents and tasks are made checkable, remembered as topic pages, used to answer, draft and watch, then pass an automatic check, a fresh reviewer and a person before going out"/>

Follow the dots. Information comes in at the top left, gets checked, and is remembered by topic. Drafts leave through three gates at the bottom. The two dashed lines do the teaching: weak drafts are sent back, and a person's corrections become standing rules.

### 🎧 Hear it twice

<img src="assets/pm-speech.webp" width="100%" alt="Two speech models transcribe one clip; they disagree on fifteen or fifty, and a person settles it"/>

Two different speech models, primed with the topic's vocabulary, transcribe the same clip. A script lists every number they disagree on and every spot where a model got stuck in a loop. Open items from last time are looked up in the new notes, so nothing quietly drops off.

### ⚖️ Know which source wins

<img src="assets/pm-weigh.webp" width="100%" alt="Four scattered sources are ranked, the answer cites the top two, and the conflicting remark is shown separately"/>

Ask a question and the answer arrives with citations. A written record beats a meeting decision, which beats a passing remark, which beats the AI's own inference. When sources disagree, you see the disagreement.

### 🏓 See whose move it is

<img src="assets/pm-board.webp" width="100%" alt="A board replays twelve days: cards move between three groups, one turns amber after eight days, another unlocks when its prerequisite is done"/>

Most boards show status. This one shows who has the ball and for how long. When a prerequisite finishes, whatever was waiting on it is marked ready.

### 🔍 Three gates before anything goes out

<img src="assets/pm-gate.webp" width="100%" alt="A draft is scanned by a script, then by a reviewer, corrected twice, and approved by a person"/>

A script catches banned phrases and formatting. Then a fresh agent gets only the finished piece and the rules, none of the reasoning behind it, and hunts for claims without a source. A person has the last word.

<details>
<summary><b>More moving parts: stale-picture alerts, the daily rhythm, and one update from start to finish</b></summary>
<br/>

**When a source changes, everything built on it raises a hand.** Charts and summaries remember what they were based on, and ask to be checked again when it moves.

<img src="assets/pm-stale.webp" width="100%" alt="A signed plan changes; the picture, chart and summary based on it are flagged, then checked one by one"/>

**It tidies up before the day starts.** Each session is condensed to one page, and the next one opens with a short map instead of the whole archive.

<img src="assets/pm-day.webp" width="100%" alt="A day from before dawn to evening: overnight tidy-up, a session opening with a short map, and a correction saved as a rule"/>

**One update, start to finish**

```mermaid
sequenceDiagram
    actor P as Person
    participant A as Drafting agent
    participant K as Topic pages
    participant C as Auto check
    participant R as Fresh reviewer
    P->>A: What changed this week?
    A->>K: Search by topic
    K-->>A: Facts with source and rank
    A->>C: Draft
    C-->>A: Banned phrase, fix it
    A->>C: Draft 2
    C->>R: Result and rules only
    R-->>A: One claim has no source
    A->>R: Source added
    R->>P: Ready to read
    P->>K: Correction saved as a rule
    P->>P: Approve and send
```

**Rules first, language model second.** "Who should look at this?" starts with a transparent scoring model anyone can read and adjust. The language model adds judgement on top, and if it's unavailable the rules still answer.

</details>

<sub>The method is described in general terms. Everything pictured is invented: a fictional project, opening a town library.</sub>

<br/>

## 🛠️ Tools I built for my own workflow

<table>
<tr>
<td width="96" align="center"><img src="https://raw.githubusercontent.com/wutiger555/quick-dispatch-for-redmine/main/src/assets/icon128.png" width="64"/></td>
<td>

**[Quick Dispatch for Redmine](https://github.com/wutiger555/quick-dispatch-for-redmine)**: a Chrome extension (MV3) that adds what Redmine is missing: bulk dispatch, personal watch lists, a "my issues" overview, pre-dispatch checks and an XML/JSON diff viewer. No server, no analytics, available in English and 繁中.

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
    2022-now  : Technical PM : Complex software delivery
    2025-now  : Indie builder : NextCup, HAIRLOOP, Pickleball Gang, Picklemaster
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
