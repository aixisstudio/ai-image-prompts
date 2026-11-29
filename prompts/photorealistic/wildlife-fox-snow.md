# Red Fox in Falling Snow

## Full prompt

```text
A red fox paused in falling snow at the edge of a winter forest, ears alert, breath visible in cold air, snowflakes caught mid-motion, muted evergreen background, wildlife photography, long telephoto compression, shallow depth of field, natural fur detail, ethical distance, realistic posture
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL realism checkpoints
- **Model adaptation note:** For SDXL, emphasize wildlife photography and telephoto compression. For Midjourney, raw style can help prevent storybook cuteness.

## Style produced
Realistic wildlife photography with a quiet winter mood. The fox should look wild and alert, not posed like a mascot.

## Lighting notes
Overcast winter light is soft and even. Breath vapor and falling snow need subtle contrast against the darker evergreen background.

## Composition notes
Use shallow depth of field and negative space ahead of the fox's gaze. Telephoto compression can layer trees into a soft background.

## Keywords that matter
- `red fox`
- `falling snow`
- `breath visible`
- `winter forest`
- `wildlife photography`
- `telephoto compression`
- `natural fur detail`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
cartoon fox, smiling animal, studio lighting, oversized eyes, impossible anatomy, extra legs, text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a horizontal frame. Because animal anatomy can fail, inspect legs, tail attachment, ears, and eye alignment before selecting a result.

## Iteration notes
If the fox looks domesticated or cute, remove adorable or portrait language and emphasize wild posture and environmental distance. If snow becomes noise, reduce the density.

## Variations to try
- Change to a fox crossing a frozen creek.
- Use dawn light for warmer rim highlights.
- Create a wider habitat-focused frame rather than a close portrait.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/wildlife-fox-snow/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Red Fox in Falling Snow](../../results/photorealistic/wildlife-fox-snow/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
