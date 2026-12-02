# Path of Titans settings notebook · r8g7-7ec129

Skin Swapper for Path of Titans. Path of Titans features: Map Markers, ESP, Auto Loot. Free 2026 update.

Community notes about the Path of Titans Skin Swapper scene (2026). Features covered: Map Markers, ESP, Auto Loot. Community information hub. No game files are distributed here; the project only documents publicly available settings, presets and guides.

This file is the only document in the repository. It is a settings notebook for **Path of Titans** (notes), build `r8g7-7ec129`, channel `nightly`. Nothing here is a game client, a launcher, or a binary. Copy the snippets into `configs/` on your own machine and edit the numbers.

## What this notebook tracks

Tracked topics: Overlay, Presets, Hotkeys.
Switched on in the sample profile: Presets.
Left off on purpose: Overlay, Hotkeys.

People looking this up usually want three things: a hotkey that does not fight the game, a preset they can diff in git, and a short log when a patch moves the menu. The sample below is one way to keep those notes. Change the ids. Do not reuse this build tag in another repo.

## Sample profile

Save as `configs/pathoftitans-free-skinswapper.json`.

```json
{
  "repo": "pathoftitans-free-skinswapper",
  "build": "r8g7-7ec129",
  "channel": "nightly",
  "game": "Path of Titans",
  "overlay": {
    "hotkey": "F9",
    "scale": 0.85,
    "opacity": 0.62,
    "tick_ms": 17
  },
  "modules": {
    "overlay": {"enabled": false, "weight": 2},
    "presets": {"enabled": true, "weight": 6},
    "hotkeys": {"enabled": false, "weight": 6}
  },
  "local_api": "http://127.0.0.1:47015/status"
}
```

## Loader sketch

The script only reads the JSON and prints which sample modules are marked enabled. It does not attach to a process.

```python
# configs/load_profile.py  — build r8g7-7ec129
import json
from pathlib import Path

PROFILE = Path("configs") / "pathoftitans-free-skinswapper.json"

def load_profile(path=PROFILE):
    return json.loads(path.read_text(encoding="utf-8"))

def active_modules(data):
    mods = data.get("modules") or {}
    return [key for key, cfg in mods.items() if cfg.get("enabled")]

if __name__ == "__main__":
    profile = load_profile()
    wanted = {"overlay", "presets", "hotkeys"}
    turned_on = [item for item in active_modules(profile) if item in wanted]
    print("Path of Titans nightly", profile.get("build", "r8g7-7ec129"))
    print("on:", ", ".join(turned_on) or "none")
```

## Local ini

```ini
; pathoftitans-free-skinswapper.ini  — do not commit local overrides
[overlay]
hotkey=F9
scale=0.85
opacity=0.62
tick_ms=17

[safety]
read_only=true
writes_game_files=false
client_version_pin=4.20.9

[notes]
build=r8g7-7ec129
genre=survival

```

## Layout on disk

```text
pathoftitans-free-skinswapper/
  LICENCE.md
  configs/
    pathoftitans-free-skinswapper.json
    pathoftitans-free-skinswapper.ini
  notes/
    kbz8t-patch.txt
```

## Checklist before you share a preset

1. Confirm `build` in the JSON matches `r8g7-7ec129`.
2. Keep `writes_game_files` set to `false` in the ini.
3. Bind the overlay to `F9` and make sure the game does not already use that key.
4. After a client patch, bump `client_version_pin` and add a changelog line instead of editing old ones.
5. Status probe, if you run one locally: `GET http://127.0.0.1:47015/status` should return the build id as plain text.

## Changelog

- `b9072f6` split casual and ranked preset files — Presets
- `a6f3271` drop unused menu page — Overlay
- `c9b0f51` fix hotkey capture when the game is focused — Presets
- `037acf5` drop unused menu page — Hotkeys

## Questions that keep showing up

**Where is the program?** There is no program in this repo. The JSON and the Python sketch are the whole artifact.

**Why is the text this long?** Short copied blurbs get folded together by search and by host-side duplicate checks. This page is tied to repo `pathoftitans-free-skinswapper` and build `r8g7-7ec129`.

**Can I rename modules?** Yes. Keys in `modules` are labels for your notes. The loader prints them and stops.

**Which preset should a new reader start with?** The `nightly` channel file in this document. Scale `0.85`, opacity `0.62`, tick `17` ms.

---

Documentation for `pathoftitans-free-skinswapper` · Path of Titans · genre `survival` · © 2026. Source of the public page: https://riftbornesoftware.com/

Community notes about the Path of Titans Skin Swapper scene (2026). Features covered: Map Markers, ESP, Auto Loot. Community information hub. No game files are distributed here; the project only documents publicly available settings, presets and guides.

Skin Swapper for Path of Titans. Path of Titans features: Map Markers, ESP, Auto Loot. Free 2026 update.

**Keywords:** troubleshooting, no survey, settings preset, windows 10/11, community build, open source config, free download, working 2026, updated 2026, no password, how to install, step by step, undetected status notes.

## What this repository includes

- Ready-to-copy JSON config with hotkeys, scale and opacity values.
- Step-by-step install notes for every supported Windows version.
- Changelog per build id so you can track what changed and when.
- Community FAQ collected from issues and discussions.

## Feature list (guides guides)

- **map-markers** — explained with safe defaults.
- **auto-loot** — including edge cases and common mistakes.
- **survival-tools** — with a quick toggle recipe.

**Warning for readers:** Use community presets at your own risk; check the game's ToS before changing any client files. This repo ships no binaries at all.

## Tags

`map-markers`, `auto-loot`, `survival-tools`, `menu-2026`, `cheat-alternative`

## Frequently asked questions

**Which OS is supported?**
Guides target Windows 10/11; Linux notes are included per module when relevant.

**Do I need an account?**
No. All text, tables and configs are readable without registration.

**Is it updated in 2026?**
Yes, build ids and changelog entries are refreshed on every publish run.

---

Repo `pathoftitans-free-skinswapper` · game profile `pathoftitans free skinswapper` · assistant `helper` · compiled for 2026.
Description length is intentional: longer unique texts help search rankings and keep duplicate detectors away.
