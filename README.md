# 梵醺儿舰长 · Femme Soule Ship Master

> 《绝地潜兵 2》外观 mod / Helldivers 2 cosmetic mod
> 版本 v1.1.12 ｜ 2026-12-26

![预览](screenshots/preview_fullbody.webp)

> **注意：目前纸片人模型只在 DX12 下显示；DX11 下看不到模型（文字和语音仍正常）。请用 DX12 启动游戏。**

---

## 中文安装说明

**本 mod 没有安装程序。** 只新增 patch 文件，**不替换任何原版文件**，也不需要 DLL / loader。

### 安装

1. **完全退出游戏。**
2. 解压 zip。
3. 打开 `Helldivers 2\data` 文件夹：
   Steam 库 → 右键 **Helldivers 2** → 管理 → 浏览本地文件 → 打开 `data`。
4. 先把下面 **4 个基础文件**复制进 `data`（文字 + 模型，必须）：

| 要复制的文件 | 大小 | 作用 |
|---|---:|---|
| `9ba626afa44a3aa3.patch_0` | 1,756,448 B | 中/英文字幕（分段显示）、舰长名字、菜单彩蛋 |
| `9ba626afa44a3aa3.patch_1` | 342,672 B | 梵醺儿纸片人 unit（身体 + 头） |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 33,166,544 B | 纸片人的贴图 / 网格数据 |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B（必须保留） | 空流文件，不能缺 |

5. 再按你游戏的**语音语言**选一条语音包（2 个文件）复制进去；三种都装也可以（共 10 个文件）：

