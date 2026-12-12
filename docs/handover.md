# mwocto — Design Spec & Implementation Handover

**Audience:** the coding agent (Claude Opus 5.5) working on Zeus, or any future implementer.
**Project:** Project Vvardenfell — Morrowind as a Final Fantasy VI Pixel Remaster.
**Repo:** `telperion2025/mwocto` (standalone OpenMW fork, GPL-3.0).
**Doc status:** v1.0, 2026-12-12. Companion doc: `docs/design.md` in this repo (aesthetic rationale + risks).

---

## 0. Mission statement

Turn the real Morrowind game data into a 16-bit-style JRPG by post-processing and camera/UI changes only. **We do not touch game logic, stats, formulas, or content.** The game underneath remains authentic Morrowind; every visual and feel change is presentation-layer.

Non-goals: sprite baking, remeshing, rebalancing, new content, asset redistribution.

## 1. Aesthetic contract (already ruled — do not relitigate)

1. **Octopath-style runtime pixelation.** World and characters stay fully 3D. The pixel look comes only from the render pipeline.
2. FF6-PR *presentation language*: chunky pixels, dither, blue gradient windows, locked camera, short fog.
3. Combat staging (Section 6) is optional per-milestone, presentation-only.

## 2. Current state of the world (2026-12-12)

- Repo `telperion2025/mwocto` = full OpenMW history + tags (through 0.52-rc2) merged with a seed commit. `README.md` = OpenMW's; project readme = `MWOCTO_README.md`; design doc = `docs/design.md`.
- The OpenMW OSG fork builds and installs on Zeus via MacPorts deps (Section 7). **Verify** whether the OpenMW cmake build itself has completed successfully before starting; it had not been attempted as of 2026-12-06.
- Work branch `pixel-remaster` may not exist yet. Create it off `main` if absent: all changes go on `pixel-remaster`; `main` stays clean for upstream merges (`upstream` = github.com/OpenMW/openmw).

## 3. Milestone PR1 — The flag and the chain

Goal: `openmw --pixel-remaster` renders the vanilla world through the full chain. This single screenshot is the project's proof of life.

**3.1 Flag.** Add `--pixel-remaster` to the openmw binary's arg parsing (start at `apps/openmw/main.cpp` / engine arguments; components also parse launch args — locate both). The flag must gate ALL changes in this document. Without it, behaviour must be bit-identical to upstream. No config-file-only path; flag only.

**3.2 Post-processing chain.** Prefer OpenMW's built-in post-processing framework (0.48+): investigate `apps/openmw/mwrender/postprocessor.cpp` and `resources/postprocessing/` first. If the framework's chains support order + offscreen render targets, the pixel work is three passes and NO render-path rewrite:

- **P1 Pixelate:** render scene to a low-res buffer. Resolution knob: 384×224 (default, max FF6) and 480×270 ("octo") — expose as `--pr-res <WxH>`. Nearest sampling only.
- **P2 Quantize + dither:** 15-bit RGB quantization (5 bits/channel, i.e. `round(c*31)/31`), then 4×4 Bayer ordered dithering applied *before* rounding, in the same pass. Dither strength knob `--pr-dither <0.0-1.0>` (default 1.0).
- **P3 Upscale:** integer nearest-neighbor to window size where divisible; sharp (unfiltered) sampling otherwise. No bilinear. No anti-aliasing anywhere in the chain.

Ordering matters: dither noise then quantize reads period-correct; quantize then upscale must stay nearest.

**3.3 Texture + fog defaults under the flag:**
- Force nearest-neighbor texture filtering on world geometry (osg state-set override).
- Reduce default fog/draw distance (config knob; start aggressive, tune to taste).
- Acceptance gate for PR1: standing in Balmora with the flag, screenshot reads as 16-bit pixel art; without the flag, identical to upstream; toggling `--pr-res` visibly changes pixel size.

## 4. Milestone PR2 — Locked JRPG camera

