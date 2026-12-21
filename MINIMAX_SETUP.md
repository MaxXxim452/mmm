# MiniMax Design setup for THE LAST STAR

## Recommended local models

Install these first from Local Models:

1. H3 Lite — Official Enhanced — Image to Video
   Use for one approved first frame and one continuous action.

2. H3 Lite — Official Enhanced — Multi-Reference / R2V
   Use when the shot contains the penguin, fawn and star together and character continuity matters.

3. H3 Full — Official Enhanced — Image to Video
   Install only after the Lite workflow works and the computer has enough VRAM and disk space.

The 2K + IR variants are for final refinement. Do not use them for first tests.

## Recommended generation settings

- Aspect ratio: 9:16
- Preview length: 5 seconds
- Frame rate: 24 FPS from H3, convert to 30 FPS during final FFmpeg export
- Start with one action per clip
- Generate two takes for difficult shots
- Keep audio disabled during visual tests and add the final soundtrack during editing

## Skills

Import the custom Skill from:

https://github.com/MaxXxim452/mmm/tree/main/skills/the-last-star

The official H3 prompt-writing Skill can also be imported from:

https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing

## Plugin package

If MiniMax accepts a repository-level plugin, import:

https://github.com/MaxXxim452/mmm

If the importer asks for a Skill directory, use the custom Skill URL above.

## First test

Use the approved frame for shot 07 and generate:

The penguin slowly places the single glowing star beside the freezing baby reindeer. The warm golden light spreads across the fur, frost melts, the trembling stops, and the fawn opens its eyes with relief. Slow push-in at snow level. Preserve the approved character faces, the single star, the red scarf and the exact night-time environment.

Do not change the character design. Do not add a second star. Do not add text or a watermark.
