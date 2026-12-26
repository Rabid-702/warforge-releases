# Warforge

![Warforge key art](docs/assets/warforge-key-art.svg)

**CS Publishing presents — a Just In Time Studios game.**

[![Watch Warforge gameplay](https://img.youtube.com/vi/ajDqyv1F124/hqdefault.jpg)](https://youtu.be/ajDqyv1F124)

▶ **[Watch gameplay on YouTube](https://youtu.be/ajDqyv1F124)** · ⬇ **[Download Warforge 0.1.23 and join the playtest](https://github.com/Rabid-702/warforge-releases/releases/tag/v0.1.23)** · 💬 **[Join Discord](https://discord.gg/QuT87S3ZP)** · 𝕏 **[@PlayWarforge](https://x.com/PlayWarforge)** · 📘 **[Facebook](https://www.facebook.com/profile.php?id=61597947929404)**

Warforge is an early 3D real-time strategy playtest. Build a base, gather,
defend, and push against the AI — then tell us what breaks. This repository
hosts official Windows installer and Linux releases only; it does not contain
the game source code.

> **Playtest ask:** download 0.1.23, play one skirmish (or a two-device
> LAN/EOS match if you have a partner), and report back in Discord
> **#bug-reports** using the feedback template below. We measure progress by
> new testers, returning testers, and useful feedback — not stars.

- **Developer:** Just In Time Studios
- **Publisher branding:** CS Publishing
- **Signed Windows publisher:** **Cody Snyder**
- **Current release:** Warforge **0.1.23** (signed Windows installer + Linux x86_64 tar.gz)
- **Platforms:** Windows 10/11 64-bit · Linux x86_64
- **Downloads:** https://github.com/Rabid-702/warforge-releases/releases/tag/v0.1.23
- **Site:** https://rabid-702.github.io/warforge-releases/
- **itch.io:** https://justintimestudios.itch.io/warforge
- **Discord:** https://discord.gg/QuT87S3ZP
- **YouTube:** https://www.youtube.com/@WarForge2.0
- **X:** https://x.com/PlayWarforge
- **Facebook:** https://www.facebook.com/profile.php?id=61597947929404
- **Business inquiries:** playwarforge@gmail.com

## What works today / what's still rough (0.1.23)

**Works / confirmed:**
- Single-player skirmish against the AI is the main playable mode.
- EOS short-code join, hangout chat, opposite-side match start, and match
  sync were confirmed on real PC + tablet hardware in 0.1.21.
- LAN lobby, chat, and versus sync have been proven on real hardware.
- 0.1.22/0.1.23 include real EOS ping numbers, an honest signal meter, a smaller
  extractor that fits near-base nodes, top-HUD team chips, a tablet shader
  crash fix, and opt-in crash/performance reports (off by default).

**Still rough / retest owed:**
- EOS ping (0.1.22/0.1.23), tablet survival through HQ destruction, extractor fit,
  and team chips await confirmation on player hardware.
- EOS voice and a full EOS match to completion are unproven.
- No campaign yet. Air and naval come last, by design.
- New Aegis buildings (Barracks, Heavy Factory, University, Orbital Lance)
  are laced in for the next build — **not live in the published 0.1.23 hotfix**.
- Intel clips are target reference for where art is headed, not a claim of
  finished in-game quality.
- Performance is still tuning on modest GPUs; use Low / 720p on older
  integrated graphics.

## Feedback template

Copy this into Discord **#bug-reports** (new testers: say hello first —
welcome path is pinned there):

```text
Version: 0.1.23
Device/OS: (e.g. Windows 11 PC, RTX 3060 / Linux distro + GPU / tablet)
Mode: skirmish / LAN / EOS
What I tried:
What happened:
Ping (multiplayer): 
Screenshot/video if you have one:
```

## Download and install

1. Open the latest release above.
2. Download `Warforge-Setup-<version>.exe`.
3. Run Setup. Administrator approval is required because Warforge installs
   to `C:\Program Files\Warforge` by default.
4. Verify Windows shows publisher **Cody Snyder** before continuing.

### Linux x86_64

Download `Warforge-0.1.23-linux-x86_64.tar.gz` from the v0.1.23 release:
https://github.com/Rabid-702/warforge-releases/releases/download/v0.1.23/Warforge-0.1.23-linux-x86_64.tar.gz

Extract it, then run `./Warforge.x86_64` from the extracted `Warforge`
folder. The Linux build is boot-verified headless; desktop playtest
reports are welcome in Discord. It is not code-signed (Linux signing is
not part of the Windows Azure Artifact Signing setup), and the in-game
auto-updater is Windows-oriented.

Warforge installers are signed releases (first signed: 0.1.12). The game executable, terrain
library, and Setup installer are code-signed through Azure Artifact
Signing and timestamped. Signing proves the publisher identity and that
the files were not changed after signing.

### SmartScreen note

Signed does not mean instant SmartScreen trust. Reputation for the new
Cody Snyder publisher identity is still building, so Windows may show
“Windows protected your PC” on early signed releases. Only continue if
you downloaded Warforge from this official repository and the publisher
reads **Cody Snyder**. Do not run copies from unknown sources.

## Honest development status

Warforge is an early playtest build, not a finished retail release.
Features, balance, maps, performance, and save compatibility may change
between versions. See "What works today / what's still rough" above —
EOS join/chat/match sync are confirmed; ping/tablet/voice/full-match
retests are still owed, and Aegis lace-in is not live yet.

## System guidance

These are practical playtest guidelines, not a guaranteed minimum-spec
promise:

- Windows 10 or Windows 11, 64-bit, or Linux x86_64
- Administrator rights for Windows installation
- About 2 GB free disk space recommended for download, install, updates,
  settings, and saves
- 8 GB system RAM recommended; more helps larger maps
- A DirectX/OpenGL-capable GPU; use Low settings and 720p on older
  integrated graphics
- Internet connection for downloads and in-game update checks
- Same home network/Wi-Fi for LAN lobby testing

Warforge includes performance settings and a low-end safeguard. If the
game is slow, lower resolution/render scale, shadows, glow, grass,
wildlife, and particles before judging a map.

## Updates

Warforge checks the official GitHub Releases `version.json` manifest over
HTTPS when the game opens. If a newer version exists, it can prompt you to
download and install it. Downloads are verified against the manifest
SHA-256 before installation. Offline or failed checks do not block the
menu.

Running a newer Setup over an existing install updates the game files in
place. Settings and saves are stored outside the install folder in Godot
user data and are kept during updates and uninstall.

If an update behaves like a partial or stale install, download the latest
full Setup from this repository and run it over the existing install. Do
not delete settings/saves unless support specifically asks you to back
them up and test clean.

## Uninstall

Use **Windows Settings → Apps → Installed apps → Warforge → Uninstall**,
or the Start Menu **Uninstall Warforge** shortcut.

Uninstall removes the game files, shortcuts, firewall rules, and uninstall
registration. It deliberately keeps settings and saves outside the install
folder so a reinstall can pick them up. Delete those separately only if
you want a completely clean reset.

## LAN firewall rules

Setup adds Windows Firewall rules for `Warforge.exe`:

- inbound TCP **24565** on Private networks for LAN lobby/game traffic
- inbound UDP **24566** on Private networks for LAN discovery
- outbound TCP **443** for HTTPS update checks/downloads

No router port-forwarding is required for update checks or same-network
LAN testing. Only approve firewall prompts for Warforge copies obtained
from this official repository.

## Privacy

Warforge has no advertising, analytics, or silent telemetry. Version 0.1.23
includes opt-in crash & performance reports, **off by default**: nothing is sent
unless you turn sharing on and choose to send a report. Reports are stored
locally and manual-send only until a reporting endpoint is announced; you can
view or delete queued reports in game.

Network activity is limited to:

- HTTPS update-manifest checks and update downloads from GitHub Releases
  when the game opens or you choose to update;
- local-network discovery/lobby traffic when you use LAN features;
- Epic Online Services (EOS) traffic when you use EOS online play.

As with any download, GitHub and your network provider can see ordinary
connection information such as IP address and request time under their own
policies. Settings, saves, and local logs stay on your PC unless you choose
to send them to support. Do not post passwords, tokens, webhook URLs, or
private save/log files publicly in Discord.

## Copyright and playtest license

© 2026 Cody Snyder. Warforge is developed by Just In Time Studios and
presented under CS Publishing branding. All rights reserved.

You may install and play official Warforge playtest builds for personal,
non-commercial use. You may share links to this official repository and
post screenshots/video of your own gameplay with credit to Warforge /
Just In Time Studios.

Unless a separate written permission says otherwise, you may not sell,
redistribute, sublicense, or repackage Warforge or its assets; claim the
game or assets as your own; remove copyright or publisher notices; or use
Warforge branding to imply endorsement. Reverse engineering is prohibited
except where applicable law expressly permits it despite this restriction.

Feedback, bug reports, and suggestions you voluntarily submit may be used
to improve Warforge without payment or obligation to credit, although
credit is appreciated where practical.

Warforge is provided **“AS IS”**, without warranties of any kind, express
or implied, including fitness for a particular purpose and
non-infringement. To the maximum extent permitted by law, Cody Snyder,
Just In Time Studios, and CS Publishing are not liable for damages arising
from use of, or inability to use, this playtest build. Nothing in this
notice limits liability that cannot legally be limited.

Third-party engine, library, font, and asset notices included with the
game remain in force for those components.

## Support

- Discord: https://discord.gg/QuT87S3ZP
- YouTube: https://www.youtube.com/@WarForge2.0
- X: https://x.com/PlayWarforge
- Facebook: https://www.facebook.com/profile.php?id=61597947929404
- Business inquiries: playwarforge@gmail.com
- Downloads/releases: https://github.com/Rabid-702/warforge-releases/releases

Real build, real growth. Tell us what breaks.
