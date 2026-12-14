# SkySea brand asset prompts

Created with the built-in Imagegen tool. The profile artwork is a creative brand asset, not a technical diagram or evidence of model performance.

## Banner — current selection

Published file: `skysea-banner-final.png` (same final artwork as `skysea-banner.png`)

Edited using the built-in Imagegen tool to remove the subtitle and display only the exact word **SkySea**. The user explicitly requested replacement of the previous banner. The existing night-sky, ocean, constellation, and luminous wave composition is retained.

Use case: text-localization / precise-object-edit. Edit the provided SkySea profile banner. Make exactly these text changes: replace the large uppercase word with the exact mixed-case text "SkySea" (capital S, lowercase k y, capital S, lowercase e a); remove the entire smaller subtitle line completely, restoring the clean night-sky background where it was. The ONLY text anywhere in the image must be "SkySea". Keep it large, elegant, silver-white, legible and centrally placed in the same refined serif typographic style. Preserve the existing panoramic proportions and the same midnight navy starry sky, delicate constellation lines, luminous cyan ocean, calm horizon, flowing cyan wave-line, colors, lighting, depth, and overall composition. Do not add a subtitle, tagline, other words, logos, objects, borders, or watermarks. Keep the background opaque.

## Avatar — creative celestial ocean, current selection

File: `skysea-avatar-creative.png`

Created for SkySea's request for a richly detailed, imaginative profile picture. Generated with the built-in Imagegen tool; no personal likeness used.

Use case: logo-brand / stylized-concept. Asset type: a striking square profile portrait artwork for the creative AI builder identity SkySea, intended for a circular GitHub avatar. This is a new original image, not a variation of a simple monogram. Create an impossible sculptural ocean wave folding upward into a star-filled sky: a powerful luminous liquid-glass wave curls around a suspended celestial portal, and the inside of the curl becomes a deep indigo cosmos containing delicate star clusters and tiny orbital streams. The wave is partly transparent crystalline turquoise water, with intricate filigree-like foam, refracted cyan light, small suspended droplets that become stars, and a few beautiful violet iridescent edges. A small brilliant star or moonlike light at the portal's center gives the eye one clear focal point. The artwork should reward close inspection with surprising physical transitions between sea, sky, liquid glass, and light, while retaining one bold recognizable spiral-wave silhouette at small avatar size. Mood: ambitious explorer, imaginative, mysterious, refined and premium. Style: high-end surreal 3D editorial fantasy art with cinematic volumetric light, precise crafted detail and strong depth, not a stock icon. Composition: square, ideally 1024 by 1024 pixels, central sculpture fully inside the middle 75 percent with generous dark breathing room for circular cropping. Background: rich midnight navy, subtle indigo-violet atmospheric depth, only a few restrained distant stars, no busy scene or landscape. Palette: luminous cyan, deep ocean blue, violet accents and silver-white starlight. No words, letters, text, initials, typography, robots, brains, circuit-board clichés, human likenesses, faces, flat vectors, simple monograms, ordinary stock logos, UI, border, watermark, or unnecessary objects. Opaque dark background.

## GitHub avatar technical export

Selected upload file: `skysea-avatar-github.jpg`

The GitHub uploader rejected the selected creative PNG because it exceeded its 1 MB limit. This JPEG is an encoding of the exact selected `skysea-avatar-creative.png` artwork, not a new generation or creative edit. Dimensions and composition are unchanged at 1254 × 1254 pixels. ImageMagick encoded it at quality 95 with 4:4:4 chroma sampling and removed metadata. JPEG compression is lossy; the source PNG remains preserved.

Command:

```bash
magick skysea-avatar-creative.png -sampling-factor 4:4:4 -quality 95 -strip skysea-avatar-github.jpg
```

Verified file size: 671654 bytes, below 1,000,000 bytes.
