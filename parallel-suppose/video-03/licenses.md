# Licenses & asset sources — video-03 (What If the Amazon Rainforest Vanished? Day 1 to 2050)

| Asset | Tool / source | License | Notes |
|---|---|---|---|
| Narration voice | Chatterbox TTS (Resemble AI): https://github.com/resemble-ai/chatterbox | MIT (commercial use OK) | Local CPU, same setup as video-01/02. No shots re-rendered (all 60 takes passed scoring). |
| Voice reference clip | Kokoro-82M, voice `am_eric`: https://huggingface.co/hexgrad/Kokoro-82M | Apache-2.0 (commercial use OK) | Synthetic voice; no real person cloned. |
| Music bed | Original, synthesized in numpy (music/make_music.py). New for this video: D minor, Dm–Bb–F–C / Dm–Bb–Gm–A, 9 s per chord, seed 47 | Own work | No third-party samples. |
| Scene images (60) | GenerateImage (Grok image generation) | xAI terms: user owns output; attribution requested | "Visuals created with Grok" is in the description. Prompts in prompts/scene01–60.txt. S30 and S32 were regenerated; the rejects are in frames/rejected/. Mark as altered/AI content at upload. |
| Thumbnail background | GenerateImage (Grok) | as above | Prompt in prompts/thumbnail.txt; base art frames/thumb_bg.jpg. |
| Thumbnail text | Rendered locally with PIL (tools/make_thumb_v03.py), Anton font | Anton: SIL OFL 1.1 | Two variants: thumbnail_rain.png ("THE RAIN / GOES TOO") and thumbnail_47.png ("UP TO 47% / BY 2050"). Text sits top-right, clear of the duration badge. No third-party images, logos or faces. |
| Upscaling | PIL Lanczos resampling (frames/hd, frames/master) | n/a | No third-party model. |
| Subtitle timing / QA | faster-whisper: https://github.com/SYSTRAN/faster-whisper | MIT | float32 compute. |
| Fonts | Noto Sans (subtitles, source captions), Roboto Condensed + Roboto Slab (chapter cards), Anton (thumbnail), all from Google Fonts | SIL OFL 1.1 | |
| Render | ffmpeg | LGPL/GPL tool (output not encumbered) | |

## Source notes
- Facts from NASA EO, WWF, Nature, PNAS, IPCC, Science Advances, EIA, WMO, INPE, Guinness and National Geographic are paraphrased or briefly attributed on screen (see sources.md A1–A29). No third-party images, video or audio are used.
- Data freshness (17 Dec 2026): INPE PRODES 2026 (3,335 km², −41.8%) and WMO State of Global Water Resources 2025 have since been published; see seo.md "Open decision".

Nothing was purchased and no paid sign-ups were made.
