# 梵醺儿舰长 · Femme Soule Ship Master

> Helldivers 2（绝地潜兵 2）外观 mod：把超级驱逐舰的**舰长**换成《酒鬼女神的酒诡》里的
> **梵醺儿**全身 2D 纸片人，同时替换中/英文字幕、名字、菜单彩蛋和日语语音包。
>
> 版本 v1.1.7 ｜ 2026-12-19 ｜ 主语言：简体中文

![预览](screenshots/preview_fullbody.webp)

## 这个 mod 改了什么

- **舰长模型 → 梵醺儿 全身纸片人**
  - 原版舰长的身体 unit（`15599629815890585244`）和头 unit（`9643537781887936485`）都换成了同一张
    全身立绘（2016×4109，取自《酒诡》的 `T_FAM_STAND1_I_TYPEA`），用硬边透明（alpha clip）材质。
  - 材质用 `alphaclip+`，带一张 **Emission 自发光**贴图（立绘亮度的 92%）→ 船内暗处脸也看得清。
  - 原版舰长手里的黄色 **PDA 也隐藏了**：`computer_tablet` 的全部 5 个 LOD 都换成地下小三角。
  - 原来那个光头的脑袋已经去掉，不会出现"两个头"。
- **会跟着你转（正面范围）**
  - 纸片绑在 `head_aim` 骨头上，跟着舰长的"头部注视"一起动。
  - **不按 E 对话也会转**：你站在她正面时，她（和纸片）会跟着你的位置转头看过来。
  - 受脖子角度限制，走到**侧面/背后**不会转（和原版人物一样）；不是 360° 全向 billboard。
- **简体中文 + 英文文本**
- **283 条舰长台词**改成梵醺儿的台词（通过转写 328 条英文舰长语音反查出来的；原版的时间码保留，不会串口型）。
  - **英文版**用《酒鬼女神的酒诡》原作的**官方英文字幕**逐条替换（不是自己翻译）；English (US) 和 English (UK) 都包含。
  - 名字：HD2 的舰长名字原本是从姓氏池里随机抽的（Brostrom / Sandberg / …）；v1.1.7 把显示模板固定为「梵醺儿舰长」（英：Ship Master Femme Soule），不再受随机姓氏影响。
  - 中文菜单彩蛋：退出游戏→今夜到此为止；继续游戏→再干一杯；主菜单→回到吧台；重新开始→再干一轮；**独自返回飞船→独自回吧台**；**开始教程→先干为敬**；**工作人员名单→幕后酒保名单**（及跳过名单提示）。
  - 英文菜单彩蛋（取自《酒诡》官方 UI/字幕）：QUIT GAME→`Last Call`；RESUME→`One more toast!`；MAIN MENU→`Back to the Bar`；RESTART→`Retry`；RETURN TO SHIP ALONE→`Go back to the bar`；PLAY TUTORIAL→`Bottoms up.`；CREDITS 与跳过名单提示保留原版英文。
- **日语语音包**
  - 日语语音里的舰长语音（328 条）全部替换成梵醺儿的语音。
  - **需要把游戏语音语言设为「日本語」才生效**；英文语音没改。

**语言默认**：文本改了**简体中文**和**英文**（US/UK）；语音只替换了**日语**舰长语音包。其它语言仍是原版。

## 兼容性

- Helldivers 2（PC）。测试于 2026-12-19 的当前游戏版本。
- 纯资源补丁：**不需要 DLL、不需要 loader、不需要额外工具**。
- 占用宿主：`9ba626afa44a3aa3`（文本 + 纸片人 unit）和 `f684a08f07d67b9d`（日语语音）。
  跟使用同一宿主/槽位的其它 mod 会冲突。
- 外观 mod 一般只在本机客户端可见，别人看到的是原版。（联机只改自己看到的东西）

## 安装

### 方式一：一键安装（推荐）

1. **把 zip 完整解压到一个文件夹**（例如 `桌面\FemmeSoule_Shipmaster_v1.1.7`）。
   不要直接在压缩包里双击。
2. **完全退出游戏**（安装脚本发现游戏在运行会拒绝继续）。
3. 双击 **`install.bat`**。
   - 脚本会自动通过 Steam 注册表 / 库文件夹找 `Helldivers 2\data`；
     找不到时会把窗口停下来，你**把游戏里的 `data` 文件夹拖进窗口**再按回车就行。
   - 它会把 6 个 patch 文件复制进 `data`，并逐个校验 SHA-256，最后显示
     `Installed 6 / 6 files. Start the game!`。
   - 如果 Windows 弹出 SmartScreen（蓝色的"已保护你的电脑"）：点 **更多信息 → 仍要运行**。
     不放心也可以关掉窗口，用下面的「方式二」手动安装。
   - 如果发现同名文件内容不同（旧版本或别的 mod），会黄色提示 `NOTE ... overwriting`。
