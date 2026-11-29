# Anime Rainy Train Station

## Full prompt

```text
Atmospheric anime illustration of a quiet rural train station in the rain, a student waiting under the shelter with a transparent umbrella, reflections on platform stones, distant mountains softened by mist, soft cel-shaded color, gentle melancholy, detailed background art, cinematic wide shot, delicate lighting
```

## Best-fit models

- **Strong fit:** Midjourney niji mode, Flux, SDXL anime checkpoints
- **Also worth testing:** Animagine or other anime-tuned SDXL models
- **Model adaptation note:** For Midjourney, use `--niji` if available in your workflow. For SDXL, anime-specific checkpoints are usually much stronger than realism checkpoints.

## Style produced
Atmospheric background-focused anime illustration. The mood should be quiet and observational rather than action-heavy.

## Lighting notes
Rain diffuses light. Use soft cool ambient illumination with a few warm station lights. Reflections should be painterly, not photorealistic.

## Composition notes
Use a wide cinematic frame with the student small in the environment. Platform lines and shelter roof create depth.

## Keywords that matter
- `anime illustration`
- `rural train station`
- `transparent umbrella`
- `rain reflections`
- `distant mountains`
- `soft cel-shaded color`
- `detailed background art`
- `cinematic wide shot`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
photorealism, heavy cyberpunk neon, crowded platform, distorted face, extra limbs, readable fake signs, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use 16:9 landscape framing. Text signs often become gibberish, so ask for abstract signs or exclude readable text.

## Iteration notes
If the character dominates too much, emphasize environment and wide shot. If color becomes neon, remove cyberpunk terms and keep rural mist palette.

## Variations to try
- Change season to winter snow.
- Make the train arriving with warm headlights.
- Use a sunset after-rain version.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/anime/rainy-train-station/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Anime Rainy Train Station](../../results/anime/rainy-train-station/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
