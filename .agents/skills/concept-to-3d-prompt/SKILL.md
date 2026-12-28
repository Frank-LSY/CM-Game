---
name: concept-to-3d-prompt
description: >-
  Transforms brief Chinese or English asset/character/scene ideas into
  AAA-grade 6-part structured prompts for CM-Game (2D orthographic 3-view
  turnarounds for Image-to-3D, A-pose character sheets, lit UE5 environment
  references, and realistic cinematic video shots), automatically fixing
  lighting, rigging, and historical conflicts. Activate whenever the user asks
  to write, optimize, or generate prompts for 3D props, characters, buildings,
  scenes, or videos in CM-Game (写prompt、优化提示词、三视图、图生3D、概念图、场景布光、视频分镜).
---

# Concept-to-3D & Cinematic Prompt Engineer Skill

Use this skill alongside **`tcm-art-bible`** to turn short natural-language
requests into production-ready English prompts that consistently achieve AAA
Ming-dynasty photorealism and clean 3D pipeline usability.

## Step 1: Classify Target Pipeline Mode & Catch Conflicts

Before writing any prompt, determine which of the 4 modes applies and resolve
common rookie conflicts proactively:

| Mode | Use Case | Mandatory Lighting & Framing | Downstream Tooling |
| :--- | :--- | :--- | :--- |
| **Mode A: Prop / Modular Kit Turnaround** | TCM props, furniture, tools, detachable gear, building modules | Strict orthographic 3-view (Front/Side/Back), **flat shadowless studio light**, neutral mid-grey `#808080`, drawers/lids closed | Crop views → Tripo / Meshy / Rodin / Hunyuan3D (Image-to-3D) → Blender cleanup |
| **Mode B: Character A-Pose Turnaround** | Protagonist concept or NPC multi-view 3D | Strict orthographic 3-view aligned horizontally, **strict neutral A-pose (45° arms, open hands)**, **flat shadowless light**, `#808080`, NO fused backpack/staff | Protagonist → UE5 MetaHuman + Marvelous Designer; Secondary NPC → Front+Back into Tripo/Meshy |
| **Mode C: Lit Scene / Mood Reference** | Environment lighting study, apothecary room, mountain village | Cinematic lens (`24mm/35mm/50mm`), **cool vs. warm practical point-light contrast**, volumetric haze, floor AO & weathering | UE5 Lumen / Megascans / PCG lighting & set-dressing reference |
| **Mode D: Realistic Video / Cutscene Shot** | AI video pre-viz or UE5 Sequencer shot spec | Shot scale + focal length + slow camera motion + physical action beats (anticipation, weight, follow-through) + color-temp lighting | UE5 Sequencer (in-game canon) or Kling / Veo / Wan Image-to-Video (pre-viz / meridian imagery) |

### Automatic Conflict Correction Rules
- **Conflict 1 (Directional/Point Light on Turnaround)**: If the user requests
  point lights, sunset lighting, or dramatic shadows on a 3-view turnaround,
  **remove directional lighting from the turnaround prompt** to prevent baked
  shadows in Albedo, explain why briefly, and offer a separate Mode C lit scene
  prompt if they want to preview mood lighting.
- **Conflict 2 (Fused Large Gear on Character)**: If the user asks for a
  character turnaround wearing a herb basket, bamboo hat, or holding a staff,
  **omit the large prop from the body turnaround** and offer a paired Mode A
  separate Socket Prop prompt so the back stays unobstructed and riggable.
- **Conflict 3 (Missing Realism Tier)**: Always inject AAA photorealistic PBR
  surface texture anchors so the image model never falls back to 2D inked
  cartoon/anime illustration.
- **Conflict 4 (Anachronisms)**: Automatically enforce Ming right-lapel collar
  (`cross-collar right-lapel`), Chinese steelyard (`Dengzi`) over Western
  scales, and restrained rural materials.

## Step 2: Assemble the 6-Part Prompt Formula

Always build the prompt strictly across these 6 slots (consult
[prompt-templates.md](./references/prompt-templates.md) for proven fill-in-the-blank
templates and verified examples):

1. **View / Shot & Pipeline Purpose**: Orthographic 3-view + A-pose (Modes A/B)
   OR camera shot + focal length + movement (Modes C/D).
2. **Era, Subject & Structural Anatomy**: Ming dynasty, authentic mortise-and-tenon
   or layered garment breakdown, clear functional silhouette.
3. **PBR Materials & Weathering**: Specific roughness contrast, patina, fray,
   oxidation, soot, dampness, or real East Asian skin pores/wrinkles.
4. **Lighting & Background Spec**: Flat shadowless neutral light on `#808080`
   (Modes A/B) OR cool-vs-warm dual lighting + atmospheric depth (Modes C/D).
5. **Color Palette & Realism Anchor**: Cool desaturated Ming-Song historical
   realism, filmic ACES color grading (no Xianxia glow / no cartoon outlines).
6. **Negative Guardrails (`--avoid`)**: Explicit exclusions tailored to the
   asset class (e.g., baked shadows, perspective distortion, left-lapel collar,
   fused backpacks, modern glossy varnish, Western scales).

## Step 3: Output Structure & Post-Generation Verification

1. Present the final **ready-to-use English Prompt** in a clean code block,
   followed by:
   - A 3-bullet Chinese explanation of the key realism/pipeline upgrades made;
   - The recommended next tool in the pipeline (and cropping/rigging notes).
2. **If you also generate the image directly** (e.g. via `generate_image`):
   - Inspect the generated image carefully right after creation;
   - Run the **`tcm-art-bible` QA Checklist** (right-lapel `y`-collar, true 90°
     side profile vs 3/4 drift, shadowless Albedo, pseudo-hanzi warning,
     historical prop accuracy);
   - Explicitly flag any imperfect detail and advise whether to crop,
     regenerate, or fix downstream in Blender/Photoshop/Substance.
