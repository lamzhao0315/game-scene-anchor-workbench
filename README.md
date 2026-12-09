# Game Scene Anchor Workbench V2.2
# 通用 2D/3D 游戏场景视觉锚点工作台 V2.2

[![Pure Offline](https://img.shields.io/badge/Offline-Single%20HTML%20File-2f483e)](./game_room_workbench_universal_v2_2.html)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20CDN%20%7C%20WebGL%201.0-4e6e61)](#quick-start)
[![License: MIT](https://img.shields.io/badge/License-MIT-9a7b4f.svg)](./LICENSE)

**[简体中文](#简体中文) | [English](#english)**

> **Live Demo（在线直接体验）**：`https://lamzhao0315.github.io/game-scene-anchor-workbench/`  
> *(开启 GitHub Pages 后直接生效，无需下载安装；亦可下载单文件 `game_room_workbench_universal_v2_2.html` 断网双击使用)*

---

<a id="简体中文"></a>
## 简体中文

### 一句话介绍
**通用 2D/3D 游戏场景视觉锚点工作台 V2.2** 是一套 **100% 纯离线、零外链 CDN、原生 WebGL 1.0** 的单文件游戏关卡/房间白盒设计工具。专为**游戏策划、独立开发者、关卡设计师与零代码创作者**打造，用于替代“反复让 AI 生图抽卡画结构图”的高返工流程。

**核心理念：1 个固定不变的通用 HTML 底座 + 每个场景 1 份轻量化 JSON 存档。**  
无需为每个新房间重写网页代码，打开同一个浏览器画室导入 JSON，即可实时编辑 2D 平面、预览 3D 立体、以 1.65m 人眼高度 360° 环视空间、自动体检门洞净空与节点穿模、可视化切图换皮，并按需导出 3200px 级高清锚点图与 Godot 4 轴序白盒 `.obj`。

---

### 核心特性

* **100% 纯离线单文件**：约 358 KB 单个 HTML 文件，不依赖任何外部服务器或 CDN，断网双击即开，项目资产完全留在本地。
* **2D/3D 实时平立切屏**：左手 2D 平面拖拽/8 向拉伸/网格吸附/多选打组/50 步撤销重做，右手原生 WebGL 1.0 实时同步 3D 体量。
* **地坪防误拖 & 自由画布**：一键锁定地坪防误拖、四向步长延展/退缩地坪、直接拖拽金色虚线外框调节画布边界。
* **三大 3D 看穿神器**：墙面三档透视（全墙 / 全透 / 前透后实）、前景建筑低切与剖切封顶（带一键解除提示）、多层楼层管理与 Z 轴水平剖切。
* **1.65m 眼高 360° 环视 & 自动体检**：一键切入任意移动节点 1.65m 第一人称视角检视玩家视线与压迫感；实时检测门洞净空（红 `<0.60m` / 黄 `0.60–0.65m` / 绿 `≥0.65m`）与节点穿模（`<0.35m`）。
* **常态 / 备选(异化)态双态对照**：支持同坐标双态切换与 2D 左右 1:1 同步对照，适合表里世界、昼夜切换、通电/断电等关卡机制。
* **零代码组件库扩展**：内置基础建筑与关卡构件（含围栏 4 种变体、架空管廊 1–4 根并行管道变体）；支持多选存为预设、粘贴 AI 十几行**微型组件配方 JSON**、或直接拖入外部 `.obj` 低模。
* **画风卡带 & 可视化切图换皮**：内置 3 套通用画风卡带（哑光淡彩白盒 / 极简建筑白模 / 冷调工程蓝图）支持导入导出；拖入 `3×3 / 2×2 / 4×4 / 1×1` 贴图集自动切分与四角边缘泛洪抠纸底，自由指派为 2D 贴片或 2D+3D 通用平铺材质，并支持导出独立皮肤包跨房间复用。
* **原生 AI 双向协作**：支持导出 AI 交接包与精简校准清单，将 AI 返回的补丁 JSON 粘贴进弹窗一键归位（支持 `Ctrl+Z` 撤销）。
* **3200px 级原生高清出图 & 引擎白盒导出**：支持收藏 3D 机位、自主选择 2D 范围与 3D 机位/底色/投影，离屏原生渲染 3200px 级高清图（512 贴图 + 2048 软阴影 + AO + 轮廓细线），以及预留的 Godot 4 轴序 `(gx, gy, gz) = (html_x, html_z, html_y)` 白盒 `.obj` 导出。

---

### 10 秒快速体验

1. **方式一（在线免下载）**：直接访问本仓库的 GitHub Pages 在线地址。
2. **方式二（本地纯离线）**：下载仓库中的 `game_room_workbench_universal_v2_2.html`，用 Chrome / Edge / Firefox 双击打开。
3. **体验随附示例（`examples/` 目录）**：
   * 点击顶栏 **`📂 导入/读档`**，选择 `examples/example_room_gallery_courtyard_v2_2.json`，即可加载示例展厅与庭院场景（试试切换顶栏的「双态对照」、3D 栏的「低切」与左侧「体检/环视」的 N1–N4 1.65m 环视）。
   * 切到左侧 **`贴图/画风`** → 点击 **`📂 导入画风 JSON`**，选择 `examples/example_theme_warm_sandstone.json`，一键切换暖砂岩自定义画风。
   * 切到左侧 **`组件库`** → 点击 **`＋ AI微型配方导入`**，粘贴 `examples/example_recipe_kiosk.json` 的内容并点击注册，即可向场景投放复合 3D 报亭组件。

---

### 推荐 AI 协作流程（阶段 A + 6 步闭环）

本工作台遵循**“先定骨、再定皮；严禁为单场景重写 HTML；未经主创明确书面确认严禁 AI 擅自调用多模态生图/视频”**的协作铁律：

1. **阶段 A · 人话简报（先于可视化）**：先用一页非正式简报对齐场景目标、空间分区与上下游关系。
2. **阶段 B · 布局与定骨（步骤 1–4）**：底座就绪（`↺ 清空重置`）→ AI 输出初始布局 JSON（`📂 导入/读档`）→ 主创手动调骨与微型配方扩展 → 导出 AI 交接包与校准补丁循环，直至空间与体检锁定。
3. **阶段 C · 按需定皮（步骤 5）**：结构锁定后按需汇总缺口材质清单与纯文字提示词；主创确认后将贴图拖入切图工坊指派并保存皮肤包复用。
4. **阶段 D · 轻量化锁版归档（步骤 6）**：锁定最终工程存档 JSON 与场景文字设定（按需配画风/皮肤包）。当前设计阶段归档包保持轻量化（不强制归档 PNG 与引擎 `.obj`；主创可随时在工具内自主导出高清 PNG 审图，`.obj` 留待后期引擎验证启用）。

---

### 仓库文件结构

| 文件 / 目录 | 说明 |
| :--- | :--- |
| `index.html` | GitHub Pages 在线运行入口（与单文件离线版内容完全一致） |
| `game_room_workbench_universal_v2_2.html` | 纯离线单文件空白底座 V2.2（推荐下载后长期固定复用） |
| `docs/通用2D_3D游戏场景视觉锚点工作台_V2.2_用户使用说明书.docx` | 面向人类使用者的图文排版 Word 操作手册（零代码门槛） |
| `docs/workbench_v2_2_universal_ai_manual.md` | 面向 AI / Agent 吸收的完整技术与接口说明书（坐标系、JSON 规范、材质键与已知事项） |
| `examples/example_room_gallery_courtyard_v2_2.json` | 通用示例场景存档（含双态对照、低切墙体、门洞体检、1.65m 环视节点与收藏机位） |
| `examples/example_theme_warm_sandstone.json` | 自定义画风卡带示例（暖砂岩考古白盒） |
| `examples/example_recipe_kiosk.json` | AI 微型组件配方示例（小型值班报亭） |
| `LICENSE` | MIT 开源协议 |

---

### 已知限制说明（V2.2）

为保证开放透明，以下两处 V2.2 已知行为在 `docs/workbench_v2_2_universal_ai_manual.md` 中已有明确登记（不影响常规工程存档与核心编辑体验）：
* 皮肤包（`skin_pack.json`）导入时，若导出前去纸底容差设为 `0`，读回会回退为默认容差 `38`。
* AI 交接包主要用于发给 AI 审校布局与体检，其内层 `scene` 未包含 `importedObjs`、`activeFloorId`、`soloFloorId`、`boundary`；日常完整备份请使用顶栏 **`💾 存档`**。

---

### 生态联动

本工作台是开源多 AI 游戏开发协作体系 **[game-multi-ai-workflow-kit](https://github.com/lamzhao0315/game-multi-ai-workflow-kit)** 的配套空间可视化底座，可独立使用，也可作为「空间与关卡视觉锚点」按需插拔模块直接挂载进你的 AI 开发 Skill。

---

<a id="english"></a>
## English

### Overview
**Game Scene Anchor Workbench V2.2** is a **100% pure-offline, zero-CDN, single-file 2D/3D level & room whitebox workbench** powered by native HTML5 Canvas and WebGL 1.0. Built for **game designers, solo indie developers, narrative designers, and non-coders**, it replaces iterative AI image-generation "gacha" with an accurate, metric-scale visual anchor workflow.

**Core Philosophy: One Permanent Universal HTML Workbench + One Lightweight JSON Blueprint per Scene.**  
Never rewrite HTML for a new room again. Open the same single-file browser studio, load any room's JSON blueprint, edit in 2D, inspect in real-time 3D and 1.65m eye-level 360° FPV, run automatic door/node clearance audits, slice & assign hand-painted textures visually, collaborate seamlessly with AI via JSON patches/recipes, and render crisp 3200px offscreen anchor sheets or Godot 4 `.obj` whiteboxes on demand.

---

### Key Features

* **100% Offline Single File (~358 KB)**: Zero external URLs or CDN dependencies. Double-click to run locally in Chrome, Edge, or Firefox.
* **Synchronized 2D/3D Split Viewport**: Edit layouts in 2D (grid snap, 8-handle resize, multi-select grouping, 50-step Undo/Redo) with live WebGL 1.0 3D preview.
* **Ground Lock & Draggable Canvas Bounds**: Lock floor slabs to prevent accidental dragging, extend/shrink slabs in 4 directions (`0.5m / 1.0m / 2.0m`), and drag the dashed outer frame directly to resize canvas bounds.
* **Clear Interior Visibility**: 3-mode wall transparency (`Solid / Transparent / Auto Front-Fade`), foreground building cutaway caps, multi-floor management (`Solid / Translucent / Hidden / Solo`), and live Z-axis horizontal section cutting.
* **1.65m Eye-Level 360° FPV & Auto Audits**: Step into any movement node at 1.65m eye height (FOV `45°–95°`) to validate player sightlines; real-time audits for door clearance (`Red <0.60m`, `Yellow 0.60–0.65m`, `Green ≥0.65m`) and node clipping (`<0.35m`).
* **Dual World-State Comparison**: Toggle between Normal and Alternate states or inspect them side-by-side 1:1 in 2D.
* **Code-Free Component Expansion**: Save grouped primitives as presets, paste lightweight **AI Micro-Component Recipes (JSON)**, or drag-and-drop external `.obj` meshes directly into the library.
* **Swappable Theme Cartridges & Visual Texture Slicer**: Switch between 3 built-in styles (Matte Gouache, Clean Whitebox, Cold Blueprint) or import custom theme JSONs. Drop `3×3 / 2×2 / 4×4 / 1×1` sprite/texture sheets, auto-remove paper backgrounds via corner-sampled BFS flood fill, assign as 2D sprites or tiled 2D+3D materials, and export reusable `skin_pack.json` packs across rooms.
* **AI Collaboration Loop**: Export AI Handoff JSON packages with audit results and apply AI Calibration Patches (`updates / add / remove`) in one click (fully undoable).
* **Crisp 3200px Offscreen Export & Engine Whitebox**: Bookmark custom 3D cameras, choose 2D scope or 3D camera/backdrop/projection independently, export native 3200px renders (512px textures + 2048 PCF soft shadows + ground AO), and export Godot 4 axis-ordered `(x, z, y)` `.obj` whiteboxes when ready for engine prototyping.

---

### Quick Start

1. **Try Online (GitHub Pages)**: Visit `https://lamzhao0315.github.io/game-scene-anchor-workbench/` (once GitHub Pages is enabled).
2. **Run Offline**: Download `game_room_workbench_universal_v2_2.html` and double-click to open it in any modern desktop browser.
3. **Load Bundled Examples (`examples/`)**:
   * Click **`📂 导入/读档`** (Import/Load) in the top bar and open `examples/example_room_gallery_courtyard_v2_2.json` to load the example gallery and courtyard scene (try the top-bar dual-state comparison, the 3D-bar low cut, and the N1–N4 1.65m look-around under the left-side audit / look-around panel).
   * Open the **`贴图/画风`** (Textures/Themes) tab → click **`📂 导入画风 JSON`** and load `examples/example_theme_warm_sandstone.json` to switch to the warm sandstone custom theme in one step.
   * Open the **`组件库`** (Component Library) tab → click **`＋ AI微型配方导入`** and paste `examples/example_recipe_kiosk.json`, then click Register to place the composite 3D kiosk in the scene.

---

### Recommended AI Collaboration Flow (Stage A + 6-Step Loop)

This workbench follows these collaboration rules: **lock the whitebox before the skin; do not rewrite the HTML for a single scene; do not let the AI call multimodal image or video generation unless the lead creator has given explicit written confirmation.**

1. **Stage A · Plain-language brief (before visualization)**: Start with a one-page informal brief to align the scene goal, spatial zones, and upstream and downstream relationships.
2. **Stage B · Layout and whitebox (steps 1–4)**: Get the base ready (`↺ 清空重置`) → the AI outputs an initial layout JSON (`📂 导入/读档`) → the lead creator adjusts the whitebox and extends it with micro-component recipes → export the AI handoff package and loop calibration patches until the space and the audits are locked.
3. **Stage C · Skins on demand (step 5)**: After the structure is locked, gather the missing-material list and plain-text prompts as needed. After the lead creator confirms, drag the textures into the slicing workshop, assign them, and save a skin pack for reuse.
4. **Stage D · Lightweight lock and archive (step 6)**: Lock the final project-save JSON and the scene text setting (theme or skin pack as needed). The current design-stage archive stays lightweight: PNG and engine `.obj` are not required. The lead creator can export a high-resolution PNG in the tool for review at any time. `.obj` is reserved for later engine verification.

---

### Repository Layout

| File / directory | Description |
| :--- | :--- |
| `index.html` | GitHub Pages entry point (identical to the single-file offline version) |
| `game_room_workbench_universal_v2_2.html` | Pure-offline single-file blank base V2.2 (recommended for download and long-term reuse) |
| `docs/通用2D_3D游戏场景视觉锚点工作台_V2.2_用户使用说明书.docx` | Illustrated Word manual for human users (no coding required) |
| `docs/workbench_v2_2_universal_ai_manual.md` | Full technical and interface manual for AI / agents (coordinate system, JSON schema, material keys, and known issues) |
| `examples/example_room_gallery_courtyard_v2_2.json` | Generic example scene save (dual-state comparison, low-cut walls, door-clearance audit, 1.65m look-around nodes, and bookmarked cameras) |
| `examples/example_theme_warm_sandstone.json` | Custom theme-cartridge example (warm sandstone archaeological whitebox) |
| `examples/example_recipe_kiosk.json` | AI micro-component recipe example (small duty kiosk) |
| `LICENSE` | MIT License |

---

### Known Limitations (V2.2)

For transparency, the following two known V2.2 behaviors are already recorded in `docs/workbench_v2_2_universal_ai_manual.md`. They do not affect ordinary project saves or core editing:

* When importing a skin pack (`skin_pack.json`), if the paper-background removal tolerance was set to `0` before export, the loaded value falls back to the default tolerance `38`.
* The AI handoff package is mainly for sending layout and audit results to an AI. Its inner `scene` does not include `importedObjs`, `activeFloorId`, `soloFloorId`, or `boundary`. For a complete everyday backup, use **`💾 存档`** in the top bar.

---

### Ecosystem

This workbench is the companion spatial visualization base for the open-source multi-AI game-development workflow **[game-multi-ai-workflow-kit](https://github.com/lamzhao0315/game-multi-ai-workflow-kit)**. It can be used on its own, or mounted into your AI development Skill as an on-demand “spatial and level visual anchor” module.

---

### License

Released under the [MIT License](./LICENSE).  
Copyright (c) 2026 **lamzhao0315 (烧肉)**.
