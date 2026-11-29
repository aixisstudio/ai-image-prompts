# Botanical Science Plate

## Full prompt

```text
Detailed botanical science illustration of a flowering medicinal plant, full plant with roots, leaves, blossoms, and seed pod arranged as an educational plate, precise linework, hand-colored engraving style, cream paper background, balanced spacing, naturalistic color, fine crosshatching, archival print quality
```

## Best-fit models

- **Strong fit:** SDXL with illustration checkpoints, Midjourney
- **Also worth testing:** Flux
- **Model adaptation note:** For SDXL, a vintage illustration or engraving LoRA can help. Do not ask for labels unless the model is reliable at text; add scientific labels manually afterward.

## Style produced
Vintage scientific plate with precise observation and archival print character. Accuracy of plant structure matters more than decorative abundance.

## Lighting notes
Lighting is implied through linework and hand coloring. Keep shadows minimal and controlled so morphology remains clear.

## Composition notes
Arrange plant components in a vertical plate layout with roots below and blossom detail offset to one side. Negative space supports legibility.

## Keywords that matter
- `botanical science illustration`
- `roots leaves blossoms seed pod`
- `precise linework`
- `hand-colored engraving`
- `cream paper background`
- `crosshatching`
- `archival print`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photorealism, fantasy plant, oversized insects, handwritten fake labels, Latin text, watermark, cluttered arrangement
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use portrait orientation. Since scientific accuracy is hard to guarantee, treat output as art inspiration rather than botanical reference unless manually verified.

## Iteration notes
If fake labels appear, strengthen the negative prompt against text. If the plant becomes decorative rather than scientific, add growth habit and structural detail terms.

## Variations to try
- Create a monochrome engraving version.
- Focus on seed morphology with magnified inset shapes.
- Use a specific real plant species, then verify anatomy manually.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/illustration/botanical-science-plate/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Botanical Science Plate](../../results/illustration/botanical-science-plate/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
