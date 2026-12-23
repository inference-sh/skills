# Discovering Apps

## Your Apps

```bash
maku app list
maku app list --search "flux"
maku app search "flux"
maku app list -l  # detailed
```

## Browse the Public Store

```bash
maku app list
```

## Pagination

```bash
maku app list --page 2
```

## Filter by Category

```bash
maku app list --category image
maku app list --category video
maku app list --category audio
maku app list --category text
maku app list --category other
```

## Search the Store

```bash
maku app search "flux"
maku app search "video generation"
maku app search "tts" -l
maku app search "image" --category image
```

Or use the flag form:

```bash
maku app list --search "flux"
maku app list --search "video generation"
maku app list --search "tts"
```

## Featured Apps

```bash
maku app list --featured
```

## Newest First

```bash
maku app list --new
```

## Detailed View

```bash
maku app list -l
```

Shows table with app name, category, description, and featured status.

## Save to File

```bash
maku app list --save apps.json
```

## Get App Details

```bash
maku app get falai/flux-dev-lora
maku app get falai/flux-dev-lora --json
```

Shows full app info including input/output schema.

## Popular Apps by Category

### Image Generation
- `falai/flux-dev-lora` - FLUX.2 Dev (high quality)
- `falai/flux-2-klein-lora` - FLUX.2 Klein (fastest)
- `infsh/sdxl` - Stable Diffusion XL
- `google/gemini-3-pro-image` - Gemini 3 Pro
- `xai/grok-imagine-image` - Grok image generation

### Video Generation
- `google/veo-3-1-fast` - Veo 3.1 Fast
- `google/veo-3-1` - Veo 3
- `bytedance/seedance-2-0` - Seedance 2.0
- `bytedance/seedance-2-0-fast` - Seedance 2.0 Fast
- `infsh/ltx-video-2` - LTX Video 2 (with audio)
- `bytedance/omnihuman-1-5` - OmniHuman avatar

### Audio
- `infsh/dia-tts` - Conversational TTS
- `falai/kokoro-tts` - Kokoro TTS
- `infsh/fast-whisper-large-v3` - Fast transcription
- `infsh/diffrythm` - Music generation

## Documentation

- [Browsing the Grid](https://inference.sh/docs/apps/browsing-grid) - Visual app browsing
- [Apps Overview](https://inference.sh/docs/apps/overview) - Understanding apps
- [Running Apps](https://inference.sh/docs/apps/running) - How to run apps
