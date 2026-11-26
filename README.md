# OS1 for macOS

**A personal assistant that runs on your own Mac.** It notices what comes in,
remembers what matters, and acts only inside limits you set.

This repository holds the releases of OS1: the Mac app, the Core package and
their update files. It contains no source code.

**[Download the latest version →](../../releases/latest)**

## Requirements

- A Mac with Apple Silicon (M1 or later)
- macOS 13 Ventura or later
- An invitation to use OS1

## Install

1. Download `OS1_<version>_aarch64.dmg` from the
   [latest release](../../releases/latest), open it, and drag **OS1** to
   **Applications**.
2. Open OS1. The app is not yet signed by Apple, so macOS blocks it the first
   time. Open **System Settings → Privacy & Security**, scroll to "OS1 was
   blocked", click **Open Anyway**, and confirm. You do this once.
3. Click **Install Core** and follow the set-up in the app. It installs
   everything OS1 needs under your own user and guides you through the rest.

## Updates

OS1 updates itself. The app and Core check this repository for a new
version, verify its signature, and ask you before they install it. If an
update of Core fails, it rolls back to the version you had, and your data
stays where it is.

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
