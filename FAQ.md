# FAQ

### My game doesn't show up in the launcher

*Showdown* (the playable preview) appears in the launcher normally. *Phantom of the
Knight* is still in development and is hidden unless you enable **Show games marked
as unstable / testing** in ScummVM's **Global Options ▸ Miscellaneous** (older
builds call it *"Show ScummVM in unstable mode"*). Either way, you can always add a
title directly from its disc path with **Add Game…**. Full details are on the
[install & run guide](https://github.barefootbetters.com/scooby-engine/docs/reference/download-and-install/#run-a-game).

### Where do I point ScummVM?

At your disc's **`\scooby\`** folder (or the disc root). That's the folder holding
`TGIFILE.ART`, `object.ini`, `Scooby.eng`, the `.dat` audio archives, and the
`BK.NNN` cutscenes. The engine never runs the disc's own `.exe` or its
`binkw32.dll` — ScummVM decodes everything itself.

### Is this official ScummVM?

No. It's our own **fork** of ScummVM with the `scooby` engine added, not part of
upstream ScummVM — installing ScummVM from a package won't include it. The honest,
longer answer (it's an AI-assisted reverse-engineering project, and upstream's
policy asks for a human sole author) is on
[Why the engine is a ScummVM fork](https://github.barefootbetters.com/scooby-engine/docs/reference/why-forked-scummvm/).

### Do I need to own the game?

Yes. This project ships **no** game data — you supply your own original
*Scooby-Doo* CD-ROM (or a copy of its files). ScummVM reads the disc you point it
at; nothing here distributes copyrighted content.

### Where do I report a problem?

On the fork's issue tracker:
[barefootbetters/scummvm issues](https://github.com/barefootbetters/scummvm/issues).
Include your OS, how you got the build (the Windows preview, or a source build with
its `configure` flags), the title, and what you expected vs. what happened. Because
this is a fork, **don't** file Scooby-engine issues on scummvm.org.

## See also

- [[Download and Install|Download-and-Install]] · [[Screenshots]]
- [Engine status & limitations](https://github.barefootbetters.com/scooby-engine/docs/reference/scummvm-wiki-scooby/)
