# QA: video-04 "What If Every Mosquito Disappeared? From Day 1 to 1 Year"
QA date: 2026-12-20, 11:17–11:30 Israel time. File under test: final/video-04.mp4 (assembled 11:16, "FINAL OK" in work/asm.log). The cue-end fix was applied to work/subs.ass **before** the first encode, so no re-encode was needed.
md5: 3897443a5e379f1d7f2d252ebc753ad0 · sha256: 80bb67118b4e808b4223f4f39b246833ce757ac575be3125acf755d14af382cb

## Result: PASS (no blocking issues).

## 1. File / format (ffprobe)
- Video: H.264, 1920x1080, 30 fps, yuv420p, 15,537 frames, 517.90 s
- Audio: AAC, 48 kHz, stereo, 517.91 s
- Duration: 8:37.9 (inside the 5–20 min range)
- Size: 289,068,035 bytes (~276 MiB)
- Full decode (`ffmpeg -v error -f null`): 0 errors. Black segments (blackdetect, 0.5 s or longer): none.

## 2. Loudness (EBU R128)
- Integrated **-14.0 LUFS**, LRA 2.2 LU, true peak -3.2 dBFS. Voice is normalized to -15 LUFS; the bed sits at -36 LUFS (about 21 dB under) with sidechain ducking. The bed is this video's own: E minor, Em–C–G–D / Em–C–Am–B, seed 64 (tools/mix_audio.py had the video-3 seed 47 hard-coded; changed to 64 in video-04 only).

## 3. Takes (score_takes, step 1) — 2 re-renders
- score_takes (faster-whisper small) over all 60 takes (work/score_takes.log). Low ratios are mostly digits vs. spelled-out words. Suspects were re-checked with faster-whisper medium.en and small.en, plus a wav2vec2 phoneme recognizer (facebook/wav2vec2-lv-60-espeak-cv-ft, tools/phonemes.py, run on all 60 takes: work/phonemes_all.log).
- **S01 (hook), re-rendered:** the original SEED=7 take spoke until 4.75–4.78 s (ASR end of "soon?" 4.66 s; energy end 4.78 s). That is under the 5 s hard limit but not under the 4.5 s target. Candidates were rendered with seeds 3, 11, 21 and 42 into audio/cand (audio/tts_cand.py). Energy end / ASR end: seed 3 = 3.93 / 3.88 s (no pause at the comma, rushed); seed 11 = 4.29 / 4.22 s; seed 21 = 4.53 / 4.48 s; **seed 42 = 4.06 / 4.02 s**, with a natural comma pause and a correct transcript. **Seed 42 was chosen.** The original is kept in audio/shots_orig_seed7/S01.wav.
- **S23, re-rendered:** the original said "a 2025 review **maps** 74 mosquito species…" (small, small.en and medium.en all heard "maps"; phonemes "m æ p s", no /t/). The script says "mapped". Candidates: seed 11 says "mapped" (medium.en and small.en both hear "mapped"; phonemes "m æ p p t"); seeds 3 and 21 say "maps". **Replaced with seed 11.** The original is kept in audio/shots_orig_seed7/S23.wav.
- Checked and kept (ASR spelling differences, not slurs): S02 "wine" = whine (homophone; phonemes hw aɪ n); S11 "15% by humans" / medium.en "bicumens" = small.en hears "bite humans", phonemes "b aɪ d h uː m ə n z" (flapped t); S12 "ASCA biologist" = "Ask A Biologist"; S26 "which were almost entirely" confirmed by medium.en; S35 name spellings; S37 "Berg"/"subtle" (small) = medium.en hears "bird"/"settled"; S38 "bidden" = flapped "bitten" (small.en hears "bitten"); S55 "gene-derived" (medium.en) = small.en "gene-drive", phonemes "dʒ iː n d ɹ aɪ v".
- Candidates for S11/S38/S55 were rendered for comparison only and not used.

## 4. Hook (tools/asr_hook.py on the final audio, work/hook_final.log; work/hook16k.wav)
- Transcribed: "What if every mosquito on Earth vanished tonight, and we celebrated too soon?" Small and medium.en, beam 5 and beam 1, all agree.
- Speech onset 0.42 s. "soon?" ends at **4.18 s** (small) / **4.24 s** (medium.en). The energy-based end is **4.245 s**. Per-shot ASR on the timeline gives 4.10 s. The subtitle cue runs 0.34–4.40 s and is gone in the 4.5 s screenshot.
- **Spoken sentence ends at about 4.25 s: under the 4.5 s target and under the 5 s hard limit. PASS.**
- Note: an earlier extraction (work/hook_final.wav, 24 kHz) gave wrong ASR timestamps. It was replaced by the 16 kHz work/hook16k.wav.

