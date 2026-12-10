# Mythic Hand Holding - Changelog

## 1.7.1

- Add Interface 120107 (Patch 12.1.7).

## 1.7.0

- Patch 12.1.5 raid: The Unbinding of Kith'ix (Kith'ix lair) as the first raid tab, with encounter/instance IDs, 37 ability spell IDs, Heroic and Mythic callouts, entrance and loot tips. Auto-opens on zone-in by map ID.

## 1.6.0

- Load on all current clients: Mists of Pandaria Classic (50504), Burning Crusade Classic Anniversary (20506), WoW Forever (16001) and Classic Era (11509).
- Raid tips for every Classic client: 7 Classic Era raids, 9 TBC raids, 5 MoP raids. Each client only shows its own; raids auto-open on zone-in by instance ID.
- Classic clients hide the Mythic+ tab and the retail LFR/N/H/M buttons; WoW Forever uses the Classic Era pack for now.
- Fix: in a raid group, tips now go to /ra instead of /p (which only reached your subgroup).

## 1.5.0

- Right-click a section to choose which tip the next click sends (out of combat).

## 1.4.1

- Add Interface 120105 (Patch 12.1.5).

## 1.4.0

- Season 2 (12.1) raid content: The Venomous Abyss (8 bosses) and The Tidebound Grotto lair (Nymrissa Wavecaller), with encounter IDs, ability spell IDs and per-difficulty callouts.
- Season 2 raids are now the first two raid tabs; Season 1 raids unchanged.

## 1.3.5

- Sync repo version with the published release; 1.3.1-1.3.4 were release-pipeline iterations with no gameplay changes.
- Releases are now cut from the version in the .toc, so main always matches what is on CurseForge.

## 1.3.0

- Version bump for Midnight Season 2 M+ pool plus Midnight expansion raid mode (alpha) on one release line.
- Includes Season 2 dungeon rotation (Patch 12.1) and expansion raid callouts from the alpha branch.

## 1.2.0-alpha.1 (Midnight Season 2 M+ pool)

- **Season 2 dungeon rotation:** replaced all 8 Season 1 dungeons with the Patch 12.1 pool:
  Altar of Fangs, Murder Row, Den of Nalorakk, The Blinding Vale, Voidscar Arena,
  King's Rest, Temple of Sethraliss, Ruby Life Pools.
- Tips sourced from Method M+ guides and Blizzard Season 2 dungeon references.
- Legacy boss encounter IDs kept for KR / Sethraliss / RLP; run `/mhh ej` in new Midnight dungeons to verify IDs.
- Removed Season 1-only spell ID tables (fill S2 IDs with `/mhh ej spells`).

## 1.1.0-alpha.5 (issue #4 — world bosses + say chat)

- **Say Mode** — checkbox and `/mhh say` broadcast tips to local `/s` instead of
  party/instance chat (closes #4).
- World bosses (Lu'ashal, Cragpine, Thorm'belan, Predaxas) were added in alpha.2;
  spell IDs for Thorm'belan and Predaxas verified in alpha.4.

## 1.1.0-alpha.4

- Thorm'belan and Predaxas world boss spell IDs from Adventure Guide.
- Linkify uses separate M+ vs raid spell name lists (fewer false matches).
- Fix `IsInInstance()` call when reading live raid difficulty.
- Spread `RefreshAllMacros` across frames to avoid secure-update hitch.

## 1.1.0-alpha.2 (issue #2 — raids alpha)

- **Verified encounter IDs** from Adventure Guide (Voidspire, Dreamrift, Quel'Danas, Sporefall, world bosses).
- **Sporefall** (patch 12.0.7): Rotmire single-boss raid with Normal/Heroic/Mythic tip variants.
- **World Bosses** entry (Lu'ashal, Cragpine, Thorm'belan, Predaxas) from EJ "Midnight".
- `/mhh ej queldanas` (and similar shortcuts) resolve March on Quel'Danas.
- **Raid difficulty UI:** LFR / N / H / M buttons; auto-detects when you zone into a raid.
- **Difficulty-specific tips:** `extraByDiff` lines append for the active difficulty; journal links use it too.
- **Adventure Guide dumps (no need to be inside the raid):**
  - `/mhh ej list` — list raid instances
  - `/mhh ej <name|id>` — boss encounter IDs
  - `/mhh ej spells <boss|id>` — ability spell IDs
  - `/mhh ej diff` / `/mhh diff` — set journal difficulty for dumps and callouts

## 1.1.0-alpha.1 (issue #2 — raids alpha)

- **Raid mode (alpha):** M+ / Raid toggle in the window; auto-selects raids on zone-in.
- **Midnight expansion raids:** The Voidspire (6 bosses), The Dreamrift (Chimaerus), March on Quel'Danas (Belo'ren, Midnight Falls).
- **Data split:** `MythicHandHolding_Raids.lua` holds raid tips, boss encounter IDs, and future tier packs.
- **New commands:** `/mhh mplus`, `/mhh raid` switch content mode.
- Encounter/spell IDs are placeholders until verified with `/mhh ej`.

## 1.0.36

- Set `X-Curse-Project-ID` so GitHub Actions can upload releases to CurseForge.

## 1.0.35

- Renamed display title to **Mythic Hand Holding** (addon list, window, minimap
  tooltip). Folder and slash commands unchanged (`MythicHandHolding`, `/mhh`).

## 1.0.34

- Bumped `## Interface:` for retail 12.0.7 (`120007`) and PTR 12.1.0
  (`120100`).

## 1.0.33

- Fix multi-line section cycling in Test Mode (line index was not advancing).

## 1.0.32

- Line badges show lines sent (`0/N` until clicked) instead of next line index.

## 1.0.31

- Line badge shows `current/total` on multi-line sections; dropdown width fix.

## 1.0.30

- `EnsureDB()` before UI build; layout fixes for empty panel / nil clickCounts.

## 1.0.29

- Compact ~224px UI, dungeon dropdown, click counters in tooltips.

## 1.0.27

- WoW 11.0+ macro-chaining ban: one `/p` per click; cycle multi-line sections on repeat clicks.

## 1.0.22

- Party chat via `SecureActionButtonTemplate` macrotext (SendChatMessage blocked in keys).

## 1.0.11

- Minimap button, default-hidden window, auto-open on zone-in to tracked dungeons.

## 1.0.1

- Initial release: eight Midnight Season 1 M+ dungeons, interrupt/dispel and boss callouts.
