# 通用 2D/3D 游戏场景视觉锚点工作台 V2.2 — 技术与 AI 协作说明书

> **适用底座**：`game_room_workbench_universal_v2_2.html`（100% 纯离线单文件，零外链 CDN，原生 WebGL 1.0）
> **文档定位**：本文件为通用关卡/房间空间设计模块的 AI 接口规范与协作 SOP，适用于任意 2D/3D 游戏项目的跨场景复用。

---

## 1. 核心架构与协作硬规

1. **底座与内容彻底解耦**：
   * HTML 文件为固定通用引擎底座。**严禁**为单个房间、新道具或新画风重写 HTML 源码。
   * 所有场景与美术差异一律通过外部 JSON/资产注入：`scene`（房间蓝图/工程存档）、`patch`（AI 校准补丁）、`recipe`（微型组件配方）、`theme`（画风卡带）、`skin_pack`（贴图皮肤包）及外部 `.obj` 低模。
2. **多模态调用硬规**：
   * 任何情况下，未经主创明确书面确认，AI **严禁**擅自调用图片或视频生成等多模态工具。
   * 需要贴图或视觉参考时，AI 必须先输出纯文字《贴图清单与生图提示词》，获书面许可后方可调用（或由主创自行生图后拖入工作台）。
3. **先定骨、再定皮**：
   * 必须在白盒几何、门洞净空与新增小组件全部锁定后，再统一整理材质贴图清单与生图提示词。
4. **贴图资产分层**：
   * **项目共用层（2D+3D 平铺材质）**：墙面、地面、屋顶、路面等无缝材质，全项目生成一次并导出 `skin_pack.json` 复用。
   * **单场景专属层（2D 去底贴片）**：仅补充当前场景独有的俯视物件贴片。

---

## 2. 坐标系、单位与体检基准

* **单位**：米（`m`）。
* **HTML 2D/数据坐标系**：`X` = 东（右），`Y` = 南（下），`Z` = 上（高度）。
* **白盒 `.obj` 导出坐标系（Godot 4 轴序）**：`(gx, gy, gz) = (html_x, html_z, html_y)`，兼作通用 3D 引擎白盒交换格式。
* **旋转朝向 `yaw`（单位：度 `°`）**：`0°` 朝东(`+X`)，`90°` 朝南(`+Y`)，`180°` 朝西(`-X`)，`270°` 朝北(`-Y`)。
* **WebGL 1.0 纹理约束**：3D 纹理严格采样为 2 的幂次（实时编辑 `256×256` 按需懒烘焙；3200px 离屏精细渲染临时升级 `512×512` 并在出图后释放）。
* **自动体检阈值**：
  * **门洞净空**：红 `< 0.60m`；黄 `0.60m ≤ 净空 < 0.65m`；绿 `≥ 0.65m`（`0.65m` 属绿灯；忽略 `z ≥ 2.15m` 高空物体与非阻断类备选态要素）。
  * **移动节点穿模**：距任意实体物件 `< 0.35m` 报红；位于非 `reachable` 地坪或备选态停用报黄。
  * **第一人称环视**：所有移动节点默认眼高 `1.65m`，支持 360° 环视与 FOV `45°–95°` 调节。

---

## 3. 通用 6 步单场景协作工作流

在进入下面 6 步的空间可视化之前，先做**阶段 A · 人话简报**：用一页非正式简报核对这个场景是干什么的、要认出什么、上下游关系、主区与附属区设想（不写坐标），以及本轮待拍板的问题。阶段 A 仍先于可视化。保留 A→B→C→D 四个阶段名：

| 阶段名 | 对应 6 步 |
| :--- | :--- |
| A · 人话简报 | 仍先于可视化，不对应某一步的空间操作 |
| B · 布局与定骨 | 6 步之 1–4 |
| C · 声光短锚、T4 与定皮 | 6 步之 5。声光短锚和 T4 按需写，不强制每个场景必交 |
| D · 正式模块 | 6 步之 6 |


