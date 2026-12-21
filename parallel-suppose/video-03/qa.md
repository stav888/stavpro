# QA: video-03 "What If the Amazon Rainforest Vanished? Day 1 to 2050"
QA date: 2026-12-17, 11:45–12:05 Israel time. File under test: final/video-03.mp4 (subs-only re-encode, finished 11:58, "FINAL OK (subs only)" in work/asm_subsonly.log).
md5: b3d67ad7e7d8f5cab4343db014915308. Previous encode, before the cue-end fix: work/video-03_pre_endfix.mp4.

## Result: PASS (no blocking issues). One open data-freshness item; see section 7.

## 1. File / format (ffprobe)
- Video: H.264, 1920x1080, 30 fps, 15,626 frames, 520.87 s
- Audio: AAC, 48 kHz, stereo, 520.88 s
- Duration: 8:40.9 (inside the 5–20 min range)
- Size: 411,861,603 bytes (~393 MiB)
- Full decode (`ffmpeg -v error -f null`): 0 errors. Black segments (blackdetect, 0.5 s or longer): none.

## 2. Loudness (EBU R128)
- Integrated **-14.0 LUFS**, LRA 2.3 LU, peak -3.1 dBFS. Voice is normalized to -15 LUFS; the bed sits at -36 LUFS (about 21 dB under) with sidechain ducking.

## 3. Takes (score_takes, step 1)
- All 60 takes transcribed correctly. Lowest similarity ratios were S16 0.844, S56 0.845, S26/S37 0.86, S50 0.873, S46 0.874, S55 0.882 and S07 0.886. Every one is caused by digits vs. spelled-out words ("50%" vs. "fifty percent", "WWF" vs. "W W F"), not by slurring. **No re-renders were needed.**

## 4. Hook (tools/asr_hook.py on the final audio, work/hook_final.log)
- Transcribed: "What if the Amazon rainforest vanished overnight and the rain went with it?" Beam 5 and beam 1 agree.
- Speech onset 0.42 s. "it?" ends at 4.02 s (ASR); the energy-based true end is 3.95 s. Subtitle cue runs 0.34–3.87 s. **First sentence ends before 5 s: PASS.**

## 5. Subtitle sync
- qa_sync.py (energy onsets vs. cues, work/qasync_final.log): every chapter start shows an offset of -0.16 to -0.18 s (subtitle slightly before speech); START -0.08 s; END last word +0.09 s. All shots with |offset| > 0.3 s: **none**.
- qa.py (ASR on the final audio, work/qa_final.log): the first word matches at every checkpoint. Max |sub-onset| 0.16 s. Loudest discarded trim head is -46.5 dB relative peak, so no speech was cut.
- Cue-end check (tools/qa_cue_ends.py): 6 shots (S14, S17, S20, S26, S32, S52) had their last cue end 0.57–0.67 s before the last spoken word. Fixed with tools/extend_cue_ends.py: the cue now ends at last word + 0.12 s, capped before the next event (backup: work/subs_before_endfix.ass), then re-encoded. Re-check: 0 shots with an early end.

## 6. Overlaps (tools/qa_overlap.py on work/subs.ass)
- 130 Sub cues, 7 chapter cards (14 ChapNum/ChapName events), 41 Src captions.
- Sub vs. title overlaps: **0**. Src vs. title: **0**. Sub vs. sub: **0**.
- All 41 Src captions fall inside their own shot (a_start to a_end + 0.35 s), and each equals that shot's shotlist.json source_caption: **0 mismatches**. The captions match sources.md (A1–A29); see seo.md for the list.

## 7. Data freshness (step 9), NOT changed in the narration
- INPE PRODES 2026 (published 16 Oct 2026; research/src/inpe_prodes_2026.md): 3,335 km² for Aug 2025–Jul 2026, -41.8% vs. 5,731 km², the lowest since 1988. Shot S56 says "fell to 5,731 square kilometers in 2025, about 12 percent less than the year before". That is still accurate for 2025 but no longer the latest figure. Decision needed.
- WMO State of Global Water Resources 2025 (published 17 Sep 2026; research/src/wmo_2025.md): 2025 was one of the driest years for river discharge in 35 years. The video's 2024 claims (A27, A28) are still correct as statements about 2024.

## 8. Visual check (qa_shots/, regenerated from the final mp4; earlier set in qa_shots/prev_pre_endfix/)
- Hook: hook_1.5 / 3.0 / 4.5 / 7.5 / 12.0 and hook_sheet.jpg. The question is on screen from the first frame and readable, with no overlap.
- Chapter cards: chapter_29.3, 66.5, 173.5, 240.7, 334.3, 384.4, 500.6 and chapter_sheet.jpg. All 7 are clean and centred, yellow "CHAPTER N" above a white title, with no subtitle at the same time. In chapter 4 the label sits over tree branches but stays readable at full size.
- Source captions: src_*.jpg (41) and src_strips_1–3.jpg (top-left crops). Every caption is readable on light sky, cloud and dark forest, and none collides with subtitles. The estimate shot reads "Source: Flores et al., Nature (2024) — Estimate".
- Ending: end_505 / 510 / 515 / 519 / 520.5 and end_sheet.jpg. Subscribe CTA, then "Tell me in the comments…". The last frames are a clean aerial river shot with no leftover text.
- endfix_245.9.jpg confirms the S32 cue now stays up through "…what grows back."
