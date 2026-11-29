# Rainy City Crosswalk

## Full prompt

```text
A rain-soaked city crosswalk at night, pedestrians with umbrellas reflected in wet asphalt, traffic lights and storefront neon softened by mist, documentary street photography, decisive moment, layered reflections, 35mm lens, high realism, natural motion blur, muted color with selective neon accents
```

## Best-fit models

- **Strong fit:** Midjourney, Flux
- **Also worth testing:** SDXL
- **Model adaptation note:** For Midjourney, use a wide aspect ratio and low-to-moderate stylization. For Flux, keep the prompt sentence coherent rather than stuffing unrelated camera terms.

## Style produced
Cinematic but believable street photography. The image should look captured rather than rendered as a concept-art city.

## Lighting notes
Neon and traffic lights are practical light sources. Rain creates reflection and diffusion. Keep contrast moderate so the wet ground does not turn into a mirror-perfect fantasy surface.

## Composition notes
Use the crosswalk stripes as strong diagonals. Pedestrians should be layered at different depths. Reflections in the lower third create visual density.

## Keywords that matter
- `rain-soaked crosswalk`
- `umbrellas`
- `wet asphalt reflections`
- `storefront neon`
- `documentary street photography`
- `35mm lens`
- `natural motion blur`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
empty street, cyberpunk exaggeration, impossible reflections, oversharpened CGI, readable fake signs, watermark, text
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
A wide 16:9 frame works well. If generating readable signs is not important, add instructions for abstract or illegible signage to reduce text artifacts.

## Iteration notes
If the output becomes cyberpunk concept art, remove neon-heavy wording or add ordinary city realism. If reflections are too clean, emphasize uneven asphalt and light mist.

## Variations to try
- Set the scene in Tokyo, London, or New York while keeping signage abstract.
- Use a lone pedestrian for a quieter image.
- Shift color palette toward teal and amber or monochrome.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/photorealistic/rainy-city-crosswalk/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Rainy City Crosswalk](../../results/photorealistic/rainy-city-crosswalk/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
