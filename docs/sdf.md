# Model a dial with signed distance functions

[Escapement](../src/examples/studies/escapement.blood) uses one slot to cut 24 openings in a bronze dial.
`sdf_polar` folds the sample into the nearest sector. Its second result identifies that sector,
so every third opening can extend farther in. `SdfJoin.Round.subtract` rounds the cut lip.
The stone uses a separate truncated icosahedron field so it can have its own material.

```sh
./scripts/bloodshot verify escapement
./target/escapement --stills target/dial --at f0,f50,f119 --size 960x540 --scale 1
./target/escapement --set cut=dodeca --set soft=true --set pattern=honeycomb \
  --set edge=chamfer --still target/honeycomb.png --at f119
```

Use `./target/escapement --params` for the full list of cuts, patterns and edge profiles.
`soft=true` uses the exponent form of the five polyhedral cuts. The other four shapes
use their own fields and ignore `soft`.

In `namespace bloodshot`, a simpler dial with circular holes looks like this:

```blood
@derive(Copy)
priv struct Dial {}

impl SdfField for Dial {
    fn dist(_dial: Dial, p: V3) -> f32 {
        let body = sdf_cylinder_cheap(p, 1.0, 0.12)
        let (q, sector) = sdf_polar(pt2(p.x, p.z), 12)
        let radius = if sector == 0.0 { 0.13f32 } else { 0.08f32 }
        let hole = std.f32.hypot(q.x - 0.7, q.y) - radius
        SdfJoin.Round.subtract(body, hole, 0.025)
    }
}
```

Distances are negative inside, positive outside. Mesh the field once with `sdf_mesh_field`
or `sdf_mesh_field_par`, then give `move result.mesh` to `Geometry3D.add`. Move the instance
or camera for each frame. Changing the field itself requires another extraction.

## Animate the field itself

[Alloy](../src/examples/studies/alloy.blood) bakes one mesh per frame, so two drops can
merge or a hole can open without matching vertices between frames. Each movement lasts
48 frames at 24 fps. Bake one movement at a time to bound memory. The camera, lights and
surface use the same phase, from 0 at frame 0 to 1 at frame 47.

```sh
./scripts/bloodshot verify alloy --set movement=machine
./target/alloy --set movement=flutes --set sectors=8 \
  --stills target/flutes --at f0,f24,f47 --size 720x720 --scale 1
```

| `movement` | What changes |
|---|---|
| `melt` | Six capsules fuse with a sphere, form a lobed blob and settle into a dodecahedron. |
| `facets` | Five polyhedral fields blend into one another, then the last cut softens. |
| `orbit` | The same five cuts sharpen together as the exponent rises from 5 to 42. |
| `lattice` | Cell indices stagger the transition from rounded boxes to spheres in a 3 × 3 × 3 array. |
| `profiles` | Rows show union, intersection and difference. Columns show chamfer, round, stairs and columns. |
| `machine` | A hexagon rounds out, the bore opens and the bevel turns into steps above mirrored grooves. |
| `fold` | A mirrored grid of discs grows into paired cones with rings around their bases. |
| `flutes` | A rotation that varies with height twists the ribs through a straight pose. |
| `dial` | Slots extend around an engraved ring with a raised hub. |

`sectors` accepts 6 through 12. It sets the number of ribs in `flutes` and half the slot count in `dial`.

## Follow one surface through a loop

[Metamorphosis](../src/examples/studies/metamorphosis.blood) uses one 30-second clock at 24 fps.
Four plane cuts divide a crystal into five plates. `sdf_mod2` repeats a drill across the plates.
Their edges become pipes, then the ribs of the cage twist and pivot out into an iris.
`blades` controls the number of ribs, blades and drops together (6–14, default 10).

```sh
./scripts/bloodshot verify metamorphosis
./target/metamorphosis --set cells=144 --set blades=10 --stills target/pearl \
  --at f0,f205,f357,f462,f539,f660,f719 --size 720x720 --scale 1
```

The full bake keeps 720 meshes in memory. For a finer grid than the default 88 cells per
axis, use `--stills` in small batches. Each batch bakes only the requested frames and
uses the same absolute clock. Play frames 0 through 719, then wrap directly to frame 0.

## Choose a sampling bound before skipping bricks

Keep the surface inside the grid and use several cells across the smallest detail.
`SdfGrid.lipschitz` must bound how fast the value can change per unit distance. A sharp
GDF built from unit directions permits `1.0`. The blob, exponent GDFs, column cutoffs and
per-cell variations do **not** automatically satisfy the default bound. Use `lipschitz: 0.0`
to sample every brick when unsure. This prevents erroneous culling, but cannot repair a
discontinuous zero contour. Keep differently sized repeats away from their cell edges.

