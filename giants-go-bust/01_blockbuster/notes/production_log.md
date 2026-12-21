# Production log: Blockbuster (video #1)

Times are Israel time (IST), 9 Dec 2026.

## Approvals
- 11:02: the parent relayed StavKing's approval of the topic, script v1 and frame style. Full production is approved. No upload, no messages, no purchases.

## TTS (narration)
- Engine: Chatterbox TTS 0.1.7 (MIT), on CPU with 8 threads. Voice cloned from the reference clip `audio/k_am_eric.wav`, which Kokoro-82M (Apache-2.0) generated with the am_eric voice.
- Settings: seed 7, reset before every shot; exaggeration 0.6; cfg_weight 0.45.
- Chunking: one WAV per shot (`audio/shots/Sxx.wav`), text from `audio/tts_items.json`.
- Speed benchmark (`audio/bench.json`): about 3-5x real time on CPU. That is acceptable, so I kept Chatterbox and did not fall back to plain Kokoro.
- resemble-perth watermarker: the native PerthImplicitWatermarker was not available, so the package fell back to its DummyWatermarker. No audible watermark is added.

### TTS-only wording tweaks
These change pronunciation only. Facts are unchanged, and the subtitles show the original script wording.
| Shot | Script text | Text sent to TTS |
|---|---|---|
| S21 | Warner Bros. | Warner Brothers |
| S51 | 7-Eleven | Seven-Eleven |
| S60 | Chapter 11 | Chapter Eleven |

## Images
- Tool: GenerateImage at 16:9. Raw output is 1280x720 JPEG, in `frames/raw/Sxx.jpg`, with the hash map in `frames/raw_map.txt`.
- The exact final prompt for every shot is in `frames/prompts_final.json`. Scenes reworded during production are in `frames/scenes_used_S47plus.tsv`, and the full prompts are also in prompts_final.json.
- **Style prefix revision (from S10/S14 onward):** the approved prefix said "...so the bottom third stays calmer for burned-in subtitles", and the model then painted fake gibberish subtitles into S10 and S14. I changed it to "...main subject in the upper two thirds, darker uncluttered foreground at the bottom ... Absolutely no text, no captions, no subtitles, no letters, no numbers, no real company logos or trademarks." The look (amber/teal, painterly, silhouettes) is unchanged.
- **Regenerated (rejects in `frames/rejected/`):**
  - S10 and S14: fake subtitles.
  - S18: legible "$200". Regenerated as a glowing warning lamp with no digits.
  - S52: pseudo-text stamps on envelopes. Regenerated with plain unprinted envelopes.
- **Scenes reworded vs. the original shot list** to avoid text or logos (the meaning is the same): S18, S24-S46 (listed in the summary below), S47-S76 (exact text in prompts_final.json).
- **Accepted minor items:**
  - Faint unreadable pseudo-text on VHS spines (S08) and on the laptop screen (S26).
  - Tiny painterly background faces (S04, S34, the S39 DVD covers). The face in S28 is a fictional fairy-tale mural.
  - Roman-numeral clock face (S57).
  - Unreadable scribbles on the plan wall (S58).
  - None of these show a real logo, real readable text or a recognizable real person.
- **Upscaling:** realesrgan-ncnn-vulkan cannot run here because the box has no Vulkan device. I used the same Real-ESRGAN model family (realesr-general-x4v3, BSD-3-Clause) in PyTorch on CPU (`tools/esrgan_cpu.py`), at x4, then Lanczos down to 1920x1080 (`frames/hd/`) and 2560x1440 Ken Burns masters (`frames/master/`).

## Music
- `music/make_music.py` is an original bed synthesized entirely in numpy/scipy: A-minor pad progression, sub bass, sparse bell plucks, filtered-noise air and algorithmic reverb. It uses no samples or third-party audio. The license is our own work, cleared for commercial use.
