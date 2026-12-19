# 梵醺儿舰长 · Fam Xun'er Ship Master

A Helldivers 2 cosmetic mod that replaces the Super Destroyer **Ship Master** with a
full-body 2D paper-doll of **Fam Xun'er** (梵醺儿) from 《酒鬼女神的酒诡》,
plus Simplified-Chinese ship-master dialogue, menu easter eggs and a Japanese voice pack.

![preview](screenshots/preview_fullbody.webp)

## Features

- **Ship Master → 梵醺儿 paper-doll**: the vanilla body unit (`15599629815890585244`) and head unit
  (`9643537781887936485`) are both replaced by a single full-body cutout (2016×4109, from
  `T_FAM_STAND1_I_TYPEA`) on an alpha-clip material.
- **Head look-at**: the card is skinned to the `head_aim` bone, so when you stand in front of her
  she turns to face you with her head — no dialogue needed. Side/behind will not turn (neck limit,
  same as vanilla). No custom script/loader.
- **Chinese text**: 49 Ship Master lines (Simplified Chinese) rewritten as 梵醺儿 lines
  (original timing codes kept); her name tag becomes 梵醺儿; four menu strings:
  退出游戏→今夜到此为止, 继续游戏→再干一杯, 主菜单→回到吧台, 重新开始→再干一轮.
- **Japanese voice**: the Japanese Ship Master voice bank (328 streams) is replaced with
  梵醺儿 voice clips extracted from 《酒诡》. Works only when the in-game voice language is
  **Japanese**; the English voice bank is untouched.

Defaults: **text = Simplified Chinese only; voice = the Japanese ship-master bank.**
No other language text/voice is changed in this release.

## Requirements / Compatibility

- Helldivers 2 (PC). Tested on the game version current at 2026-12-19.
- Pure archive patches: **no DLL, no loader, no extra tools**.
- Targets archive hosts `9ba626afa44a3aa3` (text + unit) and `f684a08f07d67b9d` (Japanese voice).
  Any mod that touches the same hosts/slots will conflict.

## Install

### Option A — one click (recommended)

1. Close Helldivers 2.
2. Extract this zip anywhere (e.g. `Desktop\FamXunEr_Shipmaster_v1.0.0`).
3. Double-click **`install.bat`**.
   - It finds `Helldivers 2\data` via the Steam registry / library folders. If it cannot find
     the game, drag the game's `data` folder into the window and press Enter.
   - It refuses to run while the game is running; it copies the 6 files and verifies their SHA-256.
   - If Windows SmartScreen warns about the `.bat`, choose "More info → Run anyway", or use Option B.
4. Start the game.
5. Language settings: **text language = 简体中文**; for the voice pack, **Options → Audio → Voice
   language → 日本語**.

### Option B — manual

1. Close the game.
2. Copy these 6 files into `steamapps/common/Helldivers 2/data/`:

| file | size |
|---|---:|
| `9ba626afa44a3aa3.patch_0` | 555,488 B — Chinese text |
| `9ba626afa44a3aa3.patch_1` | 324,224 B — unit replacement (body + head) |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 27,662,880 B — textures/mesh GPU data |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B (required) |
| `f684a08f07d67b9d.patch_0` | 84,480 B — Japanese voice toc |
| `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B — Japanese voice audio |

3. Start the game. (For the voice pack: Options → Audio → Voice language → 日本語.)

The zip also contains `manifest.json` / install scripts; mod managers that support this manifest
format may import the zip directly. The 6 patch files above are the whole mod.

## Uninstall

### One click (recommended)

1. Close the game.
2. Double-click **`uninstall.bat`** in the extracted mod folder.
   - It deletes **only the 6 files this mod added**, and only after their SHA-256 matches the
     v1.0.0 files. Nothing else is touched.
   - This mod adds new patch files only — it never overwrote an original game file, so a normal
     uninstall does **not** require "verify integrity of game files" or redownloading the game.
   - If a same-named file has different content (another mod or an older/newer version), it is
     skipped and reported. To remove such files anyway:
     `powershell -ExecutionPolicy Bypass -File uninstall.ps1 -Force`
   - If the data folder cannot be found automatically, drag the game's `data` folder into the window.

### Manual

Delete the 6 files listed above from `data/`. They are new files; no original game file is
overwritten. (Use Steam → Verify integrity only if you manually deleted the wrong things or
something still looks broken.)

## Package contents

- 6 patch files (see table above)
- `install.bat` / `install.ps1` — one-click installer (auto-find data folder + SHA-256 check)
- `uninstall.bat` / `uninstall.ps1` — one-click uninstaller (deletes only these 6 files after SHA-256 check)
- `manifest.json`, `README.md`, `CHANGELOG.md`, `screenshots/`

## Known issues / limitations

- The vanilla ship-master's yellow handheld **PDA is still there** and follows her rotation.
  We could not identify which asset draws it (it is not in the body/head units).
- The paper-doll only turns within the head look-at cone (front). Walking to her side/back
  leaves it facing the old direction (vanilla neck limit).
- Text is Simplified Chinese only; other languages fall back to vanilla.
- Uses a flat stand-in normal map; shading is flatter than the original model.

## Credits / Legal

- Mod by the **梵醺儿舰长** project, built with HD2SDK-CommunityEdition (Blender addon).
- Character art, lines and voice are from 《酒鬼女神的酒诡》. Helldivers 2 is © Arrowhead Game
  Studios / Sony. All rights belong to their respective owners.
- **Fan-made, non-commercial.** Not affiliated with or endorsed by Arrowhead or the original game.
  If a rights holder objects, the mod will be taken down.

---

# 中文说明（简版）

把超级驱逐舰的**舰长**换成《酒鬼女神的酒诡》里的**梵醺儿**全身纸片人。

- 身体 + 脑袋两个 unit 都换成同一张 2016×4109 全身立绘（alpha clip 硬边透明）。
- 纸片绑在 `head_aim` 骨上：**不按 E 对话**，只要你站在她正面，它就会跟着舰长转头的动作看向你
  （脖子角度限制，侧面/背后不转，和原版一样）。
- 中文字幕 49 条舰长台词 → 梵醺儿台词；名字改成梵醺儿；菜单彩蛋 4 条。
- 日语语音（328 条）换成梵醺儿语音；需要游戏里「语音语言 = 日本語」才生效。
- 已知问题：原版舰长的黄色 **PDA 还在**，会跟着转；没有做 360° 全向 billboard。

**安装（一键）**：解压 zip → 关掉游戏 → 双击 `install.bat`。脚本会自动找 Steam 里
`Helldivers 2/data` 目录（找不到时把 data 文件夹拖进窗口按回车），校验 SHA-256 后复制 6 个文件。
手动安装：把 6 个文件（见上表）直接复制到 `Helldivers 2/data/`。

**卸载（一键）**：关掉游戏 → 双击 `uninstall.bat`。它**只删这 6 个新增文件，而且先校验 SHA-256**，
不会动别的；本 mod 没覆盖任何原文件，所以卸载**不用** Steam「验证游戏文件完整性」。
如果同名文件内容不符（别的 mod/别的版本），脚本会跳过并提示；确实要删可运行
`powershell -ExecutionPolicy Bypass -File uninstall.ps1 -Force`。手动卸载直接删这 6 个文件也一样。

素材来自《酒鬼女神的酒诡》与 Helldivers 2，版权归各自作者；本 mod 为非商业同人作品。
