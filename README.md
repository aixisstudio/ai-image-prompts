# AI Image Prompts

**English** | [Français](README.fr.md) | [Español](README.es.md) | [中文](README.zh-CN.md) | [日本語](README.ja.md) | [Русский](README.ru.md)

A structured gallery of image-generation prompts for photorealism, illustration, 3D, anime, and product photography. Every prompt includes the complete text, model fit, lighting and composition rationale, important keywords, negative prompt guidance, iteration notes, and a reserved result slot.

## What this repository is for

Image prompting is not magic wording. Good results come from controlling subject, material, lighting, composition, style, and constraints. This repository treats each prompt as a reproducible design recipe rather than a one-line trick.

Use it to:

- copy complete prompts that already encode strong visual structure
- learn which words affect lighting, composition, and material realism
- adapt prompts across Midjourney, Flux, SDXL, and similar systems
- build a repeatable personal or team prompt library
- document generated results and settings over time

## Repository structure

```text
prompts/
  photorealistic/       # believable photography and natural environments
  illustration/         # editorial, vector, picture-book, poster, ink
  3d/                   # dioramas, claymation, product visualization, low-poly
  anime/                # atmospheric anime, sci-fi, slice-of-life, festivals
  product-photography/  # commercial-looking objects and controlled studio scenes
results/
  README.md             # how to add generated outputs and metadata
```

Every prompt file follows the same template:

1. full prompt text
2. best-fit models
3. style produced
4. lighting notes
5. composition notes
6. keywords that matter
7. negative prompt or exclusions
8. parameters and settings
9. iteration notes
10. variations
11. result slot
12. licensing and provenance checklist

## Quick start

1. Pick a style category below.
2. Open a prompt file and copy the full prompt.
3. Adapt the parameter syntax to your model.
4. Generate several candidates rather than judging the first output.
5. Inspect anatomy, architecture, product geometry, hands, text, and reflections.
6. Save the selected image under the matching `results/` directory if you want to build the gallery.

## Model notes

### Midjourney

- Parameters such as `--ar`, `--style raw`, `--stylize`, and `--no` belong after the prompt text.
- Version behavior changes over time. Pin a version explicitly when reproducibility matters instead of relying on a changing default.
- `--style raw` is often useful when you want less built-in visual opinion, especially for photography and products.
- Niji modes or anime-focused variants are generally a better fit for anime prompts than photorealistic defaults, when available in your interface.

### Flux

- Flux-family models often respond well to coherent natural-language scene descriptions.
- Keep the prompt structured: subject first, environment second, lighting and style later.
- Avoid stuffing contradictory style terms. Flux is usually better served by clear intent than long keyword noise.

### SDXL and local diffusion workflows

- Checkpoint choice matters as much as prompt wording. Use realism checkpoints for photography, anime checkpoints for anime, and illustration or 3D checkpoints where appropriate.
- Negative prompts are commonly supported by local interfaces and can reduce artifacts, but they do not guarantee correctness.
- Resolution, sampler, steps, guidance scale, seed, and LoRAs all affect reproducibility. Record them in metadata.

### Text in images

Most image models remain unreliable for exact typography unless specifically designed or configured for it. For professional work, generate clean artwork with blank label or poster areas and add typography in design software.

## Prompt anatomy

A strong image prompt usually contains these layers:

1. **Subject**: the object, person, creature, or scene anchor.
2. **Action or state**: what is happening or what condition the subject is in.
3. **Environment**: place, weather, background, and depth cues.
4. **Composition**: camera distance, angle, crop, arrangement, or negative space.
5. **Lighting**: light source, direction, color, contrast, and atmospheric behavior.
6. **Material and texture**: wood, glass, cloth, paper grain, fur, metal, dust, wear.
7. **Style**: photography, editorial illustration, anime background art, 3D render, and so on.
8. **Constraints**: no text, unbranded packaging, realistic anatomy, limited palette.

When a generation fails, identify which layer failed. Do not randomly add more adjectives.

## Gallery index

The entries below link to complete prompt files. Each entry summarizes the visual goal and the most important control lever.