- Orthographic camera, pitch ~30–35°, fixed rotation, follows player. Disable all free-look/first-person input while the flag is active (third-person mode forced).
- Locate camera control in `apps/openmw/mwrender/camera.cpp` (verify). Add a PR ortho follow mode; keep the default camera code untouched.
- **Per-cell override table** for interiors designed for 1st person: a data file (JSON or Lua) mapping cell name → pitch/distance/zoom overrides, with sane defaults. Ship it empty except a couple of test entries (Seyda Neen Cavern interior, Caius's house) with the default actually working.
- Acceptance gate: seamless walking Seyda Neen outdoor + one interior, camera never user-controllable, no collision clipping through walls in default cells.

## 5. Milestone PR3 — UI reskin

- MyGUI skinning only; no layout redesign. FF6 blue-window: deep blue vertical gradient fill, pale ornate 2px border with corner flourishes, blinking hand cursor.
- Pixel font: replace font atlas (Morrowind/OpenMW fonts are swappable, `resources/mygui` + font configs — verify). Choose a free 16-bit-style font; confirm license, commit only the atlas + license file.
- Dialogue: hyperlink topic list stays functionally identical, restyled windows.
- Acceptance gate: topic dialogue, inventory, and main menu all pass with the skin; keyboard nav unchanged.

## 6. Milestone PR4 — Encounter-mode combat (STRETCH)

- Stage 1 only: under a sub-flag `--pr-encounters`, hostiles triggering combat freezes world simulation, shows FF6-style command window (Attack / Magic / Item / Flee), resolves rounds through **unmodified** MW hit/chance/fatigue formulas (drive the existing mechanics; write NO new combat math).
- Do not attempt ATB (Stage 2) in the slice.
- Acceptance gate: a mudcrab fight plays out round-by-round; damage numbers match what vanilla would roll.

## 7. Build environment on Zeus (hard-won — read before building)

- macOS + MacPorts. MacPorts' own OpenSceneGraph port is **dead** on current toolchains (OSG 3.6.5 uses `std::mem_fun_ref`, removed in C++17). Never `port install OpenSceneGraph`.
- OSG must be the OpenMW fork (github.com/OpenMW/osg), built from source into `$HOME/.local`:
  `cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/.local -DCMAKE_PREFIX_PATH=/opt/local .`
- Do NOT force global `-DCMAKE_CXX_STANDARD=17` on the OSG build (breaks the flex-generated cfg lexer). Default standard is correct.
- The local OSG clone carries three sed-commented plugin exclusions in `src/osgPlugins/CMakeLists.txt`: dicom, ffmpeg, gstreamer. Keep them; none are used by OpenMW.
- OpenMW configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH="/opt/local;$HOME/.local" -DCMAKE_FRAMEWORK_PATH=/opt/local/Library/Frameworks .` plus `/opt/local/libexec/qt6` prepended to `CMAKE_PREFIX_PATH` if Qt isn't found.
- If MyGUI is missing from MacPorts: clone github.com/MyGUI/mygui, same `~/.local` install pattern, then re-configure.
- macOS OpenGL deprecation warnings are normal noise; only `error:` lines matter.
- Test run: `./build/openmw --skip-license --data="/path/to/Morrowind/Data Files"` (game data from Andrew's own Morrowind install; never commit or redistribute game assets).

## 8. Engineering conventions

- All changes gated on the flag; zero behavioural change upstream.
- Keep diffs surgical and mark `// PR:` comments at every touchpoint so upstream merges stay findable.
- Commit per milestone sub-step; the Project Ledger (scheduled status emails) reads Andrew's status tracker, so report milestone closes.
- File paths above marked "verify" are from memory of the OpenMW tree, not inspected: confirm against the actual checkout (0.52-era) before editing; the codebase reorganizes between versions.

## 9. Risks the implementer should watch

1. Interiors vs ortho camera (PR2) — the override table exists for this; don't try to solve it algorithmically in the slice.
2. Ashland terrain turning to mush at 384×224 — countermeasure knob: contrast/sharpen pass between P1 and P2 if needed.
3. OpenMW post-process framework and ortho camera interacting — PR2 may need to bypass camera-relative postprocess positioning; verify with a trivial fullscreen pass first.
4. Don't be tempted to make PR mode the default; mod compat requires it stay opt-in.

## 10. Definition of done (vertical slice)

Seyda Neen → Balmora corridor playable with the flag: creation restyled, Fargoth + Caius opening intact, dialogue + inventory restyled, combat Stage 0 (real-time, pixelated). PR4 is a stretch. The slice ships as a demo build gating those cells only (content gating is a config/launch concern, not code).
