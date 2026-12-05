# mwocto Design Doc — Project Vvardenfell

Morrowind as a Final Fantasy VI Pixel Remaster. Standalone OpenMW fork, real game data, PR presentation layer.

## Aesthetic ruling (decided)

Octopath-style runtime pixelation is acceptable and chosen. The world and characters stay fully 3D; the pixel look comes entirely from the render pipeline. No offline sprite baking — that removes the hardest planned subsystem.

## 1. Why this is tractable

OpenMW cleanly separates rendering (osg), scene management, and game logic (ESM loading, scripts, AI, combat). A Pixel Remaster mode is therefore a new render path + UI reskin + optional combat presentation layer, not a rewrite.

## 2. Render pipeline

Internal low-res buffer → palette quantization → dither → nearest-neighbor upscale.

| Stage | Setting | Notes |
|---|---|---|
| Internal resolution | 384×224 (SNES) or 480×270 (Octopath-ish) | config knob; 384×224 for maximal FF6 |
| Camera | Orthographic, pitched ~30-35°, locked | classic ¾ JRPG dungeon view |
| Texture filtering | Nearest on all world geometry | osg state-set override |
| Palette | 15-bit RGB (32 levels/channel) | keep full 15-bit rather than indexed |
| Dither | 4×4 Bayer, ordered, after quantization | biggest single "pixel smell" win |
| Upscale | Integer nearest-neighbor to window | fallback: sharp non-integer sampling |
| Fog | Shorter draw distance, per-region tuning | hides pop-in like FF6 background fade |
| Lighting | Simplified per-vertex / flat-ish | clamp per-pixel PBR, reads "modern" |

Optional: CRT scanline toggle, per-region colour grading (red Molag Amur, blue-green Bitter Coast).

## 3. Characters

NPCs, creatures, player remain 3D meshes with normal skeletal animation. They pixelate for free at internal resolution. Cost: smooth 3D animation rather than stepped 2D walk cycles — accepted. Tune animation playback speed slightly snappier; check per-creature readability at low res (cliff racers must still read as a threat).

## 4. UI / dialogue

Morrowind's hyperlink topic dialogue maps onto an FF6 blue-window menu: same list-of-topics interaction, restyled MyGUI widgets (bordered gradient windows, hand-drawn cursor, pixel font atlas). Inventory as grid window (paper doll optional stretch).

## 5. Combat (staged module)

- Stage 0 (slice minimum): real-time combat, unchanged, pixelated.
- Stage 1: encounter mode — combat freezes the world, FF6-style command menu (Attack/Magic/Item/Flee), rounds resolved with Morrowind's existing hit/chance formulas.
- Stage 2: ATB bars, turn order, encounter transition (screen swirl/wipe) on aggro.

All stats/spells/resistances straight from the ESM. No rebalancing, only presentation.

## 6. Vertical slice

Seyda Neen → Balmora corridor (both towns + road; Pelagiad optional). Creation (restyled), Fargoth, Caius opening. Full pipeline with all tuning knobs exposed in config. Restyled dialogue + inventory. Combat Stage 0 min, Stage 1 stretch. Out of scope for slice: world-map travel mode (Fast Travel window interim), MGE/XE shader packs.

## 7. Risks

1. Ortho camera vs interiors designed for 1st person — per-cell camera pitch/distance override table.
2. Ashland terrain noise at low res — possible contrast boost / sharpening before quantization.
3. Mod compatibility — ship PR mode as launch flag, not replacement.
4. Licensing — GPL-3 fork fine; game data from user's own install; no Bethesda assets redistributed.

## 8. Build order

1. Fork OpenMW; `--pixel-remaster` render path flag.
2. Post chain: quantize + Bayer dither + nearest upscale.
3. Ortho locked camera + per-cell overrides.
4. Font + window restyle.
5. Slice content gating.
6. Combat Stage 1.