## Photorealistic

Prompts that aim for believable photographs, real materials, natural light, and plausible environments.

### 1. [Foggy Lighthouse Editorial](prompts/photorealistic/foggy-lighthouse-editorial.md)

**Prompt intent:** Moody editorial realism with a subdued coastal color palette. The image should feel like a magazine photograph rather than a fantasy landscape.

**Lighting lever:** The lighting is overcast and diffuse. There should be no hard sun or theatrical spotlight. Fog becomes the main lighting modifier, softening edges and compressing contrast.

**Composition lever:** Use the lighthouse as a vertical anchor slightly off-center. Let the cliff create diagonal leading lines. Negative space in the fog is important because it creates isolation.

**Keywords to preserve:** `weathered lighthouse`, `basalt cliff`, `dense coastal fog`, `muted blue-gray palette`

### 2. [Artisan Baker Environmental Portrait](prompts/photorealistic/artisan-baker-portrait.md)

**Prompt intent:** Documentary environmental portraiture. The person should feel embedded in a real workplace rather than posed in a studio.

**Lighting lever:** Warm directional window light should model the face and hands. Cool ambient shadow keeps the scene believable. Flour dust can catch light if the model supports subtle atmospheric detail.

**Composition lever:** Frame subject at medium distance with hands and dough prominent. Use shallow depth of field but keep enough environment sharp to communicate bakery context.

**Keywords to preserve:** `environmental portrait`, `flour-dusted bakery`, `wooden counter`, `warm window light`

### 3. [Rainy City Crosswalk](prompts/photorealistic/rainy-city-crosswalk.md)

**Prompt intent:** Cinematic but believable street photography. The image should look captured rather than rendered as a concept-art city.

**Lighting lever:** Neon and traffic lights are practical light sources. Rain creates reflection and diffusion. Keep contrast moderate so the wet ground does not turn into a mirror-perfect fantasy surface.

**Composition lever:** Use the crosswalk stripes as strong diagonals. Pedestrians should be layered at different depths. Reflections in the lower third create visual density.

**Keywords to preserve:** `rain-soaked crosswalk`, `umbrellas`, `wet asphalt reflections`, `storefront neon`

### 4. [Mountain Cabin at Blue Hour](prompts/photorealistic/mountain-cabin-blue-hour.md)

**Prompt intent:** Quiet high-end landscape photography with a believable balance between cold environment and warm human shelter.

**Lighting lever:** Blue-hour ambient light dominates the landscape, while one warm window provides contrast. Avoid full daylight or strong golden-hour sun because the color tension is the point.

**Composition lever:** Place the cabin low in the frame and let the peaks create layered depth. The frozen lake can occupy the foreground with subtle reflection or texture.

**Keywords to preserve:** `timber cabin`, `frozen alpine lake`, `blue hour`, `warm window light`

### 5. [Desert Road Trip Still](prompts/photorealistic/desert-road-trip.md)

**Prompt intent:** Editorial travel realism with a narrative prop. The car and map suggest a story without requiring people.

**Lighting lever:** Late afternoon sunlight creates long but not extreme shadows. Heat shimmer softens distant forms. Dust on the vehicle should interact naturally with light.

**Composition lever:** Position the car in the left or right third and use the empty highway as a leading line. The open door and map create a focal triangle.

**Keywords to preserve:** `vintage road-trip car`, `empty desert highway`, `paper map on hood`, `heat shimmer`

### 6. [Red Fox in Falling Snow](prompts/photorealistic/wildlife-fox-snow.md)

**Prompt intent:** Realistic wildlife photography with a quiet winter mood. The fox should look wild and alert, not posed like a mascot.

**Lighting lever:** Overcast winter light is soft and even. Breath vapor and falling snow need subtle contrast against the darker evergreen background.

**Composition lever:** Use shallow depth of field and negative space ahead of the fox's gaze. Telephoto compression can layer trees into a soft background.

**Keywords to preserve:** `red fox`, `falling snow`, `breath visible`, `winter forest`

