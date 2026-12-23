<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/logo-dark.png">
    <img src="media/logo-light.png" width="440" alt="DecoyWarden">
  </picture>
</p>

<h3 align="center">Antivirus keeps intruders out. DecoyWarden tells you when they're already in.</h3>
<p align="center"><b>Plug &amp; Prey™</b> — the breach alarm made of decoys.</p>

<p align="center">
  <a href="https://github.com/ushanboe/decoywarden-releases/releases/latest"><img src="https://img.shields.io/github/v/release/ushanboe/decoywarden-releases?label=download&color=fbc601" alt="Latest release"></a>
  &nbsp;·&nbsp; Windows · Linux · Raspberry Pi
  &nbsp;·&nbsp; <a href="https://www.decoywarden.com">decoywarden.com</a>
</p>

---

DecoyWarden fills your computer and network with **believable fakes nobody honest ever touches** — fake password
files, fake servers, fake documents. The moment an intruder or an AI hacking tool takes the bait, **your phone knows
in seconds**, with plain-English steps on what to do. It runs quietly on your own machine; **nothing about your files
ever leaves it**.

**Free to start.** DecoyWarden **Pro** unlocks the deeper layers with a one-time licence key from
[decoywarden.com](https://www.decoywarden.com).

<p align="center"><img src="media/radar.png" width="880" alt="DecoyWarden radar — decoys, a live intrusion, and the phone alert"></p>
<p align="center"><img src="media/overview.png" width="880" alt="DecoyWarden overview — threat level, traps, and where alerts go"></p>

## ⬇️ Download

Grab the installer for your system from the **[latest release](https://github.com/ushanboe/decoywarden-releases/releases/latest)**:

| System | File |
|---|---|
| **Windows 10 / 11** | `DecoyWarden-Setup-*.exe` _(code-signed)_ |
| **Ubuntu · Linux Mint · Debian** | `decoywarden_*_amd64.deb` |
| **Arch · Survival OS · Omarchy** | `decoywarden-*-x86_64.pkg.tar.zst` |
| **Raspberry Pi OS (64-bit)** | `decoywarden_*_arm64.deb` |
| **DecoyWarden Protect** (secure documents, free) | `DecoyWarden-Protect-Setup-*.exe` / `.deb` / browser extension `.zip` |

> **Windows installers are code-signed** (publisher **Patrick Boe**). Because the certificate is brand-new,
> Windows SmartScreen may still show a "Windows protected your PC" prompt for a little while — click
> **More info → Run anyway**. It's safe, it fades as more people install, and every file has a published checksum.

## What it does

**The traps — what catches an intruder**
- **Bait files** — fake password lists, SSH keys and bank CSVs, placed where an intruder looks. Opening one trips the alarm, and DecoyWarden names the program that did it. Early warning for ransomware; never placed in cloud-synced folders.
- **Fake servers** — pretend SSH, FTP, Telnet, web, NAS, SMB and remote-desktop services on your network. Nobody honest uses them, so any device that pokes one is reported.
- **Every install looks different** — bait and servers are drawn from large pools and made to fit *your* computer, so there's no fixed signature to spot.
- **Keeps hackers busy** — slow "tarpit" lanes, a never-ending **AI-agent maze**, and a fake shell waste an automated attacker's time for ages. *(Pro:* **AI deception** plays a believable fake world live, so AI tools dig deeper into nothing.)
- **Stolen-password alarm** — if anyone tries a password from the bait on a fake server, you know at once.
- **Beyond your machine** *(Pro)* — the **outside alarm** tells you if bait is used even after it's copied off the computer. **Stealth mode** hides DecoyWarden from whoever's on the machine.

**The alerts — how you find out**
- **Plain-English alerts** with step-by-step *what to do* — no jargon, no log files.
- Straight to your **phone** (Telegram), plus **email**, **desktop pop-ups** and **webhook**.
- **No alert floods**, alerts are **never lost** (retried until they reach you), and you're warned if someone changes the settings. Optional **AI summaries** (your own local model).

**Easy to run**
- **5-minute setup**, a one-page settings screen, a live **Radar**, **incidents with steps**, and a **demo mode** to see it in action.
- Self-healing service, clean uninstall, a **Raspberry Pi box** option with an **e-paper status screen**.

**Protect your real documents — free**
- **DecoyWarden Protect** makes a secured copy of a document that people read and print normally, but an AI tool copying the text out gets gibberish. Standalone app + a Chrome/Edge extension.

**Private by design**
- Runs entirely on your computer. No accounts, no cloud, no tracking — nothing about your files leaves the machine. (The optional outside alarm sends only random codes, never your data.)

## Proven, not just promised

In a 48-hour test, DecoyWarden caught **438 of 438** simulated attacks with no false alarms — and we pointed **ARTEX**,
an autonomous AI hacking tool, at it: it spotted ARTEX and labelled it an AI attacker while it wasted its time on fakes.
Full write-up: [decoywarden.com/tested](https://www.decoywarden.com/tested.html).

## Free vs Pro

| | Starter (Free) | Pro — one-time |
|---|---|---|
| Core alarm (bait files, fake servers, phone alerts) | ✓ | ✓ |
| AI maze · runs on a Raspberry Pi | ✓ | ✓ |
| DecoyWarden Protect | ✓ | ✓ |
| Outside alarm · AI deception · stealth mode · priority support | — | ✓ |
| All minor updates for the version | fixes only | ✓ |

Pricing and Pro keys: **[decoywarden.com/pricing](https://www.decoywarden.com/pricing.html)**.

---

<sub>This repository hosts **only DecoyWarden's public installer files** — there is no product source code here.
© 2026 Kangablue (ABN 57 183 106 591). DecoyWarden™, DecoyWarden Protect™ and Plug &amp; Prey™ are trade marks of Kangablue.
DecoyWarden is an alarm, not a guarantee: no tool can detect every intrusion.</sub>
