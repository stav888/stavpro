# Video 04 — progress

Title (working): What If Every Mosquito Disappeared? From Day 1 to 1 Year
Idea: mosquitoes, approved by DESICEN on 2026-12-17 for Phases 1–2 (script, sources, sample frame for DESICEN approval).
Reserved slot: Saturday 9 Jan 2027, 18:51 Israel time (account_id youtube_strove-toman only).

## Phase 2 — pre-production for approval (done 2026-12-17, ~12:30 Israel time)
- Usage check at start: 56.1% weekly (reset Thu 24 Dec 2026 05:35 Israel time) -> below the 85% stop line.
- sources.md: claims M1–M30 verified against source pages (local copies in research/src/), including:
  - species counts (CDC >3,700; Pasteur ~3,500 described, ~15% bite humans; ASU <3% / ~90 species transmit disease, mostly Aedes, Anopheles, Culex);
  - WHO malaria 2025: 287 million cases, 634,000 deaths (WHO fact sheet 9 Dec 2026); WHO dengue: ~half the world at risk, 100–400 million infections/yr; 2024 >14.6 million reported cases, >12,000 deaths;
  - myth debunk: cacao/chocolate is pollinated mainly by biting midges (Ceratopogonidae, genus Forcipomyia), not mosquitoes (Natural History Museum);
  - Arctic debate presented as debate/estimate (Harrison >50% bird drop estimate vs Curby: midges more important; Zhemchuzhnikov 2024: crane flies + non-biting midges >50% of shorebird chick diet); caribou plant effects labelled speculation;
  - twist: Wolbachia (Yogyakarta RCT, NEJM 2021: −77.1% dengue, −86.2% hospitalisations); gene drives (Target Malaria: lab only, not released anywhere).
- Caveat: Fang 2010 (Nature) full text is paywalled; quotes taken from Anchorage Daily News (2010), which quotes the Nature piece. Noted in sources.md.
- build_data.py -> script.md, shotlist.md, shotlist.json, audio/tts_items.json, prompts/scene01–60.txt (S01 = generated sample; S02–S60 planned, not generated).
- 60 scenes, 1367 narration words, est. ~10:48 at 137 wpm incl. per-shot padding (video 3 estimated ~10:54 and the real cut was 8:41, so expect ~8.5–9 min).
- Chapters: 0 Intro (S01) · 1 Day 1 (S07) · 2 Weeks to Months (S14) · 3 The First Year (S22) · 4 The Arctic Debate (S31) · 5 The Human Side (S41) · 6 The Twist (S49) · 7 What Now? (S58).
- Hook S01: "What if every mosquito on Earth vanished tonight, and we celebrated too soon?" (13 words; timing must be measured after TTS, target < 4.5 s).
- Every shot with a claim ID has a source_caption (checked by script: all M1–M30 used and defined).
- sample_frame.png (1920x1080, from one 1280x720 GenerateImage, Lanczos), raw in research/sample_raw.jpg, prompt in prompts/sample_frame.txt. Inspected: clean, cinematic dusk wetland with a mosquito on a reed, dark lower third for subtitles, no text.
- sample_kenburns.mp4: 5 s, 1920x1080, 30 fps, 150 frames, slow zoom in 100% -> 112% toward the mosquito; frames at 0 / 2.5 / 4.9 s in research/kb_sheet.jpg.
- Nothing uploaded, no messages sent, no TTS, only 1 frame generated.

## RESUME HERE (next steps)
1. DESICEN approval of script + sample frame.
2. Phase 3: copy tools from video-03 (adapt chapter names/title cards to video 4), generate S02–S60 frames, TTS (check S01 first sentence < 4.5–5 s), mix, render, QA sync.
3. Thumbnail ideas (Phase 3): "GOOD NEWS?" over a mosquito / empty pond (from ideas.md).
4. Upload only to account_id youtube_strove-toman after final approval; slot Sat 9 Jan 2027 18:51 Israel time.

