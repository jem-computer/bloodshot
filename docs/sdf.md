# Model a dial with signed distance functions

[Escapement](../src/examples/studies/escapement.blood) cuts 24 openings in a bronze dial.
`sdf_polar` repeats a group of three eight times: one long slot and two short slots mirrored
around it. Each group meets the next between identical short slots, so the rounded lips
stay continuous. `SdfJoin.Round.subtract` cuts the group out of the dial.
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
`sdf_gdf` built from unit directions permits `1.0`. The blob, `sdf_gdf_exp`, column cutoffs and
per-cell variations do **not** automatically satisfy the default bound. Use `lipschitz: 0.0`
to sample every brick when unsure. This prevents erroneous culling, but cannot repair a
discontinuous zero contour. Keep differently sized repeats away from their cell edges.

## Choose a shape

The dial in the code above uses `sdf_cylinder_cheap(p, radius, half_height)`. Its axis
is Y and the holes stay clear of the rim. For a tilted axle or an exact distance past
the rim, use [`sdf_cylinder(p, a, b, radius)`](../src/geometry/sdf/sdf3d_ops.blood)
with endpoints `a` and `b`.

For a [faceted stone](../src/geometry/sdf/primitives.blood), `sdf_dodecahedron(p, r)`
places each face a distance `r` from the center. To animate the cut, start with
`sdf_dodecahedron_exp(p, r, 5.0)` and raise the exponent to sharpen the edges. The same
`_exp` form works for octahedra, icosahedra and both truncated cuts.

For a lobed stone, use `sdf_blob(p)` directly. Cycling the axes from `(x, y, z)` to
`(y, z, x)` preserves the lobes. Swapping just two axes changes their orientation.

## Repeat the cut

[Folds](../src/geometry/sdf/domain.blood) return a local coordinate and a cell index or side.
Evaluate the tool at the local coordinate. Use the index to vary its size or timing.
Keep the body in the original coordinates so only the cut repeats.

| Pattern | Fold |
|---|---|
| Twelve holes around the Y axis | `sdf_polar(pt2(p.x, p.z), 12)` |
| Five evenly spaced cuts along Y | `sdf_mod_interval1(p.y, 0.34, -2.0, 2.0)` |
| A square grid of holes | `sdf_mod2(pt2(p.x, p.z), pt2(0.24, 0.24))` |
| Alternating left and right teeth | `sdf_mod_mirror1(p.x, pitch)` |

## Shape the seam

For distances `a` and `b`, use `.union(a, b, r)` to join the solids, `.intersect(a, b, r)`
to keep their overlap or `.subtract(a, b, r)` to cut the second out of the first.
Choose an [edge profile](../src/geometry/sdf/joins.blood): `SdfJoin.Chamfer` for a flat bevel,
`SdfJoin.Round` for a fillet, `SdfJoin.Stairs { count: 5 }` for steps or
`SdfJoin.Columns { count: 5 }` for flutes. A zero radius leaves a sharp edge. The profile
keeps its dimensions where the surfaces meet at right angles.

To trace the seam itself, `sdf_pipe(a, b, r)` keeps just the tube. To detail the dial,
use `sdf_engrave` for a V-cut, `sdf_groove` for a rectangular recess or `sdf_tongue`
for a raised ridge. Groove and tongue take depth or height followed by half-width.
