# QA report: final/blockbuster_final.mp4

Checked 9 Dec 2026, about 12:55 IST. Tools: ffprobe, ebur128, blackdetect, speech-onset detection on the narration stem, faster-whisper, and visual checks.

## File
| Item | Value |
|---|---|
| Video | H.264 High, 1920x1080, 30 fps, yuv420p |
| Audio | AAC 48 kHz stereo |
| Duration | 525.94 s (8:46) |
| Size | 294,827,785 bytes (about 281 MiB) |

## Loudness
- Integrated loudness: **-14.0 LUFS** (target about -14)
- Loudness range: 2.1 LU
- True peak: -2.9 dBFS (no clipping)

## Black frames
- `blackdetect=d=0.1:pix_th=0.06:pic_th=0.98` found **no black segments**. Crossfades are between images, with no fade to black.

## Audio / subtitle sync
Method: speech onset and offset are measured on the narration stem (5 ms RMS, threshold 35 dB below peak, sustained 40 ms). They are compared with the cue times in the burned `build/subs.ass`. faster-whisper was used only to check the words.

faster-whisper's word start times for the *first* word of a shot are often early. For example, it puts S08's "A" 1.5 s early and S11's and S19's about 1.3 s early, and runs 0.4-0.6 s early on most other shots. So onset detection is the reference.

| Checkpoint | Shot | Speech onset | Subtitle start | Offset |
|---|---|---|---|---|
| START (hook) | S01 | 0.42 | 0.34 | -0.08 s |
| Chapter 1 | S07 | 39.26 | 39.18 | -0.08 s |
| Chapter 2 | S17 | 104.12 | 104.05 | -0.08 s |
| Chapter 3 | S25 | 158.23 | 158.15 | -0.08 s |
| Chapter 4 | S37 | 244.49 | 244.41 | -0.08 s |
| Chapter 5 | S48 | 324.03 | 323.95 | -0.08 s |
| Chapter 6 | S58 | 395.71 | 395.63 | -0.08 s |
| Chapter 7 | S70 | 479.61 | 479.53 | -0.08 s |
| END (last line starts) | S76 | 520.77 | 520.69 | -0.08 s |
| END (last word ends 522.82) | S76 | 522.82 | 523.10 (subtitle end) | +0.28 s |

**All checkpoint offsets are within 0.3 s.** Across all 76 shots, no shot's first cue is more than 0.3 s off its speech onset.

### Defects found and fixed (subtitle-only re-render, 12:52 IST)
1. **Orphan tail cues were too short.** "nineteen eighty-five." lasted 0.15 s, "to the neighborhood around it." 0.68 s, and "late fees." had a negative duration, so it never showed.
   - Fix: `tools/make_subs.py` merges a short tail of the same shot into the previous cue (up to 110 characters). There are now 130 cues, none short and none overlapping.
2. **Early subtitle starts.** Whisper's early first-word timestamps made a shot's first cue appear 0.4-0.6 s early. In about 9 shots, where the first word is a short token, it appeared 1.2-1.5 s early. The previous cue was cut short by the same amount.
   - Example: the cue with "nineteen eighty-five" disappeared before the year was spoken.
   - Fix: `tools/fix_sub_timing.py` anchors each shot's first cue to the measured speech onset with a 0.08 s lead-in, and extends the previous cue's end to match. 69 cues adjusted.
3. Only the subtitles were re-burned from the existing chapter clips. The images, Ken Burns moves and audio were not changed. The pre-fix render is kept at `final/prev/blockbuster_final_v1_subcue_defect.mp4`.
4. Verified on the re-rendered file: the frame at 42.6 s and 43.7 s still shows "...October nineteenth, nineteen eighty-five.", and at 44.2 s the next sentence appears.

## Hook timing (contradiction before 0:05)
- The opening sentence is "The Blockbuster and Netflix story everyone knows is only half true."
- Speech starts at **0.42 s** and "true" ends at **4.10 s**. The subtitle for it runs 0.34-4.36 s.
- **Passes:** the contradiction is fully spoken before second 5.
- Before the change, the contradiction ("But that story is only half true") came in the 4th sentence, at about 0:20. Details are in notes/script_changes.md.

## Clipped sentence starts
- Each shot WAV was trimmed with 60 ms of pre-roll. The loudest discarded audio at a head is -46 dB relative to peak (S08), which is silence or noise floor.
- The first 10 ms of every shot in the assembled narration is at or below -44 dB relative to peak, so there is no abrupt onset.
- **No clipped first words.**
- Narration content check (faster-whisper per shot): every shot was transcribed and compared with the script.
  - S04 seed-7 retake: the onset was fast. Replaced by the seed-8 take.
  - S51 seed-7 take: ASR heard "his" for "its". Replaced by the seed-8 take.
  - Other flags were ASR spelling or digit formatting, for example "1988" for "nineteen eighty-eight".
  - All alternate takes are in audio/takes/.

## Frames: logos, text, faces
All 76 frames were reviewed (contact sheet: notes/contact_sheet.jpg).
- **No real company logos or trademarks, and no legible real text.**
- Rejected and regenerated:
  - S10 and S14: fake subtitles.
  - S18: "$200".
  - S52: pseudo-text stamps.
- Accepted minor items, all unreadable or fictional:
  - Faint pseudo-text on VHS spines (S08) and laptop thumbnails (S26).
  - Tiny painterly background faces (S04, S34, S39 DVD covers).
  - The fictional fairy-tale mural face (S28).
  - A Roman-numeral clock face (S57).
  - Unreadable scribbles on the plan wall (S58).
- People appear as silhouettes or seen from behind. No identifiable real person.

## Review stills (1920x1080, from the final file)
- final/stills/still_01_hook_2.5s.jpg: hook contradiction subtitle
- final/stills/still_02_chapter1_title_38.2s.jpg: Chapter 1 title card
- final/stills/still_03_chapter4_title_243s.jpg: Chapter 4 title card
- final/stills/still_04_last_store_447s.jpg: last Blockbuster in Bend
