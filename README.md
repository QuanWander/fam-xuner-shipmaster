# 梵醺儿舰长 · Femme Soule Ship Master

> 《绝地潜兵 2》外观 mod / Helldivers 2 cosmetic mod
> 版本 v1.1.9 ｜ 2026-12-21

![预览](screenshots/preview_fullbody.webp)

---

## 中文安装说明

**本 mod 没有安装程序。** 只新增 6 个 patch 文件，**不替换任何原版文件**，也不需要 DLL / loader。

### 安装

1. **完全退出游戏。**
2. 解压 zip。
3. 打开 `Helldivers 2\data` 文件夹：
   Steam 库 → 右键 **Helldivers 2** → 管理 → 浏览本地文件 → 打开 `data`。
4. 把 zip 根目录里的这 **6 个文件**全部复制进 `data`：

| 要复制的文件 | 大小 | 作用 |
|---|---:|---|
| `9ba626afa44a3aa3.patch_0` | 1,753,600 B | 中/英文字幕、舰长名字、菜单彩蛋 |
| `9ba626afa44a3aa3.patch_1` | 342,672 B | 梵醺儿纸片人 unit（身体 + 头） |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 33,190,736 B | 纸片人的贴图 / 网格数据 |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B（必须保留） | 空流文件，不能缺 |
| `f684a08f07d67b9d.patch_0` | 84,480 B | 日语语音表 |
| `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B | 日语语音音频 |

5. **启动游戏。** 语言设置：
   - 文本语言：**简体中文** 或 **English**（英文版会显示《酒诡》官方英文字幕）
   - 语音语言：**日本語**（想听梵醺儿日语语音的话；英文语音没改）

> **如果 `data` 里已有同名文件：**
> - 是本 mod 的旧版本 → 先按下面「卸载」删掉那 6 个，再复制新版。
> - 是**别的 mod** → **不要覆盖它的文件**。可以改用 **HD2 Arsenal** 安装本 mod（把 zip 拖进 Arsenal → 启用 → Deploy；它会自动把冲突的 patch 改到空号），或者先备份 / 移走冲突文件再装本 mod。
>
> 用 Arsenal 安装时**不要**再手动复制同一套文件。

### 卸载

**完全退出游戏**，然后到 `Helldivers 2\data` **删掉上面表里的 6 个文件**：

`9ba626afa44a3aa3.patch_0`
`9ba626afa44a3aa3.patch_1`
`9ba626afa44a3aa3.patch_1.gpu_resources`
`9ba626afa44a3aa3.patch_1.stream`
`f684a08f07d67b9d.patch_0`
`f684a08f07d67b9d.patch_0.stream`

如果你安装时手动改过编号，则删你改名后放进 `data` 的那 6 个文件。
**不需要**用 Steam「验证游戏文件完整性」——本 mod 没有覆盖任何原版文件，删掉这 6 个就回到原版。

### 冲突 / 其它说明

- 占用宿主：`9ba626afa44a3aa3`（文本 + 纸片人 unit，`patch_0` / `patch_1`）和 `f684a08f07d67b9d`（日语语音，`patch_0`）。
  与使用同一宿主同名槽位的其它 mod 会冲突。
- 文本支持简体中文和英文（US/UK）；其它语言保持原版。
- 纸片人只在**正面 look-at 范围**内跟着你转（脖子角度限制），不是 360° 全向 billboard。
- 原版黄色 PDA 已隐藏（v1.1.4 起）。
- 外观 mod 一般只在本机客户端可见，别人看到的是原版。

### 更新记录

- **v1.1.9**：重建模型材质——4 张贴图改用新的随机唯一 ID，不再复用模板的共享贴图 ID（避免和其它 mod 的贴图互相覆盖导致纸片人全透明）。
- **v1.1.8**：移除安装/卸载脚本，改为纯手动复制（本说明）；`manifest.json` 去掉空的 `Options` 字段。
- **v1.1.7**：修复舰长名字随机的问题——名字模板固定为「梵醺儿舰长」/ 英文 `Ship Master Femme Soule`。
- **v1.1.6**：增加英文文本（《酒诡》官方英文字幕）。
- **v1.1.4**：隐藏原版黄色 PDA（`computer_tablet` 5 个 LOD）。
- 更早版本见 [CHANGELOG.md](CHANGELOG.md)。

### 版权 / 声明

- 本 mod 由「梵醺儿舰长」项目制作，使用 HD2SDK-CommunityEdition（Blender 插件）构建。
- 角色立绘、台词、语音均来自《酒鬼女神的酒诡》；Helldivers 2 版权归 Arrowhead Game Studios / Sony 所有。所有权利归各自作者。
- **非商业同人作品**，与 Arrowhead 及原作品官方无关。若权利方有异议，将下架。
- GitHub：https://github.com/QuanWander/fam-xuner-shipmaster

---

## English Installation Guide

**This mod has no installer.** It only adds 6 patch files. It does **not** overwrite any vanilla file and needs no DLL or loader.

### Install

1. **Fully close Helldivers 2.**
2. Extract the zip.
3. Open the `Helldivers 2\data` folder:
   Steam Library → right-click **Helldivers 2** → Manage → Browse local files → open `data`.
4. Copy all **6 files** from the zip root into `data`:

| File to copy | Size | What it does |
|---|---:|---|
| `9ba626afa44a3aa3.patch_0` | 1,753,600 B | Chinese / English text, Ship Master name, menu easter eggs |
| `9ba626afa44a3aa3.patch_1` | 342,672 B | Femme Soule paper-doll unit (body + head) |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 33,190,736 B | Paper-doll textures / mesh data |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B (required) | Empty stream file — must exist |
| `f684a08f07d67b9d.patch_0` | 84,480 B | Japanese voice bank |
| `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B | Japanese voice audio |

