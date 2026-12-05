# Procedural Scatter Tool

A Python tool for Maya that procedurally generates and scatters spider lilies, swords, and 1,000 grass clumps across randomized terrain, with emissive Arnold materials built in so the scene renders lit and ready.

*Coursework project, Winter 2026 · Maya 2025, Python, Arnold*

## What it does

- Builds a randomized, rolling terrain, then scatters 35 spider lilies, 20 swords, and 1,000 grass clumps (6,000 blades) across it
- Models every object from primitives in code, with randomized proportions, curvature, and scale, so no two lilies or swords match
- Creates the shaders too: glass-like emissive materials for the flowers and grass, polished metal for the swords
- Lights the scene with a low-intensity Arnold SkyDome (HDRI), so the emission from the plants drives the focal read
- Regenerates the whole scene from scratch on every run

## How it works

**Terrain.** A 75 × 75 unit plane with 35 subdivisions. Every vertex gets a random height of up to ±0.6 units, then three smoothing passes average each vertex with its neighbors to turn the noise into soft rolling hills. The terrain is re-randomized each run.

**Spider lilies.** Each plant has a stem, four leaves, and either one or two flowers (chosen at random). A flower is six outer petals, six inner petals, an inverted set of petals, and six curved stamens. Each petal starts as a subdivided plane, and the code scales and moves every row of vertices along a curve so the petal widens, arcs, and recurves toward the tip. Petal length, width, and recurve are randomized, along with stamen length and bend, stem curvature, and leaf size.

**Swords.** A tapered blade, crossguard, grip, and pommel, built from cubes, cylinders, and spheres, with randomized blade height, width, and guard size. They are flipped so the blade points down, buried roughly a third of the way into the ground, and leaned up to 25° in each direction.

**Grass.** Each clump is six tapered blades, bent with a nonlinear deformer, fanned out from a center point, and rotated. Blade height, width, and bend are randomized, and each clump gets its own scale and rotation.

**Scattering.** Every object gets a random X/Z position within the plane, a random scale, and a random rotation around Y.

## Lighting and materials

Flowers, stems, and grass use one shader function: an Arnold `aiStandardSurface` set up as glass, with full transmission, dispersion, thin-film iridescence at a random thickness, and an emission color. The petals and stamens emit warm orange-red, and the grass emits a cooler green at lower intensity. The warm emission falls on the swords, which use polished metal with randomized roughness (0.02 to 0.12) and a tint that varies between cool silver and warm steel, so the reflections read differently across the field.

The SkyDome is kept at an intensity of 0.2 on purpose. With little ambient light, the emission drives the focal read.

## Settings

All settings are variables at the top of the script.

| Setting | Variables | Default |
|---|---|---|
| Counts | `NUM_PLANTS`, `NUM_SWORDS`, `NUM_GRASS_CLUMPS`, `BLADES_PER_CLUMP` | 35, 20, 1000, 6 |
| Scale ranges | `MIN_SCALE` / `MAX_SCALE` (flowers) | 0.6 to 1.2 |
| | `SWORD_MIN_SCALE` / `SWORD_MAX_SCALE` | 2.0 to 3.5 |
| | `GRASS_MIN_SCALE` / `GRASS_MAX_SCALE` | 0.4 to 1.1 |
| Terrain | `PLANE_SIZE`, `PLANE_SUBDIVISIONS` | 75, 35 |
| | `TERRAIN_MAX_HEIGHT`, `TERRAIN_SMOOTH_PASSES` | 0.6, 3 |
| Grass clumps | `GRASS_BLADE_MIN_H` / `GRASS_BLADE_MAX_H`, `GRASS_SPREAD` | 0.6 to 1.4, 0.4 |
| Naming | `PFX` | `SE_` |

Density comes from the object counts relative to `PLANE_SIZE`. Ranges for petals, stamens, stems, and swords are set inside their own functions and can be edited there.

## Requirements

- Autodesk Maya 2025
- Arnold for Maya (MtoA), the version that ships with Maya 2025
- Python 3, as bundled with Maya

## Usage

1. Open the script in Maya's Script Editor, on the **Python** tab.
2. Set the HDRI path. The script builds the SkyDome from `IN_PATH` + `HDRI_FILE`, so edit both to point at an HDRI on your machine. To skip the HDRI and camera entirely, comment out `setup_environment()` in `main()`.
3. Run the script. It calls `main()` at the bottom, so it builds everything in one go.
4. Render with Arnold. The script also positions the perspective camera for the final shot.

Each run starts by deleting objects whose names begin with `PFX` (`SE_` by default), so it replaces the previous scene instead of stacking on top of it. Change `PFX` if your scene already uses that prefix.

Generating 1,000 grass clumps takes a while. For quick tests, lower `NUM_GRASS_CLUMPS` first.

## Known limitations and next steps

- Objects are placed at ground level (Y = 0) and don't follow the terrain height, so some sit slightly above or below the surface. Sampling the terrain height at each position is the next fix.
- Each plant part and grass clump creates its own shader. Sharing a few shaders per object type would lighten the scene.
- The setup is a script with editable variables, not a UI panel.

## What I learned

Next time I would code it so that the grass shares three different shaders instead of generating a new shader for each clump so that render times can be cut. I would also figure out a way to sample the terrain for each object so that nothing floats.

## Author

Sera Espiritu · SCAD, BFA Visual Effects and Technical Animation
