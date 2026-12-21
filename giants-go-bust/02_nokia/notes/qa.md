# QA report: final/nokia_final.mp4

Checked 10 Dec 2026, about 09:10 IST. Tools: ffprobe, ebur128, blackdetect, speech-onset detection on the narration stem (tools/qa_sync.py), faster-whisper (tools/qa.py, tools/asr_check2.py), and visual review. Raw results are in build/qa.json and build/qa_sync.json. build/ is a rebuildable folder, so the key numbers are copied here.

## File
| Item | Value |
|---|---|
| Video | H.264 High, 1920x1080, 30 fps, yuv420p |
| Audio | AAC 48 kHz stereo |
| Duration | 565.97 s (9:26). The narration ends at 545.8 s, followed by about 20 s of end-screen space (image S74 and music fading out, no subtitles). |
| Size | 319,092,093 bytes (about 304 MiB) |

## Loudness
- Integrated loudness: **-14.0 LUFS** (target -14)
- LRA: 2.3 LU
- True peak: -3.1 dBFS (no clipping)

## Black frames
`blackdetect=d=0.1:pix_th=0.06:pic_th=0.98` found **no black segments**.

## Audio / subtitle sync (reference: speech onset on the narration stem)
| Checkpoint | Shot | Speech onset (s) | Subtitle start (s) | Offset |
|---|---|---|---|---|
| START (hook) | S01 | 0.41 | 0.33 | -0.08 s |
| Chapter 1 | S07 | 38.70 | 38.62 | -0.08 s |
| Chapter 2 | S16 | 109.89 | 109.81 | -0.08 s |
| Chapter 3 | S23 | 158.60 | 158.52 | -0.08 s |
| Chapter 4 | S32 | 222.66 | 222.57 | -0.09 s |
| Chapter 5 | S42 | 300.69 | 300.62 | -0.07 s |
| Chapter 6 | S51 | 361.86 | 361.78 | -0.08 s |
| Chapter 7 | S61 | 442.97 | 442.89 | -0.08 s |
| Chapter 8 | S67 | 491.09 | 491.01 | -0.08 s |
| END (last line starts) | S74 | 543.77 | 543.69 | -0.08 s |
| END (last word ends) | S74 | 545.82 | 546.10 (subtitle end) | +0.28 s |

**Every checkpoint is within 0.3 s.** Across all 74 shots, the largest gap between a shot's first cue and its speech onset is 0.22 s (qa.py energy check), and qa_sync found none over 0.3 s.
- The -0.08 s is a deliberate subtitle lead-in, applied by `tools/fix_sub_timing.py`. As with Blockbuster, the first cue of each shot is re-anchored to the measured speech onset, because whisper's first-word times run early. 71 shots were adjusted.
- Whisper's word times (qa.py) run 0.3-0.5 s early on first words, the same bias as in Blockbuster. Whisper also sometimes stops early on Chatterbox audio (for example S51), so the energy onset is used as the reference.
- Subtitles: 139 cues. Orphan short tails are merged (make_subs.py), and there are no short (<1 s) or overlapping cues. Chapter title cards (CHAPTER n + name) appear at all 8 chapter starts.

## Hook timing (contradiction before 0:05)
"The iPhone didn't kill Nokia, at least not on its own." Speech starts at 0.41 s and "own" ends at **3.22 s**. The subtitle runs 0.33-3.77 s. **Pass.**

## Clipped sentence starts
Each shot WAV is trimmed with 60 ms of pre-roll. The loudest discarded head audio is -46.9 dB relative to peak (S28), which is the noise floor. **No clipped first words.**

## Narration content (TTS)
- Chatterbox (seed 7, exaggeration 0.6, cfg_weight 0.45, voice cloned from Kokoro am_eric). Every shot was checked with a no-prompt ASR pass (tools/asr_check2.py: 3 decode variants, number-aware scoring).
- Every shot scored at least 0.95, apart from ASR spellings of names (Quy Huy, Vuori) and digit formatting.
- S63: the seed-7 take had a stutter ("in total total"), so it was **replaced by the seed-8 take** (scored 1.00). S53: the seed-7 take was kept after a re-check scored 1.00.
- All alternate takes are in audio/takes/. That includes three truncated seed-7 takes of S01-S03 from a run under heavy CPU contention, which were regenerated.

## Frames: logos, text, faces
All 74 frames were reviewed (contact sheet: notes/contact_sheet.jpg).
- Rejected and regenerated:
  - S24: the phone looked like a modern notched iPhone (anachronistic and close to trade dress). Replaced with a plain 2007-style glass phone.
  - S35: a screaming smoke figure with a visible face. Replaced with a faceless smoke silhouette.
- Accepted minor items, all unreadable or generic:
  - Scribbled diagrams on the blackboard (S33).
  - Abstract pixel blocks on screens (S44).
  - Pseudo-text texture on a burning ledger (S66).
  - Generic chart squiggles on trading screens (S55).
  - Big Ben silhouette for London (S51, a landmark, not a logo).
- **No real logos or trademarks, and no legible text.** People appear only as silhouettes or from behind.
- The exact final prompt for every shot is in frames/prompts_final.json, with the shot-to-asset map in frames/raw_map.txt.

## Review stills (1920x1080, from the final file)
- final/stills/still_01_hook_2.5s.jpg: hook subtitle
- final/stills/still_02_chapter1_title_38.2s.jpg: Chapter 1 title card
- final/stills/still_03_chapter5_title_300.2s.jpg: Chapter 5 title card
- final/stills/still_04_endscreen_556s.jpg: end-screen space (clean, no subtitles)

Note: the chapter title card overlaps the tail of the previous subtitle for about 1 s at chapter starts (same layout as Blockbuster: titles centred, subtitles at the bottom).
