# 中医古风开放世界：游戏美术系统学习路线与 AI / MCP / Skills 工具链蓝图

> [!IMPORTANT]
> **核心心态转换**：作为非美术出身的独立开发者/策划，你的目标**不是**花 3 年去苦练 ZBrush 手工雕刻或逐帧手 K 动画，而是进化成 **「AI 时代的技术美术导演（Art Director）」**——具备**精准的审美判断力、专业术语表达力（Prompt 精度）、以及工业化的分流管线意识**。

---

## 一、为什么外行写 Prompt 出来的 3D 总显得“假、塑料、不美观”？

在开始学习之前，先定位导致作品“一眼假 / 廉价网游感”的 **6 个核心病根**：

| 常见症状 | 背后真实原因 | 正确解法 |
| :--- | :--- | :--- |
| **整体塑料感、像玩具** | **PBR 材质失真 + 贴图自带假光（Baked Lighting）**：AI 常把阴影和高光画死在颜色贴图里，且全模型粗糙度（Roughness）一致，导致老木头、粗麻布、青砖反光全一样。 | 强制生成**无阴影平光固有色（Flat-lit Albedo / Delighting）**，并配齐 `Roughness` / `Normal` / `AO` 贴图。 |
| **角色像蜡像、进恐怖谷、衣袖穿模** | **管线走错**：试图用 Text-to-3D 直接生成写实古风主角。raw AI 模型没有表情骨骼、皮肤缺乏次表面散射（SSS）、关节拓扑无法正常弯折、长袍粘在腿上。 | 写实人类走 **MetaHuman / Character Creator 4**，古风宽袍走 **布料裁剪与物理仿真**，**不要**用文生 3D 硬怼主角。 |
| **建筑诡异、古今混搭、比例打架** | **缺少历史锚点与物理尺度**：只写“古风药铺”，AI 会混入日式唐风、清宫剧、仙侠霓虹光；门高、柜高、人高不遵循真实公制尺度（`1m = 100cm`）。 | 锁定**具体朝代与地域**（如北宋江南/明代徽派），用真实建筑结构词描述，并采用**模块化资产拼装**而非整栋生成。 |
| **画面太“干净”，像廉价样板房** | **缺乏环境叙事与做旧（Weathering）**：没有墙根青苔、青石板湿渍、药柜拉手包浆、台阶磨损与物体落地接触阴影（Ambient Occlusion）。 | 在 Prompt 和材质层加入**使用痕迹、边缘磨损、潮湿渐变、环境咬合细节**。 |
| **模型还行，但放进场景立刻变丑** | **“三分模型，七分灯光与大气”**：默认白光平打、色温单一、空气全透明没有远近层次，再高精的模型也会像十年前页游。 | 学习**三点布光、冷暖色温对比、体积雾（空气透视）、电影级调色（ACES）**。 |
| **角色动作僵硬、像木偶或滑步** | **缺少物理惯性与重心转移**：没有预备动作、缓冲余韵、衣袂次级摆动，或位移与脚步速度不匹配。 | 用**手机视频 AI 动捕 + Cascadeur 物理修正（AutoPhysics）+ Root Motion**，而不是硬写动画代码或生搬硬套僵硬素材。 |

---

## 二、非美术出身的 6 大系统学习模块（专攻提升 Prompt 成功率）

按以下顺序学习，每学完一个模块，你的 Prompt 精确度和“挑刺能力”都会跃升一个台阶。

