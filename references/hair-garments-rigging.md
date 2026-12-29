# Hair Cards, Garments, Corrective Rigging & Shading Reference

Use this guide for Modules 3, 7, 8, and 9 of the character pipeline.

---

## 1. Hair Cards Technique (Stylized & Anime Hair)

Avoid sculpting anime or game hair as a single dense solid lump. Instead, build
**layered curved quad ribbons (`hair cards`)**:

1. **Scalp Base Cap**: Create a clean, form-fitting scalp cap matching the skull contour
   so no bald gaps appear between layered strands.
2. **Primary Volume Strands**: Generate curved, tapered quad strips following the major
   silhouette clumps from the 4-pose model sheet (bangs, side locks framing the face,
   back crown layers).
3. **Secondary / Accent Strands**: Layer thinner curved cards over the primary silhouette
   for wispy bangs, split tips, and natural depth.
4. **Topology & UVs**:
   - Keep every hair card an evenly spaced grid of quads from root to tapered tip so
     hair physics/bones bend smoothly.
   - Align UVs vertically along each card (root at top, tip at bottom) so anisotropic
     hair highlights and strand textures map consistently across every card.
5. **Accessories**: Model hairpins, ribbons, or clips as separate clean quad objects
   with explicit outward clearance from the hair cards.

---

## 2. Garment Modeling: Base Shape → Folds → Texturing

Do not sculpt clothing randomly onto the body. Construct garments structurally from
clean geometric base profiles:

### Example: Pleated Skirt
1. **Base Profile (`FORMA BASE`)**: Start from a closed **serrated / zig-zag cross-section
   ring** around the waist/hip circumference representing alternating outer pleat ridges
   and recessed inner folds.
2. **Waistband Loop**: Establish a clean horizontal waistband ring anchored cleanly above
   the pleats.
3. **Extrude & Flare**: Extrude the serrated profile downward to the hemline, subtly
   flaring outward to match the Front, Side, and Back views of the model sheet.
4. **Structural Folds (`DOBRAS`)**: Maintain continuous vertical quad strips along both
   outer pleat peaks and recessed inner-pleat troughs, with enough horizontal rings for
   smooth cloth bending/simulation.
5. **Interior Closure**: Give the hem clean thickness or a dark interior backing so
   upward camera angles or dynamic animations never show holes or backface disappearance.

### Layered Tops & Footwear (Shirt, Vest, Boots)
- **Layer Ordering**: Build from innermost to outermost (body → collared shirt → knit
  vest / jacket), verifying positive SDF clearance at every layer so layers never clip.
- **Tailored Details**: Model collars, button plackets, ribbed armholes, boot cuffs,
  soles, and laces as clean quad sub-structures rather than baked lumpy blobs.
- **Reference-Guided Folds & Texturing**: Place tension/compression folds at natural
  stress points (waist, elbows, armpits, ankle creases) and apply pattern textures (e.g.,
  argyle knit, fabric weave) strictly guided by the curated `Shaders` and `Estilo`
  reference cards.

---

## 3. Rigging with Corrective Bones (`Ossos Corretivos`)

Even with 5-loop hinge topology, a single deformation bone at an elbow or knee causes
sharp inner-crease collapsing and flat outer elbows when bent past 90°.

### Corrective Bone Setup
- **Placement**: Around each high-flex hinge joint (elbow, knee, and optionally shoulder
  and hip), add **4 corrective helper bones** distributed around the inner and outer
  crease sides of the joint.
- **Driving Behavior**: Drive their rotation/translation proportionally from the primary
  limb joint's bend angle (e.g., 50% twist/bend follow + outward radial push on the outer
  elbow/knee and gentle inward tuck control on the inner crease).
- **Weight Painting**: Blend the 5 concentric joint loops smoothly across the parent limb
  bone, child limb bone, and the surrounding corrective bones so limb volume stays round
  and full across the entire range of motion.

### Required Deformation Stress Tests

Before final sign-off, animate and inspect:
1. **Elbow & Knee Flexion (0° → 120°)**: Confirm rounded outer bend, clean inner crease,
   and zero paper-fold twisting.
2. **Shoulder Raise & Arm Cross**: Confirm collar/sleeve/vest clearance with no skin
   clipping through clothing.
3. **Facial Rig**: Test mouth open (`EXPANDE`), blink/squint, smile, and brow movement;
   confirm concentric eye/mouth loops expand smoothly and eyelashes follow eyelids cleanly.
4. **Skirt / Lower Body Walk Cycle**: Confirm zero holes opening at waist/hem and zero
   thigh-through-skirt clipping.

---

## 4. Reference-Matched Shader & Presentation Pass

- Match material nodes directly against the curated `Shaders` reference stack:
  - **Stylized / Anime Cel Shading**: Stepped diffuse ramps, soft shadow color shifts
    (warm/cool instead of muddy black), crisp rim lighting, soft cheek/nose blush,
    glossy anisotropic hair specular band, and clean eye highlights.
- Verify final render in turntable views (Front, 3/4, Side, Back) alongside a wireframe
  overlay so both visual quality and underlying topology remain auditable.