### 7. [Morning Workspace Interior](prompts/photorealistic/interior-morning-workspace.md)

**Prompt intent:** Warm minimalist interior photography. The scene should feel inhabited but uncluttered, closer to an editorial interiors shoot than a sterile render.

**Lighting lever:** Soft morning light through blinds is the central visual device. Shadows should be directional, gentle, and physically consistent across the desk and floor.

**Composition lever:** Use a slight diagonal view across the desk. Keep negative space in the frame. Objects should be few, purposeful, and scaled correctly.

**Keywords to preserve:** `minimalist workspace`, `large window`, `soft morning light`, `shadows through blinds`

## Illustration

Prompts for editorial, vector, picture-book, scientific, poster, and inked illustration styles.

### 1. [Editorial Climate Illustration](prompts/illustration/editorial-climate-illustration.md)

**Prompt intent:** Editorial conceptual illustration: clear metaphor, controlled palette, and polished negative space rather than literal realism.

**Lighting lever:** Lighting is not the primary realism cue. Use broad tonal separation and translucent overlaps to create depth while retaining flat illustration language.

**Composition lever:** Place the skyline centrally with foreground figures for scale. Translucent leaf-shield shapes should frame rather than obscure the city.

**Keywords to preserve:** `conceptual editorial illustration`, `layered translucent shields`, `leaf shapes`, `limited palette`

### 2. [Flat Vector Teamwork Scene](prompts/illustration/flat-vector-teamwork.md)

**Prompt intent:** Modern flat vector editorial illustration. It should reproduce well at small sizes and avoid painterly detail.

**Lighting lever:** Lighting is represented through color blocks, not realistic shadows. Use minimal soft shadows only to separate overlapping shapes.

**Composition lever:** Arrange figures around the table in a triangular composition. The puzzle should be the visual center, with each person holding a distinct piece.

**Keywords to preserve:** `flat vector illustration`, `diverse small team`, `geometric puzzle`, `bold simplified shapes`

### 3. [Children Book Forest Walk](prompts/illustration/childrens-book-forest.md)

**Prompt intent:** Picture-book illustration with warmth, tactile texture, and simplified forms. It should feel hand-made rather than digitally glossy.

**Lighting lever:** Soft diffused forest light filters through foliage. Use gentle warm highlights rather than dramatic contrast. Atmospheric depth can be created with layered watercolor washes.

**Composition lever:** Place child and fox small within a larger forest environment to emphasize wonder. The path should curve through the frame as a soft leading line.

**Keywords to preserve:** `children's book illustration`, `patient fox`, `mossy forest path`, `watercolor texture`

### 4. [Botanical Science Plate](prompts/illustration/botanical-science-plate.md)

**Prompt intent:** Vintage scientific plate with precise observation and archival print character. Accuracy of plant structure matters more than decorative abundance.

**Lighting lever:** Lighting is implied through linework and hand coloring. Keep shadows minimal and controlled so morphology remains clear.

**Composition lever:** Arrange plant components in a vertical plate layout with roots below and blossom detail offset to one side. Negative space supports legibility.

**Keywords to preserve:** `botanical science illustration`, `roots leaves blossoms seed pod`, `precise linework`, `hand-colored engraving`

### 5. [Lisbon Travel Poster](prompts/illustration/travel-poster-lisbon.md)

**Prompt intent:** Mid-century travel poster with geometric simplification and screen-print texture. It should feel designed, not merely illustrated.

**Lighting lever:** Lighting is represented by broad sunlight planes and shadow shapes. Keep shadows graphic and consistent rather than painterly.

**Composition lever:** Use the steep street as a diagonal. The tram creates a strong focal object, while rooftops and river create layered horizontal bands.

**Keywords to preserve:** `mid-century travel poster`, `Lisbon`, `yellow tram`, `steep tiled street`

### 6. [Isometric Neighborhood Illustration](prompts/illustration/isometric-neighborhood.md)

**Prompt intent:** Clean isometric vector-like illustration. The scene should feel like a thoughtful urban-design diagram with playful detail.

