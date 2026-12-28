---
name: tcm-art-bible
description: >-
  Defines and enforces the Ming-dynasty rural and Jiangnan photorealistic visual
  identity, muted traditional color palette, PBR material rules, Hanfu garment
  layering, and TCM historical QA checklist for CM-Game. Activate whenever
  designing, writing prompts for, or critiquing characters, props,
  architecture, environments, lighting, or cinematics in CM-Game
  (中医古风、美术风格、美术圣经、材质、配色、历史考据、画面验收).
---

# CM-Game TCM Art Bible Skill

Use this skill to keep every visual asset, prompt, and critique aligned with
**CM-Game's Ming-dynasty rural & Jiangnan photorealistic aesthetic** — avoiding
plastic CG gloss, Xianxia fantasy drift, and historical anachronisms.

## Core Aesthetic Pillars

1. **Realism Tier**: AAA photorealistic historical realism (grounded, tactile,
   lived-in; reference fidelity of *Black Myth: Wukong* and *Where Winds Meet*).
2. **Era & Region Anchor**: Mid-to-late **Ming Dynasty** (Ben Cao Gang Mu era),
   rural Jiangnan / Huizhou mountain villages & humble town apothecaries.
3. **Mood Keywords**: Understated (`朴实`), cool & misty (`清冷`), aged patina
   (`包浆`), damp mountain air (`潮湿山气`), quiet everyday humanity (`人间烟火`).
4. **Hard Anti-Patterns (Never Allow)**:
   - Glowing magic auras, floating particles, Xianxia neon colors, or mobile-MMO
     oversaturated red-and-gold luxury.
   - Glossy modern polyurethane varnish or uniform plastic roughness.
   - Imperial dragon carvings or gilded beast-claw legs on common village clinic
     furniture.
   - Anime outlines, airbrushed idol faces, or spotless "showroom" interiors.

## 60-30-10 Cool Desaturated Palette

- **60% Base (Muted Cool & Earthy)**: Slate grey, ink charcoal, aged dark elm
  brown, damp weathered lime-plaster off-white, bluestone grey.
- **30% Secondary (Natural & Organic)**: Muted ash brown, unbleached coarse
  linen, moss/bamboo muted green, dry soil ochre.
- **10% Accents (Warm Focus & Hardware)**: Warm charcoal embers, soft amber
  oil-lamp light, tarnished oxidized brass, muted dried jujube / cinnabar red.

## Mandatory Procedure

1. **Identify Asset Class**: Classify the request into one of:
   - **Prop / TCM Tool** (for Image-to-3D or scene dressing)
   - **Character (Protagonist / NPC)** (for MetaHuman + Marvelous Designer or
     multi-view 3D NPC)
   - **Architecture / Modular Environment Kit**
   - **Lit Scene Still / Real-Time Cinematics / AI Video Pre-viz**
2. **Apply Material & Structural Vocabulary**: Read
   [materials-and-architecture.md](./references/materials-and-architecture.md)
   to select exact PBR surface roughness, weathering cues, Ming garment layers,
   and authentic Chinese architectural/TCM terms.
3. **Enforce Pipeline Hygiene**:
   - Separate **Asset Turnaround Lighting** (flat, shadowless, neutral mid-grey
     `#808080`) from **Scene Lighting** (cool/warm contrast, point lights,
     volumetric mist).
   - Separate **Detachable Large Gear** (herb baskets, straw hats, hoes, staffs)
     from character body turnarounds so they mount via skeletal sockets.
4. **Run Visual & Historical QA**: After generating or reviewing any concept
   image, 3D model, or scene render, inspect it against
   [historical-qa-checklist.md](./references/historical-qa-checklist.md) and
   explicitly report every defect found (do not rubber-stamp flawed outputs).
