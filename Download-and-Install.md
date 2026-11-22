# Download & install

The engine is **not** in stock/upstream ScummVM — it lives on our fork,
[barefootbetters/scummvm](https://github.com/barefootbetters/scummvm) (branch
`scooby-engine`). On **Windows** you can grab a ready-to-run preview; on other
platforms you build from source.

> **You supply the games.** This project distributes **no** game data. You need
> your own original *Scooby-Doo* CD-ROM (or a copy of its files). ScummVM reads
> the disc you point it at; nothing here ships copyrighted content.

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
