---
name: ai-product-photography
description: "Generate professional AI product photography and commercial images. Models: FLUX, Nano Banana 2.1, Grok Imagine 2.0, Seedream 5.5 for product shots, lifestyle images, mockups. Capabilities: studio lighting, lifestyle scenes, packaging, e-commerce photos. Use for: e-commerce, Amazon listings, Shopify, marketing, advertising, mockups. Triggers: product photography, product shot, commercial photography, e-commerce images, amazon product photo, shopify images, product mockup, studio product shot, lifestyle product image, advertising photo, packshot, product render, product image ai"
allowed-tools: Bash(maku *)
---

> **Install the maku CLI skill:** `npx skills add belt-sh/cli`

# AI Product Photography

Generate professional product photography via [inference.sh](https://inference.sh) CLI.

![AI Product Photography](https://cloud.inference.sh/app/files/u/4mg21r6ta37mpaz6ktzwtt8krr/01kg0v0nz7wv0qwqjtq1cam52z.jpeg)

## Quick Start

> Requires inference.sh CLI (`maku`). [Install instructions](https://raw.githubusercontent.com/inference-sh/skills/refs/heads/main/cli-install.md)

```bash
maku login

# Generate product shot
maku app run pruna/flux-dev --input '{
  "prompt": "Professional product photo of wireless earbuds on white surface, soft studio lighting, commercial photography, high detail"
}'
```


## Available Models

| Model | App ID | Best For |
|-------|--------|----------|
| FLUX Dev | `pruna/flux-dev` | High quality, detailed |
| P-Image | `pruna/p-image` | Fast iterations |
| Nano Banana 2.1 | `google/gemini-nano-banana-2-1` | Photorealistic |
| Grok Imagine 2.0 | `xai/grok-imagine-image-2-0` | Creative variations |
| Seedream 5.5 | `bytedance/seedream-5-5` | Commercial quality |

## Product Photography Styles

### Studio White Background

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Product photography of a luxury watch on pure white background, professional studio lighting, sharp focus, e-commerce style, high resolution"
}'
```

### Lifestyle Context

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Lifestyle product photo of coffee mug on wooden desk, morning sunlight through window, cozy home office setting, Instagram aesthetic"
}'
```

### Hero Shot

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Hero product shot of smartphone floating at angle, dramatic lighting, gradient background, tech advertising style, premium feel"
}'
```

### Flat Lay

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Flat lay product photography of skincare products arranged aesthetically, marble surface, eucalyptus leaves as props, beauty brand style"
}'
```

### In-Use / Action

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Action shot of running shoes mid-stride, motion blur background, athletic lifestyle, Nike advertisement style"
}'
```

## Product Categories

### Electronics

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Professional product photo of wireless headphones, matte black finish, floating on dark gradient background, rim lighting, tech product photography"
}'
```

### Fashion / Apparel

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Fashion product photography of leather handbag, studio setting, soft shadows, luxury brand aesthetic, Vogue style"
}'
```

### Beauty / Cosmetics

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Beauty product photography of lipstick with color swatches, clean white background, soft lighting, high-end cosmetics advertising"
}'
```

### Food & Beverage

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Food photography of craft beer bottle with condensation, rustic wooden table, warm lighting, artisanal brand aesthetic"
}'
```

### Home & Furniture

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Interior product photo of modern armchair in minimalist living room, natural lighting, Scandinavian design style, lifestyle context"
}'
```

### Jewelry

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Jewelry product photography of diamond ring, black velvet surface, dramatic spotlight, sparkle and reflection, luxury advertising"
}'
```

## Lighting Techniques

### Soft Studio Light

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Product photo with soft diffused studio lighting, minimal shadows, clean and professional, commercial photography"
}'
```

### Dramatic / Rim Light

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Product photo with dramatic rim lighting, dark background, glowing edges, premium tech aesthetic"
}'
```

### Natural Window Light

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Product photo with natural window light, soft shadows, lifestyle setting, warm and inviting"
}'
```

### Hard Light / High Contrast

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Product photo with hard directional lighting, strong shadows, bold contrast, editorial style"
}'
```

## E-Commerce Templates

### Amazon Main Image

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Amazon product listing main image, pure white background RGB 255 255 255, product fills 85% of frame, professional studio lighting, no text or graphics"
}'
```

### Amazon Lifestyle Image

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Amazon lifestyle product image, product in natural use context, relatable setting, shows scale and use case"
}'
```

### Shopify Hero

```bash
maku app run pruna/flux-dev --input '{
  "prompt": "Shopify hero banner product image, lifestyle context, space for text overlay on left, premium brand aesthetic"
}'
```

## Batch Generation

```bash
# Generate multiple angles
PRODUCT="luxury watch"
ANGLES=("front view" "45 degree angle" "side profile" "detail shot of face")

for angle in "${ANGLES[@]}"; do
  maku app run pruna/flux-dev --input "{
    \"prompt\": \"Professional product photography of $PRODUCT, $angle, white background, studio lighting\"
  }" > "product_${angle// /_}.json"
done
```

## Post-Processing Workflow

```bash
# 1. Generate base product image
maku app run pruna/flux-dev --input '{
  "prompt": "Product photo of headphones..."
}' > product.json

# 2. Upscale for high resolution
maku app run falai/topaz-image-upscaler --input '{
  "image": "<product-url>",
  "upscale_factor": 2
}' > upscaled.json

# 3. Remove background if needed
maku app run infsh/birefnet --input '{
  "image": "<upscaled-url>"
}' > cutout.json
```

## Prompt Formula

```
[Product Type] + [Setting/Background] + [Lighting] + [Style] + [Technical]
```

### Examples

```
"Wireless earbuds on white marble surface, soft studio lighting, Apple advertising style, 8K, sharp focus"

"Sneakers floating on gradient background, dramatic rim lighting, Nike campaign aesthetic, commercial photography"

"Skincare bottle with water droplets, spa setting with stones, natural lighting, luxury beauty brand style"
```

## Best Practices

1. **Consistent style** - Match brand aesthetic across all images
2. **High resolution** - Use quality models, upscale if needed
3. **Multiple angles** - Generate front, side, detail views
4. **Context matters** - Lifestyle images convert better than plain white
5. **Props and staging** - Add relevant props for visual interest
6. **Lighting consistency** - Same lighting style across product line

## Related Skills

```bash
# Image generation models
npx skills add inference-sh/skills@ai-image-generation

# FLUX specific
npx skills add inference-sh/skills@flux-image

# Image upscaling
npx skills add inference-sh/skills@image-upscaling

# Background removal
npx skills add inference-sh/skills@background-removal

# Full platform skill
npx skills add inference-sh/skills@infsh-cli
```

Browse all image apps: `maku app list --category image`

