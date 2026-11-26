# OS1 for macOS

**A persistent, self-learning agent that runs on your own computer, on top of
the AI tools you already use.**

This repository holds the releases of OS1: the Mac app, the Core package and
their update files. It contains no source code.

**[Download the latest version →](../../releases/latest)**

## Why OS1

AI assistants today are reactive and forgetful. They wait for a prompt, start
every session from zero, and keep what they know about you on the vendor's
side. Agents that do act on their own often act with your full account
rights, and a model decides.

OS1 exists to give you one agent that knows you over time, works proactively,
acts only inside rules you set, and keeps its memory and decisions on your own
machine, whichever AI vendor does the work. Claude Code and Codex are
interchangeable runtimes. The agent itself, with what it knows, how it decides
and how it learns, is yours.

## Key features

- **Always on.** A service on your Mac or a dedicated machine. It starts work
  itself, from incoming events and schedules.
- **Deep memory.** An event log is the single source of truth. Memory,
  commitments, goals and people are derived from it, explainable and
  forgettable.
- **Self-learning.** A learned model of you and a nightly dreaming cycle that
  reflects and improves, guarded by a held-out evaluation.
- **Spaces.** Separate contexts, such as work and private, each with its own
  accounts, runtime and costs. One agent across them.
- **Bring your own AI.** Claude Code and Codex on the subscriptions you
  already have. Runtimes, models and channels are swappable.
- **Safe actions.** One Action Gateway with deterministic policy, a recipient
  allowlist and your approval. It never sends as you; spending needs a
  passkey.
- **A character.** One assistant with her own name and voice, in the Console,
  on WhatsApp and through MCP in Claude and Codex.

## Requirements

- A Mac with Apple Silicon (M1 or later), macOS 13 Ventura or later
- A Claude subscription with Claude Code, or a ChatGPT subscription with Codex
- For WhatsApp: a number of her own (a prepaid SIM with WhatsApp Business on
  a phone). Never use your own number.
- An invitation to use OS1

## Install

1. Download `OS1_<version>_aarch64.dmg` from the
   [latest release](../../releases/latest), open it, and drag **OS1** to
   **Applications**.
2. Open OS1. The app is not yet signed by Apple, so macOS blocks it the first
   time. Open **System Settings → Privacy & Security**, scroll to "OS1 was
   blocked", click **Open Anyway**, and confirm. You do this once.
3. Click **Install Core** and follow the set-up in the app. It installs
   everything OS1 needs under your own user and guides you through your
   Spaces, sign-ins and sources.

## Updates

OS1 updates itself. The app and Core check this repository for a new
version, verify its signature, and ask you before they install it. If an
update of Core fails, it rolls back to the version you had, and your data
stays where it is. Published releases are immutable.

## Verify a download

Each release has a `SHA256SUMS` file. In Terminal, in the folder with your
download:

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Every file you downloaded should report `OK`.

## License

OS1 is proprietary software. All rights reserved. See [`LICENSE`](LICENSE)
for the terms, and `THIRD_PARTY_NOTICES` in each release for the licenses of
the open-source components it includes.
