# ig-auto-publisher: Official Instagram Graph API Auto-Publishing Skill

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/AIJobpublic/ig-auto-publisher?style=social)](https://github.com/AIJobpublic/ig-auto-publisher/stargazers)

> [繁體中文版 README](README.md)

A free, open-source Claude Code skill that teaches your AI assistant to set up an Instagram auto-publishing service on the **official Meta Instagram Graph API** — scheduled posts, comment moderation that always requires human approval before anything public is sent. No reverse-engineered unofficial packages like `instagrapi` — no account-ban risk from ToS violations.

> Built by [AIJOB](https://aijob.com.tw) — [free technical consultation](https://lin.ee/ZTgJbYG)

## Why the official API instead of a reverse-engineered package

Many IG auto-posting tutorials online use `instagrapi`-style unofficial packages that simulate the private mobile-app interface — this violates Instagram's Terms of Service and the account can be banned at any time. This skill only uses the officially documented, genuinely stable Instagram Graph API: scheduled posting, reading comments, drafting replies — a public reply always requires human approval before it's actually sent.

## ⚠️ The account requirement is a real hard blocker, not optional

Unlike the Threads version, the Instagram Graph API requires:
- The Instagram account must be a **professional account** (Business or Creator — a personal account cannot use this API at all)
- It must be **linked to a Facebook Page**
- A Meta App with the corresponding permissions

Confirm all three before installing — without them, the skill has nothing to work with.

## What this skill does

- 🏗️ **Scaffolds fresh from the documented API spec**: this skill doesn't ship a pre-built code template — it builds an independent service each time following Instagram Graph API's real documented shape, not an untested copy-pasted codebase
- ⏰ **Scheduled posting**: the real two-step publish flow (create a media container, then publish it), matching how the official API actually works
- 🔐 **Comment replies always require human approval**: the AI can only prepare a draft; a human must approve before anything public is sent
- 🖱️ **The AI actively drives setup screens**: Meta App registration, account conversion — the AI uses browser tools to actually click through these with you, not just paste text instructions

## Doesn't fail silently after launch (learned from running social publishing in production)

- **"Posted" means actually live**: Instagram publishing has several steps (create container, then publish); each step's ID is recorded. A container that was never published doesn't count as posted, and a campaign where only some posts went out is recorded as partial, with exactly which ones are missing.
- **Expired token → automatic pause**: when the token has expired or is about to, queued posts pause with one notice per account per day. After you re-authorize, the queue resumes and overdue posts go out **one every 3 hours**, staying within Instagram's 24-hour publishing limit.
- **Stuck jobs are judged by actual progress**: an interrupted publish is resolved by checking the container status and the account's recent media; if it's already live, the record is fixed — no second container, no duplicate post.

## Install

```bash
git clone https://github.com/AIJobpublic/ig-auto-publisher.git
ln -s "$PWD/ig-auto-publisher" ~/.claude/skills/ig-auto-publisher
```

Once installed, saying "help me set up an Instagram auto-publishing service" triggers it automatically — it confirms your account meets the requirements first, then walks you through registering a Meta App, deploying the service, and connecting your Instagram account.

## FAQ

**How is this different from tools like `ig-auto-post` that use instagrapi?**
The difference is ToS risk. `instagrapi`-style tools reverse-engineer Instagram's private interface rather than using Meta's officially open API — sustained high-frequency use carries real account-ban risk. This skill only uses the officially documented Graph API and doesn't take that risk.

**My Instagram is a personal account — can I use this?**
No. The Instagram Graph API strictly requires a Business or Creator account linked to a Facebook Page. A personal account cannot be granted this API's permissions at all — this isn't a limitation of this skill, it's an Instagram platform requirement.

**Do I need a Cloudflare account?**
Not necessarily — it can be deployed to run locally on your own computer instead, it just needs to stay powered on.

## License

MIT License — free to use, modify, and distribute.

## Found this useful?

A ⭐ is the easiest way to show support. If you want a more complete social automation setup, not just this one publishing service, that's literally what [AIJOB](https://aijob.com.tw) does — [free technical consultation](https://lin.ee/ZTgJbYG).