**Lighting lever:** Lighting is soft and diagrammatic. Mild shadows help separate buildings but should not overwhelm the flat graphic structure.

**Composition lever:** Use a true isometric projection or near-isometric grid. Compose the block corner-to-corner with clear sidewalks and visual rhythm across repeated architectural forms.

**Keywords to preserve:** `isometric illustration`, `walkable neighborhood block`, `small shops`, `rainwater garden`

### 7. [Ink Comic Noir Alley](prompts/illustration/ink-comic-noir.md)

**Prompt intent:** Graphic novel noir illustration with strong black masses and controlled line work. It should look hand-inked, not like a grayscale photo.

**Lighting lever:** A single practical lamp should create hard-edged contrast. Rain streaks can catch light but should not turn into uniform white noise.

**Composition lever:** Use a strong diagonal from the alley and place the detective at a rule-of-thirds point. Large black negative space creates tension.

**Keywords to preserve:** `black-and-white ink comic`, `detective`, `narrow alley`, `rain streaks`

## 3D

Prompts for dioramas, claymation, product visualization, low-poly scenes, and polished render aesthetics.

### 1. [Isometric Smart Home Cutaway](prompts/3d/isometric-smart-home.md)

**Prompt intent:** Polished architectural diorama or explainer render. It should communicate systems clearly while remaining visually appealing.

**Lighting lever:** Soft studio lighting keeps the cutaway readable. Warm interior practicals contrast with neutral exterior light, but shadows should remain gentle.

**Composition lever:** Use an isometric cutaway with roof partially open. Arrange energy systems around the edges so each is visible without crowding the rooms.

**Keywords to preserve:** `isometric 3D cutaway`, `energy-efficient smart home`, `rooftop solar panels`, `heat pump`

### 2. [Miniature Rocket Workshop](prompts/3d/miniature-rocket-workshop.md)

**Prompt intent:** Collectible miniature workshop with tactile materials and playful detail. It should resemble a carefully built physical model photographed in a studio.

**Lighting lever:** Warm practical lights inside the workshop create small pools of illumination. Overall soft studio lighting reveals textures without harsh shadows.

**Composition lever:** Use a slightly elevated three-quarter view. Place the rocket body as a central vertical or diagonal element and arrange workers in readable clusters.

**Keywords to preserve:** `miniature diorama`, `rocket assembly workshop`, `tiny engineers`, `modular rocket parts`

### 3. [Claymation Barista Character](prompts/3d/claymation-barista.md)

**Prompt intent:** Stop-motion clay miniature. Surfaces should be tactile, imperfect, and handmade rather than glossy CGI.

**Lighting lever:** Warm cafe lighting should feel like small practical lamps. Shadows can be soft and localized. Keep the scene cozy but physically plausible.

**Composition lever:** Frame the barista behind the counter with the cup in the foreground. Use shallow depth of field to make the scene feel photographed at miniature scale.

**Keywords to preserve:** `claymation-style 3D`, `barista character`, `latte art`, `handmade clay textures`

### 4. [Exploded View Headphones](prompts/3d/product-exploded-view-headphones.md)

**Prompt intent:** High-end industrial design visualization. Components should look intentionally arranged, clean, and mechanically plausible.

**Lighting lever:** Soft studio lighting with broad highlights across matte surfaces. Avoid colored neon unless the design language specifically calls for it.

**Composition lever:** Align all components along one axis with even spacing. The viewer should understand assembly order. Use a slight three-quarter perspective to reveal thickness.

**Keywords to preserve:** `technical 3D exploded view`, `wireless headphones`, `components separated`, `clean vertical axis`

### 5. [Glass Abstract Sculpture](prompts/3d/glass-abstract-sculpture.md)

**Prompt intent:** Gallery-quality abstract object render. The emphasis is material, light transmission, and elegant form rather than narrative.

**Lighting lever:** Soft studio HDRI lighting should create long specular highlights. Caustics on the pedestal add realism but should be subtle rather than rainbow-heavy.

**Composition lever:** Center the sculpture with generous negative space. Interlocking ribbons should overlap at varied depths, creating layered transparency.

