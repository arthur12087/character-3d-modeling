# character-3d-modeling

An **Agent Skill** for step-by-step, animation-ready 3D character modeling (game-ready and stylized/anime characters in Blender, Python, or 3D MCP workflows).

Extracted and structured from DRVEngine's technical breakdown: [**Tripo AI vs Opus 5.6**](https://www.youtube.com/watch?v=u-ptlhet5g4).

## Why This Skill Exists

Asking an AI to generate a complete game-ready 3D character in a single prompt fails — and even auto-remeshed voxel outputs ("clean low-poly quads") routinely hide open holes, diagonal joint edge flow that twists like folded paper, and clipping during animation.

This skill teaches an AI agent to reproduce a disciplined 3D artist's technical pipeline instead:

- **Pre-Production Reference Pack**: 4-pose T-pose model sheet (Front, Front 3/4, Side, Back) + 3-pillar reference library (**Style**, **Shaders**, **Topology**).
- **Modular Part-by-Part Pipeline with Approval Gates (`APPROVED`)**: Isolate and approve one part at a time (Head & Neck → Eyes & Eyelashes → Hair Cards → Torso & Arms → Hands & Fingers → Legs → Footwear → Garments → Assembly, Rig & Shaders).
- **Spatial Grounding (Fixing LLM Depth Blindness)**: Pair viewport renders with numerical **Signed Distance Field (SDF)** / `BVHTree` clearance checks and layered anatomical construction (bone axes → muscle capsules → elastic skin wrap).
- **Animation-Ready Quad Topology**: ≥3 concentric eye/mouth loops, 5-loop perpendicular hinge joints (elbows, knees, ankles, wrists), all-quad fingers with fingernail islands, anime-specific eye meshes, and watertight boundaries.
- **Hair Cards, Base-Shape Garments & Corrective Bones**: Layered curved quad hair ribbons, garments built from geometric base profiles (e.g., serrated zig-zag ring for pleated skirts), and 4 corrective bones around high-flex creases to preserve volume.

## Repository Structure

```text
character-3d-modeling/
├── SKILL.md                                   # Main skill workflow & approval gates
└── references/
    ├── topology-loops.md                      # Facial, anime eye, 5-loop joint, hand & closure rules
    ├── spatial-sdf-verification.md            # SDF/BVHTree clearance & mesh audit scripts (Blender Python)
    └── hair-garments-rigging.md               # Hair cards, pleated garment construction, corrective bones & shaders
```

## Installation

### Antigravity (Global Skill)
Clone into your global Antigravity skills directory:

```bash
git clone https://github.com/arthur12087/character-3d-modeling.git ~/.gemini/config/skills/character-3d-modeling
```

### Workspace / Project-Local Skill (Antigravity / Agent Skills)
Clone into your project's `.agents/skills/` directory:

```bash
git clone https://github.com/arthur12087/character-3d-modeling.git .agents/skills/character-3d-modeling
```

## Credits

- Technique and workflow inspiration: **DRVEngine** — [*Tripo AI vs Opus 5.6*](https://www.youtube.com/watch?v=u-ptlhet5g4)
