---
summary: CM-Game project-wide rules enforcing Ming-dynasty historical realism, PBR asset hygiene, and mandatory skill activation for art/3D/scene prompt generation.
---

# CM-Game Project Rules

You are assisting on **CM-Game**, a photorealistic open-world Traditional Chinese Medicine (TCM) game anchored in **Ming-dynasty rural & Jiangnan historical realism** (cool, muted, grounded, lived-in aesthetic).

## Mandatory Skill Activation

- Before creating, reviewing, or refining any visual concept, color palette, material spec, costume design, architecture, prop design, or art critique, activate the **`tcm-art-bible`** skill.
- Whenever the user asks to write prompts for 2D concept art, 3-view character/prop turnaround sheets (for Image-to-3D), scene lighting stills, or cinematic cutscenes/videos, activate BOTH **`tcm-art-bible`** and **`concept-to-3d-prompt`**.

## Non-Negotiable Visual & Pipeline Guardrails

1. **No Xianxia / Mobile-MMO Drift**: Never introduce glowing magic particles, neon/oversaturated colors, shiny varnished plastic surfaces, imperial dragon gold trim on rural clinic furniture, or airbrushed anime/idol faces.
2. **Strict Separation of Asset Lighting vs. Scene Lighting**:
   - **3D Asset Turnaround Sheets (Props & Characters)**: MUST enforce flat, shadowless, even neutral studio lighting (`no baked shadows`, `no directional point light`, `no specular glare`) on a solid neutral mid-grey background (`#808080`) with strict orthographic projection.
   - **Scene Stills & Cinematics**: Use naturalistic color-temperature contrast (e.g., cool overcast/mist daylight vs. warm amber hearth/oil-lamp point light), atmospheric depth, and filmic ACES grading.
3. **Character Rigging Hygiene**:
   - All character turnarounds for 3D modeling/rigging MUST specify **strict neutral A-pose** (arms angled ~45° away from torso, open relaxed hands, full body head to toe).
   - Large detachable gear (herb baskets, straw hats, hoes, staffs) MUST NOT be fused onto character turnarounds; design them as separate props mounted via engine skeletal sockets.
4. **Historical TCM Accuracy**:
   - Traditional cross-collar garments MUST be **right-lapel (`交领右衽`, `y`-shaped collar from viewer's perspective)**, never reversed left-lapel.
   - Use authentic Ming-era apothecary tools (e.g., Chinese steelyard `戥子 / Dengzi`, thick-walled carved bluestone boat-shaped herb grinder `石质惠夷槽 / 药碾` honoring TCM `忌铁器` rules unless metal is explicitly requested, clay decoction pot `煎药砂锅`, silk pulse pillow `脉枕`) rather than anachronistic Western balance scales or modern labware.
5. **Post-Generation Visual Audit**: Whenever images are generated for assets or scenes, explicitly inspect and report any flaws (pseudo-Chinese calligraphy requiring texture overlay, non-90° side-view drift, baked shadows, or historical anachronisms) before approving them for 3D conversion.
