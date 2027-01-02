# Spring fabric

An adjustable wire bed base for Blender: long wires, hooked links and coil springs.

![A wire bed base hung inside a black steel frame](images/preview.jpg)

- **Every spring and link is modelled,** with real hooks and coils
- **Adjustable:** size, number of wires, rows and springs, wire width and sag
- **Three detail levels,** in one setting: for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

The parts inside it come from other repositories, so their folders have to sit beside this one. This gets everything, at the right versions:

```
git clone https://github.com/StoryUniverseStudio/asset-format
git clone https://github.com/StoryUniverseStudio/spring-fabric
python3 asset-format/asset_tool.py fetch spring-fabric
```

1. Link or append the **Spring fabric** object from `Spring fabric.blend`.
2. Select it and change the settings in its **Spring fabric** modifier.
3. Replace the placeholder material. **Metal** goes with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), which is what the pictures show, or your own.

The origin is in the middle, level with the wires. The long wires run along X. Length and Width are measured between the holes in the frame, where the springs hook on. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Length, Width | Between the holes in the frame |
| Long wires | How many run head to foot |
| Cross rows | Rows of hooked links that hold them apart |
| Side springs | Down each side |
| Side spacing | Between the side springs |
| Spring length, Spring width | Of each coil spring |
| Wire width | Thickness of the wire |
| Sag | How far the middle hangs down |
| Seed | Slightly different wear for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Metal | The material |
| Detail | Hero, Standard or Background |

![A small one, showing the springs, wires and links](images/close-up.jpg)

## What it's made from

| Part | Repository |
|---|---|
| Coil springs | [Coil spring](https://github.com/StoryUniverseStudio/coil-spring) |
| Wires and hooks | [Metal bar](https://github.com/StoryUniverseStudio/metal-bar) |

## Where the design comes from

It's a common type of base for dormitory and camp beds. The sizes and number of wires are estimates, not taken from a maker's drawing.

## Textures

None. Nothing here uses any image files. The frame in the first picture is made of [Steel angle](https://github.com/StoryUniverseStudio/steel-angle).

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and settings are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** made the model with Blender's Python tools, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.1:** now lists Coil spring 1.1.0 and Metal bar 1.1.0. The Blender files are the same
- **1.0.0:** first version. The shape was part of [Dorm bed](https://github.com/StoryUniverseStudio/dorm-bed) before
