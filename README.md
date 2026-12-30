# Game Scene Anchor Workbench R7.1.2
# 通用 2D/3D 游戏场景视觉锚点工作台 R7.1.2

[![Pure Offline](https://img.shields.io/badge/Offline-Single%20HTML%20File-2f483e)](./index.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN%20%7C%20WebGL%201.0-4e6e61)](#quick-start)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-9a7b4f.svg)](./LICENSE)

**[简体中文](#简体中文) | [English](#english)**

> **Live Demo（在线直接体验）**：`https://lamzhao0315.github.io/game-scene-anchor-workbench/`  
> GitHub Pages 打开仓库根目录的 `index.html`。同一份文件也可以下载到本地，断网后用桌面版 Chrome 或 Edge 双击使用。

R7.1.2 接替原来的 R6.8 通用底座。仓库里只保留这一份工作台 HTML。

---

<a id="简体中文"></a>
## 简体中文

### 一句话介绍
**通用 2D/3D 游戏场景视觉锚点工作台 R7.1.2** 是一套 **100% 纯离线、零外链 CDN、原生 WebGL 1.0** 的单文件游戏关卡 / 房间白盒工具。给游戏策划、独立开发者、关卡设计师和零代码创作者用来先把空间定准，再谈贴图。

**核心理念：1 个固定的通用 HTML + 每个场景 1 份 JSON。**  
不要为新场景重写网页。打开同一个 `index.html`，导入 JSON，即可编辑平面、查看立体、在多个场景状态之间继承修改、以 1.65 m 眼高试走，并按规则核对门洞净空。

---

### 核心特性

* **一份离线文件**：`index.html`，797,044 字节。不依赖外部服务器或 CDN。
* **平立分屏**：平面上选择、移动、旋转、改尺寸，带网格吸附和 50 步撤销；立体视图用原生 WebGL 1.0 同步体量。
* **多场景状态**：基础布局存放共用内容。每个状态继承一个父级，只记录自己的改动。可以做平级副本、继承副本或独立副本，也可以改继承关系后再删除。旧的双态工程在导入时会展开成状态，单状态工程保持一个状态。
* **高度与楼层**：新物件必须写有限正数高度 `h`。多层工程必须写清每一层的 `baseZ` 与正数 `height`。
* **独立顶板**：有独立顶板时，给该顶板物件写 `viewRole`（`ceiling` / `roof` / `structure`）。没有独立顶板就不用写；没写不因此否定定稿。查看设置只影响工作台显示，不写入布局 JSON。
* **门洞净空**：达标线是 **0.65 m**。低于 0.65 m 不得当作通过。工具里的颜色标记仍沿用旧分带：红 `< 0.60 m`，黄 `0.60–0.65 m`，绿 `≥ 0.65 m`。黄灯不是达标。本版没有改这套色标。
* **屋顶按场景判断**：室内封闭空间要有顶面；室外露天场地不加顶。不为此新增字段。
* **探索**：自由行走或沿节点移动。默认步行 1.5 m/s，眼高 1.65 m，单步 0.72 m。`T` 切换状态，`V` 切换人称，`L` 主光，`F` 手电。
* **组件、画风与贴图**：内置地坪、墙体、屋顶、围栏、门洞和关卡构件。三套通用画风卡带可以替换。贴图按图集清单拖入、切割并指派。
* **语言**：简体中文、English、日本語。场景名称和 ID 保持原文。
* **按需出图**：需要审图或进引擎时，再导出高清 PNG 或 Godot 4 轴序白盒 `.obj`。日常归档用完整备份 JSON。

---

### 10 秒快速体验

1. **在线**：打开本仓库的 GitHub Pages 地址。
2. **离线**：下载本仓库里的 `index.html`，用 Chrome 或 Edge 打开。
3. **示例场景**：在欢迎页点 **导入布局**，或把 JSON 拖进空白画布，选择 `examples/example_room_gallery_courtyard_r7_1_2.json`。北侧展馆是有顶的室内，东侧庭院是不加顶的露天场地。导入后切换场景状态，可以看到另一状态下的东侧雾区。这份示例仍使用 `v3.2` 外壳，用来说明旧格式可以直接导入。
4. **另外两份示例**仍是通用格式样本：`examples/example_theme_warm_sandstone.json` 是画风卡带，`examples/example_recipe_kiosk.json` 是微型组件配方。R7.1.2 主界面的组件库直接放置内置构件；这两份 JSON 的字段说明见说明书。

---

### 推荐协作顺序

先把白盒定住，再做贴图。不要为单个场景重写 HTML。未经主创明确书面确认，不要调用图片或视频生成。

1. 用一页简报对齐场景目标、分区和上下游关系。
2. 打开 `index.html`，导入或新建布局，调地坪、墙体、门洞和状态。新物件写清正数高度；多层写清 `baseZ` / `height`。
3. 用 0.65 m 达标线核对门洞，用探索核对路线。黄灯（0.60–0.65 m）不算通过。
4. 结构锁定后，再按清单做贴图。
5. 用左上角 **保存 → 完整备份（含贴图）** 锁版。文件名以 `_R712_backup.json` 结尾，外壳仍是 `scene_backup/v1`。正式恢复以完整备份为准；「全部状态」AI 交接包是可选辅助，不能代替完整备份。默认编辑存档是 **保存 → 编辑存档 · v4.0**，外壳为 `universal_room_workbench_project/v4.0`。

完整步骤、状态继承和 JSON 字段见 `docs/workbench_r7_1_2_universal_ai_manual.md`。

---

### 仓库文件结构

| 文件 / 目录 | 说明 |
| :--- | :--- |
| `index.html` | 唯一的工作台文件。GitHub Pages 入口，也是离线单文件 |
| `docs/workbench_r7_1_2_universal_ai_manual.md` | 唯一的说明书：界面、状态继承、净空与屋顶规则、JSON 接口 |
| `examples/example_room_gallery_courtyard_r7_1_2.json` | 通用示例场景（室内有顶的展馆、露天庭院、可展开的两个状态；外壳仍是 `v3.2`） |
| `examples/example_theme_warm_sandstone.json` | 画风卡带示例 |
| `examples/example_recipe_kiosk.json` | 微型组件配方示例 |
| `LICENSE` | MITNC-1.0（MIT + NO CLAUDE，Source-Available，排除 Anthropic PBC 及 Claude 相关产品与管线，其他所有人仍可免费商用与修改） |

---

### 使用时注意

* 门洞颜色仍是 0.60 m / 0.65 m 分带。规则上的通过线是 0.65 m，不要把黄灯当成通过，也不要以为本文件已经改过色标。
* 去纸底容差写成 `0` 时，会被当成未填写并回到 `38`；小于 `8` 的容差会被抬到 `8`。
* 日常完整备份用 **保存 → 完整备份（含贴图）**，后缀 `_R712_backup.json`，外壳仍是 `scene_backup/v1`。默认编辑存档是 **编辑存档 · v4.0**（外壳 `universal_room_workbench_project/v4.0`），不含完整图片。
* `v2.2`、`v3.2`、`v4.0` 工程和完整备份都可以直接导入，不强制改旧档。
* R7 起的可选功能包括交互连接（`interactLink`）、结构联动（`assembly4`）、批注与能力（`studio4`）、碰撞盒旋转（`yaw4`），以及「升级核对」「保存与导出中心」「跨层通行诊断」。不用这些功能也可以继续编辑旧布局。
* 从「保存与导出中心」导出「兼容副本 v3.2」时，会丢弃 `studio4`、`assembly4`、`interactLink`、`yaw4`。回旧版前先留完整备份。
* 工具内嵌指南弹窗「R7.1.2 · 工程核对」里仍有一句旧文字：「工具沿用 V3.2 工程格式」。实际默认保存格式以 v4.0 和说明书为准。
* 旧版中复制过带连接物件的存档需要人工复查。本版不会在载入时删除历史连接。新的复制会让副本不带连接；复制节点和门线会得到新 ID 并平移 1 米；旧控件新增楼层会跳过已占用编号。
* **未在本公开副本宣称已验收的范围**：模块级自动体检对部分场景的收口、Windows 实机长时间使用、超大工程性能，均未写成已验收。

---

### 生态联动

本工作台是开源多 AI 游戏开发协作体系 **[game-multi-ai-workflow-kit](https://github.com/lamzhao0315/game-multi-ai-workflow-kit)** 的配套空间底座，可以单独使用，也可以作为空间与关卡可视化模块挂进你的 AI 开发 Skill。

---

<a id="english"></a>
## English

### Overview
**Game Scene Anchor Workbench R7.1.2** is a **100% offline, zero-CDN, single-file 2D/3D level and room whitebox tool** built with HTML5 Canvas and WebGL 1.0. It gives designers, solo developers, and non-coders a metric scene they can edit before any texture work.

**One permanent HTML file plus one JSON file per scene.**  
Open `index.html`, load a scene, edit the plan, inspect it in 3D, inherit changes across scene states, walk it at 1.65 m eye height, and check door clearance against the pass line.

R7.1.2 replaces the previous R6.8 universal base. The repository keeps a single workbench HTML file.

---

### Key Features

* **One offline file**: `index.html`, 797,044 bytes. No server and no CDN.
* **Split plan and 3D view**: select, move, rotate, and resize on the plan, with grid snap and 50-step undo. The 3D view is native WebGL 1.0.
* **Scene states**: a shared base layout, with each state inheriting a parent and storing only its own changes. Duplicate a state as a sibling, a child, or an independent copy. Older dual-state projects expand into states on import. A single-state project stays one state.
* **Height and floors**: new objects need a finite positive height `h`. Multi-floor scenes need each floor's `baseZ` and a positive `height`.
* **Independent ceiling boards**: when an independent ceiling or roof board exists, set `viewRole` (`ceiling` / `roof` / `structure`). If there is no independent ceiling board, it is not required. Omitting it does not by itself reject a lock. View settings stay in the editor and are not written into layout JSON.
* **Door clearance**: the pass line is **0.65 m**. Anything under 0.65 m is not a pass. Color marks in this file still use the older bands: red `< 0.60 m`, yellow `0.60–0.65 m`, green `≥ 0.65 m`. Yellow is not a pass. This release does not change those color marks.
* **Roofs follow the scene**: indoor closed spaces get a ceiling; outdoor open sites are not roofed. There is no new roof field.
* **Explore**: free walk or node travel. Defaults are 1.5 m/s walk, 1.65 m eye height, and a 0.72 m stride. `T` switches state, `V` switches camera, `L` toggles the main light, and `F` toggles the flashlight.
* **Library, themes, and textures**: floors, walls, roofs, fences, door markers, and props are built in. Three theme cartridges ship with the file. Texture sheets can be sliced and assigned from a manifest.
* **Languages**: Simplified Chinese, English, and Japanese. Scene names and IDs stay as written.
* **Exports on demand**: high-resolution PNG and a Godot 4 axis-ordered `.obj` whitebox are available when you need them. Day-to-day archives are full-backup JSON files.

---

### Quick Start

1. **Online**: open this repository’s GitHub Pages site.
2. **Offline**: download `index.html` from this repository and open it in Chrome or Edge.
3. **Example scene**: on the welcome screen choose **Open layout**, or drop a JSON file onto the empty canvas, and select `examples/example_room_gallery_courtyard_r7_1_2.json`. The north hall is an indoor space with a roof. The east courtyard is an open outdoor site and is not roofed. After import, switch scene states to see the east fog in the other state. This sample still uses a `v3.2` shell, to show that an older file imports directly.
4. **Two more samples** keep their generic formats: `examples/example_theme_warm_sandstone.json` is a theme cartridge, and `examples/example_recipe_kiosk.json` is a micro-component recipe. The R7.1.2 library places built-in parts directly. Field notes for both JSON files are in the manual.

---

### Suggested Workflow

Lock the whitebox before the skin. Do not rewrite the HTML for one scene. Do not generate images or video unless the lead creator has given explicit written confirmation.

1. Align the scene goal, zones, and connections in a one-page brief.
2. Open `index.html` and import or create the layout. Adjust floors, walls, doorways, and states. Specify positive heights for new objects, and set `baseZ` / `height` for multi-floor layouts.
3. Check doorways against the 0.65 m pass line, then walk the route. A yellow mark (0.60–0.65 m) is not a pass.
4. Build textures only after the structure is locked.
5. Lock the scene with **Save → Backup with textures**. The download name ends in `_R712_backup.json`, and the schema is still `scene_backup/v1`. Formal restore uses the full backup. An optional all-states AI handoff package is not a substitute. The default edit file is **Save → Edit file · v4.0**, schema `universal_room_workbench_project/v4.0`.

States, inheritance, and JSON fields are documented in `docs/workbench_r7_1_2_universal_ai_manual.md`.

---

### Repository Layout

| File / directory | Description |
| :--- | :--- |
| `index.html` | The only workbench file. GitHub Pages entry and the offline file |
| `docs/workbench_r7_1_2_universal_ai_manual.md` | The only manual: interface, state inheritance, clearance and roof rules, JSON interface |
| `examples/example_room_gallery_courtyard_r7_1_2.json` | Generic example scene (roofed indoor hall, open courtyard, two expandable states; shell remains `v3.2`) |
| `examples/example_theme_warm_sandstone.json` | Theme-cartridge sample |
| `examples/example_recipe_kiosk.json` | Micro-component recipe sample |
| `LICENSE` | MITNC-1.0 (MIT + NO CLAUDE; Source-Available; excludes Anthropic PBC and Claude-related products and pipelines; everyone else may still freely use, modify, and commercially use the work) |

---

### Notes

* Door colors are still the 0.60 m / 0.65 m bands. The pass rule is 0.65 m. Do not treat yellow as a pass, and do not assume this file’s color marks were retuned.
* A paper-removal tolerance of `0` is treated as unset and falls back to `38`. Values below `8` are raised to `8`.
* Use **Save → Backup with textures** for a complete copy. The name ends in `_R712_backup.json`, and the schema is still `scene_backup/v1`. The default edit file is **Edit file · v4.0** (`universal_room_workbench_project/v4.0`) and does not include full images.
* `v2.2`, `v3.2`, and `v4.0` projects, and full backups, import directly. Older files are not forced to change.
* Optional additions since R7 are travel links (`interactLink`), linked structure (`assembly4`), notes and abilities (`studio4`), collider rotation (`yaw4`), plus Upgrade check, Save & export, and Vertical travel. Layouts that do not use them still edit as before.
* **Save & export → Compatibility v3.2** drops `studio4`, `assembly4`, `interactLink`, and `yaw4`. Keep a full backup before sending a file back to an older build.
* The in-tool guide dialog, under “R7.1.2 · 工程核对”, still contains the old sentence “工具沿用 V3.2 工程格式”. The default save format is v4.0, as stated in this README and the manual.
* Projects that copied a linked object in an older build need a manual check. This release does not delete historical links on load. A new copy omits the link; copied nodes and door lines get a new id and move 1 m; the older add-floor control skips ids that are already used.
* **Not claimed as validated here**: partial module auto-checks for some scenes, long Windows desktop runs, and very large project performance.

---

### Ecosystem

This workbench is the spatial base for the open-source multi-AI game workflow **[game-multi-ai-workflow-kit](https://github.com/lamzhao0315/game-multi-ai-workflow-kit)**. Use it alone, or mount it into an AI development Skill as the spatial and level module.

---

### License

Released under [MITNC-1.0 (MIT + NO CLAUDE)](./LICENSE): Source-Available. Anthropic PBC and Claude-related products and pipelines are excluded; everyone else may still freely use, modify, and commercially use the work.  
Copyright (c) 2026 **lamzhao0315 (烧肉)**.
