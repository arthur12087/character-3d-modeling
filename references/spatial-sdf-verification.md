# Spatial Grounding & SDF Verification Reference

LLMs working with 3D scenes via scripts or MCP tools suffer from **weak depth
perception** when relying solely on 2D viewport screenshots. Use numerical spatial
representations so the model "sees" volume, thickness, and clearances with numbers.

## 1. Signed Distance Field (SDF) Spatial Feedback

A **Signed Distance Field** maps points `(x, y, z)` in a 3D bounding grid around the
target part to their signed Euclidean distance to the mesh surface:

- **Positive (`> 0`)**: Point is **outside** the surface (magnitude = clearance distance).
- **Zero (`= 0`)**: Point lies **on** the surface boundary.
- **Negative (`< 0`)**: Point is **inside** the solid volume (magnitude = depth/thickness).

### When to Use SDF Slices

Use 2D cross-section SDF grids (or sparse 3D sample tables) whenever an organic part
has complex interlocking volumes that flatten poorly into 2D screenshots:
- Hands, palms, and separated fingers (verifying finger separation and thickness).
- Ear attachment and facial profile depth (nose projection, brow ridge, chin recession).
- Multi-layer clothing clearance (ensuring shirt/vest/skirt sit strictly in the `> 0`
  exterior zone of the underlying body).

### Practical Blender Python (`mathutils.bvhtree`) SDF & Clearance Probe

Run a lightweight probe script via Blender Python to inspect signed distances or
interpenetration numerically before presenting a part for approval:

```python
import bpy
import bmesh
from mathutils import Vector
from mathutils.bvhtree import BVHTree


def build_bvh(obj):
    depsgraph = bpy.context.evaluated_depsgraph_get()
    eval_obj = obj.evaluated_get(depsgraph)
    mesh = eval_obj.to_mesh()
    mesh.transform(obj.matrix_world)
    bm = bmesh.new()
    bm.from_mesh(mesh)
    bmesh.ops.triangulate(bm, faces=bm.faces)
    bvh = BVHTree.FromBMesh(bm)
    bm.free()
    eval_obj.to_mesh_clear()
    return bvh


def signed_distance(bvh, point: Vector) -> float:
    loc, normal, idx, dist = bvh.find_nearest(point)
    if loc is None:
        return float("inf")
    direction = point - loc
    sign = 1.0 if direction.dot(normal) >= 0.0 else -1.0
    return sign * dist


def check_garment_clearance(body_obj, garment_obj, min_clearance=0.002):
    body_bvh = build_bvh(body_obj)
    penetrating = []
    too_close = []
    mw = garment_obj.matrix_world
    for v in garment_obj.data.vertices:
        d = signed_distance(body_bvh, mw @ v.co)
        if d < 0.0:
            penetrating.append((v.index, d))
        elif d < min_clearance:
            too_close.append((v.index, d))
    return {
        "penetrating_count": len(penetrating),
        "worst_penetration": min((d for _, d in penetrating), default=0.0),
        "below_clearance_count": len(too_close),
    }
```

---

## 2. Layered Anatomical Construction (Fallback for Complex Organic Forms)

When direct vertex/polygon sculpting produces distorted proportions (most commonly on
hands, forearms, or stylized anatomy), break spatial construction into three explicit
geometric layers:

1. **Skeleton Axis Layer**: Place exact joint coordinates and bone segments matching the
   model sheet proportions (e.g., wrist → metacarpals → MCP → PIP → DIP → fingertips).
2. **Muscle / Volume Capsule Layer**: Place tapered capsules or metaball/SDF primitives
   along each bone segment to establish silhouette thickness, palm pad volume, and finger
   taper numerically.
3. **Elastic Skin Wrap (`Tecido Elástico`) & Clean Retopology**: Wrap/shrinkwrap a
   clean quad cage around the combined anatomical volumes, verify with SDF slice checks,
   and refine joint loops + fingernail islands.

---

## 3. Mandatory Automated Mesh Audit (Per Module)

Before asking the user for module approval, run a programmatic topology check in
addition to inspecting wireframe screenshots:

```python
import bmesh


def audit_mesh(obj):
    bm = bmesh.new()
    bm.from_mesh(obj.data)
    bm.verts.ensure_lookup_table()
    bm.edges.ensure_lookup_table()
    bm.faces.ensure_lookup_table()

    tri_count = sum(1 for f in bm.faces if len(f.verts) == 3)
    quad_count = sum(1 for f in bm.faces if len(f.verts) == 4)
    ngon_count = sum(1 for f in bm.faces if len(f.verts) > 4)
    boundary_edges = sum(1 for e in bm.edges if e.is_boundary)
    non_manifold_edges = sum(1 for e in bm.edges if not e.is_manifold)

    report = {
        "object": obj.name,
        "verts": len(bm.verts),
        "faces": len(bm.faces),
        "quads": quad_count,
        "tris": tri_count,
        "ngons": ngon_count,
        "boundary_edges": boundary_edges,
        "non_manifold_edges": non_manifold_edges,
    }
    bm.free()
    return report
```

**Pass Criteria**:
- `ngons == 0`
- `non_manifold_edges == 0` (except intentional open hems on hair cards or single-sided strips)
- `boundary_edges` accounted for strictly at intentional open boundaries (never stray holes)
- `penetrating_count == 0` for every garment layer over the body or lower garment layer.
