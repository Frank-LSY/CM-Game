# CM-Game（中医古风写实开放世界项目）

以**明代乡村与江南风物**为历史锚点、融合**传统中医文化（采药、炮制、望闻问切、针灸、方剂）**的写实古风开放世界游戏项目仓库。

## 仓库目录结构

```text
CM-Game/
├── AGENTS.md                                  # AI 协作总规则（自动约束画风与工作流）
├── docs/
│   ├── art-bible/
│   │   ├── CM_Game_Art_Bible.md               # 美术圣经 v1.0（朝代、色板、PBR、人物、布光规范）
│   │   └── references/                        # 已验证的高分视觉基准图（道具/角色/场景）
│   └── guides/
│       └── tcm_openworld_art_and_toolchain_guide.md  # 游戏美术系统学习路线与 AI/MCP/Skills 工具链蓝图
└── .agents/
    └── skills/
        ├── tcm-art-bible/                     # 自定义 Skill：中医古风美术圣经与质检规范
        └── concept-to-3d-prompt/              # 自定义 Skill：6 段式 2D/3D/场景 Prompt 工程师
```

## 已沉淀的 AI Skills

1. **`tcm-art-bible`**：在生成概念原画、3D 资产、角色设定、场景布光或做美术/历史考据验收前激活，确保全项目严格遵守明代清冷写实美学、低饱和传统色板与 PBR 材质真实感。
2. **`concept-to-3d-prompt`**：把一句话中文需求自动扩写为可直接投喂的 6 段式英文/双语生产级 Prompt（区分 **Image-to-3D 正交平光三视图** 与 **引擎/视频冷暖布光镜头**），并附带资产自检清单。

## 推荐工业化生产管线

`Art Bible & Prompt Skills` → `2D 概念图 / 正交无阴影三视图` → `资产分流（人物: MetaHuman/CC4 + Marvelous Designer；中医道具: Tripo/Meshy/Rodin/Hunyuan3D；自然环境: Fab Megascans + Gaea）` → `Blender 清洗（尺度/去光照/PBR/LOD）+ AI 动捕 & Cascadeur 物理精修` → `UE5 组装布光与 Sequencer 实机过场`