## Stage 3A — full production, part A (done 2026-12-17, 12:15–12:27 Israel time)
- Usage: 60.5% weekly at start -> 64.4% at end (reset Thu 24 Dec 2026 05:35 Israel time). Below the 85% stop line.
- Tools copied from video-03 (read-only there): tools/*, music/make_music.py, audio/k_am_eric.wav, audio/tts_chatterbox.py.
  - Paths video-03 -> video-04 (assemble.py, qa.py, qa_shots.py -> final/video-04.mp4; save.sh; upscale_all.sh).
  - make_thumb_v03.py replaced by tools/make_thumb_v04.py (634,000 / SAVED? and NOT JUST / A PEST).
  - music/make_music.py: new key for video 4 (E minor, Em-C-G-D / Em-C-Am-B, use seed 64).
  - Chapter cards are driven by shotlist.json chapter fields (prep_shots.py -> work/shots.json -> make_subs.py); verified: 0: Intro S01 · Ch1 Day 1 S07 · Ch2 Weeks to Months S14 · Ch3 The First Year S22 · Ch4 The Arctic Debate S31 · Ch5 The Human Side S41 · Ch6 The Twist S49 · Ch7 What Now? S58. work/shots.json already built (60 shots). Notes in tools/README_v04.md.
- TTS: Chatterbox launched detached at 12:15:57, PID 518668 (nohup, THREADS=3, SEED=7, cwd audio/), log audio/tts_full.log, finished items parsed to audio/tts_done.jsonl.
  - At 12:26:30: 19/60 WAVs done, PID alive, avg ~31 s per shot. S01 = 5.00 s (whole WAV incl. tail silence; target < 4.5 s for the hook — measure speech end with tools/asr_hook.py in 3B; if > 4.5 s re-render S01 with another SEED, --force).
  - Estimated finish: ~12:48–12:52 Israel time.
- Frames: 60/60 in frames/raw (1280x720), frames/hd (1920x1080) and frames/master (2560x1440), Lanczos. S01 = approved sample (research/sample_raw.jpg). Mapping in frames/raw_map.txt.
  - Contact sheets work/sheets/sheet_1..5.jpg all inspected: photoreal, consistent grade, no text/watermarks.
  - Regenerated: S11 (v1 showed bare bark with no visible mosquito) -> v2 with a clearly visible mosquito; v1 in frames/rejected/S11_v1_no_mosquito.jpg; prompt updated in build_data.py, shotlist.json, shotlist.md, prompts/scene11.txt.
- Thumbnails: base art frames/thumb_bg.jpg (prompt in prompts/thumbnail.txt): mosquito silhouette on a reed, red sunset, dark upper right.
  - thumbnail_634k.png ("634,000 / SAVED?") and thumbnail_pest.png ("NOT JUST / A PEST"), 1280x720, + *_small.png 168x94. Both inspected full-size and small: text readable at 168x94, strong contrast (yellow/white Anton with black stroke on dark sky), bottom-right corner clear (text ends at y<=491).
- Nothing uploaded, no messages sent.

## RESUME HERE (Stage 3B)
1. Check TTS: ps -p 518668; ls audio/shots/*.wav | wc -l (needs 60). If the PID is dead before 60, restart from audio/: cd audio && nohup env THREADS=3 SEED=7 /workspace/chatterbox_venv/bin/python tts_chatterbox.py tts_items.json >> tts_full.log 2>&1 & (it skips finished WAVs).
2. Hook check: S01 speech must end < 4.5 s (tools/asr_hook.py); if not, re-render S01 with another seed.
3. Same pipeline as video-03: score_takes/qa per shot -> build_audio.py -> music (make_music.py, seed 64) -> mix_audio.py -> asr_words(_pershot).py -> make_subs.py -> assemble.py -> qa.py / qa_sync.py / qa_overlap.py / qa_cue_ends.py / qa_shots.py.
4. Then: backup to stav888/video-hosting (parallel-suppose/video-04/ + Release asset), YouTube SEO check (both thumbnails + metadata), DESICEN final approval. Upload only to account_id youtube_strove-toman; slot Sat 9 Jan 2027 18:51 Israel time.


## Stage 3B — assembly, QA, metadata (done 2026-12-20, 10:40–11:35 Israel time)
- Usage: 73.4% weekly at start -> 77.1% at end (reset Thu 24 Dec 2026 05:35 Israel time). Below the 85% stop line.
- TTS: all 60 WAVs were present (last written Dec 17 16:40); PID 518668 no longer running.
- Step 1 takes: score_takes on 60 takes (work/score_takes.log), cross-checked with medium.en / small.en and a wav2vec2 phoneme recognizer (tools/phonemes.py, work/phonemes_all.log).
  - Re-rendered S23: the original said "review maps" instead of "review mapped". Replaced with SEED=11 (audio/cand/S23_s11.wav).
  - Other low scores were ASR spelling/homophone differences only (S02 wine/whine, S11, S12, S35, S37, S38 flapped "bitten", S55); kept.
  - Originals of replaced shots: audio/shots_orig_seed7/. Candidates: audio/cand/.
- Step 2 hook: the original S01 speech ended at ~4.75 s (under 5 s, not under 4.5 s). Candidates SEED 3/11/21/42; chose SEED=42 (speech ends ~4.06 s in the raw file, comma pause kept, correct transcript). Final video: spoken sentence ends ~4.25 s (ASR 4.18–4.24, energy 4.245). PASS.
- Step 3 pipeline: prep_shots -> build_audio (517.91 s) -> asr_words_pershot (no flagged shots) -> music bed E minor seed 64 -> mix_audio (-14.0 LUFS) -> make_subs (129 cues, 7 titles, 36 src) -> fix_sub_timing -> extend_cue_ends (9 late-ending cues: S10 S11 S18 S27 S31 S32 S38 S49 S50; before encode) -> assemble plan -> kenburns (60 clips) -> assemble -> final/video-04.mp4 (11:16).
  - Tool fixes in video-04 only: tools/mix_audio.py had seed 47 hard-coded for the bed -> 64; tools/qa_sync.py hook check "with it?"/"it" -> "too soon?"/"soon"; tools/qa_shots.py end screenshot times -> 502–517.5. Added tools/tts helper audio/tts_cand.py and tools/asr_check.py, tools/phonemes.py.
- Step 4 QA: PASS. 8:37.9, 1920x1080 30 fps, 289,068,035 bytes, -14.0 LUFS, TP -3.2 dBFS, decode 0 errors, no black segments. Sync: chapter offsets -0.16/-0.17 s, all shots within 0.3 s. Overlaps 0/0/0. Source captions 36, 0 mismatches, all in sources.md. Chapter cards = video 4 chapters. qa.md written; screenshots in qa_shots/ inspected.
- Step 5: seo.md (draft, 1646-char description, 403-char tags, both thumbnails noted) and licenses.md written.
- Nothing uploaded, nothing pushed to GitHub, no agents messaged. video-01/02/03 not modified by this stage.

### RESUME HERE (after Stage 3B)
1. GitHub backup to stav888/video-hosting (parallel-suppose/video-04/ + Release asset) — not done, not authorized in this run.
2. YouTube SEO review of both thumbnails (thumbnail_634k.png vs thumbnail_pest.png) + seo.md.
3. DESICEN final approval. Then upload only to account_id youtube_strove-toman; slot Sat 9 Jan 2027 18:51 Israel time. Do not start video 5 before the 24.12 reset if weekly usage nears 80–90%.

## Backup to stav888/video-hosting (done 2026-12-20 ~11:24 Israel time)
- DESICEN final approval 2026-12-20. seo.md status updated to: DESICEN FINAL APPROVAL (2026-12-20). Ready for private upload on Wed Dec 23, 2026 after 10:30 IL, for slot Sat Jan 9, 2027 at 18:51 Israel time. Thumbnail thumbnail.png = thumbnail_pest.png ("NOT JUST / A PEST"). Title, description and tags are the YouTube SEO-approved text.
- Folder: https://github.com/stav888/video-hosting/tree/main/parallel-suppose/video-04 (commit 1846fbe717bd6578a2ccb446819eed286b9ff01d, only parallel-suppose/video-04/ changed)
- Release: https://github.com/stav888/video-hosting/releases/tag/parallel-suppose-video-04
- Asset: https://github.com/stav888/video-hosting/releases/download/parallel-suppose-video-04/video-04.mp4 — 289,068,035 bytes
- SHA256: 80bb67118b4e808b4223f4f39b246833ce757ac575be3125acf755d14af382cb (matches expected; downloaded asset re-verified, same size and SHA256)
- Temporary clone deleted. Nothing uploaded to YouTube, no messages sent.

## Dec 23 2026 10:36 Israel time: UPLOADED (private)
- videoId **-cLv_9b9Fek** on Parallel Suppose (UCoWqtvjnUStrzXdiWK8L-9g) via Composio MULTI_EXECUTE, account youtube_strove-toman. Do NOT upload again.
- Checked: private, processed, PT8M38S, HD, category 27, madeForKids false, title/description/tags (20) match seo.md.
- Local final/ was empty, so the GitHub release asset was used; SHA256 80bb6711...af382cb and size 289,068,035 matched.
- Thumbnail NOT set: 403, channel not phone-verified.
- Manual in Studio: schedule Sat Jan 9 2027 18:51 IL, Altered content = Yes, video language English, upload thumbnail.png.
- Keep GitHub backup and this folder until PUBLIC.
- Studio: https://studio.youtube.com/video/-cLv_9b9Fek/edit
