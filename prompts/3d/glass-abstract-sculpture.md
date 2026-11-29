# Glass Abstract Sculpture

## Full prompt

```text
Abstract 3D sculpture of interlocking translucent glass ribbons, elegant curved forms suspended over a stone pedestal, subtle internal bubbles, soft studio HDRI lighting, delicate caustics on the pedestal, restrained color palette of clear glass, pale aqua, and warm gray, high-end gallery render, physically plausible reflections
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL realism or 3D checkpoints
- **Model adaptation note:** For SDXL, physically plausible glass is difficult; iterate seeds and keep the form simple. For Midjourney, restrained stylization helps maintain realism.

## Style produced
Gallery-quality abstract object render. The emphasis is material, light transmission, and elegant form rather than narrative.

## Lighting notes
Soft studio HDRI lighting should create long specular highlights. Caustics on the pedestal add realism but should be subtle rather than rainbow-heavy.

## Composition notes
Center the sculpture with generous negative space. Interlocking ribbons should overlap at varied depths, creating layered transparency.

## Keywords that matter
- `translucent glass ribbons`
- `interlocking curved forms`
- `stone pedestal`
- `internal bubbles`
- `studio HDRI lighting`
- `delicate caustics`
- `gallery render`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
plastic material, rainbow lens flare, chaotic shards, opaque glass, text, watermark, cluttered gallery background
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Square or portrait orientation works. Glass requires careful evaluation because many models confuse transparency with reflections.

## Iteration notes
If the glass looks plastic, add thickness variation, internal bubbles, and controlled caustics. If reflections are noisy, reduce environmental complexity.

## Variations to try
- Use amber glass for warmth.
- Suspend the sculpture in front of a dark backdrop.
- Create a macro detail crop of intersecting edges.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/glass-abstract-sculpture/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Glass Abstract Sculpture](../../results/3d/glass-abstract-sculpture/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
