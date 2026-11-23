# FAQ

### My game doesn't show up in the launcher

*Showdown* (the playable preview) appears in the launcher normally. *Phantom of the
Knight* is still in development and is hidden unless you enable **Show games marked
as unstable / testing** in ScummVM's **Global Options ▸ Miscellaneous** (older
builds call it *"Show ScummVM in unstable mode"*). Either way, you can always add a
title directly from its disc path with **Add Game…**. Full details are on the
[install & run guide](https://github.barefootbetters.com/terraglyph-engine/docs/reference/download-and-install/#run-a-game).

### Where do I point ScummVM?

At your disc's **`\scooby\`** folder (or the disc root). That's the folder holding
`TGIFILE.ART`, `object.ini`, `Scooby.eng`, the `.dat` audio archives, and the
`BK.NNN` cutscenes. The engine never runs the disc's own `.exe` or its
`binkw32.dll` — ScummVM decodes everything itself.

### Is this official ScummVM?

No. It's our own **fork** of ScummVM with the `terraglyph` engine added, not part of
upstream ScummVM — installing ScummVM from a package won't include it. The honest,
longer answer (it's an AI-assisted reverse-engineering project, and upstream's
policy asks for a human sole author) is on
[Why the engine is a ScummVM fork](https://github.barefootbetters.com/terraglyph-engine/docs/reference/why-forked-scummvm/).

### Do I need to own the game?

Yes — you point ScummVM at your own original *Scooby-Doo* disc (or a copy of its
files) and it reads them directly. See
[Where can I buy or find the games?](#where-can-i-buy-or-find-the-games) below for
how to get one.

### Where can I buy or find the games?

Honestly, you mostly can't *buy* them anymore — these are out-of-print CD-ROMs
from 2000–2002, no storefront still carries them, and they never got a digital
re-release (see **Not on Steam** below). The practical way to get a playable copy
today is a preserved disc image from the **Internet Archive** (links below).
[MobyGames](https://www.mobygames.com/) is the catalog for pinning down the exact
release — each title's page lists its editions, platforms, and cover art.

The titles this engine targets:

| Title | MobyGames | Status here |
|---|---|---|
| *Scooby-Doo!: Show Down in Ghost Town* (2000) | [catalog page](https://www.mobygames.com/game/52007/scooby-doo-show-down-in-ghost-town/) | **Playable** (preview) |
| *Scooby-Doo!: Phantom of the Knight* (2001) | [catalog page](https://www.mobygames.com/game/38439/scooby-doo-phantom-of-the-knight/) | In development |
| *Scooby-Doo!: Jinx at the Sphinx* (2001) | [catalog page](https://www.mobygames.com/game/62493/scooby-doo-jinx-at-the-sphinx/) | In scope (not yet playable) |
| *Scooby-Doo!: Case File #1 – The Glowing Bug Man* (2002) | [catalog page](https://www.mobygames.com/game/28063/scooby-doo-case-file-1-the-glowing-bug-man/) | In scope (not yet playable) |
| *Disney Activity Center: Disney's 102 Dalmatians* (2000) | [catalog page](https://www.mobygames.com/game/120509/disney-activity-center-disneys-102-dalmatians/) | Same engine family (confirmed) |

They all come from the same studio, **TerraGlyph** — its full catalog is on
MobyGames under
[TerraGlyph Interactive Studios, L.P.](https://www.mobygames.com/company/3679/terraglyph-interactive-studios-lp/)
and
[TerraGlyph Productions Limited](https://www.mobygames.com/company/35436/terraglyph-productions-limited/);
the later *Case File* title was published by
[ImageBuilder Software](https://www.mobygames.com/company/3355/imagebuilder-software-inc/).

**Not on Steam.** We checked directly — none of the classic Learning Company
*Scooby-Doo* titles are on Steam. The only Scooby *game* sold there is the
unrelated
[*Scooby-Doo! & Looney Tunes Cartoon Universe: Adventure*](https://store.steampowered.com/app/294280/)
(WayForward / Warner Bros., 2014) — a modern title this engine doesn't touch, so
Steam isn't where you'll find these.

**Get a playable copy — Internet Archive.** For *Showdown in Ghost Town*, two
genuinely different builds are archived: an
[earlier release](https://archive.org/details/scooby-doo-showdown-in-ghost-town-2000)
and the
[later v1.2 revision](https://archive.org/details/ShowdowninGhostTown1.2) (different
`Scooby.exe` and `TGIFILE.ART`, so they're distinct versions, not the same disc
twice). ScummVM reads the disc image's files directly — that *is* the game. If
you'd rather own a physical original, used discs still turn up secondhand (eBay,
used-software sellers), but that's a collector's option, not a requirement.
[Emuparadise](https://www.emuparadise.me/roms-isos-games.php) catalogs the series
too, though it no longer hosts downloads.

Curious how these were identified? The engine's casefile walks through
[reconciling the TerraGlyph catalog against MobyGames](https://github.barefootbetters.com/terraglyph-engine/docs/work-packets/WP-011-casefile-decompdecomp/#mobygames-dev-catalog-reconciled-11-titles-two-entities-what-it-misses-2026-11-21)
— which of these titles share the engine, and which ones the catalog misses.

### Where do I report a problem?

On the fork's issue tracker:
[barefootbetters/scummvm issues](https://github.com/barefootbetters/scummvm/issues).
Include your OS, how you got the build (the Windows preview, or a source build with
its `configure` flags), the title, and what you expected vs. what happened. Because
this is a fork, **don't** file TerraGlyph-engine issues on scummvm.org.

## See also

- [[Download and Install|Download-and-Install]] · [[Screenshots]] · [Screen map](Screenshots#screen-map)
- [Engine status & limitations](https://github.barefootbetters.com/terraglyph-engine/docs/reference/scummvm-wiki-scooby/)
