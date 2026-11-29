# Isometric Smart Home Cutaway

## Full prompt

```text
Isometric 3D cutaway of a small energy-efficient smart home, visible rooms, rooftop solar panels, heat pump, rainwater tank, warm interior lights, clean modern materials, soft studio lighting, high-quality octane render, detailed miniature diorama, clear architectural proportions, gentle shadows
```

## Best-fit models

- **Strong fit:** Midjourney, Flux, SDXL
- **Also worth testing:** 3D-render-focused checkpoints
- **Model adaptation note:** For SDXL, use 3D or isometric LoRAs if available. For Midjourney, put isometric cutaway near the front and keep object count controlled.

## Style produced
Polished architectural diorama or explainer render. It should communicate systems clearly while remaining visually appealing.

## Lighting notes
Soft studio lighting keeps the cutaway readable. Warm interior practicals contrast with neutral exterior light, but shadows should remain gentle.

## Composition notes
Use an isometric cutaway with roof partially open. Arrange energy systems around the edges so each is visible without crowding the rooms.

## Keywords that matter
- `isometric 3D cutaway`
- `energy-efficient smart home`
- `rooftop solar panels`
- `heat pump`
- `rainwater tank`
- `miniature diorama`
- `soft studio lighting`
- `octane render`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photorealistic full-size house, distorted rooms, impossible stairs, cluttered wiring, text labels, watermark, oversaturated plastic
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Square framing is effective. If labels are desired, add them in design software rather than relying on image generation.

## Iteration notes
If systems overlap, reduce furnishings and prioritize the energy objects. If the model outputs normal perspective, repeat isometric and remove camera lens terms.

## Variations to try
- Create versions for apartment retrofit, tiny home, or passive house.
- Highlight only one system per image for an explainer series.
- Use a winter night version with visible thermal envelope concept.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/3d/isometric-smart-home/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Isometric Smart Home Cutaway](../../results/3d/isometric-smart-home/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
