# bobcodec

**BDK category library — codecs.** One category library per domain: the domain's major libraries, held as pinned reference submodules, to be combined into a unified library under the BDK program.

## Status — Dec 29, 2026

**Staging: COMPLETE** (Dec 18, 2026). This repository is a pinned reference collection — the domain's major libraries held as git submodules at live-verified pins (table below). Combining them into a unified library is the long-term BDK program; no combining work has been run.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the pinned-submodule structure is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), the library family of United Beats Technology Company (United Beats LLC). In the boblibs architecture spec (Dec 22, 2026), this collection is a Stratum-1 reference shelf. Program record: the BDK split registry, held by the BDK hub lane.

## Scope

Video and audio compression implementations.

Boundaries: codecs live here, except Opus, which was pinned earlier in bobsound and is cross-referenced, not duplicated. Image formats live in bobimage, not here.

## Reference submodules (7)

| Path | Source | Pin |
|---|---|---|
| libs/dav1d | https://github.com/videolan/dav1d.git | cb287e947ecb40e1fb6626212143fdb35743c5a7 |
| libs/flac | https://github.com/xiph/flac.git | 59fa3402cb19b6b7c85b916f138cfb03c7b27504 |
| libs/libaom | https://aomedia.googlesource.com/aom | 763342fa54c4b65f5c75ba4a9d977823a5212cf5 |
| libs/libvpx | https://github.com/webmproject/libvpx.git | 047feb87a4dbb02c69471dd6456c22a4b9f0fc7a |
| libs/svt-av1 | https://github.com/AOMediaCodec/SVT-AV1.git | 11eab0ff868c9f6ea9bb55dcb9e017623d7e87a2 |
| libs/x264 | https://code.videolan.org/videolan/x264.git | 0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee |
| libs/x265 | https://github.com/videolan/x265.git | 419182243fb2e2dfbe91dfc45a51778cf704f849 |

Pins were live-verified at staging (Dec 18, 2026) and are read back from this repository's live tree for this rewrite. A pin is the version: a bump is a pin change, verified the same way.

## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