### 模块 1：美术风格定位与“美术圣经（Art Bible）”
**学什么：**
- **写实度光谱**：照片级写实（参考《黑神话：悟空》《燕云十六声》）vs 风格化电影写实（参考《对马岛之魂》）vs 国风青绿水墨写实。写实度必须全项目统一，否则写实草地配二次元人脸会极度违和。
- **朝代与地域锚定（中医古风防翻车关键）**：
  - **宋代江南风（最推荐入门且高级）**：雅致、低饱和度、清素木构、粉墙黛瓦、竹林烟雨、文人药庐（参考《清明上河图》《千里江山图》）。模型纹样克制，最不容易出“廉价网游感”。
  - **明代徽派/市井风（最贴合《本草纲目》）**：马头墙、深色老榆木百子药柜、石板老街、市井烟火气、青花药罐与黄铜药碾。
  - **唐代官式风**：体量雄浑、斗拱硕大、朱柱青瓦、长安药市（建筑复杂度更高，适合作为远期主城）。
- **配色法则（60-30-10）**：60% 低饱和主调（青灰、烟墨、枯木褐），30% 次调（竹青、月白、米麻），10% 点缀提神色（朱砂印、炉火暖橙、晒干红枣/枸杞/灯笼暖光）。**远离高饱和荧光色与影楼大红大紫**。
- **剪影与大中小节奏（Shape Hierarchy）**：好的建筑与角色设计，拉成纯黑剪影也能一眼认出是谁；物体表面永远遵循“大块面留白 + 中等结构 + 局部精细雕饰”，不能满屏堆满碎细节。

**产出物**：一页纸的《CM-Game 美术圣经》+ 一块参考图板（用 **PureRef** 整理 50~100 张故宫/徽州古村/宋画/真实中药房/电影剧照参考）。

---

### 模块 2：3D 资产基础与 PBR 材质学（告别塑料感的核心）
**学什么：**
- **核心 3D 概念**：
  - **网格与拓扑（Mesh & Topology）**：四边面（Quads，适合变形的人物/布料）vs 三角面（Tris，引擎最终渲染格式）；**LOD（多细节层次）**控制开放世界帧率。
  - **UV 展开与像素密度（Texel Density）**：决定贴图清不清晰，避免门板高清而旁边桌子模糊。
- **PBR（基于物理的渲染）四大贴图**（必须理解）：
  - `Albedo / Base Color`（固有色）：物体纯粹的颜色，**绝不能含光影和黑阴影**。
  - `Roughness`（粗糙度，`0`=镜面，`1`=完全哑光）：写实感的灵魂！旧木头不是均匀反光，而是**被手磨亮的边缘粗糙度低（0.35），缝隙积灰处粗糙度高（0.85）**。
  - `Metallic`（金属度）：物理上非 0 即 1——黄铜药碾、银针、铜锁是金属（1），木头、泥土、布料、陶瓷都是非金属（0）。
  - `Normal / Bump / AO`（法线与环境光遮蔽）：用极低性能消耗“骗”出砖缝、木纹、麻布编织纹理和缝隙暗影。
- **进阶写实材质**：
  - **SSS（次表面散射）**：阳光穿透耳朵、手指、玉佩、白瓷药碗、鲜嫩草药叶片时的柔和透光感。
  - **各向异性（Anisotropy）**：丝绸衣襟与头发丝上的丝状高光。

**中医古风高频材质 Prompt 词典（中英对照）：**

| 中文材质 | 高命中率英文 Prompt 描述 | 关键粗糙度/做旧特征 |
| :--- | :--- | :--- |
| 老药柜包浆榆木 | `aged elm wood with natural patina, warm dark brown, subtle wood grain, worn brass drawer pulls` | 边角微亮包浆，缝隙哑光积灰 |
| 粗糙天然麻布/棉布 | `coarse unbleached linen fabric, visible woven threads, matte finish, natural creases` | 高粗糙度、绝无反光、微起毛 |
| 湿润青石板与青苔 | `weathered bluestone flagstones, damp surface sheen, moss growing in crevices` | 干湿粗糙度对比极大（最出质感） |
| 徽派粉墙黛瓦 | `aged whitewashed lime plaster wall with subtle water stains and peeling edge, dark grey clay roof tiles` | 墙面水渍渐变、瓦片自然色差 |
| 古旧黄铜药碾/铜炉 | `tarnished antique bronze, oxidized dark verdigris in recesses, softly polished edges` | 金属度高、凹处氧化发暗、凸处微亮 |
| 粗陶煎药砂锅 | `unglazed dark earthenware clay pot, soot-blackened bottom from charcoal fire, porous rough texture` | 底部烟熏黑焦、表面颗粒感 |
| 晒干中草药 | `dried traditional Chinese medicinal herbs, wrinkled roots, desiccated leaves, earthy muted tones` | 干枯褶皱、低饱和土黄/褐绿 |

