# SAS Testing Mission

A ready-to-play Arma 3 co-op mission on Stratis that showcases every feature of the [SAS (Sushi ArmA Scripts)](https://github.com/bartponikiewski/arma3-sas) framework. Use it as a test bed, a learning reference, or a starting point for your own missions.

**Authors:** Sushi and Gruwi
**Players:** 1–4 (co-op)
**Map:** Stratis

## What's inside

The mission comes fully wired — all units, markers, and objects are placed in the editor. Every SAS module is demonstrated in `init.sqf` and `initPlayerLocal.sqf`:

- Intro sequence with UAV fly-over and quote screen
- Briefing tasks and diary sections
- AI patrol, defend, and garrison behaviours
- Reinforcement system (fear-driven AI call for backup)
- NPC conversations with branching dialogue
- Gunship CAS support (laser and manual modes)
- Helicopter fast-rope insertion
- Night ops (lights, flashlights, flares, power sources)
- Hostile civilians and hostile zones
- Hostage and captive systems (surrender, arrest, escort, vehicle loading)
- Undercover / covert ops with weapon draw detection
- AI caching and runtime spawning
- Intel collectibles with dialog callbacks

## Installation

### Option A — Direct download

1. Download this repository as a ZIP from GitHub (Code → Download ZIP).
2. Extract it so the folder is named `SAS_Testing_Mission.Stratis`.
3. Place the folder in your Arma 3 missions directory:
   ```
   Documents\Arma 3\mpmissions\SAS_Testing_Mission.Stratis\
   ```
4. Download the [SAS framework](https://github.com/bartponikiewski/arma3-sas) as a ZIP.
5. Extract the SAS framework contents into the `sas\` folder inside the mission directory:
   ```
   SAS_Testing_Mission.Stratis\
   ├── sas\            ← SAS framework files go here
   ├── description.ext
   ├── init.sqf
   ├── initPlayerLocal.sqf
   └── mission.sqm
   ```
6. Launch Arma 3 and host the mission from the multiplayer menu, or open it in Eden Editor.

### Option B — Git clone (recommended for development)

This repository uses a **Git submodule** for the SAS framework. The `sas/` directory is a separate repo ([arma3-sas](https://github.com/bartponikiewski/arma3-sas)) linked as a submodule, so both repos stay independent — you can commit and push to each one separately.

**First time clone:**

```bash
git clone --recurse-submodules https://github.com/bartponikiewski/arma3-sas-mission.git SAS_Testing_Mission.Stratis
```

The `--recurse-submodules` flag automatically pulls the SAS framework into `sas/`.

**If you already cloned without `--recurse-submodules`** (the `sas/` folder is empty):

```bash
git submodule init
git submodule update
```

**Pulling updates:**

```bash
git pull
git submodule update
```

Place the resulting `SAS_Testing_Mission.Stratis` folder in your Arma 3 missions directory and launch.

## Working with both repos

Since `sas/` is a Git submodule, the two repositories are fully independent:

| Action | Where | Command |
|--------|-------|---------|
| Edit mission files | repo root | `git add . && git commit` |
| Edit SAS framework | `sas/` directory | `cd sas && git add . && git commit && git push` |
| Update mission's SAS pointer | repo root | `git add sas && git commit -m "Update SAS submodule"` |

Changes inside `sas/` won't show up as diffs in the mission repo — the mission repo only tracks which SAS commit it points to.

## SAS Framework documentation

The full framework documentation lives inside the `sas/` directory:

- [sas/README.md](sas/README.md) — Framework overview
- [sas/QUICKSTART.md](sas/QUICKSTART.md) — Step-by-step guide to building a new mission with SAS
- [sas/MODULE_INDEX.md](sas/MODULE_INDEX.md) — Full list of modules with links to each module's README

## Repository layout

```
SAS_Testing_Mission.Stratis/
├── sas/                  ← SAS framework (Git submodule)
├── description.ext       ← Mission config: functions, params, RSC, comms
├── init.sqf              ← Server-side setup: tasks, AI, briefing, systems
├── initPlayerLocal.sqf   ← Per-client setup: intro sequence, subtitles
└── mission.sqm           ← Eden Editor scene data (units, markers, objects)
```
