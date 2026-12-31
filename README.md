# Nail

A fingernail and toenail material for Blender and Cycles.

![A thumbnail and two fingernails close up](images/preview.jpg)

- **Pink bed, lighter free edge and a pale moon,** which shows most on the thumb
- **Follows the person's skin tone**
- **CC0:** free for anything, with no credit needed

## How to use it

Link the **Nail** material from `Nail.blend` and put it in the Nail setting of [Hand detail](https://github.com/StoryUniverseStudio/hand-detail) or [Foot detail](https://github.com/StoryUniverseStudio/foot-detail). They mark where the moon and the free edge go. It reads the same Tone, Warmth, Redness and Shine as [Skin](https://github.com/StoryUniverseStudio/skin), as custom properties on the object.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human figure](https://github.com/StoryUniverseStudio/human-figure), which puts them all together.

## Limits

- It needs Hand detail or Foot detail. On another model it's one plain colour.
- There's no nail polish yet.
- When one nail fills the picture, its edge looks slightly ragged, by about a tenth of a millimetre.

## Where it comes from

It was made by eye, from general knowledge of nails.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version
