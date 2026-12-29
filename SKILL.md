---
name: character-3d-modeling
description: >-
  Guides step-by-step, animation-ready 3D character modeling (game-ready and
  stylized/anime characters in Blender, Python, or 3D MCP workflows) using a
  modular part-by-part pipeline with mandatory human approval gates, 4-pose T-pose
  model sheets, 3-pillar reference packs (style, shaders, topology), animation-ready
  quad loops (face, joints, hands), numerical/SDF spatial verification, anime eye
  meshes, hair cards, base-shape garment modeling, and corrective-bone rigging.
  Use when modeling 3D characters with an AI agent, teaching topology and edge flow
  for deformation, replacing one-shot or voxel-generated meshes, or organizing an
  iterative character-modeling workflow (modelagem 3D, topologia para animação).
---

# Animation-Ready 3D Character Modeling Pipeline

Reproduce a disciplined 3D artist's technical workflow instead of asking for a
character in a single prompt. Every mesh must be **animation-ready**, not merely
"clean low-poly quads" that look acceptable from afar.

## Core Principles

1. **Never one-shot a full character.** Even high-capability vision/reasoning models
   fail when asked to generate an entire body, face, hair, and outfit in one pass.
2. **Separate artistic design from technical modeling.** Lock proportions, silhouette,
   and style in 2D first so 3D construction is an exact, repeatable engineering process.
3. **Clean quads ≠ animation-ready topology.** Auto-remeshed or voxel-generated meshes
   (e.g., Tripo AI) routinely hide open holes, diagonal joint flow that twists like
   folded paper, and interpenetrating clothing during motion.
4. **Never rely on 2D screenshots alone.** Pair visual renders with numerical spatial
   checks (coordinates, cross-sections, clearances, or Signed Distance Field sampling)
   so depth and volume stay accurate.
5. **Enforce part-by-part human approval gates.** Build one anatomical or garment module
   at a time and wait for explicit user approval (`APPROVED`) before advancing.

---

## Phase 0: Pre-Production Reference Pack (Mandatory Before Modeling)

Do not place vertices until the reference foundation is locked. Collect or guide the
user to provide:

1. **4-Pose T-Pose Model Sheet**:
   - Refine the initial concept sketch into a clean full-body T-pose design, then
     produce four aligned orthographic views: **Front**, **Front 3/4**, **Side Profile**,
     and **Back**.
   - Lock key proportions (head-to-body ratio, shoulder/hip width, limb lengths, garment
     hemlines) from the sheet before building geometry.
2. **Three-Category Reference Library**:
   - **Style (`Estilo`)**: Art direction, silhouette language, stylized/anime vs. realistic
     proportions.
   - **Shaders & Materials (`Shaders`)**: Cel/toon shading steps, rim lights, specular
     highlights, blush/skin gradients, fabric weave/patterns.
   - **Topology (`Topologia`)**: Wireframe quad-grid references for each body region
     (face loops, anime eyes, fingers/nails, elbow/knee rings, hair cards, pleated skirts).

---

## Phase 1: Modular Part-by-Part Pipeline (With Approval Gates)

Build the character in isolated modules in this order. For **every module**, inspect
both wireframe topology and shaded silhouette across multiple angles, run the
validation gate, and wait for user approval before starting the next module:

