# Spring fabric: notes for AI agents

One adjustable base model, made for Blender with geometry nodes. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Spring fabric.blend` | The model. The node group and the object are both called `Spring fabric`. **This is the master** |
| `asset.json` | The version, every setting with its limits, and what it needs |

## What to rely on

- **Origin:** in the middle, level with the wires. The long wires run along X.
- **Length and Width** are between the holes in the frame that the springs hook into, not the size of the frame.
- **Parts are linked:** the springs come from [Coil spring](https://github.com/StoryUniverseStudio/coil-spring) and the wires from [Metal bar](https://github.com/StoryUniverseStudio/metal-bar). Keep their folders beside this one.
- **Attributes:** `UVMap` and `wear`.
- **Material slot:** `Metal`.

## Change it

Edit the node group in the Blender file. Keep setting names, slots and the origin the same. Then follow the shared guide.
