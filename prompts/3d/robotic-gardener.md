# Robotic Gardener Greenhouse

## Full prompt

```text
Friendly small robotic gardener tending seedlings in a compact glass greenhouse, rounded utility robot with articulated arms, trays of herbs, watering mist, warm sunlight through glass, detailed but tidy mechanical design, soft 3D render, optimistic practical technology, tactile materials, shallow depth of field
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL 3D checkpoints
- **Model adaptation note:** For SDXL, mechanical articulation may fail; simplify the robot to fewer joints. For Midjourney, friendly and practical keep it away from intimidating military robot tropes.

## Style produced
Optimistic near-future product or editorial render. The robot should feel functional and approachable, not humanoid or uncanny.

## Lighting notes
Warm sunlight through greenhouse glass creates soft directional light and gentle haze. Watering mist can catch the light subtly.

## Composition notes
Place robot slightly off-center among seedling trays. The greenhouse structure should frame the scene without overwhelming it.

## Keywords that matter
- `small robotic gardener`
- `glass greenhouse`
- `rounded utility robot`
- `articulated arms`
- `trays of herbs`
- `watering mist`
- `warm sunlight`
- `optimistic practical technology`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
humanoid uncanny face, weapon-like robot, messy wires, broken joints, extra arms, dark dystopian mood, text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use a landscape or square frame. If arms fail anatomically, reduce the number of arms or partially occlude them behind trays.

## Iteration notes
If the robot becomes too human, emphasize utility design and simple sensor face. If plants look plastic, emphasize leaf variation and soil texture.

## Variations to try
- Set the greenhouse on a rooftop.
- Make the robot repair irrigation tubing.
- Create a night version with grow lights.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/robotic-gardener/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Robotic Gardener Greenhouse](../../results/3d/robotic-gardener/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