## 5. Subtitle sync
- qa_sync.py (energy onsets vs. cues, work/qa_sync.json): START -0.08 s; CH1–CH7 -0.16 to -0.17 s (subtitle slightly before speech); END last word +0.10 s. All shots with |offset| > 0.3 s: **none**. (qa_sync.py's hook check looked for video 3's "with it?"; it now looks for "too soon?".)
- qa.py (ASR on the final audio, work/qa.json, work/qa_final.log): the first word matches at every checkpoint. Max |sub-onset| 0.23 s. The loudest discarded trim head is -46.1 dB relative peak, so no speech was cut. (qa.py's end offsets read work/cues.json, which the ASS-only end fix does not update. For S31 and S49 it therefore shows -0.63 / -0.44 s, but the burned-in ASS is correct; see the next point. S01/S60 start offsets in qa.py are whisper artifacts at the file edges; the energy check is the reference.)
- Cue-end check (tools/qa_cue_ends.py): 9 shots (S10, S11, S18, S27, S31, S32, S38, S49, S50) had their last cue end 0.44–0.90 s before the last spoken word. Fixed with tools/extend_cue_ends.py before encoding: each cue now ends at the last word + 0.12 s, capped before the next event (backup: work/subs_before_endfix.ass). work/subs.srt was regenerated from the fixed ASS. Re-check: 0 shots with an early end.

## 6. Overlaps (tools/qa_overlap.py on work/subs.ass)
- 129 Sub cues, 7 chapter cards (14 ChapNum/ChapName events), 36 Src captions.
- Sub vs. title overlaps: **0**. Src vs. title: **0**. Sub vs. sub: **0**.
- All 36 Src captions fall inside their own shot, and each equals that shot's shotlist.json source_caption: **0 mismatches**.
- Chapter cards (work/titles.json): 0:28.3 CHAPTER 1 Day 1 · 1:26.3 CHAPTER 2 Weeks to Months · 2:35.4 CHAPTER 3 The First Year · 3:46.0 CHAPTER 4 The Arctic Debate · 5:10.4 CHAPTER 5 The Human Side · 6:28.9 CHAPTER 6 The Twist · 7:59.3 CHAPTER 7 What Now?. These are video 4's chapters.

## 7. Source captions vs sources.md
21 distinct captions across 36 on-screen appearances. Every one names a source listed in sources.md (M1–M30):
CDC, About Mosquitoes; Institut Pasteur (2025); ASU Ask A Biologist, Mosquito Species; CDC, Life Cycle of Aedes Mosquitoes; Britannica, What purposes do mosquitoes serve in ecosystems? [+ "— speculation"]; J. Fang, Nature 466, 432–434 (2010), via Anchorage Daily News [+ "— estimate", "— scientific debate"]; Herreros-Moya et al., Environmental Entomology (2025); Lahondère et al., PNAS (2019); Natural History Museum, Flies are saving your chocolate cravings; Natural History Museum; Anchorage Daily News (2010), quoting Nature; Zhemchuzhnikov et al., Food Webs (2024); WHO, Malaria fact sheet (9 Dec 2026); WHO, Dengue and severe dengue fact sheet; World Mosquito Program, How it works; World Mosquito Program; Utarini et al., NEJM (2021); World Mosquito Program; Target Malaria, FAQ.
The estimate, debate and speculation labels match how sources.md classifies those claims (M14 estimate, M15 debate, caribou = speculation).

## 8. Visual check (qa_shots/, from the final mp4)
- Hook: hook_1.5 / 3.0 / 4.5 / 7.5 / 12.0 and hook_sheet.jpg. The question is on screen from the first frame, readable in the dark lower third. It is gone at 4.5 s, and "Imagine a summer evening…" follows at 7.5 s.
- Chapter cards: chapter_28.3, 86.3, 155.4, 226.0, 310.4, 388.9, 479.3 and chapter_sheet.jpg. All 7 are clean and centred, yellow "CHAPTER N" above a white title, with no subtitle at the same time. Chapter 3's label sits over a bright misty background but stays readable.
- Source captions: src_*.jpg (36) and src_strips_1–3.jpg (top-left crops). Every caption is readable on dark, light and bright backgrounds, and none collides with subtitles (e.g. src_205: NHM cacao caption top-left, subtitle bottom).
- Ending: end_502 / 503.5 / 505 / 507 / 509.5 / 512 / 515 / 517.5 and end_sheet.jpg. The subscribe CTA (502.2–506.8 s), then "We take one huge what-if…", then "Tell me in the comments… And thanks for watching." (ends 514.87 s). The last frames are a clean sunset lake with a mosquito on a post and no leftover text.
