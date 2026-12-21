# Licenses & asset sources — video-01 (What If Every Insect Vanished Tonight?)

| Asset | Tool / source | License | Notes |
|---|---|---|---|
| Narration voice | Chatterbox TTS 0.1.7 (Resemble AI) — https://github.com/resemble-ai/chatterbox | MIT (commercial use OK) | Run locally on CPU, seed 7, exaggeration 0.6, cfg 0.45. Same setup as StavKing's approved giants-go-bust pipeline (reused read-only). |
| Voice reference clip | Kokoro-82M, voice `am_eric` — https://huggingface.co/hexgrad/Kokoro-82M | Apache-2.0 (commercial use OK) | Synthetic voice; no real person cloned. |
| Music bed | Original, synthesized in numpy (music/make_music.py) | Own work | No third-party samples. |
| Scene images (56) + thumbnail background | GenerateImage (Grok image generation) | xAI terms: user owns output; attribution requested | Description must include "Images created with Grok". Prompts saved in prompts/. Mark video as altered/AI content at upload. |
| Upscaler | Real-ESRGAN realesr-general-x4v3 — https://github.com/xinntao/Real-ESRGAN | BSD-3-Clause | CPU PyTorch. |
| Subtitle timing | faster-whisper — https://github.com/SYSTRAN/faster-whisper | MIT | Word timestamps. |
| Fonts | Roboto / Noto Sans (subtitles), Anton (thumbnail) — Google Fonts | SIL OFL 1.1 | Burned into video / thumbnail. |
| Render | ffmpeg | LGPL/GPL tool (output not encumbered) | |

Nothing was purchased and no paid sign-ups were made.
