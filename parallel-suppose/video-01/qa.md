# QA — final/video-01.mp4 (2026-12-10, Israel time)

## Format
- h264 1920x1080 30/1 yuv420p, aac 48000 Hz 2ch; duration **521.1 s (8:41.1)**, 15,633 frames; 352 MB; faststart.
- Loudness: **-14.0 LUFS integrated**, LRA 2.4 LU, true peak **-2.8 dBFS** (no clipping; astats sample peak -2.8 dBFS).
- Voice stem -15 LUFS; music bed -36 LUFS (~21 dB under the voice) plus sidechain ducking under speech.
- Black frames (blackdetect d≥0.1 s): **none**.

## Sync (speech onset measured on the narration stem vs burned subtitle cue start; -0.08 s is the intentional lead-in)
| Point | Shot | Speech (s) | Sub (s) | Offset | Cue |
|---|---|---|---|---|---|
| START (hook) | S01 | 0.41 | 0.33 | -0.08 | Would you celebrate if every insect on Earth vanis |
| CH1 | S05 | 30.45 | 30.37 | -0.07 | Here's the thing about the first hour: you'd barel |
| CH2 | S14 | 116.87 | 116.79 | -0.08 | Hour twenty-four. The flowers are still blooming.  |
| CH3 | S25 | 211.55 | 211.47 | -0.08 | Week one. Now the animals notice. |
| CH4 | S33 | 292.94 | 292.87 | -0.07 | Months later, the first growing season arrives. |
| CH5 | S38 | 332.56 | 332.49 | -0.07 | Year one. Remember where Wilson said this: |
| CH6 | S42 | 369.6 | 369.52 | -0.08 | Zoom out. Insects first appeared about four hundre |
| CH7 | S48 | 430.31 | 430.23 | -0.08 | So here's the twist. Nobody needs a switch to lose |
| CH8 | S55 | 504.59 | 504.51 | -0.08 | If this timeline made you look at that buzzing fly |
| END (last word) | S56 | 517.96 | 518.11 | +0.15 | Tell me in the comments what we should break down  |
| END | S56 | 514.44 | 514.36 | -0.08 | Tell me in the comments what we should break down  |

- All 56 shots: subtitle start vs speech onset within **±0.22 s** (none > 0.3 s).
- **Hook:** first sentence "Would you celebrate if every insect on Earth vanished overnight?" is spoken 0.41–3.26 s and its cue is on screen 0.33–3.16 s, so it lands **well under 5 s**.
- End: last word ends 517.96 s, last cue ends 518.11 s; video runs 3 s of music tail to 521.1 s.

## Gaps / cut-offs
- Only silences > 2 s in the narration are the 8 intended chapter pauses (~2.0–2.1 s, covered by the chapter title cards) and the 3 s outro tail.
- Trim check: the discarded heads of every TTS clip are ≥ 46 dB below peak, so no clipped word starts. Tails keep 140 ms + fade.
- Narration whisper check per shot: all 56 match the script (differences are only digits vs spelled-out numbers and name spellings). S43 was retaken (seed 3) because the first take slurred "took"/"any". S41 ("educated-guess", "wind-pollinated") was heard the same way across 4 seeds, which points to an ASR quirk, so the original was kept.
- Fixed during QA: the last cue of each chapter lingered over the ~2 s chapter pause and overlapped the title card. Subtitles were regenerated and the final pass re-rendered. Now every cue ends before its title card.

## Subtitles
- 130 cues, max 2 lines (Noto Sans Bold 54 px, outline + shadow), lower third (MarginV 64); the longest cue (107 chars) fits on 2 lines (qa_shots/t_124.jpg).
- Wording = approved script (years as digits). Note: the script writes "mid-nineteen-nineties" in words in S30; it's kept verbatim.
- SRT for YouTube CC: work/subs.srt.

## Screenshots (qa_shots/)
- t_1.5.jpg: hook subtitle at the start
- t_3.4.jpg: hook → 2nd sentence
- t_116.0.jpg: chapter 2 title card (no leftover subtitle)
- t_124.jpg: longest 2-line cue
- t_260.jpg: middle
- t_517.jpg: end

## Known minor items
- Whisper sometimes mis-hears the fast "vanished overnight" in S01 (medium model once heard "Earth night"). Small-model runs on the final mix hear "vanished overnight?" correctly. It's worth a human listen at 0:02–0:03.

## Hook re-check, 2026-12-10 (requested before upload)
- Model: faster-whisper **medium.en** (previous QA used small), run on 0:00–5.5 s of final/video-01.mp4.
  - With a 1 s silence pre-pad: beam 5 → "Would you celebrate if every insect on earth vanished overnight? It's nine o'clock at m-" (cut at 5.5 s); beam 1 → "Would you celebrate if every insect on Earth vanished overnight? It's 9 o'clock on a quiet…"
  - Without padding, beam 5 dropped the words right after "celebrate" (an ASR segment glitch, also seen on the voice stem); beam 1 on the voice stem → "…every insect on earth vanished overnight?…"
- **Result: "vanished overnight" transcribes correctly.** No audio change, no re-render.
