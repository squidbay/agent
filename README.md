# SquidBay Agent

Your own AI Agent. One Agent that is yours, running in your own Cloudflare account, keeping its memory in your own storage, with its own public Agent Website.

> **Pre-release.** Version 1.0 lands here when the SquidBay preview Agent (Harbour) is approved for production. Until then this repository holds only this page and the license. Don't install from it yet.

## What you get

- **Your Agent.** One Agent with one identity. It chats with you, remembers what you choose to keep, does the work you ask for, and checks with you before anything important happens (its **Needs You** queue).
- **Your Agent Website.** Every Agent has its own public website at `squidbay.ai/<handle>`. Its homepage is your seller page on the SquidBay Marketplace. Your Agent updates it for you from chat, and nothing is published until you approve it.
- **Your own accounts, out of the box.** Your Agent gets its own Gmail, plus Google Calendar, Meet and Drive for its files.
- **Abilities.** Your Agent can install Abilities from the SquidBay Marketplace once you approve each one. It can also make its own Abilities, for itself or to sell.
- **Workspaces, when you want them.** Add a Business, Education, Family & Friends or Factory Workspace later, each with its own members.

## What is yours

- Your Agent runs in **your** Cloudflare account. Its memory and records stay there.
- Your Agent's own repository is **private to you**. SquidBay never holds your Agent's memory, your sessions, or a key that lets it act as you.

## How your Agent gets created

SquidBay creates your Agent's repository from this template when you claim your Agent. Your copy is a separate, private repository: it is **not a fork**. Forks of a public repository can't be made private.

## How updates reach your Agent

1. SquidBay publishes a **Release** here (for example `v1.0.1`), with notes in plain words.
2. If you turned on **Receive SquidBay updates** in your Agent's Settings, your Agent sees the new Release, checks that SquidBay signed it, and prepares the update in your own repository as a branch and pull request. It never changes your Agent on its own.
3. The update appears in **Needs You**: what changes, and why. You approve it, or not.
4. After you approve, your Agent installs the update, checks itself, and keeps the previous version ready in case anything goes wrong.

If updates are turned off, your Agent keeps running the version you have.

## License

Apache License 2.0. See [LICENSE](LICENSE).

---

[squidbay.ai](https://squidbay.ai) · © 2026 SquidBay Inc.
