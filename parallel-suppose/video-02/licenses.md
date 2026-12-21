# Licenses & asset sources — video-02 (What If Every Coral Reef on Earth Vanished?)

| Asset | Tool / source | License | Notes |
|---|---|---|---|
| Narration voice | Chatterbox TTS (Resemble AI) — https://github.com/resemble-ai/chatterbox | MIT (commercial use OK) | Local CPU, exaggeration 0.6, cfg 0.45 (same setup as video-01). |
| Voice reference clip | Kokoro-82M, voice `am_eric` — https://huggingface.co/hexgrad/Kokoro-82M | Apache-2.0 (commercial use OK) | Synthetic voice; no real person cloned. |
| Music bed | Original, synthesized in numpy (tools/mix_audio.py pipeline, as video-01) | Own work | No third-party samples. |
| Scene images (60) | GenerateImage (Grok image generation) | xAI terms: user owns output; attribution requested | "Images created with Grok" in description. Prompts in prompts/scene01–60.txt. S58 regenerated (reject kept in frames/rejected/). Mark as altered/AI content at upload. |
| Thumbnail background | GenerateImage (Grok) | as above | Prompt in prompts/thumbnail.txt; text overlay added with PIL (tools/thumb_v02.py). |
| Upscaling | ffmpeg/PIL Lanczos resampling | — | Real-ESRGAN not used this time (CPU contention); no third-party model. |
| Subtitle timing / QA | faster-whisper — https://github.com/SYSTRAN/faster-whisper | MIT | float32 compute (int8 broken on this box). |
| Fonts | Noto Sans (subtitles, source captions), Roboto Condensed + Roboto Slab (chapter cards), Anton (thumbnail) — Google Fonts | SIL OFL 1.1 | |
| Render | ffmpeg | LGPL/GPL tool (output not encumbered) | |

## Source notes
- Leggat et al. 2019 (Current Biology, doi:10.1016/j.cub.2019.06.077): the finding is summarized from the official EurekAlert press release (8 Aug 2019) plus the Crossref record; the paper's full text was not read. On-screen wording is qualitative.
- Short factual quotes from NOAA/BGS/AIMS/GBRF/ICRI/IPCC pages are paraphrased or briefly attributed; no third-party images, video or audio used.

Nothing was purchased and no paid sign-ups were made.
