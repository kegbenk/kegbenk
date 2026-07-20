### Hi, I'm Benjamin

Building on-device reading tech for Apple platforms.

**Open source**

- **[Scribe](https://github.com/kegbenk/scribe)** — on-device PDF & EPUB extraction for iOS/macOS. Reading-app-ready chapters, footnotes, and images using Apple frameworks only: no server, no network, your documents never leave the device.
- **[folio](https://github.com/kegbenk/folio)** — reconstructs the structure of a *scanned* book: chapters, titles, footnotes, and the printed-folio → PDF-page offset that nothing else recovers. Sits on top of [Marker](https://github.com/datalab-to/marker)'s output; not affiliated with Datalab.
- **[rsvp-timing](https://github.com/kegbenk/rsvp-timing)** — Optimal Recognition Point and per-word pacing, as parity-locked JavaScript and Swift twins. A derivative of [thomaskolmans/rsvp-reading](https://github.com/thomaskolmans/rsvp-reading) (MIT), whose authors established its API; see the repo's NOTICE for the full contributor chain.
- **[vidstrackt](https://github.com/kegbenk/vidstrackt)** — video-to-text via Apple Vision. `brew install kegbenk/tap/vidstrackt`.

**Products**

- **Velo** — an RSVP reader for iOS and macOS, built on Scribe, with on-device document intelligence.
- **Chorez** — household chore tracking.

**On evidence.** Scribe's extraction quality is measured, not claimed: a hand-annotated book corpus, locked regression baselines, and [published benchmarks](https://github.com/kegbenk/scribe/blob/main/docs/benchmarks.md). folio ships the same way — a corpus of real scanned books, each with an expected outcome, where degrading safely counts as a pass and shipping confident garbage counts as a failure. rsvp-timing holds its two implementations to 527 golden vectors in CI, because the hand-written "byte-for-byte parity" comment it used to rely on had been quietly false for months.