1. **底座就绪**：打开 `game_room_workbench_universal_v2_2.html`；新建场景可点顶栏 `↺ 清空重置` 恢复空白画室，按需加载项目共用画风卡带与基础皮肤包。
2. **AI 出初稿蓝图**：玩法与空间设定确认后，AI 输出符合 §4.1 Schema 的房间初始布局 JSON；主创点顶栏 `📂 导入/读档` 载入。
3. **主创调骨（白盒定结构）**：主创手动调整画布边界、地坪延展/退缩、建筑高度、门洞标记与节点；库外新物件由 AI 输出 §4.3 **微型组件配方 JSON**（在左侧 `组件库 -> ＋ AI微型配方导入` 注册）或指导导入外部 `.obj`，不改 HTML。
4. **回传校准（按需循环）**：主创点顶栏 `⇄ AI交接 -> 📦 一键导出交接包给 AI` 回传 JSON；AI 审校净空、穿模与动线，返回 §4.2 **校准补丁 JSON** 一键归位，直至结构锁定。
5. **先定骨、再定皮（按需换贴图）**：结构锁定后，AI 读取交接包汇总缺口材质清单与纯文字生图提示词；主创确认生图后，在左侧 `贴图/画风` 页拖入 `3×3 / 2×2 / 4×4 / 1×1` 图集自由指派，或在右侧属性栏单件拖图换皮，并导出 `skin_pack.json` 复用。声光短锚和 T4 按需写，不强制每个场景必交。概念图不是定稿强制产物，仅在该场景空间已锁定、且本次生成已获主创明确书面许可时作为可选探索，产出不收入当前阶段单场景定稿归档包。**未经主创明确书面确认，严禁调用多模态。**
6. **轻量化锁版归档**：锁定最终工程存档 JSON，同步更新该场景文字设定，完成单场景定稿（按需附 `theme.json` / `skin_pack.json`）。当前设计阶段的定稿归档包不收 PNG，也不收引擎导出的 `.obj`。主创可随时在工作台内自主选视角导出高清 PNG 做临时审图，该 PNG 不进入定稿归档包。Godot `.obj` 导出仅预留。

---

## 4. 标准 JSON 数据接口规范

### 4.1 工程存档 / 房间初始蓝图（`scene`）

* **原生保存外壳**：`universal_room_workbench_project/v2.2`
* **读档兼容性**：导入器不强校验 `schema` 字符串，兼容任意包含 `scene` 对象的工程存档、AI 交接包或直接传入裸 `scene` 对象。

```json
{
  "schema": "universal_room_workbench_project/v2.2",
  "saved_at": "2026-12-09T00:00:00.000Z",
  "theme_id": "matte_gouache",
  "scene": {
    "roomMeta": {
      "project": "项目名称",
      "room_id": "01",
      "room_name": "01 示例场景",
      "version": "V2.2"
    },
    "canvasBounds": { "minX": -2.0, "maxX": 22.0, "minY": -2.0, "maxY": 18.0 },
    "frameNotes": {
      "title": "场景主标题 — 2D/3D 视觉锚点平面结构图",
      "subtitle": "副标题说明",
      "leftTitle": "【左栏 · 常态】",
      "rightTitle": "【右栏 · 备选/异化态】",
      "col1": "• 空间分区说明（换行分隔）",
      "col4": "• 动线与视线规则（换行分隔）"
    },
    "floors": [
      { "id": "F1", "name": "F1 一层地面", "baseZ": 0.0, "height": 4.0, "mode": "solid" }
    ],
    "activeFloorId": "F1",
    "grounds": [
      {
        "id": "g_main_1", "name": "主地坪区",
        "x": 0.0, "y": 0.0, "z": 0.0, "w": 20.0, "d": 16.0, "h": 0.14,
        "material": "concrete", "reachable": true, "floorId": "F1", "worldState": "both"
      }
    ],
    "doors": [
      { "id": "DOOR_1", "name": "北侧入口门", "orient": "EW", "y": 0.0, "x1": 9.0, "x2": 11.0, "dir": 1, "z": 0, "h": 2.4 }
    ],
    "items": [
      {
        "id": "wall_n", "name": "北侧外墙", "category": "building", "shape": "building_box",
        "x": 0.0, "y": -1.5, "z": 0.0, "w": 20.0, "d": 1.5, "h": 4.2, "yaw": 0,
        "color": "plaster_wall", "floorId": "F1", "worldState": "both",
        "foreground": false, "lowCut": 1.55, "wallTransparentable": true
      }
    ],
    "nodes": [
      { "id": "N1", "x": 10.0, "y": 8.0, "z": 0, "innerDisabled": false, "floorId": "F1" }
    ],
    "groups": [],
    "customPresets": [],
    "cameraBookmarks": []
  }
}
```