**Keywords to preserve:** `translucent glass ribbons`, `interlocking curved forms`, `stone pedestal`, `internal bubbles`

### 6. [Low-Poly Floating Island](prompts/3d/low-poly-island.md)

**Prompt intent:** Polished low-poly game art. Forms should be simplified but intentional, with crisp silhouettes and cohesive palette.

**Lighting lever:** Gentle ambient lighting is enough. Slight directional light can reveal facets, but heavy realism would undermine the style.

**Composition lever:** Center the island with the underside tapering downward. Use the waterfall as a vertical counterweight and the path as a visual guide around the island.

**Keywords to preserve:** `low-poly 3D`, `floating island`, `tiny lighthouse`, `waterfall`

### 7. [Robotic Gardener Greenhouse](prompts/3d/robotic-gardener.md)

**Prompt intent:** Optimistic near-future product or editorial render. The robot should feel functional and approachable, not humanoid or uncanny.

**Lighting lever:** Warm sunlight through greenhouse glass creates soft directional light and gentle haze. Watering mist can catch the light subtly.

**Composition lever:** Place robot slightly off-center among seedling trays. The greenhouse structure should frame the scene without overwhelming it.

**Keywords to preserve:** `small robotic gardener`, `glass greenhouse`, `rounded utility robot`, `articulated arms`

## Anime

Prompts for atmospheric anime scenes, background art, slice-of-life, sci-fi, and festival environments.

### 1. [Anime Rainy Train Station](prompts/anime/rainy-train-station.md)

**Prompt intent:** Atmospheric background-focused anime illustration. The mood should be quiet and observational rather than action-heavy.

**Lighting lever:** Rain diffuses light. Use soft cool ambient illumination with a few warm station lights. Reflections should be painterly, not photorealistic.

**Composition lever:** Use a wide cinematic frame with the student small in the environment. Platform lines and shelter roof create depth.

**Keywords to preserve:** `anime illustration`, `rural train station`, `transparent umbrella`, `rain reflections`

### 2. [Magical Library Interior](prompts/anime/magical-library.md)

**Prompt intent:** Painterly anime fantasy interior with detailed background art and a clear sense of scale.

**Lighting lever:** Use two light sources: cool moonlight through windows and warm candlelight. This complementary contrast creates depth and magic without clutter.

**Composition lever:** Let towering shelves create vertical rhythm. Place the small reader on the staircase to provide scale and a human focal point.

**Keywords to preserve:** `anime background art`, `magical library`, `towering shelves`, `floating candles`

### 3. [Cyberpunk Courier Motion](prompts/anime/cyberpunk-courier.md)

**Prompt intent:** High-energy cyberpunk anime action still. The rider should feel fast and integrated into a dense urban environment.

**Lighting lever:** Neon signs, headlights, and street reflections create colored rim light. Rain mist softens the background while preserving strong foreground contrast.

**Composition lever:** Use a low-angle diagonal composition. Motion lines and slight blur should direct the eye along the courier path rather than smearing the whole image.

**Keywords to preserve:** `anime illustration`, `bicycle courier`, `neon-lit megacity`, `rain mist`

### 4. [Slice-of-Life Kitchen Morning](prompts/anime/slice-of-life-kitchen.md)

**Prompt intent:** Warm slice-of-life anime interior. The appeal comes from ordinary details, steam, sunlight, and small signs of care.

**Lighting lever:** Morning sun through the window creates warm patches of light. Steam catches the light subtly. Shadows should remain soft and domestic.

**Composition lever:** Use a medium-wide interior view. The window and plants create depth while the pot and cat form secondary focal points.

**Keywords to preserve:** `slice-of-life anime`, `small apartment kitchen`, `morning sunlight`, `steam rising`

### 5. [Mecha Maintenance Bay](prompts/anime/mecha-maintenance-bay.md)

**Prompt intent:** Industrial sci-fi anime background art. The machine should feel heavy, maintained, and operational rather than a pristine toy.

