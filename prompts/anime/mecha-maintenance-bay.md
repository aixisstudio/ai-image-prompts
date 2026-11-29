# Mecha Maintenance Bay

## Full prompt

```text
Detailed anime sci-fi illustration inside a mecha maintenance bay, technicians on platforms repairing a weathered humanoid machine, exposed mechanical joints, hanging cables, diagnostic lights, oil stains, industrial scaffolding, scale contrast between humans and machine, cinematic wide shot, muted industrial palette with selective warning-color accents
```

## Best-fit models

- **Strong fit:** SDXL anime checkpoints, Midjourney niji mode
- **Also worth testing:** Flux
- **Model adaptation note:** Mecha anatomy and perspective are complex. Anime checkpoints trained on mechanical subjects usually outperform general models.

## Style produced
Industrial sci-fi anime background art. The machine should feel heavy, maintained, and operational rather than a pristine toy.

## Lighting notes
Use overhead industrial lights and small diagnostic lights. Lighting should reveal metal wear and scale without relying on excessive neon.

## Composition notes
Use a wide shot with technicians distributed across platforms. Mechanical lines and scaffolding should lead toward the mecha torso or head.

## Keywords that matter
- `anime sci-fi illustration`
- `mecha maintenance bay`
- `technicians on platforms`
- `weathered humanoid machine`
- `exposed mechanical joints`
- `hanging cables`
- `industrial scaffolding`
- `scale contrast`

## Negative prompt or exclusions

Use these exclusions when your model or interface supports negative prompts:

```text
clean toy-like robot, photorealism, random weapons, unreadable control text, extra human limbs, impossible perspective, watermark
```

If negative prompts are not supported, phrase the exclusion positively in the main prompt or remove unwanted artifacts through inpainting.

## Parameters and settings
Use 16:9 landscape framing. Expect mechanical inconsistencies; choose generations where load-bearing joints and platforms are plausible.

## Iteration notes
If the machine is too clean, add wear, oil stains, panel gaps, and maintenance tools. If composition is cluttered, reduce the number of technicians.

## Variations to try
- Focus on a close-up of one technician inspecting a joint.
- Make the mecha non-humanoid and industrial.
- Create an emergency repair version with alarms.

## Result slot

No generated image is committed yet. To add one:

1. Save the selected result as `results/anime/mecha-maintenance-bay/cover.png`.
2. Optionally save the exact generation settings in `metadata.json` beside it.
3. Uncomment the image embed below.

<!--
![Mecha Maintenance Bay](../../results/anime/mecha-maintenance-bay/cover.png)
-->

## Licensing and provenance checklist

- Confirm you have the right to use any reference image or style reference.
- Record the model, interface, seed, and generation date in `metadata.json` when available.
- Do not use generated output as evidence of real product performance, scientific accuracy, or editorial fact.
- Avoid living-artist name mimicry. Describe visual properties instead.
