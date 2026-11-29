# Results Directory

Generated outputs belong here, organized by the same style and slug used in `prompts/`.

## Recommended structure

```text
results/
  photorealistic/
    foggy-lighthouse-editorial/
      cover.png
      metadata.json
```

## Recommended metadata

```json
{
  "model": "model or interface name",
  "model_version": "version if known",
  "prompt_file": "prompts/photorealistic/foggy-lighthouse-editorial.md",
  "seed": 12345,
  "aspect_ratio": "16:9",
  "generated_at": "YYYY-MM-DD",
  "notes": "what was edited, inpainted, upscaled, or rejected"
}
```

## Contribution rules

- Do not commit copyrighted reference images unless you have rights to distribute them.
- Do not commit outputs that imitate a living artist by name or use protected characters or logos.
- Prefer compressed web-resolution images for gallery display.
- Keep original generation settings in metadata when available.
- If the image was edited, inpainted, retouched, or composited, say so.
