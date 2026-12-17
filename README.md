# agentic-gamedev-skills

A curated set of Agent Skills (SKILL.md) for AI agents doing game development —
Godot 4.7 and engine-neutral disciplines, genres, and publishing workflows.

Agent-agnostic: written for AI agents in JetBrains Air (Copilot and ACP agents),
adapted from the Hermes Agent skill set. Also readable by Hermes itself and any other
agent that supports the Agent Skills format (`SKILL.md` in a named folder).

## Layout

- `skills/godot-*` — Godot 4.7 (GDScript and C#): scripting, scenes, signals, movement,
  tilemaps, physics, animation, UI, resources, audio, shaders, 3D, export, headless tests.
- `skills/<discipline>` — engine-neutral game development: AI, audio, cameras, dialogue,
  game feel, UI/UX, input, level design, performance, physics, procedural generation,
  save systems, shaders, asset creation.
- `skills/<genre>` — card game, FPS, platformer, puzzle, roguelike, RPG, survival-crafting,
  tower defense, visual novel.
- `skills/<workflow>` — game docs, game jam, itch.io publishing, Steam publishing,
  fast prototypes.
- `skills/phase-checkpoint-workflow` — outline → design doc → ROADMAP → per-phase
  checkpoint workflow for phased projects.

## Edits made from the Hermes originals

- Removed `Related skills` sections and cross-references to skills that are not in this repo
  (Unity/Unreal/Roblox/three.js/Phaser/PixiJS companion skills). References to those now point
  to the engine's documentation instead; Context7 can fetch it.
- Removed all Roblox references (not a target engine); the engine-neutral skills now cite
  Godot, Unity and Unreal only.
- Removed Hermes-specific metadata and tool references; `create-game-assets` now hands off to
  whatever image-generation tool the environment provides, or stops at the brief if none exists.
- Everything else is unchanged: all engine-specific code samples, gotchas, scripts and
  `references/` files are kept.

## Using in JetBrains Air

Settings | AI | Air | Skills → Manage Skill Directories → add the absolute path to
`skills/` in this checkout. A skill's body is loaded only when it is triggered, so the
standing cost of each skill is its one-line `description`.

## Syncing

These are copies, not symlinks, so upstream Hermes skill updates are not picked up
automatically. Re-copy the skill folder and re-apply the edits above when that matters.
