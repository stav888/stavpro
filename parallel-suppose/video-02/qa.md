# QA — video-02 "What If Every Coral Reef on Earth Vanished? From Day One to 500 Million Years"
QA date: 2026-12-17, 09:26–09:32 Israel time. File under test: final/video-02.mp4 (final encode PID 341651, started 09:18 after the make_subs/subs.ass updates, finished 09:25 with "FINAL OK" in work/asm.log).
md5: a797a714836bdd291ba501c7d1067d79

## Result: PASS (no blocking issues)

## 1. File / format (ffprobe)
- Video: H.264, 1920x1080, 30 fps (avg 30/1), yuv420p, 16,251 frames, 541.70 s
- Audio: AAC, 48 kHz, stereo, 541.67 s (A/V lengths match within 0.03 s)
- Duration: 541.70 s = 9:01.7 (inside the 5–20 min range)
- Size: 408,076,233 bytes (~389 MiB / 408 MB). Note: over GitHub's 100 MB per-file limit, so the backup needs a release asset, LFS, or chunks.
- Full decode test (`ffmpeg -i final/video-02.mp4 -f null -`): no errors.
- Black segments (blackdetect): none.

## 2. Loudness (EBU R128, ffmpeg ebur128)
- Integrated: **-14.0 LUFS** (target -14)
- Loudness range: 2.2 LU
- True peak: -3.3 dBFS (no clipping)

## 3. Hook (tools/asr_hook.py on the final audio, work/hook_final.log)
- Transcribed: "What if every coral reef on Earth died overnight, and the ocean barely seemed to notice?" (same with beam 5 and beam 1)
- First sentence is a question that doesn't answer itself. It starts at 0.33 s (subtitle) / ~0.41 s (speech onset) and the word "notice?" ends at 4.42 s (true spoken end 4.40 s). **First sentence finishes before 5 s: PASS.**
- Hook subtitle cue: 0.33–4.70 s.

## 4. Subtitle sync
### tools/qa_sync.py (energy-based speech onset/offset vs. subtitle cues, work/qasync_final.log)
| Point | Shot | Speech | Sub | Offset |
|---|---|---|---|---|
| START (hook) | S01 | 0.41 | 0.33 | -0.08 |
| CH1 | S05 | 31.26 | 31.10 | -0.16 |
| CH2 | S13 | 90.97 | 90.81 | -0.16 |
| CH3 | S21 | 150.91 | 150.75 | -0.16 |
| CH4 | S30 | 232.65 | 232.50 | -0.15 |
| CH5 | S39 | 308.22 | 308.05 | -0.17 |
| CH6 | S43 | 346.10 | 345.93 | -0.17 |
| CH7 | S49 | 401.75 | 401.59 | -0.16 |
| CH8 | S59 | 524.97 | 524.81 | -0.16 |
| END (S60 onset) | S60 | 533.96 | 533.88 | -0.08 |
| END (last word) | S60 | 538.54 | 538.61 | +0.08 |
- Shots with |offset| > 0.3 s: none. Max offset about 0.17 s (subtitles appear slightly before speech, which is acceptable).
- Loudest trimmed heads: about -46.5 dB relative peak or lower, so no speech was cut off.

### tools/qa.py (faster-whisper ASR on the final audio, work/qa_final.log)
- ASR first word matches the expected first word at every checkpoint except S60.
- Start offsets 0.02–0.36 s, end offsets 0.04–0.29 s.
- S60 shows asr_first_word "By" and offset 1.48 s. This is an ASR artefact: the previous cue (S59, 8:50.22–8:53.47) ends with "...and follow it, step by step.", and whisper put "By" at 532.4 s. The energy-based check above puts the real S60 onset at 533.96 s vs. subtitle 533.88 s (-0.08 s), so S60 is in sync.
- Per-cue subtitle onset check: max |sub-onset| 0.17 s.

## 5. Subtitle / title overlap (work/subs.ass)
- 136 Sub cues, 21 Src captions, 8 ChapNum + 8 ChapName events.
- Subtitle vs. chapter-title overlaps: **0**. Subtitle vs. subtitle overlaps: **0**.

## 6. Visual check (qa_shots/ refreshed from the final mp4 at 09:26; earlier shots moved to qa_shots/prev_0918/)
- Hook: hook_1.5, hook_3.0, hook_4.5, hook_7.5, hook_12.0. The opening question is on screen from the first frame, white bold with a black outline, centred at the bottom, readable. No overlap.
- Chapter cards: chapter_29.9, 89.6, 149.5, 231.3, 306.8, 344.7, 400.4, 523.6 (chapters 1–8). All 8 are clean and centred, yellow "CHAPTER N" above the white title, with no subtitle showing at the same time.
- Source captions: src_18, 53, 107, 116, 162, 195, 226, 247, 258, 267, 275, 301, 312, 356, 367, 377, 415, 425, 438, 452, 464 (all 21 Src events). Each is top-left italic white with a shadow and readable on every background checked (light sky, dark water, pale bleached reef). None overlaps the subtitles. The 84% shot (src_415) carries "Source: NOAA (June 2026). Bleaching-level heat stress, early 2023 to mid-2025", which matches sources.md C22.
- Ending: end_527, 531.5, 536, 540.0, 541.5. Subscribe CTA ("...subscribe to Parallel Suppose."), then "Tell me in the comments which what-if we should break down next. And thanks for watching.". The last frames (~540–541.5 s) are a clean aerial reef shot with no leftover text.
- Overview sheets: overview_sheet.jpg, src_sheet.jpg. No garbled, corrupt or malformed frames seen.
- Thumbnail: thumbnail.png (1280x720), "84% / ALREADY HIT". Still readable in thumbnail_small.png (168x94).

## 7. Metadata check (seo.md, licenses.md)
- Chapter timestamps in seo.md (0:00, 0:28, 1:28, 2:28, 3:50, 5:05, 5:43, 6:39, 8:42) match work/titles.json starts (28.75, 88.46, 148.40, 230.13, 305.70, 343.58, 399.24, 522.46 s).
- Tags: 438 chars (< 500).
- "#WhatIf #CoralReefs #Science", "Images created with Grok" and the AI-generated narration disclosure are all present.
- **Fix applied:** the on-screen caption "Source: NOAA Ocean Service, How stony corals grow" (221–230 s) was missing from the description's source list. Added it to the NOAA Ocean Service line. Description is now 2734 chars. Backup of the old file: work/seo_before_qa_fix.md.
- licenses.md: covers all assets (Chatterbox MIT, Kokoro Apache-2.0, original music, GenerateImage, OFL fonts, faster-whisper MIT, ffmpeg). No changes needed.
