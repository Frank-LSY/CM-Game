# 《杏林春晓》路线 A：UE5 3A 写实垂直切片立项计划（Vertical Slice Spec v1.0）

> 架构决策日期：2026-12-29  
> 核心原则：**完整保留《杏林春晓》v1.1.0 经验证的玩法与中医世界观总纲，彻底告别 WebGL 纯代码低多边形拼装，以 Unreal Engine 5 (UE 5.8/5.9) 为正式载体，先打通一个 `30m × 30m` 的电影级写实垂直切片。**

---

## 1. 垂直切片目标与范围（绝不贪大，先做透“第一诊”）

直接取材自 [xinglin_chunxiao_master_design_v1.1.0.md](../design/xinglin_chunxiao_master_design_v1.1.0.md) 第 2 节「开局状态 · 第一阶段乡野草庐」：

- **切片空间范围**：
  1. **核心室内外庭院（`30m × 30m`）**：照水村 · **杏花坞 · 杏林草堂**（含诊堂室内、门前青石板小院、檐下晒药架、木门与篱笆）；
  2. **微型采药坡道（紧邻院外延伸 `40m`）**：**杏雨坡**山脚入口小径（湿润青石阶、溪边薄荷丛、晨雾竹林与杏树）。
- **切片完整可玩与实机演出闭环（对应主线第 1 项「鹤生首诊」）**：
  1. **接诊辨方**：首位来客**鹤生**到访杏林草堂，年轻郎中**沈青**于诊桌前为其切脉问诊，辨出缺药**薄荷**（柜中已有甘草）；
  2. **出院采药**：沈青背上**采药竹背篓**（Socket 挂载），穿过晨雾小径走到杏雨坡采集新鲜薄荷；
  3. **归馆炮制与煎药**：归馆卸下背篓 → 在老榆木**百子药柜**取甘草 → 在**石质惠夷槽**推研药材 → 在炭炉**粗陶砂锅**文火煎药；
  4. **结案与实机运镜**：交付汤药、触发 3 个 **UE5 Sequencer** 电影级微距/中景特写镜头（把脉手部特写、石质惠夷槽推研、砂锅起烟与冷暖光影定格）。

---

## 2. 资产分流清单（MVP 极简闭环，不重复造轮子）

### 2.1 角色资产（先做 2 人）
| 角色 | 剧情定位 | 推荐 3A 写实管线 | 基准设定状态 |
| :--- | :--- | :--- | :--- |
| **沈青（主角）** | 23 岁左右明代江南年轻郎中，接手师父草堂 | 三视图定妆 → **UE5 MetaHuman** 捏脸/骨骼 + **Marvelous Designer** 明代交领右衽分层旧麻布打版 + UE5 布料仿真 | ✅ 已定妆归档 [ref_char_shenqing_apose_turnaround.jpg](../art-bible/references/ref_char_shenqing_apose_turnaround.jpg) |
| **师父 / 林翁**（兼长者 NPC 基准） | 60 岁清瘦山村老医者 | 同上（次要 NPC 可用前/后正交视图走 Tripo/Meshy + 绑骨） | ✅ 已归档 [ref_char_ming_herbalist_turnaround.jpg](../art-bible/references/ref_char_ming_herbalist_turnaround.jpg) |
| **鹤生（首位来客）** | 照水村乡邻患者 | UE5 MetaHuman 乡民预设微调 + 朴素麻布平民衣 | 切片第 3 阶段补齐 |

### 2.2 核心中医道具（仅 6 件，全部走 Image-to-3D → Blender 清洗 → UE5）
| 序号 | 资产名（UE 命名建议） | 交互与材质要点 | 当前状态 |
| :--- | :--- | :--- | :--- |
| 1 | `SM_Prop_Baizigui_01`（百子药柜） | 老榆木哑光包浆 + 氧化铜拉环；小药签后期叠真实毛笔书法贴图 | ✅ 三视图基准已归档 |
| 2 | `SM_Prop_HuiyiCao_Trough` & `Wheel`（石质惠夷槽） | **100% 非金属粗凿老青石（呼应忌铁器）**，槽与轮已做拆件分模，木轴居中设 Pivot 供滚动动画 | ✅ 装配+拆件基准已归档 |
| 3 | `SM_Prop_DecoctionPot_Brazier`（炭炉与煎药砂锅） | 底部烟熏焦黑粗陶砂锅 + 暗红发光炭火点光源 + Niagara 极克制微烟 | 待出三视图 |
| 4 | `SM_Prop_PulseDesk_Set`（诊桌、脉枕、宣纸脉案） | 老木诊桌 + 粗麻/素绢脉枕 + 砚台毛笔 | 待出三视图 |
| 5 | `SM_Prop_Dengzi_Scale`（中式戥子小杆秤） | 象牙/老骨秤杆 + 氧化小铜盘 + 丝绳秤砣（**严禁西洋双盘天平**） | 待出三视图 |
| 6 | `SK_Gear_HerbBasket` & `SM_Gear_HerbHoe`（可拆卸采药背篓与小药锄） | **独立建模，通过骨骼 Socket 挂载到沈青背部与腰间** | 待出三视图 |