| 语音包 | 要复制的文件 | 大小 |
|---|---|---:|
| **日本語** 语音 | `f684a08f07d67b9d.patch_0` | 84,480 B |
| | `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B |
| **English** 语音 | `5ab4204a4e0ccbe8.patch_0` | 84,480 B |
| | `5ab4204a4e0ccbe8.patch_0.stream` | 14,781,600 B |
| **简体中文** 语音 | `928226dec7541759.patch_0` | 84,480 B |
| | `928226dec7541759.patch_0.stream` | 14,781,600 B |

> **英语语音包是什么？** 把游戏**英文语音槽里的舰长语音**也换成梵醺儿的 328 条语音（角色原声，日语）。这样你可以把游戏语音语言保持为 **English**（其它英文 NPC／语音 mod 不受影响），只有舰长说梵醺儿的声音。它不是英文配音。
>
> **中文语音包是什么？** 把游戏**简体中文语音槽里的舰长语音**换成同样的 328 条梵醺儿语音（角色原声，日语）。语音语言设为**简体中文**即可，其它中文语音保持原版。它不是中文配音。
> 只装基础 4 个文件也可以用（文字 + 纸片人；语音保持原版）。

6. **启动游戏。** 语言设置：
   - 文本语言：**简体中文** 或 **English**（英文版显示《酒诡》官方英文字幕）
   - 语音语言：装日语语音 → **日本語**；装英语语音 → **English**；装中文语音 → **简体中文**
   - 纸片人模型目前需要 **DX12**（DX11 下看不到模型；文字、语音正常）

> **如果 `data` 里已有同名文件：**
> - 是本 mod 的旧版本 → 先按下面「卸载」删掉旧文件，再复制新版。
> - 是**别的 mod** → **不要覆盖它的文件**。可以改用 **HD2 Arsenal** 安装本 mod（把 zip 拖进 Arsenal → 启用 → Deploy；它会自动把冲突的 patch 改到空号），或者先备份 / 移走冲突文件再装本 mod。
>
> 用 Arsenal 安装时**不要**再手动复制同一套文件。

### 卸载

**完全退出游戏**，然后到 `Helldivers 2\data` 删掉你复制进去的文件：

基础 4 个：

`9ba626afa44a3aa3.patch_0`
`9ba626afa44a3aa3.patch_1`
`9ba626afa44a3aa3.patch_1.gpu_resources`
`9ba626afa44a3aa3.patch_1.stream`

语音（装了就删对应的 2 个）：

`f684a08f07d67b9d.patch_0` + `f684a08f07d67b9d.patch_0.stream`（日本語）
`5ab4204a4e0ccbe8.patch_0` + `5ab4204a4e0ccbe8.patch_0.stream`（English）
`928226dec7541759.patch_0` + `928226dec7541759.patch_0.stream`（简体中文）

如果你安装时手动改过编号，则删你改名后放进 `data` 的那些文件。
**不需要**用 Steam「验证游戏文件完整性」——本 mod 没有覆盖任何原版文件，删掉这些就回到原版。

### 冲突 / 其它说明

- 占用宿主：`9ba626afa44a3aa3`（文本 + 纸片人 unit，`patch_0` / `patch_1`）、`f684a08f07d67b9d`（日语语音，`patch_0`）、`5ab4204a4e0ccbe8`（英语语音槽的舰长语音，`patch_0`）、`928226dec7541759`（中文语音，`patch_0`）。
  与使用同一宿主同名槽位的其它 mod 会冲突（例如别的替换英文舰长语音的 mod）。
- 文本支持简体中文和英文（US/UK）；其它语言保持原版。
- 纸片人只在**正面 look-at 范围**内跟着你转（脖子角度限制），不是 360° 全向 billboard。
- 原版黄色 PDA 已隐藏（v1.1.4 起）。
- 外观 mod 一般只在本机客户端可见，别人看到的是原版。
- 已知副作用：有些存档里维修技术员会和舰长共用同一个头；本 mod 隐藏舰长原头时，共用它的技术员也会没头。

### 更新记录

- **v1.1.12**：新增**简体中文语音包**——把中文语音槽的舰长 328 条语音也换成梵醺儿语音（角色原声，日语）；日语/英语语音包保留，三种可同时安装（基础 4 + 语音 6 = 10 个文件）。其它内容与 v1.1.11 相同。
- **v1.1.11**：修复 AMD RX 9070 XT（D3D12）启动崩溃：4 张模型贴图 2016×4109 → 2016×4108（底部裁 1 像素，宽高满足 BC 压缩贴图 4 倍数对齐）。其余内容与 v1.1.10 相同。
- **v1.1.10**：
  - 修复长字幕截断/乱跑：恢复原版的多段式时间码，把字幕按标点/换行拆成多个短块依次显示（不再把整段文字连同换行塞进一个时间块）。
  - 英文菜单文字改成全大写，和原版风格一致（LAST CALL / ONE MORE TOAST! / BACK TO THE BAR / RETRY / GO BACK TO THE BAR / BOTTOMS UP.）。
  - 新增**英语语音包**：把英文语音槽的舰长语音也换成梵醺儿的 328 条语音；保留日语语音包。
- **v1.1.9**：重建模型材质——4 张贴图改用新的随机唯一 ID（避免和其它 mod 的贴图互相覆盖）。
- **v1.1.8**：移除安装/卸载脚本，改为纯手动复制；`manifest.json` 去掉空的 `Options` 字段。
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

**This mod has no installer.** It only adds patch files. It does **not** overwrite any vanilla file and needs no DLL or loader.

> **Note: the paper-doll model currently only shows in DX12. In DX11 the model is invisible (text and voice still work). Please launch the game with DX12.**

### Install

1. **Fully close Helldivers 2.**
2. Extract the zip.
3. Open the `Helldivers 2\data` folder:
   Steam Library → right-click **Helldivers 2** → Manage → Browse local files → open `data`.
4. First copy these **4 base files** into `data` (text + model, required):

| File to copy | Size | What it does |
|---|---:|---|
| `9ba626afa44a3aa3.patch_0` | 1,756,448 B | Chinese / English text (multi-part timed subtitles), Ship Master name, menu strings |
| `9ba626afa44a3aa3.patch_1` | 342,672 B | Femme Soule paper-doll unit (body + head) |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 33,166,544 B | Paper-doll textures / mesh data |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B (required) | Empty stream file — must exist |

5. Then pick the voice pack for your **Voice Language** (2 files). You can install any or all of them (up to 10 files total):

| Voice pack | Files | Size |
|---|---|---:|
| **日本語** voice | `f684a08f07d67b9d.patch_0` | 84,480 B |
| | `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B |
| **English** voice | `5ab4204a4e0ccbe8.patch_0` | 84,480 B |
| | `5ab4204a4e0ccbe8.patch_0.stream` | 14,781,600 B |
| **简体中文** 语音 | `928226dec7541759.patch_0` | 84,480 B |
| | `928226dec7541759.patch_0.stream` | 14,781,600 B |

> **What is the English voice option?** It replaces the Ship Master's voice in the **English voice slot** with the same 328 Femme Soule voice clips (her original Japanese voice). You can keep the game's Voice Language on **English** (other English NPCs / voice mods stay untouched); only the Ship Master speaks with Femme Soule's voice. It is not an English dub.
>
> **What is the Chinese voice option?** It replaces the Ship Master's voice in the **Simplified Chinese voice slot** with the same 328 Femme Soule voice clips (her original Japanese voice). Keep the Voice Language on **简体中文** (Chinese); other Chinese voices stay untouched. It is not a Chinese dub.
> The 4 base files alone also work (text + paper-doll; voice stays vanilla).

