---
name: hz
description: Generate photorealistic fashion try-on cutouts from either exactly three user-provided images or a batch folder of image sets. Use when the user uploads/references three images, or provides a folder containing images named like 衣服参考图1, 模特姿势1, and 脸部参考图1, and asks to merge, combine, try on clothing, swap face identity, create e-commerce model product photos, batch-generate matching composites, remove/cut out backgrounds, save transparent outputs, or generate final dressed model cutouts into 已换装抠图.
---

# HZ

## Overview

Create photorealistic fashion e-commerce cutouts from three fixed image roles:

- clothing reference
- model pose/composition base
- face identity reference

Support two modes:

- **Single set mode:** the user supplies exactly three images.
- **Batch folder mode:** the user supplies a folder containing multiple numbered sets.

Important: generate the final dressed model cutout in one image-generation pass whenever possible. Do not first generate a full-background image and then run a second background-removal generation unless the user explicitly asks for both versions or the first result failed to produce transparency/cutout quality.

## Input Roles

- **Image 1 / clothing reference / 衣服参考图N:** Use for garment color, silhouette, collar, sleeve length, button/placket details, logo/embroidery placement, fabric texture, and overall fit.
- **Image 2 / model pose / 模特姿势N:** Use for pose, body proportions, camera angle, crop, accessories, bottoms, shoes, socks, bags, and styling not explicitly replaced.
- **Image 3 / face reference / 脸部参考图N:** Use for facial features, skin tone, expression, hair shape/color, bangs, and visible head identity while matching the model pose image's angle, scale, and lighting.

If the user gives local file paths instead of inline images, inspect the images first so they are visible in context before using `image_gen`.

## Single Set Workflow

1. Confirm there are three usable images and assign them to the fixed roles above in the same order the user specified unless the user clearly labels them differently.
2. Treat the task as `compositing`, `identity-preserve`, and `transparent cutout` image editing.
3. Call the built-in `image_gen` tool once with a structured prompt that requests both the clothing/face replacement and transparent-background cutout.
4. Preserve the pose image's pose and styling aggressively. Replace only the upper garment and visible face/head identity unless the user requests additional changes.
5. Save the generated final cutout into the requested or available output directory.
6. If the image-generation output has a non-transparent background or obvious background remnants, run one targeted correction prompt that says to preserve the existing dressed subject and remove only the background.

## Batch Folder Workflow

Use this workflow when the user provides a directory containing many images named with numbered roles such as:

- `衣服参考图1`, `衣服参考图2`, `衣服参考图3` ...
- `模特姿势1`, `模特姿势2`, `模特姿势3` ...
- `脸部参考图1`, `脸部参考图2`, `脸部参考图3` ...

Also accept close English equivalents such as `clothing reference 1`, `model pose 1`, and `face reference 1`.

1. List image files in the provided folder. Match common image extensions: `.jpg`, `.jpeg`, `.png`, `.webp`, `.bmp`, `.tif`, `.tiff`.
2. Parse the trailing number from each filename and build sets by number. For each number `N`, require one clothing reference, one model pose, and one face reference.
3. If some numbers are incomplete, report the missing roles and skip only those incomplete sets. Continue with complete sets unless the user asked to stop on errors.
4. Create a single output folder named `M月D日换装` in a directory Codex can write to. Inside it, create only one result subfolder:
   - `已换装抠图`
5. For each complete set, inspect or load the three images, then call `image_gen` once using the cutout prompt pattern below. Use the model pose image as the pose and styling base.
6. Save or copy each generated image into `已换装抠图` with a stable filename. Prefer `已换装抠图N.png`, where `N` is the matched set number. If a file already exists, avoid overwriting unless the user explicitly requested overwrite; use `已换装抠图N-2.png`, `已换装抠图N-3.png`, etc.
7. At the end, summarize counts: complete sets found, cutout images saved, skipped incomplete sets, and any failures. Provide the final output directory path.

## Batch Pairing Rules

- Pair by the same trailing number, not by sort order alone.
- Ignore existing output folders when scanning inputs.
- Preserve user files. Do not delete or move originals.
- If filenames have spaces, punctuation, or extensions after the number, still parse the final numeric group before the extension.
- If multiple files match the same role and number, choose the most recently modified file and mention the ambiguity in the final summary.

## Output Handling

Generated images from `image_gen` may be saved to a default generated-images directory. Copy the generated result into the writable date folder under `已换装抠图`, leaving the original generated file in place.

Prefer PNG output so transparency is preserved. If the model cannot produce actual alpha transparency, request a clean isolated cutout on a solid white or neutral background only as a fallback and mention that transparency may need manual verification.

## Cutout Prompt Pattern

Use this structure and adapt details from the actual images:

```text
Use case: compositing and transparent-background fashion cutout
Asset type: photorealistic e-commerce dressed model cutout PNG
Primary request: Use Image #2 as the pose, body, styling, and accessory base. Replace the current upper garment with the garment from Image #1, adapting it naturally to the model's pose, body angle, perspective, and proportions. Replace the visible face/head identity with the model face from Image #3, preserving Image #3's facial features, hair, skin tone, and natural expression while matching Image #2's pose angle, scale, and lighting. Remove the entire background in the same generation and output only the dressed model/person as an isolated cutout on a transparent background.
Input images: Image #1 is the clothing reference; Image #2 is the pose, styling, composition, accessories, and lower-body base; Image #3 is the face identity reference.
Subject: the model from Image #2 wearing the garment from Image #1 with the face/head identity from Image #3.
Style/medium: photorealistic fashion e-commerce photography, realistic fabric drape and body fit, clean product cutout.
Composition/framing: preserve Image #2's pose, camera angle, body proportions, crop, and all styling not explicitly replaced.
Lighting/mood: match Image #2's lighting and shadows on the subject, but do not keep the background.
Materials/textures: keep Image #1 garment details recognizable: color, collar/neckline, sleeves, placket/buttons, logos/embroidery if visible, fabric texture, silhouette, and fit.
Cutout constraints: transparent background; preserve the complete person, hair edges, hands, shoes, clothing hems, bags, held props, accessories, and realistic occlusions. Remove walls, floors, furniture, streets, studio backdrops, captions, shadows detached from the person, and all background objects.
Avoid: extra text, watermark, subtitles, background remnants, floor shadows, distorted limbs, duplicated faces, mismatched skin tone, pasted-on clothing, incorrect garment color, missing garment details, changed accessories, or unrealistic fabric folds.
```

## Quality Checklist

- Garment identity from the clothing reference is recognizable after adapting to the pose.
- Pose, crop, accessories, bottoms, footwear, bags, and held props from the model pose image remain stable.
- Face/head identity from the face reference is recognizable and naturally integrated.
- The final output is a single dressed-model cutout, preferably transparent PNG.
- Lighting, shadows on the subject, scale, and occlusions are coherent.
- No unwanted text, watermark, duplicated body parts, severe artifacts, or background remnants are introduced.
- Batch outputs are saved only in `已换装抠图` inside the writable `M月D日换装` folder.