**Lighting lever:** Use overhead industrial lights and small diagnostic lights. Lighting should reveal metal wear and scale without relying on excessive neon.

**Composition lever:** Use a wide shot with technicians distributed across platforms. Mechanical lines and scaffolding should lead toward the mecha torso or head.

**Keywords to preserve:** `anime sci-fi illustration`, `mecha maintenance bay`, `technicians on platforms`, `weathered humanoid machine`

### 6. [Festival Night Anime Scene](prompts/anime/festival-night.md)

**Prompt intent:** Festive slice-of-life anime scene with warm environmental storytelling and layered depth.

**Lighting lever:** Paper lanterns and stall lights are the primary light sources. Fireworks remain distant accents so they do not flatten the scene.

**Composition lever:** Use the street as a central perspective line. Lanterns form repeating overhead rhythm. Figures in yukata create scale and movement.

**Keywords to preserve:** `anime illustration`, `summer festival street`, `paper lanterns`, `food stalls with steam`

### 7. [Spirit Forest Traveler](prompts/anime/spirit-forest-traveler.md)

**Prompt intent:** Painterly anime fantasy environment with reverent atmosphere. The traveler should be small compared with the forest.

**Lighting lever:** Shafts of pale green light and tiny spirit glows create layered illumination. The shrine can catch a small warm highlight.

**Composition lever:** Use massive tree trunks as vertical framing devices. The path curves toward the shrine, while spirits form a trail of light.

**Keywords to preserve:** `anime fantasy illustration`, `glowing forest spirits`, `ancient moss-covered path`, `massive trees`

## Product photography

Prompts for commercial-looking product images with controlled lighting, composition, and blank branding areas.

### 1. [Luxury Watch Macro](prompts/product-photography/luxury-watch-macro.md)

**Prompt intent:** Premium commercial macro photography. The goal is controlled reflections, tactile materials, and precise focus rather than fantasy glow.

**Lighting lever:** Use strip-light style controlled reflections on the bezel and a soft key light across the dial. Reflections must follow the curved geometry.

**Composition lever:** Focus on crown and dial edge with shallow depth of field. Slate texture supports the product without competing with it.

**Keywords to preserve:** `luxury macro product photograph`, `unbranded mechanical wristwatch`, `dark slate`, `dial texture`

### 2. [Skincare Ingredient Still Life](prompts/product-photography/skincare-ingredient-still-life.md)

**Prompt intent:** Minimal wellness commercial photography. The image should feel clean, ingredient-led, and premium without medical claims.

**Lighting lever:** Soft daylight from one side produces gentle shadows and realistic glass refraction. Water droplets should be sparse and physically placed.

**Composition lever:** Place bottle slightly off-center with ingredients arranged in a loose diagonal. Negative space leaves room for marketing copy in layout.

**Keywords to preserve:** `unbranded amber glass skincare bottle`, `fresh botanical ingredients`, `water droplets`, `pale stone surface`

### 3. [Dynamic Sneaker Splash](prompts/product-photography/sneaker-dynamic-splash.md)

**Prompt intent:** Premium sports advertising image. Motion and energy should support product detail rather than obscure it.

**Lighting lever:** Studio strobes freeze the splash and create crisp edges. Accent lighting can add color but the shoe material should remain legible.

**Composition lever:** Use a diagonal shoe orientation and place the splash below or behind it. Keep the shoe as the sharpest object.

**Keywords to preserve:** `unbranded running sneaker`, `suspended midair`, `controlled splash`, `colored mist`

### 4. [Coffee Bag Cafe Scene](prompts/product-photography/coffee-bag-cafe-scene.md)

**Prompt intent:** Artisanal cafe product photography. The scene should feel warm, tactile, and believable rather than overly staged.

**Lighting lever:** Morning window light creates soft directional shadows. Steam can catch light, but too much steam becomes smoke or fog.

**Composition lever:** Place the coffee bag as the central vertical object, use beans in foreground for depth, and keep the cup soft in the background.

**Keywords to preserve:** `unbranded kraft paper coffee bag`, `cafe counter`, `roasted coffee beans`, `ceramic cup`

