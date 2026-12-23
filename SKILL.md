---
name: openscad
description: Write, run, debug, and export OpenSCAD (.scad) models for 3D printing. Use whenever the task involves creating or editing OpenSCAD code, turning a part description into a parametric model, exporting STL or 3MF files from OpenSCAD, rendering preview images, fixing non-manifold or broken geometry, or checking that a generated model is printable. Trigger on "OpenSCAD", ".scad", "parametric model", "make an STL", or "design a part in code".
---

# OpenSCAD for 3D Printing

Produce clean, parametric, printable models, export them, and verify the result before handing it over. Use this together with `flexi-joint-design` when the part has moving joints.

## Setup check

Run these first and report anything missing:

```
openscad --version
which openscad
```

If missing on Debian or Ubuntu: `apt install openscad` (ask before installing). STL export works without a display. PNG previews may need a virtual display: `xvfb-run -a openscad ...`.

Optional: use libraries such as BOSL2 only if already installed. Don't rely on a library without checking that it's available, and say so in the readme if the model depends on it.

## Workflow

1. **Write a brief.** Purpose, key dimensions (with units in mm), material, printer, and how the part will be oriented on the bed. List any missing numbers as questions. Don't guess dimensions that affect fit.
2. **Write the model** following the rules below.
3. **Export:** `openscad -o part.stl part.scad`
4. **Check the result** (see Verification).
5. **Preview:** render a PNG from a few angles and look at them.
6. **Deliver** the `.scad`, the `.stl`, the preview images, and a short readme.

Change one thing at a time when debugging, and re-export after each change.

## Modeling rules

**Parametrize everything.** Put all dimensions at the top as named variables with comments. Never bury numbers inside geometry.

```openscad
// ---- Parameters (mm) ----
wall        = 2.4;   // wall thickness, multiple of nozzle width
clearance   = 0.4;   // gap for moving or mating parts (tune per printer)
inner_d     = 32;    // diameter of the object that must fit
height      = 40;
$fn         = 96;    // smooth circles; lower while editing
```

**Use modules** for each feature, with parameters, so parts can be reused and tested alone.

**Keep units in millimeters** and say so in a comment.

**Smooth curves:** set `$fn` (or `$fa` and `$fs`). Use a low value while editing and a higher one for export. Very high values slow rendering with little benefit; 64 to 128 is usually plenty.

**Avoid coplanar faces.** When subtracting, make the cutting shape extend past the surface by a small epsilon so no faces coincide. Otherwise you get thin skins and ghost surfaces.

```openscad
eps = 0.01;
difference() {
    cube([20, 20, 10]);
    translate([10, 10, -eps]) cylinder(d = 8, h = 10 + 2*eps);
}
```

**Union overlapping parts** slightly instead of letting faces just touch. Touching faces cause non-manifold edges.

**Design for printing:**
- Keep the largest flat face on the bed
- Avoid overhangs steeper than about 45 degrees from vertical; use chamfers instead of flat undersides
- Add a small bottom chamfer on parts that sit on the bed
- Keep walls at multiples of the nozzle width (0.4 mm nozzle: 0.8, 1.2, 1.6, 2.0, 2.4 mm)
- Use teardrop or diamond-shaped horizontal holes when printing without supports
- Place fillets or chamfers where thin sections meet bodies
- Keep minimum feature size at about 0.8 mm or more

**Fit and clearance:** use the `clearance` variable for every mating surface, and never a hard-coded number. If there is no measured value for the printer and material, say so and plan a test print.

**Multiple parts:** build each part in its own module and lay them out on the plate in a final assembly module, spaced at least 5 mm apart. Export each part separately when they are printed on different orientations.

## Useful constructs

- `hull()` for rounded or tapered shapes
- `minkowski()` for fillets (slow; use sparingly on simple shapes)
- `rotate_extrude()` for round parts with a profile
- `linear_extrude()` for extruded or twisted 2D shapes
- `offset(r = ...)` for rounding 2D shapes
- `for` loops and `let()` for repeated features
- `assert()` for catching bad parameters early:

```openscad
assert(wall >= 1.2, "wall too thin to print");
assert(inner_d > 0, "inner_d must be positive");
```

## Exporting

```
# STL
openscad -o part.stl part.scad

# Override a parameter without editing the file
openscad -o part.stl -D 'clearance=0.45' part.scad

# 3MF (keeps units and supports multiple objects, if supported)
openscad -o part.3mf part.scad

# PNG preview (use xvfb-run if no display)
xvfb-run -a openscad -o preview.png --imgsize=1000,800 --camera=0,0,0,60,0,30,200 part.scad
```

Newer OpenSCAD versions offer a faster Manifold rendering backend. Check `openscad --help` for a backend option and use it for complex models if available. Don't assume it's present.

## Verification

Never hand over an STL without checking it.

1. **Export warnings:** read the console output. Messages about non-manifold or "object may not be a valid 2-manifold" mean a fix is needed.
2. **Mesh check** (if Python is available):

```
pip install trimesh numpy --break-system-packages
python3 -c "
import trimesh
m = trimesh.load('part.stl')
print('watertight:', m.is_watertight)
print('volume mm3:', round(m.volume, 1))
print('bounding box mm:', m.bounding_box.extents)
"
```

The `--break-system-packages` flag is needed on recent Debian and Ubuntu; skip it inside a virtual environment. The mesh should be watertight, with a positive volume.

3. **Dimensions:** compare the bounding box to the brief. Check key dimensions against the numbers the owner gave.
4. **Visual check:** look at renders from at least three angles, plus a cross-section for hollow parts (use `projection(cut = true)` or a cutting cube in a debug render).
5. **Slicer check** (ask the owner to do this): open the STL in the slicer, check the layer preview for gaps, thin walls, and overhangs, and look at the estimated print time and material.

## Common problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Shape has a thin skin or ghost face after a cut | Coplanar faces | Extend the cutter by epsilon |
| Non-manifold warning | Parts only touch at a face or edge | Overlap the parts slightly |
| Circles look faceted | Low `$fn` | Raise `$fn` for export |
| Render takes forever | High `$fn`, minkowski, or many boolean ops | Lower `$fn` while editing, simplify shapes, try the Manifold backend |
| Part doesn't fit the real object | Missing clearance or wrong measurement | Use the `clearance` variable and confirm measurements |
| Wrong size in the slicer | Units confusion | Everything is mm; check the bounding box |
| Preview looks fine but the export is broken | Preview (F5) is more forgiving than render (F6) | Always test with a real export, not only the preview |

## Project layout

Keep one folder per product:

```
product-name/
  product.scad     # source with parameters at the top
  product.stl      # exported model
  preview.png      # renders
  README.md        # dimensions, clearances, print orientation, settings, test results
```

## Output format

When delivering a model, provide:
1. The brief and any assumptions or open questions
2. The `.scad` source with parameters at the top
3. The exported STL (and 3MF if requested)
4. Verification results: watertight status, volume, and bounding box against the brief
5. Preview images
6. Recommended print orientation and settings
7. Risks and what to test first

Record any measured clearances or settings that worked in the readme so later designs start from real numbers.
