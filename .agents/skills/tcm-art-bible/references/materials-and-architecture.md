# CM-Game PBR Materials, Architecture & Costume Vocabulary Reference

Use these exact bilingual descriptors to maximize realism and prompt fidelity.

## 1. PBR Material & Weathering Dictionary

| Material (中文) | Prompt-Ready English Descriptor | Roughness & Weathering Rules |
| :--- | :--- | :--- |
| 老榆木药柜/家具 | `aged dark elm wood with natural matte patina, subtle wood grain, edge wear around handles` | Matte-to-satin (`0.55-0.85`), slight hand-worn sheen on edges only; dusty recessed corners; NO modern gloss varnish. |
| 粗糙天然麻布 | `coarse unbleached linen / worn hemp fabric, visible woven threads, matte finish, subtle frayed hem, natural cloth creases` | Very high roughness (`0.85-0.98`), zero specular reflection, subtle mending patches & mountain dust near hem. |
| 氧化老黄铜（拉环/铜锁/戥子秤盘） | `tarnished antique brass / oxidized bronze, dark verdigris in recesses, softly rubbed dull-gold edges` | `Metallic = 1.0`; dark oxidation in crevices, softly burnished contact edges, never chrome-like. |
| 手工粗凿老青石/麻石（石质惠夷槽/石臼） | `heavy hand-chiseled weathered grey bluestone / granite, 100% non-metallic natural stone, thick carved walls, fine chisel marks and mineral pores, faint pale dried herbal dust in crevices, smoothly abraded lighter grey satin-matte grinding track inside groove` | `Metallic = 0.0` strictly; high roughness (`0.85-0.95`) on chiseled outer walls vs smoother abraded matte sheen inside grinding track; thick stone-appropriate solid pedestal base (NO thin metal legs). |
| 粗陶煎药砂锅 | `unglazed dark earthenware clay decoction pot, porous rough texture, soot-blackened bottom from charcoal fire` | High roughness clay body with matte charcoal soot gradient at base. |
| 湿润青石板与青苔 | `weathered bluestone flagstones, damp surface variation, moss and packed dirt in crevices` | Strong dry-vs-damp roughness contrast (`0.85` dry vs `0.25` damp patches). |
| 徽派风化粉墙 | `aged whitewashed lime plaster wall, subtle damp water stains at base, faint peeling plaster revealing grey brick` | Ultra-matte grainy plaster; mandatory ground-contact grime & dampness near floor. |
| 晒干中草药 | `dried traditional Chinese medicinal herbs, wrinkled roots, desiccated mugwort bundles, earthy desaturated tones` | Dry papery roughness, dusty muted ochre/olive/bark hues. |
| 东亚写实肤质与毛发 | `authentic weathered East Asian facial anatomy, natural bone structure, fine age wrinkles, subtle skin pores, matte natural skin with subtle subsurface scattering, grey-streaked hair with wispy stray strands` | Avoid smooth plastic skin; preserve sun-tanning, crow's feet, weathered hands for herbalists. |

## 2. Ming-Dynasty Rural & Jiangnan Architecture Grammar

- **Roofs**: `Xuanshan roof` (悬山顶), `Yingshan roof` (硬山顶) with Huizhou
  `horse-head gable wall (Matouqiang / 马头墙)`, `Xieshan roof` (歇山顶 for key
  halls), `weathered dark grey clay cylindrical/flat tiles` (青灰旧瓦).
- **Timber Framing**: `mortise-and-tenon timber joinery` (榫卯木构), exposed
  dark timber columns on stone plinth bases (`stone column base / 柱础` to
  prevent moisture rot), `carved wooden lattice window covered with translucent
  mulberry paper` (糊宣纸雕花花格窗).
- **Modular Breakdown**: Never prompt or generate an entire village as one mesh.
  Decompose into 3m wall bays, lattice windows, timber doors, roof eaves/corners,
  stone steps, and interior props.

## 3. Authentic Ming-Era Apothecary Props (环境叙事道具库)

- **Furniture**: `Baizigui` (百子药柜), worn timber counter, wooden medicine
  step-ladder, pulse-diagnosis desk.
- **TCM Tools**: Thick-walled carved grey bluestone boat-shaped herb grinder
  (`石质惠夷槽 / 石药碾`, default non-metallic stone trough & stone wheel with aged
  hardwood axle honoring TCM `忌铁器` herb-processing rules; separate trough &
  wheel for interactive rolling animation), carved stone mortar & pestle (`石臼`),
  cast-iron herb slicing knife (`药铡刀`), **traditional Chinese handheld
  steelyard scale (`戥子 / Dengzi`)**, clay decoction pot (`砂锅`) on charcoal
  brazier (`炭炉`), ceramic mortar & pestle (`捣药钵`), silk-wrapped pulse pillow
  (`脉枕`), woven bamboo herb-drying trays (`晒药竹匾`), brushed ink prescriptions
  on yellowed mulberry paper (`泛黄宣纸脉案`), acupuncture needle roll
  (`针灸布卷`), wooden gourd sign hanging under eaves (`悬壶`).
- **Detachable Character Field Gear (Separate Socket Props)**: Woven bamboo
  herb basket (`采药背篓`), short iron herb digging hoe (`小药锄`), bamboo rain
  hat (`斗笠`), walking staff (`山行木杖`).

## 4. Ming-Dynasty Garment Layering (医者/乡民服饰分层)

Always specify layers from inside out so clothes never merge into a flat blob:

1. **Inner Layer**: Off-white/unbleached coarse linen cross-collar inner tunic
   (`中衣`) peeking cleanly at the collar.
2. **Main Robe / Tunic**: Muted slate-grey, faded indigo, or ash-brown
   **cross-collar right-lapel (`交领右衽`)** knee-length scholar-herbalist tunic
   or robe (avoid floor-dragging hems for field gatherers to keep rigging clean).
3. **Waist & Small Hip Props**: Humble hemp cloth sash (`布腰带`) with small
   worn cloth herb pouch (`旧布药囊`) and small dried calabash gourd (`小药葫芦`).
4. **Lower Body & Footwear**: Loose dark linen trousers (`宽腿布裤`), cloth calf
   wraps/puttees (`绑腿`) for mountain travel, worn braided straw sandals
   (`草鞋`) or cloth shoes (`布鞋`) lightly dusted with dry earth.
5. **Hair**: Modest Ming topknot (`发髻`) secured with a plain dark wooden
   hairpin (`素木簪`) or simple cloth headwrap (`网巾/布巾`).