## Porting from hg-ast

This maps the [Mercury port](https://github.com/cosmic-computation-laboratory/hg-ast/tree/f12d4c7618ed0ecc204363324708dd52255c8698/src)
to native Blood CPU operations. Use `pt2` for coordinate pairs and `v3` for triples.
There is no shader AST or new renderer dependency.

### [Primitives](../src/geometry/sdf/primitives.blood) and [existing equivalents](../src/geometry/sdf/sdf3d_ops.blood)

| hg-ast | Bloodshot |
|---|---|
| `fSphere`, `fPlane` | `sdf_sphere`, `sdf_plane` (unit normal, **plus** offset) |
| `fBox`, `fBoxCheap` | `sdf_round_box(p, half, 0.0)`, `sdf_box_cheap` |
| `fBox2`, `fBox2Cheap`, `fCorner` | `sdf_box2`, `sdf_box2_cheap`, `sdf_corner` |
| `fBlob`, `fCone`, `fDisc` | `sdf_blob`, `sdf_cone` (base at y = 0), `sdf_disc` (filled, unsigned) |
| `fCylinder`, `fCapsule` | `sdf_cylinder_cheap`, `sdf_capsule_y` with half-height. `sdf_cylinder` instead measures exact exterior rim distance between arbitrary endpoints. |
| `fTorus(p, small, large)`, `fCircle(p, r)` | `sdf_torus(p, large, small)`, `sdf_torus(p, r, 0.0)` |
| `fHexagonCircumcircle`, `fHexagonIncircle` | `sdf_hexagon_circumcircle`, `sdf_hexagon_incircle`. As in the port, the first takes the +Z face distance, the second the +X vertex distance. |
| `GDFVectors`, `fGDF`, `fGDFE` | `sdf_gdf_vector(i)`, `sdf_gdf(p, r, first, last)`, `sdf_gdf_exp(p, r, exponent, first, last)`; indices 0 through 18 inclusive |
| `fOctahedron`, `fDodecahedron`, `fIcosahedron`, `fTruncatedOctahedron`, `fTruncatedIcosahedron` | `sdf_octahedron`, `sdf_dodecahedron`, `sdf_icosahedron`, `sdf_truncated_octahedron`, `sdf_truncated_icosahedron`. Append `_exp` and pass the exponent last for each `E` variant. |

### [Domain folds](../src/geometry/sdf/domain.blood)

Instead of mutating an `inout` parameter, folds return `(local, cell)` or `(local, side)`.
Cell indices are signed integer-valued floats. Periods must be positive to repeat.

| hg-ast | Bloodshot |
|---|---|
| `pR`, `pR45` | `sdf_rotate`, `sdf_rotate45` return the clockwise-rotated point; angles in radians |
| `pMod1`, `pMod2`, `pMod3` | `sdf_mod1`, `sdf_mod2`, `sdf_mod3`; `sdf_repeat` if only the 3D point matters |
| `pModMirror1`, `pModMirror2`, `pModGrid2` | `sdf_mod_mirror1`, `sdf_mod_mirror2`, `sdf_mod_grid2` |
| `pModSingle1`, `pModInterval1` | `sdf_mod_single1` (positive half only), `sdf_mod_interval1` (inclusive limits) |
| `pModPolar` | `sdf_polar(point, count)` with a `u32` sector count |
| `pMirror`, `pMirrorOctant`, `pReflect` | `sdf_mirror`, `sdf_mirror_octant`, `sdf_reflect` |
| `sgn`, `sgn2`, `vmax2`, `vmax3` | `sdf_sgn`, `sdf_sgn2`, `sdf_vmax2`, `sdf_vmax3`; zero has positive sign |

### [Intersection profiles](../src/geometry/sdf/joins.blood)

Choose `SdfJoin.Chamfer`, `SdfJoin.Round`, `SdfJoin.Columns { count: 5 }` or
`SdfJoin.Stairs { count: 5 }`. Each supports `.union(a, b, r)`, `.intersect(a, b, r)`
and `.subtract(a, b, r)` for Mercury's `fOpUnion*`, `fOpIntersection*` and `fOpDifference*`.
Use positive radii and integer counts. Zero disables the profile. The circular fillet assumes
perpendicular gradients. At other angles its cross-section can distort.

`fOpUnionSoft` maps to `sdf_smin_quad`, **not** the cubic `SdfOp3D.SmoothUnion`.
`fOpPipe` keeps only the tube (`sdf_pipe`); `fOpEngrave`, `fOpGroove` and `fOpTongue`
modify the first solid along the second surface (`sdf_engrave`, `sdf_groove`, `sdf_tongue`).
Groove and tongue take depth or height followed by half-width.