5. **Start the game.** Language settings:
   - Text language: **简体中文** or **English**
   - Voice language: **日本語** (for the Japanese Femme Soule voice; English voice is untouched)

> **If a file with the same name already exists in `data`:**
> - It is an older version of this mod → uninstall it first (delete the same 6 files), then copy the new ones.
> - It belongs to **another mod** → **do not overwrite it.** Either install this mod with **HD2 Arsenal** (drop the zip into Arsenal → enable → Deploy; it automatically moves conflicting patches to a free number), or back up / move the conflicting files first.
>
> If you install with Arsenal, do **not** also copy the same files manually.

### Uninstall

**Fully close the game**, then delete these **6 files** from `Helldivers 2\data`:

`9ba626afa44a3aa3.patch_0`
`9ba626afa44a3aa3.patch_1`
`9ba626afa44a3aa3.patch_1.gpu_resources`
`9ba626afa44a3aa3.patch_1.stream`
`f684a08f07d67b9d.patch_0`
`f684a08f07d67b9d.patch_0.stream`

If you manually renumbered them during install, delete the 6 files you actually added instead.
**No Steam "Verify integrity of game files" is needed** — the mod does not overwrite anything vanilla; deleting those 6 files restores the game.

### Conflicts / notes

- Host archives used: `9ba626afa44a3aa3` (text + paper-doll unit, `patch_0` / `patch_1`) and `f684a08f07d67b9d` (Japanese voice, `patch_0`). It conflicts with other mods that use the same host/slot names.
- Text: Simplified Chinese and English (US/UK). Other languages remain vanilla.
- The paper-doll only turns within the **front head look-at cone** (neck limit); it is not a 360° billboard.
- The vanilla yellow PDA is hidden (since v1.1.4).
- Cosmetic mod: other players still see the vanilla Ship Master.

### Changelog

- **v1.1.9**: Rebuilt the model material with 4 new random, unique texture IDs (instead of reusing shared template IDs), so other mods can no longer overwrite our textures / alpha mask (which could make the paper-doll fully transparent).
- **v1.1.8**: Removed the installer/uninstaller scripts; manual copy only (this guide). Removed the empty `Options` field from `manifest.json`.
- **v1.1.7**: Ship Master name is now fixed to `梵醺儿舰长` / `Ship Master Femme Soule` regardless of the random surname.
- **v1.1.6**: English text added (official English subtitles from Drunken Goddess Reflux).
- **v1.1.4**: Vanilla yellow PDA hidden (all 5 LODs of `computer_tablet`).
- See [CHANGELOG.md](CHANGELOG.md) for older versions.

### Credits / legal

- Built with HD2SDK-CommunityEdition (Blender add-on).
- Character art, lines and voice from 《酒鬼女神的酒诡》; Helldivers 2 © Arrowhead Game Studios / Sony. All rights belong to their owners.
- **Fan-made, non-commercial.** Not affiliated with Arrowhead or the original game. Will be taken down on request.
- GitHub: https://github.com/QuanWander/fam-xuner-shipmaster