* `doors`：`orient` 为 `"NS"`（需 `x, y1, y2`）或 `"EW"`（需 `y, x1, x2`）；`dir` 为 `1` 或 `-1`（指向净空检测侧）。
* `items.category`：`"building"` | `"fence"` | `"prop"` | `"anomaly"`。
* `worldState`：`"both"` | `"surface"` | `"inner"`。
* `floors.mode`：`"solid"` | `"translucent"` | `"hidden"`。

### 4.2 AI 校准补丁（`patch`）

粘贴至顶栏 `⇄ AI交接` 弹窗一键归位（支持 50 步 `Ctrl+Z` 撤销）：

```json
{
  "updates": [
    { "id": "wall_n", "h": 4.5 },
    { "id": "pipe_1", "pipeCount": 3, "verticalDrop": true }
  ],
  "add": [
    { "kind": "ground", "id": "g_2", "name": "侧廊", "x": 20, "y": 4, "w": 6, "d": 4, "material": "concrete", "reachable": true },
    { "kind": "door", "id": "DOOR_2", "name": "东门", "orient": "NS", "x": 20, "y1": 5, "y2": 7, "dir": -1 },
    { "kind": "node", "id": "N2", "x": 18.0, "y": 6.0 },
    { "kind": "item", "id": "crate_1", "name": "掩体箱", "category": "prop", "shape": "box", "x": 12, "y": 8, "z": 0, "w": 1.6, "d": 1.2, "h": 1.2, "color": "tarp_olive" }
  ],
  "remove": ["old_entity_id"]
}
```

* `updates` 允许字段白名单：`name`, `x`, `y`, `z`, `w`, `d`, `h`, `yaw`, `color`, `material`, `reachable`, `variant`, `leftPost`, `rightPost`, `lowBase`, `pipeCount`, `supportPosts`, `endExtend`, `verticalDrop`, `foreground`, `lowCut`, `innerDisabled`, `floorId`, `worldState`。

### 4.3 AI 微型组件配方（`recipe`）

粘贴至 `组件库 -> ＋ AI微型配方导入`，以相对中心坐标 `(ox, oy, oz)`（`oz` 为底面抬高）拼装复合 3D 物件：

```json
{
  "name": "工业设备控制柜",
  "color": "steel_blue",
  "parts": [
    { "shape": "plinth", "ox": 0, "oy": 0, "oz": 0, "w": 1.2, "d": 0.7, "h": 0.25, "color": "concrete_curb" },
    { "shape": "box",    "ox": 0, "oy": 0, "oz": 0.25, "w": 1.0, "d": 0.55, "h": 1.45, "color": "steel_blue" },
    { "shape": "cyl_v",  "ox": 0.35, "oy": 0, "oz": 1.70, "w": 0.14, "d": 0.14, "h": 0.65, "color": "steel_dark" }
  ]
}
```

* `parts[].shape` 支持的 9 种基础积木：`box`、`cyl_h`、`cyl_v`、`truss`、`ramp`、`pillar`、`plinth`、`mesh_panel`、`fog_curtain`。

### 4.4 画风卡带（`theme`）

通过 `贴图/画风 -> 导入画风 JSON` 加载；内置 3 套通用卡带：`matte_gouache`（哑光淡彩白盒）、`clean_whitebox`（极简建筑白模）、`blueprint_dark`（冷调工程蓝图）。

