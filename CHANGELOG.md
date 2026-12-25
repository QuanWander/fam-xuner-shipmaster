# Changelog

## 1.1.12 — 2026-12-26

- Added a **Simplified Chinese voice pack**: `928226dec7541759.patch_0` (84,480 B) + `.stream` (14,781,600 B) replaces the 328 Ship Master streams in the Chinese voice bank (archive `928226dec7541759`, bank `6212200272068150941`) with the same 328 Femme Soule clips.
  - Keep Voice Language = 简体中文 (Chinese) to hear it; other Chinese voices stay untouched.
  - Same method as the Japanese/English packs. All three can be installed: 4 base files + up to 6 voice files = 10 files.
- Everything else (text patch, v1.1.11 model patch 2016×4108, Japanese/English voice packs, screenshots) is unchanged from v1.1.11.

## 1.1.11 — 2026-12-25

- Fixed a startup crash on AMD RX 9070 XT / D3D12 (confirmed by the reporter: removing the model files let the game boot; the dump showed D3D12 E_INVALIDARG right after `Starting load #ID[9ba626afa44a3aa3]`).
  - The 4 BC textures were 2016×4109; height 4109 is not a multiple of 4. On D3D12 systems without unaligned block-compressed texture support, creating such a texture returns E_INVALIDARG.
  - Rebuilt the model patch from PNGs cropped by 1 pixel at the bottom: **2016×4108**. Two BC7_UNORM + two BC1_UNORM, 13 mips; mesh/material method unchanged.
  - `patch_1` 342,672 B (same); `.gpu_resources` **33,166,544 B** (was 33,190,736); `.stream` 0 B.
- Everything else (text patch `9ba626afa44a3aa3.patch_0`, Japanese/English voice packs, screenshots) is unchanged from v1.1.10.

## 1.1.10 — 2026-12-24

- Fixed long subtitle lines being cut off / scrolling back in from the left:
  - The v1.1.6+ text patch wrote each replaced line as a single `{0.00->END}` timing block and kept literal `\n` line breaks. Vanilla HD2 lines never contain `\n`; they split long lines into 2–6 timed blocks.
  - v1.1.10 rebuilds all 283 CN/EN caption entries: text is split at sentence punctuation / line breaks into short chunks (display width ≤32 for Chinese, ≤45 for English; vanilla max 34 / 100) and distributed across the original total time window as multiple `{start->end}` blocks. No literal newlines remain.
  - All 283 lines, names and the `#NAME` template fix are unchanged in wording.
- English menu strings now fully uppercase to match vanilla style: LAST CALL, ONE MORE TOAST!, BACK TO THE BAR, RETRY, GO BACK TO THE BAR, BOTTOMS UP.
- Added an optional **English voice pack**: `5ab4204a4e0ccbe8.patch_0` (84,480 B) + `.stream` (14,781,600 B) replaces the 328 Ship Master streams in the English voice bank (bank 17698733087289151777) with the same Femme Soule clips used by the Japanese pack. Keep voice language = English to use it; other English voices are untouched. Conflicts with other mods that replace the English Ship Master voice.
- README: updated file list (4 base files + 2 voice files per language, up to 8), DX12 requirement note, menu/subtitle notes, technician side-effect note.
- Unchanged: model patch (same as v1.1.9), Japanese voice patch, screenshots.

## 1.1.9 — 2026-12-21

- Rebuilt the paper-doll material so its 4 textures use **new random, unique texture IDs** (HD2SDK `GenerateRandomTextureIDs=True`). Before, we had reused the material template's shared texture IDs (GenerateRandomTextureIDs=False), which can be overwritten by other mods' textures (or overwrite them) — a plausible cause of the paper-doll rendering fully transparent for some users while text/voice still worked.
- Only `9ba626afa44a3aa3.patch_1` changed (new material ID + 4 new texture IDs; same size 342,672 B). The `.gpu_resources` payload is byte-identical (only the TOC IDs changed).
- All other files (text patch `patch_0`, Japanese voice, README, manifest) are the same as v1.1.8.

## 1.1.8 — 2026-12-21