---

### 模块 3：中式古建语法、开放世界布局与环境叙事
**学什么：**
- **中式古建核心词汇（写对名字，AI 才不乱建）**：
  - 屋顶：`Xieshan roof`（歇山顶，优雅大气）、`Xuanshan roof`（悬山顶，民居药庐常见）、`Yingshan roof`（硬山顶，配马头墙 `horse-head gable wall / Matouqiang`）、`upturned eaves`（飞檐翘角）、`grey cylindrical clay tiles`（青灰筒瓦/板瓦）。
  - 木构：`Dougong bracket sets`（斗拱）、`mortise and tenon timber frame`（榫卯木构）、`carved wooden lattice window`（木雕花格窗，糊宣纸 `translucent mulberry paper`）。
- **模块化思维（Modular Environment Kit）**：
  - 开放世界不是“生成一整座镇子”，而是拆成标准尺寸组件：**3m 墙段、门洞墙、窗墙、立柱、屋檐直线段/转角段、石阶、围栏**，像乐高一样在引擎里拼装，再通过材质混合（Vertex Painting / Decals）打破重复感。
- **环境叙事（Environmental Storytelling）**：
  - 一间有“活人味”的中医馆，靠道具组合讲故事：门外竹匾晾晒当归/艾草、檐下悬葫芦招牌、案头宣纸脉案与砚台、墙面百子药柜贴毛笔药签、角落炭火小炉煎药冒微烟、墙角陶缸与药渣。
- **开放世界构图三层次**：远景（水墨剪影山峦 + 体积云雾）→ 中景（梯田药圃、曲折溪桥、村落炊烟）→ 近景（可采集草药、青苔岩石、落叶泥路）。

---

### 模块 4：写实人物、东亚人设与汉服/古风服饰层级
**学什么：**
- **破除“网红锥子脸 / 塑料美颜感”**：真实写实角色靠**自然骨相 + 合理的不完美**——真实的东亚颧骨与眼窝、肤色冷暖变化（鼻尖/耳垂略暖红，眼下略青灰）、皮肤微纹理（毛孔、细纹、老年斑、采药人手背的青筋与厚茧）。
- **古风服饰穿戴层级（Layering）**：AI 生成丑衣服的常见原因是把衣服糊成一整块。Prompt 中明确分层结构：
  1. **内层**：素色交领右衽中衣（`cross-collar right-lapel inner robe`）
  2. **中层**：青灰/枯茶色长衫或道袍（`loose-fitting Song/Ming dynasty scholar-physician robe`）
  3. **外层/配饰**：半臂/比甲/披肩、布腰带（`cloth sash`）、实用中医随身物（**竹编采药背篓、药葫芦、针灸布卷、药锄、粗布香囊**）
  4. **足部**：绑腿布鞋/草鞋（沾泥土灰尘）。
- **发髻与毛发**：木簪束发、白发夹杂黑丝、自然散落的鬓边碎发（`wispy stray hairs`）。
- **生成 3D 专用姿态铁律**：凡是准备拿去转 3D 或绑骨的人物三视图，必须指定 **`A-pose`（双臂自然下垂呈约 45°）、双脚微开、正面/侧面/背面正交视图、中性平光、无背景、衣服下摆不过度粘连**。

---

