# CM-Game Visual, Technical & Historical QA Checklist

Run this checklist every time an AI-generated image, turnaround sheet, 3D mesh,
or scene render is produced. Explicitly report any failed item to the user with
a concrete remediation step.

## 1. Aesthetic & Realism Check (审美与去塑料感)

- [ ] **No Style Drift**: Zero 2D cartoon outlines, zero anime proportions, zero
      Xianxia glow/magic particles, zero oversaturated mobile-MMO colors.
- [ ] **No Plastic/Varnish Gloss**: Wood, coarse linen, plaster, and unglazed
      clay look genuinely matte and tactile with realistic roughness contrast.
- [ ] **Lived-in Wear**: Surfaces show subtle patina, edge wear, fray, soot,
      moss, or dust appropriate to age and usage.

## 2. Historical & Cultural Accuracy Check (明代与中医考据)

- [ ] **Right-Lapel Collar (`交领右衽`)**: From the viewer's front perspective,
      the collar forms a lowercase **`y`** shape (wearer's left lapel crossing
      over right). Immediately flag and reject reversed left-lapel (`入` shape).
- [ ] **Authentic TCM Instruments**: Check for anachronisms — especially
      Western two-pan balance scales (replace with Chinese handheld steelyard
      `戥子 / Dengzi`), modern glass vials, or non-Chinese architecture motifs
      (Japanese torii/shoji drift, Qing-dynasty queue hairstyles).
- [ ] **Stone-First Grinding Tools (`忌铁器`)**: Default boat-shaped herb grinders
      (`惠夷槽 / 药碾`) and mortars (`药臼`) to **100% non-metallic carved grey
      bluestone/granite** with thick stone walls and a solid integral stone base
      (never thin spindly metal legs or iron/bronze sheen), unless metal is
      explicitly specified.
- [ ] **Social Class Restraint**: Rural clinics and village herbalists must NOT
      feature imperial dragons, bright gold leaf trim, or aristocratic silk
      brocade.
- [ ] **Calligraphy / Labels**: Inspect Chinese text on herb drawer labels,
      scrolls, or plaques. Flag AI "gibberish pseudo-hanzi" and remind the user
      to overlay authentic calligraphy textures in Photoshop/Substance during
      final asset texturing.

## 3. 3D Production & Rigging Readiness Check (3D 管线可用性)

- [ ] **Clean Albedo (Turnarounds Only)**: Pure solid neutral mid-grey
      background (`#808080`), flat shadowless lighting, zero baked directional
      point-light shadows, zero harsh white specular glare.
- [ ] **Strict Orthographic Alignment (Turnarounds Only)**: Verify Front, Side,
      and Back views match vertically (head, shoulders, waist, knees, feet) AND
      verify the Side view is a true **90° profile** (not a 3/4 turned pose!).
      *Remediation*: If Side view drifted to 3/4, crop and feed only the clean
      Front + Back views into multi-view Image-to-3D, or regenerate the 90°
      side profile separately.
- [ ] **Rigging Pose (Characters Only)**: Strict neutral **A-pose** (~45° arms
      away from torso, open relaxed fingers, clear gap under armpits and
      between legs, full head-to-sandal framing).
- [ ] **No Fused Obstructions**: Drawers/lids closed on props; no backpacks,
      baskets, or staffs glued onto character turnarounds; left/right hip props
      mirror consistently between Front and Back views.
- [ ] **Pre-Upload Cropping Reminder**: Remind the user to crop out view text
      labels (`FRONT / SIDE / BACK`) and split the sheet into individual view
      images before feeding into Tripo / Meshy / Rodin / Hunyuan3D.

## 4. Scene Lighting & Composition Check (场景与视频镜头)

- [ ] **Color Temperature Contrast**: Clear balance between cool ambient sky /
      mist daylight and warm practical point lights (oil lamp, charcoal stove).
- [ ] **Grounding & Ambient Occlusion**: Furniture legs, pots, and feet sit
      heavily on floors with natural contact shadows and floor grime (no
      "floating sticker" effect).
- [ ] **Camera Clarity**: Defined focal length (`24mm / 35mm / 50mm / 85mm`),
      clear focal point, natural depth of field, and atmospheric depth haze.
