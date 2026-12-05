# mwocto

**Project Vvardenfell** — a standalone OpenMW fork that plays the real Morrowind game data (ESM, meshes, textures) through a Final Fantasy VI Pixel Remaster presentation layer.

- Fixed locked orthographic camera (~30-35° JRPG 3/4 view)
- Low internal resolution (384×224 SNES / 480×270), nearest-neighbor upscale
- 15-bit palette quantization + 4×4 Bayer ordered dithering
- Nearest texture filtering, short tuned fog, simplified lighting
- Characters stay fully 3D (**Octopath-style runtime pixelation** — no sprite baking)
- Morrowind hyperlink dialogue restyled as FF6 blue-window menus
- Staged combat module: Stage 0 real-time pixelated → Stage 1 frozen encounter mode with command menu (Attack/Magic/Item/Flee) using unmodified MW hit formulas → Stage 2 ATB

## Status

Design phase. Design doc: docs/design.md.

## Vertical slice

Seyda Neen → Balmora corridor: character creation (restyled), Fargoth encounter, opening Caius questline. Full render pipeline with tuning knobs in config. Restyled dialogue + inventory. Combat Stage 0 (Stage 1 stretch).

## Build order

1. Fork OpenMW; add `--pixel-remaster` render-path flag
2. Post-processing chain: quantize + Bayer dither + nearest upscale
3. Orthographic locked camera + per-cell override table
4. Font + window restyle
5. Vertical-slice content gating (demo build loads only Seyda Neen/Balmora cells)
6. Combat Stage 1

## Legal

Engine fork under GPL-3.0 (OpenMW). No Bethesda assets are committed or redistributed; the game data comes from the user's own Morrowind installation, exactly as with vanilla OpenMW.

## Licence

GPL-3.0 (inherits OpenMW).