### 模块 5：灯光、大气与电影级摄影（写实视频与引擎画面核心）
**学什么：**
- **经典布光公式**：
  - **三点布光**：主光（Key Light，定方向与明暗主调）+ 辅光（Fill Light，天光/漫反射补暗部细节，不死黑）+ 轮廓光（Rim Light，逆光勾勒人物发丝、肩线与衣袂，把人和背景剥离出来）。
  - **冷暖对比**：室外清晨冷青色山雾（6500K~8000K）vs 室内药堂暖黄色油灯/煎药炉火（2200K~3000K），瞬间拉满电影氛围。
  - **体积光与空气透视**：利用晨雾、林间丁达尔光线（`volumetric god rays filtering through bamboo forest`）、药炉袅袅轻烟增加空间纵深感。
- **电影摄影机术语（AI 视频 Prompt & UE5 Sequencer 通用）**：
  - **焦段（Focal Length）**：`24mm wide-angle`（山谷/村落大景）、`35mm / 50mm`（自然叙事跟拍）、`85mm portrait lens, shallow depth of field, f/1.8`（把脉/施针/人物情绪特写）。
  - **运镜（Camera Movement）**：`slow dolly in`（缓推镜头，制造沉浸与悬念）、`tracking shot following from behind`（背后跟拍进药谷）、`gentle crane up`（缓升俯瞰全景）、`subtle handheld breathing`（极轻微手持呼吸感，增加纪实真实度，忌剧烈晃动）。
  - **胶片质感**：`shot on 35mm cinema lens, natural film grain, ACES Filmic color grading, soft highlight roll-off`（高光柔和过渡，避免数码过曝）。

---

### 模块 6：真实动作、骨骼与中医特色表演设计
**学什么：**
- **写实动画的 5 条底层物理原则**（看懂这 5 条，你就能精准验收动捕和 AI 动画）：
  1. **重心与重量感（Weight & Center of Mass）**：人迈步、弯腰采药、背起药篓时，胯部（Pelvis）一定会先偏移找平衡。没有重心变化的动作一定像飘着的假人。
  2. **预备动作（Anticipation）**：拔草药前先下蹲蓄力、施针前先凝神稳腕、挥药锄前先向后引臂。
  3. **跟随与重叠（Follow-through & Overlapping）**：身体停下后，宽大衣袖、腰带、发带、背篓上的挂饰还要顺着惯性再晃半拍。
  4. **慢入慢出（Ease In / Ease Out）**：真实生物几乎没有匀速直线运动，起止都有加减速。
  5. **呼吸与微动（Idle Life）**：待机（Idle）绝不是静止木桩，必须有胸腔微起伏、视线轻扫、手指轻捻等微动作。
- **引擎动画工程必知术语**：
  - **Skeleton Retargeting（骨骼重定向）**：录一次动作，复用到不同高矮胖瘦的 NPC 身上。
  - **Root Motion（根骨骼运动）**：由动画本身驱动角色位移，彻底消除“脚底打滑”。
  - **Foot IK（足部反向动力学）**：角色走在山坡石阶上时，两只脚自动贴合不同高度的地面。
  - **Motion Matching（动作匹配，UE5 内置强项）**：开放世界丝滑起步、急停、转身的核心方案。
- **中医专属动作设计**：把脉、捻针、悬灸、切片、碾药、采药、八段锦/导引术。这类动作**重心细腻、手部精度极高**，适合用“近景特写镜头 + 手部单独精细动画/实拍参考”来突出质感。

---

## 三、实战对比：外行 Prompt vs 美术导演级 Prompt

### 案例 1：中医道具三视图（用于 Image-to-3D 建模）
> ❌ **外行写法**：`一个中国古代中医用的中药柜，木头的，好看一点，3D模型`
> *问题：没有朝代、没有结构、自带透视和复杂场景灯光，转 3D 后背面崩坏、贴图带黑影。*

