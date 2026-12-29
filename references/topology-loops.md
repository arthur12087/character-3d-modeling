# Animation-Ready Topology Loops Reference

Use this guide when constructing or auditing topology for the Head, Eyes, Hands,
Arms, and Legs. Every loop exists to follow muscular or skeletal motion so the mesh
deforms smoothly without pinching, twisting, or collapsing.

## 1. Facial Topology (Expression-Ready)

Organize the face into distinct, continuous quad flow zones rather than a uniform grid:

- **Eyes (Mask / Orbital Loops)**:
  - Place at least **3 concentric quad loops** around each eye socket.
  - Keep upper and lower eyelid loop density matched so blinking closes cleanly without
    overlapping geometry.
- **Mouth (Oral Loops)**:
  - Place at least **3 concentric quad loops** around the lips/mouth opening.
  - Ensure the outer oral loop merges cleanly into the nasolabial fold (nose-to-mouth
    smile line) so wide-open mouths (`EXPANDE`) and smiles stretch evenly outward.
- **Supporting Facial Zones**:
  - **Forehead**: Clean horizontal/radial quad grid bridging the brow bridge to the hairline.
  - **Nose Bridge & Tip**: Continuous vertical strip running from brow bridge over the
    nose tip, wrapping cleanly into the nostrils.
  - **Cheeks & Jawline**: Flowing quads connecting the orbital mask, nasolabial zone,
    chin, and ear base without poles sitting on high-deformation cheek curves.
  - **Ears (Human or Stylized/Animal)**: Build as clean quad extrusions anchored to a
    dedicated radial socket on the head/side-skull so ear rigging doesn't tear cheek loops.

### Anime vs. Realistic Eye Mesh

Do **not** reuse realistic recessed eye-socket topology for anime characters:

- **Stylized/Anime Eyes**:
  - Build shallow, wide, gently curved eye openings that match the 2D sheet silhouette.
  - Construct the iris/sclera surface with clean radial/concentric rings (flat or slightly
    convex/concave depending on the shader style) to hold crisp iris gradients, pupil, and
    specular highlights.
  - Model **eyelashes as separate curved quad strips** (thick stylized upper lash line with
    winged outer tips + subtle lower lash strokes) anchored to the eyelid deformation rig.
  - Model **eyebrows as separate floating or offset quad strips** above the brow ridge so
    expressions remain sharp and legible.

---

## 2. Hinge Joint Topology (Elbows, Knees, Ankles, Wrists)

A clean quad cylinder will still fail during animation if edge loops cross the joint
diagonally or lack support rings.

### The 5-Loop Joint Standard

Across every major hinge joint (elbow, knee, ankle, wrist), construct **5 concentric
quad loops** strictly perpendicular to the limb axis:

1. **Outer Support Loop (Proximal)** — anchors upper limb volume (`green`).
2. **Inner Transition Loop (Proximal)** — absorbs gradual compression/stretch (`yellow`).
3. **Center Joint Crease Loop** — sits directly on the pivot axis (`red`).
4. **Inner Transition Loop (Distal)** — absorbs lower compression/stretch (`yellow`).
5. **Outer Support Loop (Distal)** — anchors lower limb volume (`green`).

### Failure Modes to Eliminate

- **Paper-Fold Twisting**: Caused by diagonal or spiraled edge flow across an elbow or
  knee. Fix by re-aligning edge rings perpendicular to the bone axis before rigging.
- **Volume Collapse**: Caused by fewer than 3–5 loops at the crease or missing corrective
  bones. Keep loop spacing tighter on the inner flexion side and slightly wider on the
  outer extension side.

---

## 3. Hands & Fingers Topology

Hands fail most often in AI-assisted 3D modeling because proportions and inter-finger
spacing collapse when judged only from 2D screenshots.

- **Fingers**: All-quad cylindrical loops along each phalanx with concentrated 3–5 loop
  clusters at each knuckle joint (MCP, PIP, DIP).
- **Fingernails**: Reserve dedicated, clean **quad islands** on the dorsal distal phalanx
  of every finger and thumb so nails can be beveled, shaded, or textured without distorting
  finger topology.
- **Palm & Thumb Webbing**: Maintain clean quad loops transitioning from the wrist into
  the metacarpals and radiating around the thumb base (thenar eminence) for thumb
  opposition without pinching.

---

## 4. Watertight Closure Rules

Auto-generated meshes frequently leave invisible gaps that tear open in motion.
Explicitly close or cap:

- Neck-to-torso and wrist-to-hand seams (when joined) or give clean tucked overlap (when
  modular under clothing).
- Undersides of collars, cuffs, sleeves, pant hems, and skirts (give garments real
  thickness or clean tucked interior loops so the camera can never see through the model).
- Mouth interior bag and eye socket backing so open mouths and wide eyes never reveal
  empty space behind the face.