### 5. [Perfume Crystal Refraction](prompts/product-photography/perfume-crystal-refraction.md)

**Prompt intent:** High-end fragrance advertising with restrained luxury. Refraction should add intrigue without becoming a rainbow explosion.

**Lighting lever:** Controlled studio lighting creates crisp glass edges and small spectral highlights. Fine mist can soften background but should not hide the product.

**Composition lever:** Place bottle centrally or slightly off-center with crystal pieces leading toward it. Negative space supports luxury typography in post-production.

**Keywords to preserve:** `unbranded rectangular glass perfume bottle`, `fractured crystal pieces`, `refracted light`, `restrained rainbow highlights`

### 6. [Floating Tech Earbuds](prompts/product-photography/tech-earbuds-floating.md)

**Prompt intent:** Minimal consumer electronics advertising. The style sits between studio photography and polished industrial render.

**Lighting lever:** Soft diffuse studio light creates gentle shadows. Reflections should be restrained and should define curved surfaces without glare.

**Composition lever:** Use symmetrical or near-symmetrical spacing. Floating objects need consistent shadow placement so the arrangement feels intentional.

**Keywords to preserve:** `unbranded wireless earbuds`, `charging case`, `floating in clean white studio`, `soft shadows`

### 7. [Chocolate Texture Stack](prompts/product-photography/chocolate-texture-stack.md)

**Prompt intent:** Premium food advertising macro. Texture and controlled light should make the chocolate feel tactile without looking greasy or artificial.

**Lighting lever:** Warm side lighting reveals surface texture and broken edges. Shadows should be deep but not muddy. Avoid bright glossy light that makes chocolate look plastic.

**Composition lever:** Stack pieces in a stable low composition with the broken piece as focal point. Cocoa crumbs lead the eye around the base.

**Keywords to preserve:** `macro product photograph`, `stacked dark chocolate`, `broken piece`, `cocoa texture`

## Category guidance

### Photorealistic prompts

Photorealism depends on plausibility. Use real lighting behavior, plausible lens or camera language, natural material imperfections, and coherent environmental scale. Avoid stacking too many dramatic conditions at once. A real photograph rarely has perfect fog, neon, golden light, crisp motion, and flawless composition simultaneously.

Inspect:

- hands, fingers, ears, teeth, and eyes
- text and logos
- perspective lines and architectural geometry
- reflections and shadows
- object count and scale relationships

### Illustration prompts

Illustration quality comes from deliberate simplification. Specify palette, shape language, texture, and intended print context. Editorial illustrations need a conceptual metaphor. Picture-book illustrations need emotional tone and readable character shapes. Poster work benefits from bold geometry and separately added typography.

Inspect:

- whether the metaphor is readable
- whether the palette stayed limited
- whether texture supports or clutters the image
- whether fake text appeared
- whether the composition works at thumbnail size

### 3D prompts

3D prompting is often about material and construction. Decide whether you want a physically photographed miniature, a polished CGI render, claymation, low-poly game art, or technical visualization. These styles conflict if mixed carelessly.

Inspect:

- scale consistency
- joint and mechanism plausibility
- object intersection and floating artifacts
- material distinction between plastic, glass, clay, metal, and wood
- projection consistency for isometric scenes

### Anime prompts

Anime prompts benefit from specialized checkpoints or modes. Use language that distinguishes cel shading, painterly background art, cinematic framing, and slice-of-life atmosphere. Avoid living-artist name imitation; describe desired visual properties instead.

Inspect:

- line consistency and face structure
- hand and limb anatomy
- perspective in detailed architecture
- fake signage text
- crowd consistency

### Product photography prompts

Commercial product images require geometry control. Keep products unbranded unless you own the assets and are intentionally compositing real packaging. Blank labels are usually better than generated fake text. Lighting should describe the material: sharp controlled reflections for glossy objects, soft diffused light for matte objects.

Inspect:

- logo or label artifacts
- symmetry and mechanical geometry
- material reflections
- shadow consistency
- whether the product remains the sharpest object