> ✅ **导演级写法（先出 2D 设定再转 3D）**：
> ```text
> Orthographic 3-view turnaround sheet (front view, side view, back view) of a traditional Ming-dynasty Chinese apothecary medicine cabinet (Baizigui), realistic game asset concept. Crafted from aged dark elm wood with subtle natural patina and edge wear, grid of 6x8 small wooden drawers with oxidized brass ring pulls and faded hand-brushed ink paper labels on each drawer, mortise-and-tenon joinery frame, slightly worn base plinth. Flat neutral studio lighting, completely shadowless diffuse illumination (no baked shadows, no dramatic lighting), isolated on solid neutral mid-grey background, realistic proportions, PBR material clarity, 4k detail.
> --avoid: perspective distortion, dramatic shadows, glowing magic effects, modern varnish, cartoon style, cluttered background
> ```

### 案例 2：写实古风采药医者（用于概念设定 / MetaHuman 参考）
> ❌ **外行写法**：`古风写实老中医，在山上采药，很帅，电影质感，8K`
> *问题：容易出成“仙侠白胡子神仙”或影楼古偶磨皮脸。*

> ✅ **导演级写法**：
> ```text
> Photorealistic cinematic character portrait of a 55-year-old Song-dynasty Chinese herbalist physician in misty mountain bamboo woods. Authentic weathered East Asian facial features, fine crow's feet, subtle sun-tanned skin pores, neat grey-streaked hair tied in a modest topknot with a plain wooden hairpin, sparse natural beard. Wearing layered muted-tone traditional attire: unbleached coarse linen inner robe, faded indigo-grey cross-collar scholar robe with worn sleeves, hemp cloth sash, carrying a hand-woven bamboo herb basket strapped over his shoulder filled with fresh green medicinal roots and dried mugwort, mud-dusted cloth shoes. Soft overcast morning diffused light with faint rim light from valley mist, 85mm cinema lens, shallow depth of field f/2.0, natural film grain, muted earthy color palette inspired by Song dynasty paintings and historical realism.
> --avoid: fantasy glowing aura, shiny silk cosplay, smooth airbrushed skin, heavy armor, saturated neon colors
> ```

### 案例 3：写实过场视频（用于 AI 视频动态分镜或 UE5 实机运镜）
> ✅ **导演级镜头脚本写法**：
> ```text
> [Shot] Medium close-up transitioning slowly into a tight close-up, 50mm anamorphic lens, subtle dolly-in movement.
> [Action] Inside a dimly lit traditional Ming-dynasty wooden apothecary at dusk, an elderly physician gently rests three fingers on a patient's wrist over a silk-wrapped pulse pillow (Maizhen). His hand settles with calm weight and micro-pause; in the soft-focus background, faint white steam rises steadily from a dark clay decoction pot over glowing charcoal embers.
> [Lighting & Mood] Warm flickering amber key light from an oil lamp on the wooden desk contrasting with cool deep blue twilight entering through a translucent mulberry-paper lattice window. Natural skin subsurface scattering, visible linen fabric weave, quiet contemplative pacing, realistic physics, 24fps cinematic film look.
> ```

---

## 四、2026 全链路工具、MCP 与 Skills 架构蓝图

### 1. 推荐工业化生产管线（核心原则：资产分流，各司其职）

```mermaid
flowchart LR
    A["1. 美术圣经 & Prompt 规范<br/>(Custom Skills)"] --> B["2. 2D 概念与正交三视图<br/>(Image Gen / ComfyUI)"]
    B --> C1["人物角色<br/>(UE5 MetaHuman / CC4<br/>+ Marvelous Designer)"]
    B --> C2["中医特色道具与建筑部件<br/>(Tripo / Meshy / Rodin<br/>/ Hunyuan3D Image-to-3D)"]
    A --> C3["开放世界地形与自然生态<br/>(Gaea 2 + Fab Megascans<br/>+ SpeedTree)"]
    C2 --> D["3. 拓扑/去光照/PBR/LOD 清理<br/>(Blender + Blender MCP<br/>+ Substance)"]
    C1 --> E["4. 动作与面部表演<br/>(手机视频 -> Move.ai/Rokoko<br/>-> Cascadeur 物理精修<br/>-> MetaHuman Animator)"]
    D --> F["5. 引擎组装、布光与实机视频<br/>(UE5 + Unreal MCP<br/>+ Lumen/PCG/Sequencer)"]
    C3 --> F
    E --> F
    B -. "概念动态预演 / 经脉意象片" .-> G["AI 视频生成<br/>(Kling / Veo / Wan<br/>首尾帧控制)"]
```

