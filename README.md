<div align="center">

# TokMeter

**Your AI usage, always at a glance in your menu bar.**

What did I just use? What did I just spend? How much have I got left? Should I push or slow down? TokMeter keeps the answers in one simple dropdown — only the tools you use, and only the ones you want to see.

[![macOS](https://img.shields.io/badge/macOS-13.0%2B-black?style=flat-square&logo=apple)](https://github.com/Jbsorge/TokMeter-app/releases/latest)
[![License](https://img.shields.io/badge/license-Proprietary-blue?style=flat-square)](#license)
[![Download](https://img.shields.io/badge/Download-Free-brightgreen?style=flat-square)](https://github.com/Jbsorge/TokMeter-app/releases/latest)
[**Download TokMeter**](#download) · [**See Features**](#features) · [**OpenClaw Support**](#tokmeter--openclaw--ai-agents)


</div>

---
## What's new in 0.2.8: all your accounts, your way

- **All your Claude accounts, side by side.** Work and personal Claude subscriptions each get their own figures. TokMeter can spot Claude sign-ins already saved on your Mac and **asks before showing them**: "Spotted 2 more Claude sign-ins". Signed in to the same subscription twice? It shows once, with its sign-in count, and is checked once. **ChatGPT accounts are next.**

- **Name your accounts.** Call an account Work, Personal or anything you like. The menu bar keeps it short: **C** for one Claude account, **C1** and **C2** when you have two. The dropdown shows **Work [C1]**, so you always know which is which.

- **Your menu bar, your way.** A new Settings window lets you choose **up to four figures** for the menu bar, put them in your order, and drag the dropdown's cards into your order under Card order. **Hide what you don't need**; its history is kept. Right-click, or press and hold, the TokMeter figures to jump straight there.

- **Find what's new.** For two weeks after updating in TokMeter, **click "What's new in 0.2.8"** near the top of the dropdown. It opens a What's new page in Settings with each new feature and where to find it.

- **Snails 🐌🐌🐌 and rockets 🚀🚀🚀: your weekly pace at a glance.** With suitable history, the weekly line tells you where you're heading three days into your allowance window. Without that history, TokMeter waits until its first reading in the window is three days old.<br>
  **Snails 🐌🐌🐌:** you're on course to leave plenty unused. You have plenty of room: use it, and maximise your allowance usage.<br>
  **Rockets 🚀🚀:** you're on course to use most of it, and three rockets 🚀🚀🚀 mean you'll hit your limit before the reset.<br>
  Hover over them for a short explanation. Prefer plain numbers? Switch off "Weekly pace nudges 🐌 🚀" in the dropdown's Settings section.

- **Your main Claude history stays with you.** After updating, TokMeter links your earlier main-Claude history to the account proved by its first new reading, **even after a long gap**. The old files stay untouched; extra sign-ins keep their own history.

- **Forecast and reality, clearly apart.** On the timeline, your real reading is a solid dot. When you're on course, the forecast is a **hollow ring** with its own "~" value; a red dot marks when you'd reach your limit.

  <p align="center"><img src="images/0.2.8/forecast-on-course.png" width="400" alt="On course: the solid white dot is your latest reading; the dashed line and hollow ring show the forecast, about 20% used by the reset."><br><em>On course: the solid white dot is your latest reading; the dashed line and hollow ring show the forecast, about 20% used by the reset.</em></p>

  <p align="center"><img src="images/0.2.8/forecast-hits-limit.png" width="400" alt="Heading for the limit: the red dot shows when you'd reach 100%, on Friday at 23:57."><br><em>Heading for the limit: the red dot shows when you'd reach 100%, on Friday at 23:57.</em></p>

- **Sign in to Claude in your browser.** "Sign in to Claude" opens Claude's own browser sign-in. Terminal is still there if you prefer it. **TokMeter never sees your password or sign-in code.**

- **Calm when an account is resting.** An account you haven't used for a while keeps its last reading and time, **with no false alarms**. Once its window resets, the bar turns quietly grey until you use it again. And readings keep updating while the dropdown is open.

- **Your Claude API figures stay on screen.** Anthropic sometimes asks apps to wait before reading API spend again. TokMeter waits as asked, **keeps your last figures on screen**, and one short line tells you when Anthropic asked it to try again.

- **Check the key you're typing.** The eye beside a key field lets you check unsaved text. **It never reveals an already saved key**, and hides the text again when you save or leave the field.

- **Safety & tips.** Clear headings and spacing make the short built-in page easier to scan. It explains how TokMeter keeps you safe and offers a few handy tips. **It works offline.**

- **A festive touch.** Through December, little bells, a red bauble and holly lights decorate the dropdown. Not in the mood? Click **"Christmas off"** in the dropdown's Settings section. They pack themselves away on 1 January.

- **OpenAI resets.** See how many resets are available and how many are ready to use now. **Hover over the reset line** for expiry dates and times, soonest first. Mac alerts, **all on by default**, tell you when a new reset arrives, when one is ready as your allowance reaches 80%, and 1 week, 3 days and 1 day before a reset expires. Switch any of them off in Settings → My subscriptions.

**Safety first.** TokMeter only reads the sign-ins your apps have already saved and the keys you give it, **asks before showing any sign-in it finds**, and leaves signing in to the provider.

---
## What is TokMeter?

You've spent 12% of your weekly quota since the last time you looked, three hours ago this morning. What was it that spent so much? You go to the Claude dashboard and all you get is one number: 67% used, Fable at 75% of weekly allowance, and reset five days from now at 6:00 pm. Two days into the week, two-thirds already gone — something is wrong, and you can't put your finger on it. What was it, so you can turn it off or calm it down?

You click TokMeter in your menu bar and see it immediately: tall columns between 9:40 and 11:10, all on the Claude and Fable bars. Your agents spent the whole morning vibe-coding on the most expensive model — searches, routine edits, retries — work that Haiku or a cheaper model would have handled just as well. Switch the model down, watch the columns settle, and make it to Friday with quota to spare.

TokMeter stays small. One bar shows where you are, the waveform shows when you got there, and the projection shows whether your current pace will make it to reset.

It tracks only the providers you use, with model-specific limits where they are available. Add API or extra-usage spending too if you need it.

TokMeter is a macOS menu bar app that brings subscription allowances and API or extra-usage spending together across **Anthropic Claude, OpenAI and ChatGPT, Google Gemini and Antigravity, Cursor, OpenRouter, Grok / xAI, and GitHub Copilot**.

See direct Claude and ChatGPT plans, models bundled with Cursor, and usage routed through OpenRouter in one place. TokMeter makes overlapping usage visible, helping you decide where each kind of work belongs and whether every plan is earning its place.

It shows the provider's own percentage or dollar figure when one is available. It does not invent a combined percentage for providers that expose separate limits.

<p align="center"><img src="assets/menubar-mockup.svg" alt="TokMeter menu bar: C:42% O:17% | API $32.05" /></p>

It lives quietly in your menu bar, updating throughout the day. Instead of switching between provider consoles, you get an at-a-glance view of allowance pace, per-model detail where the provider supplies it, and API or extra-usage spending while you work.

Whether you're vibe-coding, burning through API credits on a product, or juggling multiple AI subscriptions, TokMeter turns fragmented usage numbers into a clear at-a-glance picture — with the hour-by-hour story one hover away.

---
## Why

Checking your AI usage usually means opening each provider one by one—or opening a comprehensive dashboard full of providers, bars and features you never use. Either way, you still have to hunt for the answer.

**TokMeter** gives you the answer in one dropdown: where each subscription stands, whether your current pace will last until reset, how much you may leave unused, and whether you are heading to run out early and have to wait or pay for extra usage. It puts that beside your extra spending, so you can see where tokens—or money—may be left on the table.

---
## Only What You Use. Only What You Choose to See.

**TokMeter** only shows the supported providers you use, all at a glance.

If you use one but do not want it in view, you can hide it yourself—and bring it back whenever you want.

---
## Features

### 🔴 Live Burn Rate — with Severity States
**TokMeter** tracks your spend velocity and surfaces it with three visual severity states: calm, elevated, and critical. You know at a glance whether you're on track or approaching a limit.

### 💰 Multi-Provider Cost Tracking
Monitor API or extra-usage spending and subscription progress across:

- **Anthropic Claude** — Claude API costs and Claude Pro, Max or Ultra subscription allowances, with limits where Claude reports them
- **OpenAI** — OpenAI API costs and ChatGPT Plus or Pro subscription allowances
- **Google Gemini / Antigravity** — supported local API costs and the separate allowance pools the provider reports
- **Cursor** — plan allowance, Cursor-model and other-model allocation where available, and provider-reported on-demand spending
- **OpenRouter** — today and month-to-date costs, credit balance, and per-model spending detail
- **Grok / xAI** — Grok Bot weekly allowance and extra-usage credits, plus separately configured xAI API spending
- **GitHub Copilot** — the personal plan’s monthly allowance

### 📊 Subscription Spend Projection
Are you going to hit your usage limit before your plan resets? Or do you have enough headroom to push harder this week?

Where available, TokMeter projects your allowance windows as readings update, showing whether your current pace is likely to last until reset. Decide whether to throttle back or push while you have room to spare.

### 🔐 Privacy-First Architecture
TokMeter uses provider and supported local sources to calculate and display your usage, allowances and costs. It does not extract, display, transmit or persist conversation text. Reporting keys you save in TokMeter are protected by macOS Keychain.

### ⚡ A Small Native macOS Menu-Bar App
TokMeter is a signed macOS menu-bar application, notarised by Apple and built on Python and AppKit. It stays out of the Dock and keeps its interface in the menu bar, where the information is needed.

---
## TokMeter + OpenClaw + AI Agents

Fed up with cron jobs, heartbeats, skills you didn't know were loading, or bloated agents quietly torching your token budget?

If you run **OpenClaw**, **Hermes**, or any combination of agentic AI and orchestration pipelines, TokMeter gives you fast visibility into model usage and cost without opening provider after provider, right in your macOS menu bar.

TokMeter records periodic provider readings and shows API or extra usage since you last checked, with provider, model and token detail where the source supplies it. If you ran one thing and nothing else was active, that change is a close proxy for your run cost. If several things were active, the timeline still shows when usage moved—down to the relevant part of the hour—so you can focus on what was happening then.

Right in your menu bar, while you work.

---
## Why TokMeter?
| Problem | TokMeter |
|---|---|
| Surprise invoice at end of month | API or extra-usage costs beside the time window where provider and model usage moved |
| Multiple AI tools, no unified view | One dropdown for Claude, OpenAI, Gemini, Antigravity, Cursor, OpenRouter, Grok and GitHub Copilot |
| Don't know if you'll hit your subscription limit | Projection against reset where the allowance supports it |
| Menu bar cluttered with providers you don't use | Only the providers you use and choose to see |
| Running OpenClaw or Hermes with no cost feedback between runs | Usage since you last checked, with provider and model detail and when it moved |
| Usage changed — when did it happen? | The timeline narrows it to the relevant period, by provider and model |

---
## Download

**TokMeter** is free to download.

**Option A — Homebrew**

```bash
brew tap jbsorge/tokmeter && brew install --cask tokmeter
```

Homebrew downloads, verifies, and installs TokMeter for you. Launch it from Applications.

**Option B — Direct Download**

| Platform | Minimum OS | Download |
|---|---|---|
| macOS (Apple Silicon) | 13.0 Ventura | [**Download TokMeter.dmg**](https://github.com/Jbsorge/TokMeter-app/releases/latest) |

Open `TokMeter.dmg`, double-click TokMeter, and choose **Install**. TokMeter copies itself to Applications and reopens from there. You can then eject the disk image.

If macOS unexpectedly rejects a valid download, confirm that it came from the latest release page and try the download again before using any security override.

---

## Setup

**TokMeter** uses the source appropriate to each provider:

| Data | Local source |
|---|---|
| Anthropic API spending | Anthropic admin key entered in **Settings and Connections → API keys and sign-ins** ([Anthropic console](https://console.anthropic.com)) |
| OpenAI API spending | OpenAI admin key entered in **Settings and Connections → API keys and sign-ins** ([OpenAI settings](https://platform.openai.com/settings/organization/admin-keys)) |
| Claude subscription allowances | Existing Claude Code sign-in |
| ChatGPT subscription allowances | Existing Codex CLI sign-in |
| Gemini / Antigravity | Supported local Gemini or Antigravity sources |
| Cursor allowances and on-demand spending | Existing signed-in Cursor app |
| OpenRouter billed usage and credit balance | OpenRouter Management key |
| Grok Bot allowance and extra-usage credits | Existing Grok Bot connection; connect in **Settings and Connections** |
| xAI API spending | xAI Management key with Billing read access, entered in **Settings and Connections** |
| GitHub Copilot personal allowance | Existing GitHub CLI connection or TokMeter’s GitHub sign-in |

Reporting keys you save in TokMeter are protected by macOS Keychain. Supported OpenRouter environment or local-discovery sources are not copied into TokMeter’s configuration. TokMeter reads Cursor's existing local database in read-only mode and never reads its refresh token.

After setup, TokMeter begins checking the available sources. Only providers with a verified connection or eligible saved snapshot appear.

---

## Supported Providers & Plans

**TokMeter** deliberately focuses on the most widely used AI tools so it stays simple and intuitive while delivering the most value to the most people. New providers are added based on real usage and user requests—not simply to make the list longer.

| Provider | API / extra-usage spending | Subscription allowance |
|---|---:|---:|
| Anthropic Claude | Yes | Claude Pro / Max / Ultra, with limits where reported |
| OpenAI | Yes | ChatGPT Plus / Pro |
| Google Gemini / Antigravity | Supported local sources | Reported Gemini / Antigravity pools |
| Cursor | Provider-reported on-demand spending | Plan and model pools where Cursor reports them |
| OpenRouter | Yes, with per-model detail | Pay-as-you-go; no subscription percentage |
| Grok / xAI | xAI API spending and Grok Bot extra usage | Grok Bot weekly allowance where available |
| GitHub Copilot | Monthly allowance; not API spending | Personal plan’s monthly allowance |

---
## FAQ

**Does TokMeter store my credentials on a server?**

TokMeter does not operate a credential-storage server. Reporting keys you save in TokMeter are protected by macOS Keychain, while supported existing sign-ins are read locally.

**Why do Anthropic and OpenAI API costs need Admin API keys? Can I use a regular project key?**

Their account or organisation usage data requires the corresponding admin credential. Subscription allowances, Cursor and OpenRouter use their own supported local sources instead.

**Why can't I see a provider in the menu bar?**

TokMeter only shows a provider when it can verify a supported local connection or eligible saved snapshot. A provider or bar you hide stays out of view until you restore it from **Hidden**.

**Does spend projection work for API usage?**

Spend projection is focused on subscription allowance windows, where usage resets on a known schedule. API or extra-usage spending remains a money total rather than a universal allowance percentage.

**Does TokMeter show per-run costs for OpenClaw?**

Not exactly. TokMeter shows API or extra usage since you last checked, with provider and model detail where available. Its timeline helps you narrow a change to the relevant part of the hour, even when several things were running at once.

**Is TokMeter open source?**

No. TokMeter is a proprietary app distributed via GitHub Releases.

---
## System Requirements

- **macOS:** 13.0 Ventura or later — Apple Silicon
- Internet connection for provider usage polling

---

## Feature Requests

**Missing a tool, found an issue, or have an idea?** [Tell me here](https://github.com/Jbsorge/TokMeter-app/issues/new?title=Feedback%20or%20provider%20request%3A%20).

---

## License

TokMeter is proprietary software. All rights reserved. You may not redistribute, reverse-engineer, or modify the application. See [LICENSE](LICENSE) for full terms.

---
## Contact

- 💬 **Missing a tool, found an issue, or have an idea?** [Tell me here](https://github.com/Jbsorge/TokMeter-app/issues/new?title=Feedback%20or%20provider%20request%3A%20).
- 📧 **Everything else:** [hello@tokmeter.app](mailto:hello@tokmeter.app)

---

<div align="center">

Built for developers, builders, and AI power users who like to know exactly where their compute goes.

**[⬇ Download TokMeter](https://github.com/Jbsorge/TokMeter-app/releases/latest)**

</div>
