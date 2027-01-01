# Boojy Suite

**Your creative space.** I'm Tyr. I build free, open-source creative apps that I want to use
myself. I want them to feel welcoming on day one and capable enough to keep using for years.
Every creative feature is free, including for commercial use. The apps work offline without
an account and keep your work in your hands.

**New here?** This page tells you what exists and where to go. **[`VISION.md`](VISION.md)** explains
*why* Boojy exists and where it's heading. Each app repo's own README covers how to run it.
The live site is **[boojy.org](https://boojy.org)**.

## The apps

Boojy Audio and Boojy Notes are my main projects. There's no fixed release order.

| Repo | What it is | Status |
|------|------------|--------|
| **[boojy-audio](https://github.com/boojyorg/boojy-audio)** | Cross-platform DAW for recording, arranging and mixing audio and MIDI, with VST3 support | **Early access — v0.6.0.** Reliability is the priority for v0.7.0. |
| **[boojy-notes](https://github.com/boojyorg/boojy-notes)** | Markdown notes in ordinary files, with optional Dropbox sync | **Beta — v0.27.0.** Android in testing. |
| **boojy-design** | Drawing and image editing | **Experimental — v0.4.0.** Private preview, offline. |
| **[boojy-web](https://github.com/boojyorg/boojy-web)** | Source for [boojy.org](https://boojy.org) | **Live** |
| **boojy-cloud** | Possible [optional sync service](VISION.md#sync-and-boojy-cloud) | **Dormant.** No planned launch. |

*Status is updated on releases and when an app's state changes. Each repo's `CHANGELOG.md` is
authoritative if this table trails, and each repo's `docs/BACKLOG.md` says what's next.*

## How this folder works

This repo is the **suite umbrella** — a thin container for cross-project strategy and shared
conventions. Each app is its own independent git repo nested inside it (gitignored here, tracked in
its own remote). This README is an orientation map, **not** how-to-run-an-app docs.

## Where things live

| Looking for… | Go to |
|--------------|-------|
| **Strategy / why** (lineup, roadmap, principles, licensing) | [`VISION.md`](VISION.md) |
| **Shared rules** every repo inherits (process, branch discipline, memory model) | [`AGENTS.md`](AGENTS.md) |
| **Brand** (colors, logos, name & handles) | [`docs/BRAND.md`](docs/BRAND.md) |
| **Repo scaffold** (what a standard Boojy repo contains + how to set up its gate) | [`docs/REPO_TEMPLATE.md`](docs/REPO_TEMPLATE.md) |
| **App-specific** architecture, stack, gotchas | that repo's own `AGENTS.md` + `.claude/rules/` |

Starting a new app? Scaffold its repo from
[`docs/REPO_TEMPLATE.md`](docs/REPO_TEMPLATE.md).

## Contributing

Boojy is a personal project and isn't accepting code contributions or pull requests right now.
Feedback and bug reports are welcome by email at [tyr@boojy.org](mailto:tyr@boojy.org).
See [CONTRIBUTING.md](CONTRIBUTING.md).
