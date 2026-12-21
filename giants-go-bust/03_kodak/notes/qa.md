# QA report: final/kodak_final.mp4

Checked 17 Dec 2026, about 10:35 IST. Tools: ffprobe, ebur128, blackdetect, speech-onset detection on the narration stem (tools/qa_sync.py, tools/qa.py), faster-whisper (tools/asr_check2.py, tools/asr_words_pershot.py), visual review of stills and contact sheet. Raw results: build/qa.json, build/qa_sync.json, build/qa_midcue_sync2.json.

## File
| Item | Value |
|---|---|
| Video | H.264, 1920x1080, 30 fps, yuv420p |
| Audio | AAC 48 kHz stereo |
| Duration | 588.5 s (9:48.5). Narration ends at about 568.4 s, then about 20 s of end-screen space (last image, music fading, no subtitles). |
| Size | 301,765,496 bytes (about 288 MiB) |

## Loudness
- Integrated loudness: **-14.0 LUFS** (target -14)
- LRA: 2.4 LU
- True peak: -2.9 dBFS (no clipping)
- Music: original numpy bed (music/make_music_kodak.py, A minor, seed 31). Voice: Chatterbox TTS (MIT), same cloned reference and settings as Nokia.

## Black frames
blackdetect found **no black segments**.

## Audio / subtitle sync (reference: speech onset on the narration stem)
| Checkpoint | Shot | Speech onset (s) | Subtitle start (s) | Offset |
|---|---|---|---|---|
| START (hook) | S01 | 0.42 | 0.34 | -0.08 s |
| Chapter 1 | S06 | 32.95 | 32.88 | -0.07 s |
| Chapter 2 | S14 | 92.52 | 92.44 | -0.08 s |
| Chapter 3 | S23 | 160.75 | 160.67 | -0.08 s |
| Chapter 4 | S33 | 225.03 | 224.95 | -0.08 s |
| Chapter 5 | S39 | 284.60 | 284.52 | -0.08 s |
| Chapter 6 | S43 | 314.91 | 314.83 | -0.08 s |
| Chapter 7 | S55 | 397.38 | 397.30 | -0.07 s |
| Chapter 8 | S61 | 443.87 | 443.79 | -0.08 s |
| Chapter 9 | S67 | 493.62 | 493.55 | -0.07 s |
| END (last line starts) | S80 | 566.33 | 566.25 | -0.08 s |
| END (last word ends) | S80 | 568.37 | 568.65 (subtitle end) | +0.28 s |

- **Every checkpoint is within 0.3 s.** Across all 80 shots, the subtitle start minus speech onset ranges from -0.20 s to +0.14 s. The -0.08 s is the deliberate lead-in applied by tools/fix_sub_timing.py.
- Mid-sentence cues (8 checked with per-shot word timestamps): every matched cue starts 0.08 s before its first word. Pass.
- Whisper word times in tools/qa.py run early/late on first words of shots after chapter cards (whisper hears the chapter card gap), as in Nokia; the energy onset is the reference.
- 148 cues, none shorter than 0.8 s, no overlaps. Chapter title cards appear at all 9 chapter starts (Chapter 1 card keeps the approved title with quotes: "YOU PRESS THE BUTTON").

## Hook
"The story of Kodak's fall is famous. In nineteen seventy-five, a young Kodak engineer built the world's first portable digital camera, and the company buried it to protect its film." Speech starts at 0.42 s; the legend sentence is fully on screen by about 10.1 s, and "That's the legend. But it leaves out one awkward fact." follows right after. The contradiction lands well inside the first 30 s. Pass.

## First word of each sentence audible
Each shot WAV is trimmed with pre-roll. The loudest discarded head audio is -53.3 dB relative to peak (noise floor). **No clipped first words.**

## Narration content (TTS)
- Every shot checked with the no-prompt ASR pass (tools/asr_check2.py). Retakes with seeds 8 and 9 for flagged shots (audio/retake.json, takes in audio/takes/):
  - S06: seed-7 take lost the final word "rest" -> replaced by seed 8 (1.00).
  - S14: the first word "In" was dropped in the first pass (ASR of seed 7) -> replaced by seed 9 (0.986, "In 1973 ... joined Kodak").
  - S59, S63: first word heard as "Codex" -> replaced by seed 8 (both heard as "Kodak").
  - S12, S35, S69: seed-7 re-checks matched the script (1.0 / spelling only); kept.
  - Other low scores were ASR name spellings (Sasson, Kodachrome, Hewlett-Packard, Agfa) or digit formatting, not narration errors.
- Pronunciation-only respellings in the TTS input (I.D.C., Easy-Share, Fuji-film, Koda-chrome, Super-Eight); subtitles keep the approved script wording.
- The cash comparison (2001 vs 2011) is absent; Chapter 7 says "By two thousand eleven, Kodak was rapidly using up its cash reserves."

## Frames
80 frames, contact sheet notes/contact_sheet.jpg. Rejected and regenerated before upscaling: S25 (modern compact camera in a 1970s scene) and S30 (modern DSLR for the 1989 prototype). No readable logos or trademarks, no realistic faces of real people.

## Review stills (1920x1080, from the final file)
final/stills/: hook 3.0 s, hook 11.0 s, Chapter 1 title card 32 s, Chapter 3 card 160.5 s, Chapter 8 card 443 s, mid 500 s, end-screen space 578 s (clean, no subtitles). Combined: notes/review_stills.jpg.

## Result
All checks pass. No fixes needed after the final render.