```json
{
  "id": "custom_theme",
  "name": "自定义画风名称",
  "paper2d": { "paperBg": "#ebe6da", "paperInnerBg": "#6d706d", "inkLine": "#4a4640", "frameBorder": "#7c7467", "axisTagBg": "#a68248", "axisTagText": "#fdfaf3" },
  "stage3d": { "paperBg": [0.945, 0.922, 0.875], "darkBg": [0.165, 0.185, 0.195], "sunDir": [-0.52, 0.82, 0.38], "lineColor": [0.24, 0.21, 0.18], "shadowColor": [0.18, 0.16, 0.14] },
  "materials": {
    "brick": { "label": "红砖砌体", "hex": "#9f6956", "op": "masonry", "rows": 14, "cols": 7, "mortar": 0.22, "wear": 0.30, "hiRes": true }
  }
}
```

* 支持的 8 种通用程序画笔算子 `op`：`slab_grid`、`masonry`、`ribbed`、`plaster_damp`、`speckle`、`weathered_metal`、`organic_dab`、`flat_wash`。

### 4.5 皮肤包（`skin_pack`）— 缺口登记

说明书要求导出独立 `skin_pack.json` 跨场景复用，**但未给出 `skin_pack` 字段级 Schema**。本节不发明字段，也不把 HTML 实际导出的键登记成正式字段表。

已知问题（未修复，本轮不改 HTML）：皮肤包导入时，去纸底容差写成 `Number(...) || 38`；导出时若容差为 0，读回来会变成 38。

### 4.6 AI 交接包 — 缺口登记

说明书规定主创「一键导出交接包给 AI」，未给出交接包外壳 JSON Schema。本节不发明字段，也不把 HTML 实际导出的键登记成正式字段表。AI 审校时以主创实际贴来的 JSON 为准。

已知问题（未修复，本轮不改 HTML）：

- AI 交接包按钮写「完整布局」，但其 `scene` 只含 `floors`、`grounds`、`doors`、`items`、`nodes`、`groups`、`customPresets`，缺少 `importedObjs`、`activeFloorId`、`soloFloorId`、`boundary`。`room_meta`、`canvas_bounds`、`frame_notes`、`camera_bookmarks` 在交接包外层。若把交接包当工程存档读回，外部 `.obj` 组件 `importedObjs` 会变成空，当前楼层会回到第一层，边界会回到默认。
- 通用底座没有房间信息时，交接包 `room_meta` 默认写成 `room_id` `01`、`room_name`「01 空白场景」。

---

## 5. 内置构件形态与 27 项标准材质键

### 5.1 内置 `shape` 字典
* **建筑类**：`building_box`（支持 `foreground: true` + `lowCut` 深色剖切封顶）、`gable_factory`（双坡天窗建筑）、`brick_wall`（分段砖垛围墙）。
* **围栏/门类**：`fence`（`variant`: `brick_iron` | `angle_mesh` | `concrete_bar` | `scrap_pile`；布尔 `leftPost`, `rightPost`, `lowBase`）、`main_gate`（双墩铁栅门）。
* **通用关卡构件**：`pipe_bridge`（`pipeCount` 1–4、`supportPosts`、`endExtend` 0–3.0m、`verticalDrop`）、`bike_shed`、`tarp_machine`、`roller_stack`、`steel_stack`、`slogan_board`、`gallery_board`、`flowerbed`、`signpost`、`attendance_board`、`brick_pillar`、`street_lamp`（弯臂朝向按 `yaw`）、`poplar_tree`（多簇有机树冠）。
* **备选/异常态**：`rust_band`、`rust_stain`、`fog_volume`、`fog_wall`。
* **基础积木与扩展**：`box`、`cyl_h`、`cyl_v`、`truss`、`ramp`、`pillar`、`plinth`、`mesh_panel`、`fog_curtain`、`recipe`、`obj`。

### 5.2 27 项标准材质键（严禁输出未定义键）
`concrete`, `concrete_unreach`, `asphalt`, `dirt`, `gravel`, `brick`, `brick_dark`, `roof_slate`, `plaster_wall`, `plaster_dark`, `cut_cap`, `door_green`, `steel_rust`, `steel_dark`, `steel_blue`, `tarp_olive`, `wood_aged`, `slogan_red`, `glass_dark`, `foliage_poplar`, `trunk_bark`, `rust_water`, `fog_inner`, `fog_wall`, `lamp_glow`, `soil_bed`, `concrete_curb`。