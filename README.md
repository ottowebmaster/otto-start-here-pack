<p align="center">
  <img src="assets/banner.png" alt="Otto Start Here pack: your first answer in 5 minutes. Connect one account and see your last 7 days in 5 lines, against your own usual week" width="100%">
</p>

<h3 align="center">Connect Otto and see your last 7 days in 5 lines, in about 5 minutes.<br><sub>Free: the prompts and skills are MIT licensed, and connecting Otto costs nothing.<br>Built and tested on Claude. The prompts also work in ChatGPT with Otto connected.</sub></h3>

<p align="center">
  <a href="https://ottowebmaster.com/mcp"><img src="https://img.shields.io/badge/Connect%20Otto%20to%20Claude-1E9CF3?style=for-the-badge" alt="Connect Otto to Claude"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0b0b0b" alt="MIT license"></a>
  <img src="https://img.shields.io/badge/skills-3-0b0b0b" alt="3 skills">
  <img src="https://img.shields.io/badge/prompts-6-0b0b0b" alt="6 prompts">
  <img src="https://img.shields.io/badge/version-0.1.10-0b0b0b" alt="version 0.1.10">
</p>

---

**TL;DR**

- **What:** 6 prompts and 3 skills that take you from "I signed up" to a first useful answer about your own accounts, in one chat.
- **Why it's different:** no tour and nothing to export. Otto checks what's connected, fixes what's stuck, and judges your week against **your own** usual week, not someone else's benchmark.
- **What you get:** a connection checklist with one link per missing account, your last 7 days in 5 lines, then your first post, written from what already worked for you.
- **Start:** [connect Otto](#1-connect-otto), then say *"set up Otto"*. No install needed for the prompts.
- **Cost:** free. The prompts and skills are MIT licensed, and connecting Otto to Claude or ChatGPT costs nothing. The few steps that need Otto Pro are named under [Good to know](#good-to-know).

## See it

Say *"set up Otto"* and you get a checklist first: what's connected, what's missing, and what's stuck halfway, each with the one thing to do.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/connection-checklist-dark.webp">
  <img src="assets/connection-checklist-light.webp" alt="Otto connection checklist for a demo bike repair shop: Instagram connected, YouTube needs a fix because no channel is selected, website missing, each with a connect link and what to do">
</picture>

In the same reply, as soon as one account has numbers: your last 7 days in five lines, each against your own usual.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/snapshot-dark.webp">
  <img src="assets/snapshot-light.webp" alt="Five-line Instagram snapshot for the demo shop: 19,380 views, 1.6x the usual week of 12,110; best post 9,240 views, 3.0x the usual post of 3,080; weakest post 1,720 views; 14,860 followers; one thing to do this week">
</picture>

<sub>Demo data: Sam's bike repair shop is an invented business, and every handle and number in these screens is made up. Your own run shows your accounts.</sub>

## Quick start

### 1. Connect Otto

Add Otto to Claude (or ChatGPT) from the [Otto connect page](https://ottowebmaster.com/mcp). It takes about a minute. You don't need any account connected yet: the first prompt does that with you.

<img src="assets/add-otto-claude.png" alt="Add Otto to Claude in 3 steps: open ottowebmaster.com/mcp and copy the connector address; in Claude open Customize, then Connectors, name it Otto and paste it; connect, sign in, and say set up Otto. ChatGPT uses the same address." width="100%">

Connecting an account works the same way for every platform:

<img src="assets/connect-steps.png" alt="Connect an account in 3 steps: open the link Otto gives you; sign in and pick your account (Instagram: your Facebook Page and Instagram account; YouTube: your channel; Google: your Analytics property and Search Console site); come back and say done" width="100%">

### 2. Paste the first prompt (nothing to install)

This is prompt 1 from [PROMPTS.md](PROMPTS.md). Paste it into a chat with Otto connected:

<!-- prompt:1 -->
<!-- copy -->
```
Use the otto-start skill. Help me set up Otto. More than one business: ask which first. Several accounts on a platform: list them by name and ask which before any numbers. Check which sources are connected. One connected social account: last 7 full days of views against the usual week (median of the 4 weeks before, each pulled separately; never average reach). Name the account. If the biggest of those four is more than 5 times the smallest, there is no usual week: give this week and the range, and whether they fell or rose. Nearly empty: say so and show the last 28 instead. Then two missing sources that fit the business, each with a connect link and one line on what it unlocks. No link: name it in one line, don't invent one. Nothing selected: give that link and say to choose the account. One next step.
```
<!-- /prompt:1 -->

### 3. Or install the skills

**Claude Code**

```
/plugin marketplace add ottowebmaster/otto-start-here-pack
/plugin install otto-start-here-pack@otto-start-here-pack
```

**Claude.ai or the Claude desktop app:** download the skill zips from the [latest release](https://github.com/ottowebmaster/otto-start-here-pack/releases/latest), then go to Settings → Capabilities → Skills → Upload, one zip per skill.

Then say these, in this order:

1. *"set up Otto"*: the connection checklist and your last 7 days (`otto-start`).
2. *"how did yesterday's posts do"*: a quick daily check (`daily-pulse`).
3. *"make my first post with Otto"*: one finished post, modelled on your best recent one (prompt 5).

## The skills

| Skill | What it does | Ask Claude |
| --- | --- | --- |
| `otto-start` | Gets a new Otto user from "signed up" to a first useful answer. Checks which accounts are connected through the Otto MCP, gives a connect link for each missing one, fixes the common dead ends (signed in but no Page or channel picked, a personal Instagram account, several accounts), then shows the last 7 days in 5 lines against the user's own usual and points to the right next pack. Read-only. | *"set up Otto"* |
| `daily-pulse` | A quick daily check of yesterday's posts through the Otto MCP, shown as a small dashboard: which posts are taking off, which stalled, what to remix today, and anything broken. Same look as the weekly review, scaled down to one day. | *"how did yesterday's posts do"* |
| `brand-brain` | Build and keep a plain `brand/` folder (settings, voice, audience, offer, facts, winners) that every Otto content skill reads, seeded from your real Instagram numbers, comments and website copy pulled through the Otto MCP, and updated when you wrap up a session. Works with a folder (Claude Code, Cowork, desktop) or without one (claude.ai, ChatGPT) via downloadable files and a short brand card. | *"set up my brand"* |




## The prompts

6 prompts that work with nothing installed, in Claude or ChatGPT with Otto connected. Paste prompt 1 first; the full text of each is in [PROMPTS.md](PROMPTS.md).

<!-- prompts-table -->
| # | Prompt | What you get |
| --- | --- | --- |
| 1 | Set up Otto with me | Every account connected, in order, with a link for each. |
| 2 | "I can't see my Instagram" | The exact fix, step by step. |
| 3 | My last 7 days in 5 lines | A first snapshot of whatever you just connected. |
| 4 | What can Otto do for my business? | A short list of what Otto can do with the accounts you have. |
| 5 | Make my first post with Otto | One finished post, modelled on what has already worked for you. |
| 6 | Remember my business | A brand card Claude reuses so you never repeat yourself. |
<!-- /prompts-table -->

## Good to know

- **Read-only by default.** Nothing here posts, replies, schedules or changes ads. Connecting an account happens only through a link you open yourself.
- **What needs Otto Pro:** posting, scheduling, comment auto-replies and the Otto app. In this pack that's one step: when your first post is ready, Otto Pro can post or schedule it for you; on other plans, you copy it and post it yourself. Everything else works on any plan.
- **Your numbers, your usual.** Every comparison is against your own recent weeks and posts. When there's too little data to judge, it says so instead of guessing.
- **Visuals are made in code.** No AI-generated images or faces.

## FAQ

<details>
<summary><b>Do I need an Otto account?</b></summary>

Yes. The prompts and skills read your accounts through Otto, so you need an Otto account added to Claude or ChatGPT. You don't need anything connected yet: prompt 1 (or *"set up Otto"*) checks what's there and gives you a link for each account that's missing. Connecting Otto and reading your accounts is free on every plan.
</details>

<details>
<summary><b>I connected Instagram but Otto can't see it. What's wrong?</b></summary>

Usually one of three things: it's a personal account, it isn't linked to a Facebook Page, or it's linked but not selected in Otto. Paste prompt 2 or say *"I can't see my Instagram"*. Otto lists the Instagram accounts it can see and tells you if yours is linked but not selected. If yours isn't in the list, it is one of the first two. The fix:

<img src="assets/instagram-fix.png" alt="Don't see your Instagram in Otto? Three steps: switch to a Business or Creator account in the Instagram app; link it to your Facebook Page; open the Instagram link from Otto and tick both the Page and the Instagram account" width="100%">
</details>

<details>
<summary><b>Will it post anything or change my accounts?</b></summary>

No. It only reads. Your first post comes back as text and a description of the image or video, with the steps to post it yourself. On Otto Pro, Otto can post or schedule it once you say yes.
</details>

<details>
<summary><b>I only post now and then. Will the snapshot still work?</b></summary>

Yes. With small numbers it shows counts instead of percentages, and with too few posts it says it's too early to call a usual post. If you haven't posted for two weeks, the one thing to do is to post again, modelled on your most-viewed recent post.
</details>

<details>
<summary><b>I run more than one business in Otto.</b></summary>

It lists them and asks which one first, once, then sticks to it for the rest of the chat. The same goes for several Instagram accounts or channels: it asks before showing any numbers.
</details>

<details>
<summary><b>What do I do after the first answer?</b></summary>

Otto asks what you want it to make and points you to the pack that does it: Instagram, YouTube, a Facebook Page, your website, or your ads. To keep your voice, offer and best posts for next time, say *"set up my brand"*.
</details>

<details>
<summary><b>Is the Start Here pack free?</b></summary>

Yes. The prompts and skills are free and MIT licensed, and connecting Otto and reading your accounts is free on every plan. Posting, scheduling, comment auto-replies, the Otto app, and changing an ad, a budget or an audience through Otto are Otto Pro.
</details>

<details>
<summary><b>What can Otto see once it's connected?</b></summary>

Only the accounts you connected and picked when you signed in. This pack reads them; it doesn't post, reply, schedule or change ads. Connecting an account only happens through a link you open yourself.
</details>

<details>
<summary><b>Is there a limit on Otto's free plan?</b></summary>

Yes. Without a paid Otto plan, Otto answers up to 25 data reads per workspace in any 24 hours. Checking what's connected doesn't count, and one prompt can use several reads. When they're used up, Otto says so, and reads come back as the 24 hours pass. Paid Otto plans raise or remove the limit.
</details>

<details>
<summary><b>Which Claude plan do I need?</b></summary>

Any plan, including Free. Claude lets Free, Pro, Max, Team and Enterprise accounts upload skills and add a custom connector such as Otto. Skills need code execution switched on in Claude's settings. The Free plan allows one custom connector, and Otto can be that one. On Team and Enterprise, an owner adds the connector for the organization first.
</details>

<details>
<summary><b>Does it work in ChatGPT, and do I need Claude Code?</b></summary>

The prompts work in Claude or ChatGPT with Otto connected, with nothing to install. The skills are for Claude, and you don't need Claude Code: in claude.ai or the desktop app, download the skill zips from the latest release and upload each one in Settings, Capabilities, Skills. In Claude Code, the two install commands above add the whole pack.
</details>

## License

MIT. Made by [Otto Webmaster](https://ottowebmaster.com). More packs and skills: every public Otto repo is at [github.com/ottowebmaster](https://github.com/ottowebmaster).