### 2. 核心软件与 AI 工具选型清单

| 环节 | 首选推荐（写实古风开放世界） | 备选 / 补充 | 为什么选它 |
| :--- | :--- | :--- | :--- |
| **游戏引擎** | **Unreal Engine 5 (UE 5.8/5.9)** | Unity 6 (HDRP) | UE5 对“高写实古风 + 开放世界 + 写实电影视频”几乎是小团队最优解：原生自带 **Lumen（动态全局光照）+ Nanite（超高细节几何）+ World Partition（大世界流式加载）+ PCG（程序化播撒竹林/药草/石块）+ Sequencer（电影级渲染出片）**。 |
| **写实人物** | **UE5 MetaHuman** | Character Creator 4 (CC4) | 内置真实扫描级皮肤毛孔、SSS、牙齿眼睛、完整面部+身体骨骼；还支持用 `Mesh to MetaHuman` 把你定制的人头转成完整可动画数字人。 |
| **古风服装** | **Marvelous Designer / CLO 3D** | Fab / 商城现成古风模块化服饰改材质 | 真实服装打版与布料垂坠褶皱模拟，做汉服、道袍、长衫的唯一写实正解，导出后直接接 UE5 布料物理模拟。 |
| **AI 3D 资产（图生 3D）** | **Tripo (H3.x)** + **Meshy (7.x)** + **Hyper3D Rodin (Gen-2.5)** | **腾讯混元 3D (Hunyuan3D)** / **TRELLIS.2**（开源本地） | **分工用法**：普通中医道具（药罐、竹匾、书卷）用 **Tripo**（性价比高、支持部件分割与多视图）；需要贴图重绘和快速标准骨骼绑定用 **Meshy**（直接支持 UE5 Mannequin/Mixamo）；核心英雄道具（针灸铜人、精密雕花香炉、主药柜）用 **Rodin Gen-2.5**；对中式传统器物语义理解极好且想本地部署看 **Hunyuan3D**。 |
| **地形/植被/自然扫描** | **Fab (原 Quixel Megascans)** + **Gaea 2** | SpeedTree（定制古松/竹林/药树） | 绝不要手建或 AI 生成普通石头、崖壁、泥地、枯枝——直接用真实照片扫描的 Megascans 资产，瞬间把场景拉到 3A 基准线。 |
| **3D 清理与材质加工** | **Blender** + **Substance 3D Painter / Sampler** | ArmorPaint / Material Maker（免费替代） | Blender 负责修模型尺度、去重面、改轴心点（Pivot）、导出标准 FBX/GLB；Substance 负责把实拍布料/木头照片一键转 PBR 贴图与加做旧。 |
| **真实动作与动捕** | **手机拍摄 → Move.ai / Rokoko Vision 3.0 / QuickMagic → Cascadeur** | Mixamo（仅限初期白盒占位） | 自己拿手机拍一段“采药、捣药、把脉、慢走”，AI 视频动捕提取骨骼，再丢进 **Cascadeur** 开 **AutoPhysics** 自动补全真实重心与惯性，彻底解决飘浮和僵硬感；面部表情用手机配 **MetaHuman Animator**。 |
| **写实视频与过场** | **UE5 Sequencer + Movie Render Queue**（实机主线） | **Kling（可灵）/ Veo / Wan / Seedance**（预演/宣传/意象动画） | 实机角色对话、剧情演出一定要用引擎渲染（角色服装 100% 连贯）；AI 视频工具配合**首尾帧锁定（Image-to-Video）**，最适合做前期动态分镜和“经脉气血/药性入脏腑”这类超现实意象短片。 |