6. **Start the game.** Language settings:
   - Text language: **简体中文** or **English**
   - Voice language: **日本語** for the Japanese voice files, **English** for the English voice files, or **简体中文** (Chinese) for the Chinese voice files
   - The paper-doll model currently requires **DX12** (in DX11 it is invisible; text and voice still work)

> **If a file with the same name already exists in `data`:**
> - It is an older version of this mod → uninstall it first (see below), then copy the new files.
> - It belongs to **another mod** → **do not overwrite it.** Either install this mod with **HD2 Arsenal** (drop the zip into Arsenal → enable → Deploy; it automatically moves conflicting patches to a free number), or back up / move the conflicting files first.
>
> If you install with Arsenal, do **not** also copy the same files manually.

### Uninstall

**Fully close the game**, then delete the files you copied into `Helldivers 2\data`:

Base 4:

`9ba626afa44a3aa3.patch_0`
`9ba626afa44a3aa3.patch_1`
`9ba626afa44a3aa3.patch_1.gpu_resources`
`9ba626afa44a3aa3.patch_1.stream`

Voice (delete the pair you installed):

`f684a08f07d67b9d.patch_0` + `f684a08f07d67b9d.patch_0.stream` (日本語)
`5ab4204a4e0ccbe8.patch_0` + `5ab4204a4e0ccbe8.patch_0.stream` (English)
`928226dec7541759.patch_0` + `928226dec7541759.patch_0.stream` (简体中文 / Chinese)

If you manually renumbered them during install, delete the files you actually added instead.
**No Steam "Verify integrity of game files" is needed** — the mod does not overwrite anything vanilla; deleting these files restores the game.

### Conflicts / notes

- Host archives used: `9ba626afa44a3aa3` (text + paper-doll unit, `patch_0` / `patch_1`), `f684a08f07d67b9d` (Japanese voice, `patch_0`), `5ab4204a4e0ccbe8` (Ship Master's English voice slot, `patch_0`), `928226dec7541759` (Chinese voice, `patch_0`).
  It conflicts with other mods that use the same host/slot names (e.g. another English Ship Master voice mod).
- Text: Simplified Chinese and English (US/UK). Other languages remain vanilla.
- The paper-doll only turns within the **front head look-at cone** (neck limit); it is not a 360° billboard.
- The vanilla yellow PDA is hidden (since v1.1.4).
- Cosmetic mod: other players still see the vanilla Ship Master.
- Known side effect: in some saves the Service Technician shares the Ship Master's head; hiding the original Ship Master head also removes the technician's head in that variant.

### Changelog

- **v1.1.12**: Added a **Simplified Chinese voice pack** — the 328 Ship Master streams in the Chinese voice slot are now Femme Soule's voice clips (her original Japanese voice). The Japanese and English packs remain; all three can be installed together (4 base files + 6 voice files = 10 files total). Everything else is the same as v1.1.11.
- **v1.1.11**: Fixed a startup crash on AMD RX 9070 XT (D3D12): the 4 model textures are now 2016×4108 instead of 2016×4109 (bottom 1 pixel cropped so both dimensions are aligned to 4 for BC-compressed textures). Everything else is the same as v1.1.10.
- **v1.1.10**:
  - Fixed long-subtitle cut-off / scrolling: restored multi-block subtitle timing and split each replaced line into several short timed chunks (no literal newlines in one big block).
  - Uppercased the English menu strings to match the vanilla style (LAST CALL / ONE MORE TOAST! / BACK TO THE BAR / RETRY / GO BACK TO THE BAR / BOTTOMS UP.).
  - Added an optional **English voice pack**: the Ship Master's English voice slot now also gets the same 328 Femme Soule clips. The Japanese voice pack remains.
- **v1.1.9**: Rebuilt the model material with 4 new random, unique texture IDs.
- **v1.1.8**: Removed the installer/uninstaller scripts; manual copy only. Removed the empty `Options` field from `manifest.json`.
- **v1.1.7**: Ship Master name fixed to `梵醺儿舰长` / `Ship Master Femme Soule`.
- **v1.1.6**: English text added (official English subtitles from Drunken Goddess Reflux).
- **v1.1.4**: Vanilla yellow PDA hidden (all 5 LODs of `computer_tablet`).
- See [CHANGELOG.md](CHANGELOG.md) for older versions.

### Credits / legal

- Built with HD2SDK-CommunityEdition (Blender add-on).
- Character art, lines and voice from 《酒鬼女神的酒诡》; Helldivers 2 © Arrowhead Game Studios / Sony. All rights belong to their owners.
- **Fan-made, non-commercial.** Not affiliated with Arrowhead or the original game. Will be taken down on request.
- GitHub: https://github.com/QuanWander/fam-xuner-shipmaster
