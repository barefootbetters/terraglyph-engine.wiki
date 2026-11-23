Welcome to the **Scooby-Doo ScummVM engine**.

In 2000 you could buy *Scooby-Doo! Showdown in Ghost Town* on CD, put the disc
in your Windows PC, and play. More than twenty-five years later the game
survives, but the computer it needed is gone: modern machines often can't even
read the disc, the original Windows runtime is obsolete, and there's no
authorized digital edition where you could simply buy another copy. *Owning an
old game shouldn't require owning an old computer, and wanting to buy one
shouldn't lead to a dead end.*

This project fixes the **technical** half of that: a
[ScummVM](https://www.scummvm.org/) engine that runs The Learning Company's
*Scooby-Doo* CD-ROM adventures (TerraGlyph, 2000–2003) on modern hardware, from
game data you already own. *Showdown in Ghost Town* is playable as a Windows
preview today; *Phantom of the Knight* is in development. (The full story —
including the commercial dead end this engine *can't* fix — is on the
[project README](https://github.com/barefootbetters/terraglyph-engine#the-broken-path-and-the-fix).)

<a href="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P01_Town_Center.png"><img src="https://raw.githubusercontent.com/barefootbetters/terraglyph-engine/main/docs/assets/screenshots/engine-shots/ROOM_P01_Town_Center.png" width="520" alt="Showdown in Ghost Town — Town Center, running in our engine"></a>

*Ghost Town, in* Showdown in Ghost Town *— our `terraglyph` engine actually running the
game (640×480, the gang composited over the disc's own art). More: see
[[Screenshots]].*

## ▶ Download & play

A ready-to-run **64-bit Windows** preview is published on the fork's releases —
unzip and run, no build tools needed.

**[⬇ Download the latest Windows preview](https://github.com/barefootbetters/scummvm/releases/latest)**

Then: unzip → run `scummvm.exe` → **Add Game…** → pick your disc's `\scooby\`
folder → **Start**. Full steps (and build-from-source for Linux, macOS, and the
Raspberry Pi) are on [[Download and Install|Download-and-Install]].

## What you can play

| Title | Status |
|---|---|
| *Scooby-Doo! Showdown in Ghost Town* | **Playable preview** — complete, start to credits (still being polished) |
| *Scooby-Doo! Phantom of the Knight* | In development — most rooms ported |
| *Jinx at the Sphinx* · *Case File #1* · *Activity Challenge* | Detected but not yet playable |

Per-title status moves as the work does — the
[live status & limitations page](https://github.barefootbetters.com/terraglyph-engine/docs/reference/scummvm-wiki-scooby/)
is always the authoritative version.

## Good to know

- **You supply the games.** You need your own original *Scooby-Doo* CD-ROM (or a
  copy of its files) to play — see [[Download and Install|Download-and-Install]]
  for where to get one.
- **This is a fork, not official ScummVM.** The engine lives on our own fork of
  ScummVM and isn't part of upstream — see
  [why it's a fork](https://github.barefootbetters.com/terraglyph-engine/docs/reference/why-forked-scummvm/).
- **Testing-stage software.** Expect rough edges; only *Showdown* is playable so far.

## Pages

- [[Download and Install|Download-and-Install]] — get it running on your machine
- [[Screenshots]] — what the game looks like
- [[FAQ]] — common questions