---

### 3. MCP Servers 该怎么配？（务必区分两类 MCP！）

很多开发者踩的第一个坑，是以为装了 `Blender MCP` 就能让 AI 靠写 Python 脚本凭空变出 3A 写实古风模型——**这是不可能的**。3D MCP 必须分成 **「引擎/软件操作类」** 和 **「资产生成类」** 组合调用：

| 类别 | MCP Server | 核心能力（让 AI 干什么） | 明确边界（不要让 AI 干什么） |
| :--- | :--- | :--- | :--- |
| **DCC 自动化操作** | **MCP for Blender** (`ahujasid/mcp-for-blender` 等) | 批量导入资产、统一公制尺度与朝向、重置轴心点、搭建 PBR 材质节点、自动生成 LOD 与碰撞体、切换相机截图给 AI 做视觉自检、一键从 Poly Haven/Sketchfab 拉基础素材。 | **不要**让它用 Python 几何原语（立方体/圆柱）硬拼复杂古风人脸或雕花建筑。 |
| **引擎场景操作** | **Unreal Engine MCP** (`chongdashu/unreal-mcp` / `ChiR24/Unreal_mcp` EngineWire / `IvanMurzak/Unreal-MCP`) | 在 UE5 编辑器中批量放置 Actor、按规则摆放药堂家具、调灯光/体积雾参数、自动绑定材质实例、生成数据表与基础蓝图框架。 | 复杂关卡手雕细节、美术最终精调光照仍需你在编辑器里配合微调。 |
| **引擎场景操作（备选）** | **Unity MCP** (`CoplayDev/unity-mcp` / 官方 Unity MCP) | 如果最终选用 Unity 6，功能定位同上。 | 同上。 |
| **3D 资产生成** | **Meshy MCP** (`meshy-dev/meshy-mcp-server`) / **Tripo MCP** (`tripo mcp`) / **Rodin MCP** | 把审定好的 2D 概念图直接通过 Agent 发起 Image-to-3D、自动重拓扑、纹理重绘、基础骨骼绑定，并自动下载回本地目录交由 Blender MCP 清洗。 | 每次生成后**必须经过质检**（去光、面数、接缝），不可无脑直导进大世界。 |
| **2D / 贴图流水线** | **ComfyUI MCP** | 自动化运行固定风格 LoRA + ControlNet 批量产出统一画风的三视图、自动做**贴图去光照（Delighting）**、从单张图派生 `Normal` / `Roughness` / `Height` 无缝贴图。 | 工作流需先在 ComfyUI 里调试定型，再交给 MCP 批量跑。 |

> [!NOTE]
> **关于当前云端环境 vs 本地电脑环境的分工**：
> - **当前这个云端对话环境（Antigravity VM）**：已连接你的 GitHub 仓库 `Frank-LSY/CM-Game`，内置了图像生成能力（可直接画美术情绪板、概念原画、三视图参考）和自定义 Skills 能力，**但云端无本地 GPU 桌面 GUI，当前仅挂载了浏览器 DevTools MCP 与 GitHub 插件**。它最适合做你的 **「策划总控 + 美术指导 + Prompt 工厂 + Skills 沉淀 + 自动化脚本/代码仓库」**。
> - **你的本地带独显电脑**：安装 UE5、Blender、Cascadeur 等软件，并在本地配置上述 Blender MCP / Unreal MCP / Meshy MCP 等，通过 GitHub 仓库与这里的规范文档和脚本协同运转。

---

### 4. 最值得为你立刻创建的 5 个专属 Skills

与其每次写 Prompt 都死记硬背几十条美术规范，不如把知识封装成项目专属 **Skills**，让 AI 每次干活自动遵守你的审美标准：