- Removed the installer/uninstaller scripts (`install.bat`, `install.ps1`, `uninstall.bat`, `uninstall.ps1`). Installation is now manual: copy the 6 patch files into `Helldivers 2\data`; uninstall = delete those 6 files. README is now a bilingual (中文 + English) install/uninstall guide.
- `manifest.json`: removed the empty `"Options": []` field (a mod with no options should omit it, per the HD2 modding wiki).
- README: fixed the changelog label for the v1.1.6 English-text change (was wrongly shown as v1.1.7).
- No content changes: the 6 patch files are byte-identical to v1.1.7 (text, ship-master name template, voice, paper-doll model are the same).

## 1.1.7 — 2026-12-20

- Fixed the Ship Master's speaker name: HD2 picks the Ship Master's surname at random from a pool (Brostrom, Sandberg, Quinto, ...). v1.1.6 only replaced one of them, so other players still saw their own random surname.
  The title template `#NAME舰长` / `Ship Master #NAME` (Simplified Chinese, English US & UK) is now fixed to `梵醺儿舰长` / `Ship Master Femme Soule`.
- No other changes: same 283 lines (CN + official EN), same voice pack, same paper-doll model.

## 1.1.6 — 2026-12-19

- **English text support**: all 283 Ship Master lines now also replace English (US & UK) subtitles with the **official English lines from Drunken Goddess Reflux** (same line pool / same order as the Chinese version; not machine-translated).
- English name and menu easter eggs use official Drunken Goddess Reflux strings: `Brostrom` → `Femme Soule`, `Last Call`, `One more toast!`, `Back to the Bar`, `Retry`, `Go back to the bar`, `Bottoms up.`; CREDITS and its skip prompt stay vanilla English.
- English voice is untouched; Japanese voice pack unchanged.
- zh-CN content is identical to v1.1.5.

## 1.1.5 — 2026-12-19

- Corrected the character's official English name to **Femme Soule** (previously written "Fam Xun'er").
  README, manifest, installer messages, package / zip name and the mod page now use Femme Soule.
  No in-game content changed.

## 1.1.4 — 2026-12-19

- Hide the vanilla yellow PDA the Ship Master holds: unit `computer_tablet` (14970376349450767867)
  has 5 LOD raw meshes; all 5 are now replaced by an off-screen tiny triangle.
  Verified in game: PDA gone, no other issue found.
- Screenshot `preview_closeup` replaced with the new self-lit, PDA-free shot.

## 1.1.3 — 2026-12-19

- Paper-doll material switched from `alphaclip` to `alphaclip+` with an **Emission** map
  (the portrait at 92% brightness): the face stays readable in the dark parts of the ship.
- No other changes (same 283 ship-master lines, model, head look-at, Japanese voice).

## 1.1.2 — 2026-12-19

- Text: localized remaining menu entries — “开始教程” → “先干为敬”, “工作人员名单” → “幕后酒保名单”,
  and the skip prompt → “要跳过余下的幕后酒保名单吗？”.
- No other changes (same 283 ship-master lines, paper-doll and Japanese voice pack).

## 1.1.1 — 2026-12-19

- Text: localized the remaining button “独自返回飞船” → “独自回吧台”.
- No other changes (same 283 ship-master lines, paper-doll and Japanese voice pack).

## 1.1.0 — 2026-12-19

- Text: ship-master lines expanded **49 → 283** — all 282 subtitle keys found by transcribing the 328
  English ship-master voice streams with Whisper small.en and fuzzy-matching against the US string
  bank; 234 new keys. All 283 lines now use 梵醺儿 dialogue (timing codes kept).
- Known: the 234 new lines are filled sequentially from the 236-line 梵醺儿 pool (not always
  semantically matched to the original line; 47 lines repeat).

## 1.0.0 — 2026-12-19

- First public release.
- Ship Master body + head units → one full-body 2D paper-doll of 梵醺儿 (2016×4109, alpha clip).
- Paper-doll is skinned to the `head_aim` bone: turns with her head look-at toward the player
  (front cone, no dialogue needed).
- 49 Simplified-Chinese Ship Master lines rewritten as 梵醺儿 lines; name tag changed; 4 menu strings.
- 328-stream Japanese voice pack from 《酒诡》.
- One-click install/uninstall scripts (`install.bat`, `uninstall.bat`): auto-find the game,
  SHA-256 verify, delete only the 6 added files — no Steam "verify integrity" needed.
- Docs: full Simplified-Chinese README / tutorial (install, uninstall, FAQ, known issues);
  short English summary kept at the bottom.
- Known issues: vanilla handheld PDA still visible and follows the turn; not a full 360° billboard;
  Chinese text only.
