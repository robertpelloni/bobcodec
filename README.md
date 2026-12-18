# bobcodec

**bobcodec — the codecs — video and audio compression category library** of the b[lib] family.

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No combining work has been
done; it follows the stabilization gate (library/tooling/language first).

One category library per domain, each combining that category's major
libraries as pinned reference submodules — these become "the libs for the
other software eventually": the standard library layer the rest of the stack
(btk/bobui, blang, bobwm, bobos) builds on. Registry:
`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §8. Build instructions:
[BUILDER-PROMPT.md](BUILDER-PROMPT.md).

## Reference submodules (`libs/`)

| Path | Source | Pin |
|---|---|---|
| libs/x264 | https://code.videolan.org/videolan/x264.git | 0480cb05fa188d37ae87e8f4fd8f1aea3711f7ee |
| libs/x265 | videolan/x265 | 419182243fb2e2dfbe91dfc45a51778cf704f849 |
| libs/libvpx | webmproject/libvpx | 047feb87a4dbb02c69471dd6456c22a4b9f0fc7a |
| libs/libaom | https://aomedia.googlesource.com/aom | 763342fa54c4b65f5c75ba4a9d977823a5212cf5 |
| libs/dav1d | videolan/dav1d | cb287e947ecb40e1fb6626212143fdb35743c5a7 |
| libs/svt-av1 | AOMediaCodec/SVT-AV1 | 11eab0ff868c9f6ea9bb55dcb9e017623d7e87a2 |
| libs/flac | xiph/flac | 59fa3402cb19b6b7c85b916f138cfb03c7b27504 |

Boundary (registry §8.5): codec implementations live here. Opus is NOT duplicated here — it is already pinned in bobsound (libs/opus) and is cross-referenced. Image codecs (PNG/JPEG/WebP/TIFF/EXR formats) live in bobimage, not here. x264 and libaom are pinned at their canonical homes (VideoLAN GitLab, AOMedia googlesource); x265, dav1d, and SVT-AV1 are pinned from their GitHub mirrors of Bitbucket/VideoLAN-GitLab/GitLab canonical homes respectively.
