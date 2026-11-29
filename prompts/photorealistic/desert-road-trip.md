# Desert Road Trip Still

## Full prompt

```text
A vintage but well-maintained road-trip car parked beside an empty desert highway, open driver door, paper map weighted on the hood, heat shimmer in the distance, scrubland and red rock formations, late afternoon sunlight, authentic road-trip photography, dust and wear, 40mm lens, natural color
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL
- **Model adaptation note:** For Midjourney, use landscape ratio and raw style. For SDXL, specify car type loosely if you do not want trademark-like exactness, then iterate on shape.

## Style produced
Editorial travel realism with a narrative prop. The car and map suggest a story without requiring people.

## Lighting notes
Late afternoon sunlight creates long but not extreme shadows. Heat shimmer softens distant forms. Dust on the vehicle should interact naturally with light.

## Composition notes
Position the car in the left or right third and use the empty highway as a leading line. The open door and map create a focal triangle.

## Keywords that matter
- `vintage road-trip car`
- `empty desert highway`
- `paper map on hood`
- `heat shimmer`
- `red rock formations`
- `late afternoon sunlight`
- `dust and wear`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
brand logo, futuristic car, clean studio vehicle, crowded road, unrealistic chrome, text, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Landscape framing works best. If the model invents badges or logos, include brandless or unmarked vehicle in the positive prompt.

## Iteration notes
If the car becomes too polished, increase dust, wear, and travel use. If the road dominates too much, move the car closer and crop part of the scene.

## Variations to try
- Add a lone figure photographing the horizon.
- Change to dawn light with cooler shadows.
- Use a dusty station wagon, pickup, or motorcycle instead.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/desert-road-trip/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Desert Road Trip Still](../../results/photorealistic/desert-road-trip/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
