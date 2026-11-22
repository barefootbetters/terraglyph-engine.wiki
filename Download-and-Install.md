# Download & install

The engine is **not** in stock/upstream ScummVM — it lives on our fork,
[barefootbetters/scummvm](https://github.com/barefootbetters/scummvm) (branch
`scooby-engine`). On **Windows** you can grab a ready-to-run preview; on other
platforms you build from source.

> **You supply the games.** This project distributes **no** game data. You need
> your own original *Scooby-Doo* CD-ROM (or a copy of its files). ScummVM reads
> the disc you point it at; nothing here ships copyrighted content.

## Where to get the games

These are out-of-print CD-ROMs from 2000–2002 — not sold on Steam, and long gone
from retail shelves. You can buy an original disc secondhand (eBay, Amazon
Marketplace, used-software sellers), or use a preserved disc image from the
Internet Archive. [MobyGames](https://www.mobygames.com/) is the catalog for
confirming the exact release:

- *Scooby-Doo!: Show Down in Ghost Town* (2000) — [MobyGames](https://www.mobygames.com/game/52007/scooby-doo-show-down-in-ghost-town/) — **playable now**
- *Scooby-Doo!: Phantom of the Knight* (2001) — [MobyGames](https://www.mobygames.com/game/38439/scooby-doo-phantom-of-the-knight/) — in development
- *Scooby-Doo!: Jinx at the Sphinx* (2001) — [MobyGames](https://www.mobygames.com/game/62493/scooby-doo-jinx-at-the-sphinx/)
- *Scooby-Doo!: Case File #1 – The Glowing Bug Man* (2002) — [MobyGames](https://www.mobygames.com/game/28063/scooby-doo-case-file-1-the-glowing-bug-man/)
- *Disney Activity Center: Disney's 102 Dalmatians* (2000) — [MobyGames](https://www.mobygames.com/game/120509/disney-activity-center-disneys-102-dalmatians/)

**Preserved copies.** Original disc images are on the Internet Archive — the
[2000 release](https://archive.org/details/scooby-doo-showdown-in-ghost-town-2000)
and a later [v1.2 (2001)](https://archive.org/details/ShowdowninGhostTown1.2)
revision (useful for telling the Riverdeep and TLC builds apart).
[Emuparadise](https://www.emuparadise.me/roms-isos-games.php) catalogs the series
too, though it no longer hosts downloads.

See the [FAQ](https://github.com/barefootbetters/scooby-engine/wiki/FAQ#where-can-i-buy-or-find-the-games)
for the developer catalog and the engine's title-reconciliation notes.

## Windows — the one-click preview

A ready-to-run **64-bit Windows** preview is published on the fork's releases. It's
portable (unzip and run; SDL2 and the runtime DLLs are bundled) and ships no game
data.

**[⬇ Download the latest Windows preview](https://github.com/barefootbetters/scummvm/releases/latest)**

To run it:

1. **Unzip** the download anywhere.
2. Run **`scummvm.exe`**.
3. Click **Add Game…** and choose your disc's **`\scooby\`** folder (or the disc root).
4. Select *Showdown in Ghost Town* and click **Start**.

Only *Showdown* is playable so far. If a game doesn't show up in the launcher, see
the [[FAQ]].

## Other platforms — build from source

Linux, macOS, and the Raspberry Pi build from the fork. The full, maintained
instructions — toolchains, `configure` flags, and how to verify the engine
compiled in — live on the authoritative install guide (so there's one copy to keep
current):

**→ [Full install & build guide](https://github.barefootbetters.com/scooby-engine/docs/reference/download-and-install/)**

That page also covers keeping a source build current with upstream ScummVM.

## See also

- [Engine status & supported titles](https://github.barefootbetters.com/scooby-engine/docs/reference/scummvm-wiki-scooby/) — what's playable, data files, known limits
- [Why the engine is a fork](https://github.barefootbetters.com/scooby-engine/docs/reference/why-forked-scummvm/)
- [[Screenshots]] · [[FAQ]]