## Iteration workflow

Use this loop instead of rewriting the whole prompt after every imperfect output:

1. **Generate a small batch.** Three to six candidates are usually enough to see variation.
2. **Classify the failure.** Subject, anatomy, composition, lighting, material, style, text, or model randomness.
3. **Change one control lever.** Adjust the smallest phrase responsible for the failure.
4. **Preserve what works.** Do not remove strong composition or lighting terms when fixing anatomy.
5. **Use seeds when available.** A fixed seed can help compare prompt edits, although seed behavior differs by system.
6. **Retouch selectively.** Inpainting is often better than endless full regeneration for local artifacts.

## Common failure modes and fixes

### The image is beautiful but generic

Add a specific visual constraint: exact time of day, unusual focal length, limited palette, precise object arrangement, or a narrative prop. Generic prompts create generic images because the model fills every unspecified slot with the most average answer.

### The image becomes too cinematic or dramatic

Remove words such as epic, dramatic, cinematic lighting, or highly detailed. Replace them with documentary, overcast, natural light, quiet, restrained, or ordinary realism.

### Hands, limbs, bicycles, or mechanical objects break

Reduce complexity. Move the object farther away, partially occlude difficult geometry, simplify the pose, or generate multiple candidates. No prompt phrase reliably guarantees correct anatomy.

### Fake text appears

Exclude readable text in the negative prompt. Ask for blank labels, abstract signage, or illegible marks. For professional output, add real typography afterward.

### Style and realism fight each other

Decide which is primary. For example, do not combine photorealistic, flat vector, watercolor, claymation, and cinematic render in one prompt unless you intentionally want a hybrid and know how to control it.

## Parameter reference

Parameter syntax differs by model and interface. These are common patterns, not universal commands.

| Control | Midjourney-style example | SDXL-style equivalent |
|---|---|---|
| Aspect ratio | `--ar 16:9` | set width and height directly |
| Negative prompt | `--no text, watermark` | negative prompt field |
| Stylization | `--stylize 250` | guidance scale, checkpoint, LoRA strength |
| Reproducibility | seed controls where supported | seed field |
| Raw photographic look | `--style raw` | realism checkpoint plus low stylization |

Always check the current documentation for your tool. Do not paste Midjourney parameters into a system that does not parse them.

## Contribution guide

### Add a new prompt

1. Choose the correct style directory.
2. Copy the structure of an existing prompt file.
3. Write a complete prompt that controls subject, environment, composition, lighting, and style.
4. Explain which keywords matter and why.
5. Add negative prompt guidance where useful.
6. Include model adaptation notes without claiming every model behaves identically.
7. Add at least three meaningful variations.
8. Open a pull request describing what visual problem the prompt solves.

### Add a generated result

1. Create a folder under `results/<style>/<slug>/` if it does not exist.
2. Save the selected image as `cover.png` or `cover.jpg`.
3. Add `metadata.json` with model, seed, settings, date, and edits when known.
4. Uncomment the image embed in the matching prompt file.
5. Confirm you have the right to distribute the output and any reference material.

### Quality bar

Strong contributions are:

- visually specific
- model-aware but not dependent on one temporary parameter trick
- honest about failure modes
- technically inspectable
- free of fake brand marks and protected characters
- useful to someone learning how image prompts work

Weak contributions are:

- a long list of adjectives with no structure
- copied prompt spam from social media
- prompts that depend on celebrity or living-artist imitation
- product prompts with fake generated labels treated as final packaging
- outputs with no metadata or provenance

## Ethics and licensing

Image generation raises rights and provenance questions that differ by jurisdiction and platform. At minimum:

- Do not use a real person's likeness without permission.
- Do not imitate living artists by name. Describe properties such as palette, line, composition, and texture instead.
- Do not use protected characters, logos, or packaging for commercial work without rights.
- Record model and editing provenance when images are published.
- Do not present generated imagery as documentary evidence.

## License

MIT. See [LICENSE](LICENSE).

---
Maintained by [aixisstudio](https://github.com/aixisstudio).
