# Procedural-Spider-Lily-and-Sword-Scatter-Tool
Python tool for Maya that procedurally scatters spider lilies, swords, and grass across randomized terrain, lit with emissive Arnold materials.
# Procedural Scatter Tool

A Python tool for Maya that procedurally generates and scatters spider lilies, swords, and grass clumps across randomized terrain. It builds the emissive Arnold materials too, so the scene renders lit and ready.

![Render of the generated scene](docs/render.png)
<!-- Replace with a render, or a GIF of the tool regenerating the scene -->

*Coursework project, Winter 2026 · Maya, Python, Arnold*

## What it does

- Generates 1,000 grass clumps, plus spider lilies and swords, across a randomized terrain
- Randomizes proportions, curvature, and scale per object, so no two lilies or blades match
- Builds emissive Arnold materials for the flowers and grass
- Lights the scene with a low-intensity HDRI SkyDome, so the emission drives the focal read
- Regenerates the whole scene quickly from adjustable settings

## Lighting setup

The flowers and grass are emissive and cast warm light onto the swords, which use varied roughness values so the metal reads differently across the scene. The SkyDome is kept low on purpose. With little ambient light, the warm emission from the plants becomes the main light source and pulls the eye to the focal point.

## Adjustable settings

| Setting | What it controls |
|---|---|
| Counts | How many lilies, swords, and grass clumps to generate |
| Scale ranges | Minimum and maximum size for each object type |
| Terrain | The surface the objects scatter across |
| Density | How tightly objects are packed |


## Usage

1. Copy `LilliesAndSwords.py` into your Maya scripts folder, or open it in the Script Editor.

3. Adjust the settings and generate. Run it again to regenerate with new random values.

## What I learned



## Author

Sera Espiritu · SCAD, BFA Visual Effects and Technical Animation
[Portfolio link] · [LinkedIn link]