| Order | Module | Primary Technical Focus | Reference |
| :---- | :----- | :---------------------- | :-------- |
| 1 | **Head & Neck** | Semantic facial zones + concentric eye/mouth loops + clean ear/neck flow | [topology-loops.md](./references/topology-loops.md) |
| 2 | **Eyes & Eyelashes** | Style-specific eye mesh (e.g., anime iris/sclera) + separate upper/lower lash strips + brows | [topology-loops.md](./references/topology-loops.md) |
| 3 | **Hair & Accessories** | Layered, curved, tapered quad **hair cards** + separate hairpin/accessory meshes | [hair-garments-rigging.md](./references/hair-garments-rigging.md) |
| 4 | **Torso & Arms** | Clean silhouette + 5-loop hinge topology at shoulders, elbows, and wrists | [topology-loops.md](./references/topology-loops.md) |
| 5 | **Hands & Fingers** | All-quad finger loops + knuckle rings + fingernail quad islands; use SDF / layered anatomy if proportions fail | [spatial-sdf-verification.md](./references/spatial-sdf-verification.md) |
| 6 | **Legs** | Quad flow aligned to limb axis + 5-loop hinge topology at knees and ankles | [topology-loops.md](./references/topology-loops.md) |
| 7 | **Footwear / Boots** | Clean quad shell, sole, tongue, and laces; closed cuff interior | [hair-garments-rigging.md](./references/hair-garments-rigging.md) |
| 8 | **Clothing / Garments** | Start from geometric **base profiles** (`FORMA BASE`), add structural folds (`DOBRAS`), maintain layer clearance | [hair-garments-rigging.md](./references/hair-garments-rigging.md) |
| 9 | **Assembly, Closure, Rig & Shaders** | Stitch/close all boundaries, rig + add **corrective bones**, run bend/expression stress tests, apply reference-matched shaders/textures | [hair-garments-rigging.md](./references/hair-garments-rigging.md) |

---

## Phase 2: Spatial Grounding Rules (Fixing LLM Depth Blindness)

When creating or revising complex 3D forms via code (e.g., Blender Python / `bmesh` /
MCP tools):

- **Inspect numerically, not just visually**: Query vertex coordinates, bounding-box
  extents, cross-section slices, symmetry error, and minimum clearance between overlapping
  layers (skin vs. shirt vs. vest vs. skirt).
- **Use Signed Distance Field (SDF) feedback for difficult organic forms**: Sample a 3D
  grid where each point stores signed distance to the target surface (`> 0` outside,
  `0` boundary, `< 0` inside). Numbers give the model precise spatial awareness that
  2D viewport screenshots hide.
- **Layered anatomical fallback (especially for hands)**: When direct mesh generation
  distorts, construct **bone axes → muscle capsules → elastic skin wrap**, then extract
  clean quad topology.

See [spatial-sdf-verification.md](./references/spatial-sdf-verification.md) for concrete
SDF sampling and clearance-check recipes.

---

## Phase 3: Mandatory Per-Part Approval Gate Checklist

Before presenting any module for user approval (`APROVADO`), verify **all** of the
following:

- [ ] **All-Quad Discipline**: Primary deforming surfaces use clean quads (no n-gons;
      isolate unavoidable triangles outside bending zones).
- [ ] **Deformation Loops Present**:
  - Face: ≥3 concentric loops around each eye and ≥3 around the mouth.
  - Hinge joints (elbow, knee, ankle, wrist, knuckles): 5 concentric loops perpendicular
    to the bend axis (`outer support → transition → center crease → transition → outer support`).
- [ ] **Watertight / Closed Boundaries**: Zero unintended holes, inverted normals, or
      open edges that reveal the mesh interior when animated (especially under skirts,
      collars, sleeves, and cuffs).
- [ ] **Zero Layer Clipping**: Garments and accessories have positive outward clearance
      over the body and lower clothing layers.
- [ ] **Model-Sheet Match**: Verified against Front, 3/4, Side, and Back views in both
      shaded and wireframe overlays.

Only after the user approves the current part should you move to the next module.

---

## Phase 4: Rigging & Animation Stress-Test Gate

Do not declare a character "game-ready" until it passes live deformation tests:

1. **Corrective Bones (`Ossos Corretivos`)**: Add corrective/helper bones around high-flex
   creases (e.g., 4 corrective bones around inner/outer elbow and knee joints) to prevent
   volume collapse and sharp pinching.
2. **Pose Stress Tests**:
   - Bend elbows and knees ≥110°: confirm smooth arc with no paper-fold twisting or
     self-intersection.
   - Test facial expressions (mouth wide open, eyes squeezed shut, brow furrow): confirm
     concentric loops expand/contract cleanly without jagged artifacts.
   - Test limb swing/twist with clothing: confirm zero holes opening up and zero body-through-cloth
     clipping.
3. **Shader & Texture Pass**: Match the curated `Shaders` and `Estilo` references
   (e.g., stepped toon/cel shading, rim lighting, blush, crisp hair highlights, fabric patterns).
