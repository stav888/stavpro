# Licenses & asset sources — video-04 (What If Every Mosquito Disappeared? From Day 1 to 1 Year)

| Asset | Tool / source | License | Notes |
|---|---|---|---|
| Narration voice | Chatterbox TTS (Resemble AI): https://github.com/resemble-ai/chatterbox | MIT (commercial use OK) | Local CPU, same setup as video-01/02/03 (SEED=7). Re-rendered: S01 (hook timing, SEED=42) and S23 ("mapped", SEED=11). Originals kept in audio/shots_orig_seed7/; candidates in audio/cand/. |
| Voice reference clip | Kokoro-82M, voice `am_eric`: https://huggingface.co/hexgrad/Kokoro-82M | Apache-2.0 (commercial use OK) | Synthetic voice; no real person cloned. |
| Music bed | Original, synthesized in numpy (music/make_music.py). New for this video: E minor, Em–C–G–D / Em–C–Am–B, 9 s per chord, seed 64 | Own work | No third-party samples. |
| Scene images (60) | GenerateImage (Grok image generation) | xAI terms: user owns output; attribution requested | "Visuals created with Grok" is in the description. Prompts in prompts/scene01–60.txt. S11 was regenerated (v1 had no visible mosquito); the reject is in frames/rejected/. Mark as altered/AI content at upload. |
| Thumbnail background | GenerateImage (Grok) | as above | Prompt in prompts/thumbnail.txt; base art frames/thumb_bg.jpg. |
| Thumbnail text | Rendered locally with PIL (tools/make_thumb_v04.py), Anton font | Anton: SIL OFL 1.1 | Two variants: thumbnail_634k.png ("634,000 / SAVED?") and thumbnail_pest.png ("NOT JUST / A PEST"). Text sits top-right, clear of the duration badge. No third-party images, logos or faces. |
| Upscaling | PIL Lanczos resampling (frames/hd, frames/master) | n/a | No third-party model. |
| Subtitle timing / QA | faster-whisper: https://github.com/SYSTRAN/faster-whisper | MIT | float32 compute. Take checks also used wav2vec2 phoneme model facebook/wav2vec2-lv-60-espeak-cv-ft (Apache-2.0), analysis only, not in the output. |
| Fonts | Noto Sans (subtitles, source captions), Roboto Condensed + Roboto Slab (chapter cards), Anton (thumbnail), all from Google Fonts | SIL OFL 1.1 | |
| Render | ffmpeg | LGPL/GPL tool (output not encumbered) | |

## Source notes
- Facts from CDC, Institut Pasteur, ASU Ask A Biologist, Britannica, Nature (Fang 2010, via Anchorage Daily News), Environmental Entomology, PNAS, Natural History Museum, Food Webs, WHO, World Mosquito Program, NEJM and Target Malaria are paraphrased or briefly attributed on screen (see sources.md M1–M30). No third-party images, video or audio are used.
- Fang 2010 (Nature) full text is paywalled; quotes come from the Anchorage Daily News article that quotes it (noted in sources.md).

Nothing was purchased and no paid sign-ups were made.
