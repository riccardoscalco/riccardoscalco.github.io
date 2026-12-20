---
name: to-webp
description: Convert PNG or JPG images to WebP with cwebp. Use when the user asks to convert, compress or optimise an image for the site, or to make a WebP matching the size of another image.
---

# Convert an image to WebP

1. Read the size of the source, and of the reference image if one is given:

   ```bash
   sips -g pixelWidth -g pixelHeight <file>
   ```

2. Convert, writing the `.webp` next to the source with the same name:

   ```bash
   cwebp -q 80 -metadata icc <name>.png -o <name>.webp
   ```

   To shrink, add `-resize <width> 0` (height 0 keeps the proportions).

3. Check the result: size in pixels (`webpinfo`), weight against the source, and how it looks. Open the image and make sure text and thin lines are sharp; if not, raise `-q`.

4. Report the command used, the dimensions and the weight before and after.

## Rules

- Never upscale. If the source is smaller than the requested size, keep its own size.
- Never distort. If the requested size has different proportions, say so and ask before converting.
- If the `.webp` already exists, ask before overwriting it.
- Leave the source file untouched, and don't update the HTML unless asked.
- If no page references the source file, point out that it can stay out of the commit.
