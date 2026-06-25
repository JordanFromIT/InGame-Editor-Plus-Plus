# InGame Editor++ (IGE++)

A fork of **In-Game Editor+ (IGE+) v46** by N.Core (itself a fork of DonQuiche's
original In-Game Editor), targeted at **modern Vox Populi (5.x)**.

Upstream: <https://github.com/n-core/InGame-Editor-Plus> (`upstream` remote)

## Why this fork exists

IGE+ v46 (May 2023) was written against an older Vox Populi database schema.
Newer VP releases (5.x) **deleted three database tables** that were made obsolete
by an improvement-adjacency / era-yield rework. IGE+ calls these tables directly
as Lua iterators (`for row in GameInfo.SomeTable(...)`), and calling a
now-missing table is a call on a `nil` value — which **aborts IGE+ startup**:

```
IGE_API_Data.lua:1138: attempt to call field
'Improvement_AdjacentImprovementYieldChanges' (a nil value)
→ "IGE couldn't start, probably because of another mod."
```

## The fix

Verified against a live VP **5.3.3** database (828 tables) that exactly **one**
referenced table is both *live in IGE code* and *missing from VP*:
`Improvement_AdjacentImprovementYieldChanges` (replaced upstream by
`Improvement_YieldPerXAdjacentImprovement`). The two other removed tables
(`Feature_YieldPerEra`, `Terrain_EraYieldChanges`) are inside `--[[ ]]` block
comments, so they never execute.

`IGE_API_Data.lua` now guards the table before iterating it:

```lua
if GameInfo.Improvement_AdjacentImprovementYieldChanges then
    for row in GameInfo.Improvement_AdjacentImprovementYieldChanges(...) do
        ...
    end
end
```

Cost: IGE+'s yield tooltips no longer list "adjacent-improvement" yield bonuses
(a mechanic VP redesigned anyway). Everything else works.

## Mod identity

| Field   | IGE+ (upstream) | IGE++ (this fork)                      |
|---------|-----------------|----------------------------------------|
| Name    | InGame Editor+  | InGame Editor++                        |
| Mod GUID| `170c8ed1-…`    | `017a9a61-8562-4331-891d-c26cfef72d2f` |
| Version | 46              | 47                                     |

A new GUID makes IGE++ a distinct mod, so it can coexist with / replace IGE+
cleanly. Disable the old IGE+ in the Mods menu and enable IGE++.

## Deploying (Linux / Steam Proton)

Copy everything except dev files (`.git`, `*.civ5proj`, `README.md`) into:

```
~/.local/share/Steam/steamapps/compatdata/8930/pfx/drive_c/users/steamuser/Documents/My Games/Sid Meier's Civilization 5/MODS/IGE++ (v 47)/
```

Then delete `cache/Civ5ModsDatabase.db` so the game rescans the mod list, and
enable **InGame Editor++** from the Mods menu.