4. 启动游戏。
5. 语言设置（重要）：
   - 文本语言：**简体中文** 或 **English**（英文版会显示官方英文《酒诡》台词）
   - 语音语言：**日本語**（想听梵醺儿日语语音的话；英文语音没改）

> 装完如果游戏提示更新、或你用 Steam「验证游戏文件完整性」，补丁文件会被删掉，需要重新装一次。

### 方式二：手动安装（没有脚本也能装）

1. 关闭游戏。
2. 把下面 6 个文件复制到 `steamapps\common\Helldivers 2\data\`（Steam 库 → 右键 Helldivers 2 →
   管理 → 浏览本地文件 → `data`）：

| 文件 | 大小 | 作用 |
|---|---:|---|
| `9ba626afa44a3aa3.patch_0` | 1,753,600 B | 中/英文字幕（283 条 + 名字 + 菜单） |
| `9ba626afa44a3aa3.patch_1` | 342,672 B | 纸片人 unit（身体 + 头） |
| `9ba626afa44a3aa3.patch_1.gpu_resources` | 33,190,736 B | 纸片人的贴图/网格数据 |
| `9ba626afa44a3aa3.patch_1.stream` | 0 B（必须保留） | 空流文件，不能缺 |
| `f684a08f07d67b9d.patch_0` | 84,480 B | 日语语音表 |
| `f684a08f07d67b9d.patch_0.stream` | 14,781,600 B | 日语语音音频 |

3. 启动游戏。语音语言设「日本語」、文本语言设「简体中文」或「English」都可以。

> 这 6 个文件就是 mod 的全部。zip 里的 `install.bat`、`uninstall.bat`、`install.ps1`、
> `uninstall.ps1`、`manifest.json`、`README.md`、`CHANGELOG.md`、`screenshots` 都不用复制。

## 卸载

### 方式一：一键卸载（推荐）

1. 关闭游戏。
2. 双击 **`uninstall.bat`**。
   - 脚本会用同样的方法找到 `data` 文件夹（找不到就拖进去）。
   - 它**只删除本 mod 新增的这 6 个文件**，而且删之前先核对 SHA-256——别的文件一概不碰。
   - 看到 `removed ...` 六行 + `Uninstall complete: removed 6 file(s)` 就卸干净了。
   - 如果同名文件的内容和 v1.1.7 不一样（比如你装过别的版本 / 别的 mod），它会**跳过并提示
     `SKIPPED`**，不会乱删。确认那是旧版本的话可以强制删：
     `powershell -ExecutionPolicy Bypass -File uninstall.ps1 -Force`
3. **不需要**去 Steam「验证游戏文件完整性」。
   因为这个 mod 没有覆盖任何原版文件，只是新增了 6 个 patch；删掉它们就等于回到原版。

### 方式二：手动卸载

把上面表格里的 6 个文件名从 `data` 文件夹里删掉即可（`9ba626afa44a3aa3.patch_0`、
`9ba626afa44a3aa3.patch_1`、`9ba626afa44a3aa3.patch_1.gpu_resources`、
`9ba626afa44a3aa3.patch_1.stream`、`f684a08f07d67b9d.patch_0`、`f684a08f07d67b9d.patch_0.stream`）。

**什么时候才需要 Steam 验证完整性？** 只有你手动删错了别的文件、或者改坏了别的东西时才需要：
Steam 库 → 右键 Helldivers 2 → 属性 → 已安装文件 → 验证游戏文件完整性。

## 常见问题（FAQ）

**Q：进游戏舰长没变化？**
A：① 确认 6 个文件确实在 `Helldivers 2\data` 里（不是解压到了别的文件夹）；
② 确认没有别的 mod 也改了 `9ba626afa44a3aa3` 的同名槽位（会冲突）；
③ 完全退出游戏再重开一次。

**Q：文本没变成梵醺儿台词？**
A：文本改了**简体中文**和**英文（US/UK）**；请确认游戏文本语言是简体中文或 English，且没有别的 mod 占用同名槽位。

**Q：舰长名字没变成梵醺儿（比如显示成「某某舰长」）？**
A：v1.1.7 修复了这个随机名字问题——HD2 的舰长名字是从姓氏池随机抽的（Brostrom / Sandberg / …），之前只改了其中一个。v1.1.7 起把名字模板固定成「梵醺儿舰长」/ 英文「Ship Master Femme Soule」，不再受随机姓氏影响。

**Q：语音没变？**
A：语音只替换了**日语**舰长语音。请到 选项 → 音频 → 语音语言 → 日本語。
英文语音没有改。

**Q：为什么走到她侧面/背后，纸片就不对着我了？**
A：纸片绑的是原版舰长头部的 look-at 骨，所以只能跟着"脖子能转到"的正面范围转；
走到侧面/背后原版人物的头也不会转过去。不按 E 对话也会在正面范围内跟着你转。

**Q：她手里还有原版的黄色平板（PDA）吗？**
A：没有了。自 v1.1.4 起把 `computer_tablet`（14970376349450767867）的 5 个 LOD 全部隐藏了；实机确认 PDA 消失，暂未发现影响其它终端。

**Q：纸片人画质/光影有点平？**
A：用的是硬边透明 + 自发光材质（Emission 压到 92%），暗处也清晰可见；法线贴图仍是占位的平面图，所以比原 3D 模型的光影平一些。

**Q：装了之后别的 mod 不生效 / 冲突了？**
A：这个 mod 用了 `9ba626afa44a3aa3` 的 patch_0、patch_1 和 `f684a08f07d67b9d` 的 patch_0。
如果别的 mod 也用同样的宿主槽位，只能二选一。用 `uninstall.bat` 卸掉本 mod 就能恢复别的。

**Q：这个 mod 会影响成就/联机吗？**
A：它只改本地外观/文本/语音，不改数值和玩法；没有 DLL/loader。是否使用 mod 风险自负，
建议先备份喜欢的存档/设置（一般不需要）。

**Q：以后游戏更新了还能用吗？**
A：测试于 2026-12-19 的版本。游戏更新后补丁可能失效或需要重新适配；失效时先卸载更新即可。

## 文件清单（zip 里有什么）

- 6 个 patch 文件（见上表）
- `install.bat` / `install.ps1` — 一键安装脚本
- `uninstall.bat` / `uninstall.ps1` — 一键卸载脚本
- `manifest.json` — 供支持该格式的 mod 管理器识别
- `README.md`（本文件）、`CHANGELOG.md`、`screenshots/`（3 张实机截图）

## 已知问题 / 限制

- 自 v1.1.4 起原版黄色 PDA 已隐藏（`computer_tablet` 的 5 个 LOD）。
- 纸片人只会在**正面 look-at 范围**内跟着玩家转（脖子角度限制），不是 360° 全向 billboard。
- 文本支持简体中文和英文（US/UK）；其它语言保持原版。
- 自带 92% 亮度的自发光（暗处可见），但平面法线是占位图，光影比原模型平。
- 版本：v1.1.7（2026-12-19）。

## 版权 / 声明

- 本 mod 由「梵醺儿舰长」项目制作，使用 HD2SDK-CommunityEdition（Blender 插件）构建。
- 角色立绘、台词、语音均来自《酒鬼女神的酒诡》；Helldivers 2 版权归 Arrowhead Game Studios / Sony 所有。
  所有权利归各自作者。
- **非商业同人作品**，与 Arrowhead 及原作品官方无关。若权利方有异议，将下架。

---

## English (short)

Helldivers 2 cosmetic mod: replaces the Super Destroyer **Ship Master** with a full-body 2D
paper-doll of **Femme Soule** (梵醺儿) from 《酒鬼女神的酒诡》.

- Text: Simplified Chinese + **English (US & UK)**. English lines are the **official English subtitles from Drunken Goddess Reflux** (not machine-translated), same line pool and order as the Chinese version. Chinese: 283 lines + Chinese names/menu easter eggs. English: 283 lines + `Femme Soule` name + official-phrase English menu easter eggs (`Last Call`, `One more toast!`, `Back to the Bar`, `Retry`, `Go back to the bar`, `Bottoms up.`; CREDITS stays vanilla).
- Voice: Japanese ship-master bank replaced (set voice language = 日本語); English voice is untouched.
- Head look-at: stands in front of her → the card turns to face you with her head, no dialogue needed
  (neck-angle cone only, not 360°).
- Self-lit: `alphaclip+` material with an Emission map at 92% brightness — the face stays visible in dark corners of the ship.
- 283 ship-master lines (found via Whisper ASR of the 328 EN ship-master streams; v1.0.0 had 49) + name + 4 menu strings; 328 Japanese voice streams.
- Install: extract the zip, close the game, run `install.bat` (auto-finds `Helldivers 2\data`,
  SHA-256 verified) or copy the 6 patch files into `data\`.
- Uninstall: run `uninstall.bat` — deletes only the 6 added files after SHA-256 check;
  no Steam "verify integrity" needed.
- v1.1.7: fixed the Ship Master's random surname problem — the `#NAME舰长` / `Ship Master #NAME` title template is now fixed to `梵醺儿舰长` / `Ship Master Femme Soule`.
- v1.1.7: English text support added — official English lines from Drunken Goddess Reflux for all 283 Ship Master lines (non-English languages untouched).
- v1.1.4+: the vanilla yellow PDA (`computer_tablet`) is hidden — all 5 LODs replaced by an off-screen triangle.
- Fan-made, non-commercial. Character art/lines/voice from 《酒鬼女神的酒诡》;
  Helldivers 2 © Arrowhead Game Studios / Sony.