1. **`tcm-art-bible`（中医古风美术圣经 Skill）**
   - 固化你选定的朝代、地域、60-30-10 传统色板、材质风格禁区、中式古建形制规范。以后无论生成原画、道具还是剧情镜头，自动对齐画风，彻底解决“画风撕裂”。
2. **`concept-to-3d-prompt`（多视图概念与 3D 提示词工程师 Skill）**
   - 你只要说“做一个宋代切药铡刀”或“做一个晒干的当归草药束”，它自动补全历史结构细节、PBR 材质词、正交无阴影平光规范、负面避坑词，直接输出高成功率 Prompt。
3. **`cinematic-lighting-director`（光影氛围与写实视频分镜导演 Skill）**
   - 把一句模糊需求（如“主角清晨上山采药”）自动翻译成专业分镜脚本：焦段、光圈景深、三点布光色温、体积雾参数、运镜轨迹，既可用于 AI 视频模型，也可直接对照在 UE5 Sequencer 里布灯摆机位。
4. **`tcm-motion-choreographer`（中医动作拆解与动捕指导 Skill）**
   - 把“把脉、针灸、捣药、采药、八段锦”拆解成：**起势（预备）→ 核心发力 → 停顿呼吸 → 缓冲余韵** 的帧级动作指导，并给出你用手机自拍动捕素材时的机位、光线、服装避坑清单。
5. **`asset-qa-and-pipeline`（3D 资产质检与引擎入库规范 Skill）**
   - 定义命名规范（如 `SM_Prop_Baizigui_01`）、面数预算表、公制尺度校验、去光照检查项，并能自动生成 Blender/UE5 Python 批量质检与预处理脚本。

---

## 五、4 周「最小惊艳垂直切片」边学边做路线（拒绝一上来就做大地图）

开放世界最大的陷阱是第一天就建 `10km × 10km` 空地图。**用 4 周打通一个 `30m × 30m` 的极限写实小角落**——比如：**「晨雾中的江南山村小药堂门口 + 一位采药归来的老医者 + 15~30 秒电影级实机演示」**：

- **第 1 周｜审美定调 + Prompt 脱敏（只碰 2D，不碰 3D）**
  - 确定朝代与写实等级，整理 PureRef 参考图板，写完《美术圣经》。
  - 练习写出 5 张**风格完全统一**的高质量 2D 概念图（1 张场景氛围图 + 1 张医者人设 + 3 张正交无阴影道具三视图），并在这里沉淀成你的第一个 Skill。
- **第 2 周｜跑通单资产 PBR 工业管线**
  - 把 3 个中医道具（如百子药柜、黄铜药碾、晒药竹匾）用 Image-to-3D 生成，导入 Blender 检查尺度、去光照、调 Roughness/Metallic/Normal，直到放在中性灰棚里打光“看不出是塑料”。
- **第 3 周｜小场景组装 + 灯光大气魔术**
  - 在 UE5 里用 Megascans（青石板、苔藓、竹林、老木墙）+ 你做的 3 个中医道具搭出一个 `30m × 30m` 的药庐庭院。
  - 重点练灯光：调出“清晨冷青雾气 + 药屋窗内暖黄炉火 + 林间丁达尔光”，学会看参考照片调色。
- **第 4 周｜写实人物 + 中医专属动作 + 电影镜头出片**
  - 用 MetaHuman 捏一位东亚老医者，套上古风服饰。
  - 用手机拍一段自己演的“放下背篓、整理草药、缓步进屋”视频 → AI 动捕 → Cascadeur 物理精修 → 导入引擎。
  - 用 Sequencer 架 3 个镜头（24mm 远景进村 → 50mm 跟拍背影 → 85mm 手部把脉/拣药特写），渲染出你的第一支写实切片视频！

> [!TIP]
> 跑通这 4 周后，你不仅真正懂了建模、材质、光影、动作和镜头的底层逻辑，更拥有了一套**可无限复用到整个开放世界的自动化生产流水线**。
