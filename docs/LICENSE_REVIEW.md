# Preliminary redistribution review

Inspected the 0168 source ZIP inventory and selected license texts. Simply Love declares GPL-3.0-or-later; the included OpenOrbis license text is GPLv3. DejaVu includes Bitstream Vera terms; Noto CJK has a bundled copyright file. FFmpeg 6.1.1 source archive, Lua, miniz, minimp3 and other dependencies require individual review. The reference ITGmania directory includes Simply Love assets and a Miso font application EULA. The archive contains a compiled `sce_module/GrooveStats.prx`; provenance and redistribution rights require verification. Review all music, graphics, noteskins, fonts, binary modules, dependency build flags, source obligations and secrets before publication. No project-wide license selected. This is an inventory, not a completed legal audit.

## Build 0168 source inspection

Developer: SBUXSURG with AI assistance. Intended project license: GPL-3.0-or-later, pending compatibility review.

| Component | Evidence and action |
|---|---|
| Simply Love | Simply-Love-license.txt and reference theme LICENSE present; preserve notices. |
| StepMania / ITGmania | Verify exact upstream revisions and component-specific notices. The reference root LICENSE alone is not proof of all asset rights. |
| OpenOrbis | OpenOrbis-license.txt present; review distributed SDK components separately. |
| Noto / DejaVu | License files present; map converted font assets to originals. |
| miniz / minimp3 | License files present; preserve both. minimp3 notice is CC0 1.0. |
| FFmpeg 6.1.1 | Source tarball and build script present; script enables static linking without enable-gpl or enable-nonfree. Confirm actual configuration and LGPL compliance, including relinking requirements where applicable. |
| Miso | Separate application EULA in reference tree; exclude restricted material unless redistribution rights are established. |
| Lua | Headers present; verify version and preserve applicable copyright notice. |
| GrooveStats.prx | Compiled module present; verify provenance, corresponding source and redistribution permission. |
| Songs and theme audio | assets/songs includes original0.ssc (Goin' Under, NegaRen, chart credit Fraxtil), other original charts and test chart. Verify music/chart rights individually; exclude unverified material from public source and PKG. Theme audio requires equivalent review. |

Release gate: keep repository private; do not publish existing PKG until assets and corresponding source obligations are resolved. This is a preliminary source inspection, not a completed legal clearance.