### 2.3 建筑与自然环境（零自建浪费，重度复用扫描库）
- **杏林草堂模块化套件**：拆分为标准 3m 风化粉墙段、糊宣纸花格窗、老木双开门、青灰旧瓦悬山顶直段/转角、榫卯木柱与石柱础（在 Blender/UE5 中按真实公制 `1m = 100cm` 模块拼接）。
- **自然生态与地表（100% 走 Fab / Quixel Megascans + UE5 PCG）**：湿润青石板、墙角青苔 Decal、泥土山径、江南竹林/老杏树、山谷岩石与薄荷草药簇。
- **光照与大气（UE5 Lumen + Exponential Height Fog）**：清晨冷灰青山雾天光（6500K–7500K）vs 室内炭炉/油灯柔和暖橙点光源（2400K–2800K）+ 体积尘埃 + ACES Filmic 调色。

---

## 3. 核心写实动作管线（攻克“动作真实感”的 6 套 MVP 动作）

全部放弃纯手 K 与代码插值，统一走 **「手机实拍动作参考 → AI 视频动捕（Move.ai / Rokoko Vision 3.0 / QuickMagic）→ Cascadeur AutoPhysics 物理重心精修 → UE5 Retargeting + Control Rig / Foot IK / MetaHuman Animator」**：

1. **基础移动与呼吸待机**：沈青慢走、微停、转身（UE5 **Motion Matching** + **Root Motion** 杜绝滑步 + **Foot IK** 贴合山坡石阶）。
2. **采药动作**：杏雨坡下蹲（重心下沉）→ 轻捏/小锄采下薄荷 → 反手放入背后竹篓 → 起身抖土。
3. **背篓摘戴过渡**：伸手取下/背上背篓（配合动画 Notify 切换背部 Socket 挂载状态）。
4. **诊桌切脉**：坐定 → 眼神落向手腕 → 抬腕轻沉 → 三指贴实脉枕上方患者手腕（**Hand IK 精准锁定接触点**）→ 凝神微停顿与胸腔呼吸起伏 + **MetaHuman Animator** 面部微表情。
5. **石质惠夷槽推研**：4 拍重心转移循环（预备蓄力 → 肩背压重推进 → 槽端极限微停顿与药尘微粒 → 换气回拉），双手 Hand IK 锚定木轴，石轮沿槽底 Spline 按弧长严格同步滚动防打滑。
6. **炭炉煎药**：轻扇炉火 / 拎砂锅倒药汤（叠加衣袖布料物理次级摆动）。

---

## 4. 本地开发机与云端仓库分工

| 端 | 职责 | 关键工具 / MCP |
| :--- | :--- | :--- |
| **本云端环境（Antigravity + GitHub `CM-Game`）** | 总策划、美术圣经维护、6 段式 Prompt 工厂、概念/三视图初稿与视觉 QA、UE5/Blender Python 批处理脚本、动作拆解脚本与自定义 Skills 沉淀 | `tcm-art-bible`、`concept-to-3d-prompt`、GitHub CLI |
| **你的本地独显 PC** | 运行 UE5（5.8/5.9）、Blender、Cascadeur、MetaHuman / Marvelous Designer；接入本地 3D MCP 执行资产清洗、自动入库与关卡搭建 | `Blender MCP`、`Unreal Engine MCP`、`Tripo / Meshy / Rodin MCP` |

---

## 5. 分阶段推进里程碑（一步一步来）

- **Phase 0（当前）**：完成主角**沈青**三视图定妆，补齐剩余 4 件切片道具三视图，学完「第 2 课（下）写实动作落地管线」并沉淀第 3 个 Skill `tcm-motion-choreographer`。
- **Phase 1（单资产 PBR 过关）**：用 Image-to-3D + Blender 跑通百子药柜、石质惠夷槽等 6 件道具的真实尺度、去光照与 PBR 材质入库 UE5。
- **Phase 2（杏林草堂光影过关）**：在 UE5 用模块化古建 + Megascans + Lumen 搭出 `30m × 30m` 杏林草堂与杏雨坡，调出电影截图级冷暖光影。
- **Phase 3（沈青与 6 套写实动作落地）**：MetaHuman 建沈青 + 手机动捕/Cascadeur 跑通 6 套中医核心动作 + Sequencer 输出第一支 30 秒 3A 写实切片实机视频！
