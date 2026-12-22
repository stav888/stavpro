# Video 03 — progress

Title (working): What If the Amazon Rainforest Vanished? Day 1 to 2050
Idea: #1 from ideas.md, approved by DESICEN on 2026-12-17.
Reserved slot: Monday 4 Jan 2027, 18:47 Israel time (account_id youtube_strove-toman only).

## Phase 1 — ideas (done 2026-12-17)
- ideas.md + research/scan*.txt

## Phase 2 — pre-production for approval (done 2026-12-17 ~09:55 Israel time)
- sources.md: claims A1–A29 verified against primary pages (local copies in research/src/), including the debunk of the "20% of the world's oxygen" myth (National Geographic 2025 citing Y. Malhi; Oxford Nature Network / Malhi 2021).
- build_data.py -> script.md, shotlist.md, shotlist.json, audio/tts_items.json, prompts/sceneNN.txt (planned prompts, not generated).
- 60 scenes, 1371 narration words, est. ~10:54 at 137 wpm (video 2 estimate ran long vs. real cut; check real runtime after TTS).
- Every shot with a claim ID has a source_caption.
- sample_frame.png (1920x1080, from 1280x720 GenerateImage, Lanczos), prompt in prompts/sample_frame.txt, raw in research/sample_raw.jpg.
- sample_kenburns.mp4: 5 s, 1920x1080 30 fps, slow zoom in 100% -> 112%.
- Nothing uploaded, no messages sent, no TTS, only 1 frame generated.

## NEXT (Phase 2 list — superseded by RESUME HERE below)
1. DESICEN approval of script + sample frame.
2. Phase 3: generate all 60 frames, TTS, mix, render, QA.
3. Thumbnail (Phase 3, NOT done): DESICEN wants two text variants for YouTube SEO comparison — "THE RAIN GOES TOO" vs a bold number "47% AT RISK". Any on-thumbnail number must match sources.md (A23: Flores et al. 2024 estimate "10% to 47% ... exposed to compounding disturbances that may trigger unexpected ecosystem transitions"; if "47%" is used, consider whether it needs "by 2050"/estimate context).

## Checks for production
- Hook first sentence timing: measure with ASR after TTS; must end < 5 s (DESICEN rule).
- Re-check INPE/PRODES and WMO pages for newer releases before final render.

## Stage 3A — frames, thumbnails, detached TTS (2026-12-17, ~09:52–10:05 Israel time)
- Usage at start: 25.8% weekly; after Stage 3A: 29.9% (reset Thu 24.12 05:35 Israel time). Stop rule: ~85% -> write RESUME HERE and stop; hard stop ~90%.
- Frames: 60/60 in frames/raw (1280x720). S01 = approved sample (research/sample_raw.jpg). S02–S60 GenerateImage from shotlist.json prompts; map in frames/raw_map.txt.
  - Contact sheets: work/sheets/sheet_1..5.jpg, inspected. Regenerated 2: S30 (river dolphin looked plastic/cartoonish) and S32 (acacia trees read as African savanna -> South American cerrado-like). Rejects: frames/rejected/S30_v1.jpg, S32_v1.jpg. New prompts written back into build_data.py -> prompts/scene30.txt, scene32.txt (check: work/sheets/regen1.jpg).
  - Upscaled with Lanczos: frames/hd 60 x 1920x1080, frames/master 60 x 2560x1440.
- Thumbnails (Phase 3 request from DESICEN): base art frames/thumb_bg.jpg (prompt: prompts/thumbnail.txt), renderer tools/make_thumb_v03.py (Anton, OFL).
  - thumbnail_rain.png "THE RAIN / GOES TOO" + thumbnail_rain_small.png (168x94)
  - thumbnail_47.png "UP TO 47% / BY 2050" + thumbnail_47_small.png (Flores et al. 2024, A23: 10–47% by 2050, estimate; "UP TO" = upper end). Note: "2050" also appears in the title — flag to YouTube SEO bot.
  - Text top-right, bottom ends at y≈457; bottom-right timestamp zone clear. Both legible at 168x94.
- Tools copied from video-02 (tools/, music/make_music.py, audio/k_am_eric.wav, audio/tts_chatterbox.py), paths video-02 -> video-03. thumb_v01/v02 (video-2-specific) not copied. video-01/02 untouched.
  - CHECK before step 2+: tools were written for video 2 (60 shots, chapter titles in tools/assemble.py / make_subs.py / titles.json, CHAPTERS list). Re-read each tool and adapt chapter names/times + title cards to video 3 (7 chapters + intro) before running.
- TTS: detached Chatterbox started 09:52, PID 381179 (THREADS=3 SEED=7, audio/tts_full.log). ~45–75 s per shot -> expect ~60–70 min total (finish ~11:00 Israel time). At 10:03: 8/60 WAVs.
  - S01 (hook = one sentence) rendered 4.12 s including trailing silence -> under 5 s. Confirm with asr_hook.py in step 7.

## RESUME HERE (Stage 3B)
1. When audio/shots has 60 WAVs (check: ls audio/shots | wc -l; ps for PID 381179): score takes: /workspace/chatterbox_venv/bin/python tools/score_takes.py 'audio/shots/S*.wav' ; re-render any slurred/mismatched shot with another SEED into audio/cand and copy over (as video 2). If S01's first sentence runs ≥ 5 s, tighten/re-record S01 (another SEED, or trim silence) until it ends < 5 s.
2. python3 tools/prep_shots.py && python3 tools/build_audio.py
3. /workspace/chatterbox_venv/bin/python tools/asr_words_pershot.py (faster-whisper small)
4. python3 music/make_music.py (new original bed for this video) then python3 tools/mix_audio.py (-36 LUFS bed ≈ 21 dB under -15 LUFS voice, sidechain duck, final -14 LUFS)
5. python3 tools/make_subs.py && python3 tools/fix_sub_timing.py (chapter title cards = video 3 chapters; source captions from shotlist.json source_caption)
6. python3 tools/assemble.py plan && python3 tools/kenburns.py work/plan.json 3 && python3 tools/assemble.py   -> final/video-03.mp4
7. /workspace/chatterbox_venv/bin/python tools/qa.py ; tools/qa_sync.py ; tools/asr_hook.py ; screenshots to qa_shots/ ; write qa.md (check: no cue overlaps titles/source captions, hook first sentence < 5 s, -14 LUFS, every source_caption shown during its shot).
8. seo.md (title "What If the Amazon Rainforest Vanished? Day 1 to 2050", chapters from work/titles.json real times, Key sources line = every on-screen source caption, tags <500 chars, #WhatIf #Amazon #Science, "Visuals created with Grok (AI images) and AI narration. Music: original composition."), licenses.md (copy video-02's + thumbnail notes), both thumbnails to the YouTube SEO bot for the A/B choice, update this file.
Then: DESICEN approval -> GitHub backup (release asset, >100 MB) -> upload pinned to account_id youtube_strove-toman for Mon 4 Jan 2027 18:47 Israel time, AI content flag.

## Stage 3B log (2026-12-17)
- Step 1 DONE: score_takes over 60 takes. Lowest ratio 0.844 (S16); all low ratios are digit-vs-words normalization only, transcripts verified correct -> no re-renders. S01 = 4.12 s total (first sentence < 5 s).
- Step 9 findings: INPE PRODES 2026 (16/10/2026) = 3,335 km² (Aug 2025-Jul 2026), -41.8% vs 5,731, lowest since 1988 -> narration S56 outdated (NOT changed; reported). WMO State of Global Water Resources 2025 published 17/09/2026 (2024 claims still accurate).
- Steps 3-6 DONE (timeline 520.88 s; mix_final -14.0 LUFS, new bed D minor seed 47; 130 cues, 7 titles, 41 src). Kenburns clips done.
- Step 7 DONE 11:44: final/video-03.mp4. Step 8 QA: 6 cue ends extended (tools/extend_cue_ends.py), subs-only re-encode at 11:58; final md5 b3d67ad7…; 520.88 s, 1920x1080, -14.0 LUFS. qa.md written; qa_shots/ refreshed.
- Step 10 DONE: seo.md (draft, chapter times from titles.json), licenses.md.
### RESUME HERE: Stage 3B complete. Waiting on: (1) decision on S56 INPE update (keep + pinned note, or re-record S56 with the PRODES 2026 figure); (2) thumbnail choice; (3) SEO bot review + DESICEN final approval; then upload to youtube_strove-toman ONLY, slot Mon Jan 4 2027 18:47 Israel time. Nothing has been uploaded.

## Final approval + metadata + GitHub backup (2026-12-17, ~12:06 Israel time)
- DESICEN FINAL APPROVAL received. S56 decision: Option A (keep S56 as-is; add PRODES 2026 note to description + pinned comment).
- seo.md updated: status line, 2026 update line above Key sources, Key sources -> "INPE/PRODES (2025, 2026)", description length 1348 -> 1519 characters, Pinned comment section added, Open decision marked resolved (Option A). Pre-update copy: work/seo_before_final_update.md.
- GitHub backup (commit 8d54d02 on main, only parallel-suppose/video-03/ added; no other folders changed):
  - Folder: https://github.com/stav888/video-hosting/tree/main/parallel-suppose/video-03 (README.md, seo.md, thumbnail.png, qa.md)
  - Release: https://github.com/stav888/video-hosting/releases/tag/parallel-suppose-video-03
  - Asset: https://github.com/stav888/video-hosting/releases/download/parallel-suppose-video-03/video-03.mp4 (411,861,603 bytes, verified by download)
  - SHA256: f8dae2d5b856f701017b688933764ab6c050323484f67d967f615b824fbad802
  - DO NOT DELETE the backup until the video is confirmed live & PUBLIC on YouTube.
- Nothing uploaded to YouTube; no agents messaged.
### NEXT: private upload to youtube_strove-toman (explicit account_id) on Tue Dec 22, 2026 after 10:30 IL, for slot Mon Jan 4, 2027 18:47 IL. Before any Composio scheduling proxy PUT, verify it acts on youtube_strove-toman (default was TAT_Mind); otherwise leave private and send StavKing the Studio link for scheduling + AI flag.

## Dec 22 2026 ~10:40 Israel time: UPLOADED (private)
- videoId **pczKUEz6nj4** on Parallel Suppose (UCoWqtvjnUStrzXdiWK8L-9g) via Composio MULTI_EXECUTE, account youtube_strove-toman. Private, category 27, madeForKids false, processed, PT8M41S, HD. Do NOT upload again.
- Local final/video-03.mp4 was missing from the box (final/ empty in all four video folders), so the GitHub release asset was used; SHA256 f8dae2d5...bad802 matched.
- Thumbnail NOT set: 403, channel not phone-verified.
- Manual in Studio: schedule Mon Jan 4 2027 18:47 IL, Altered content = Yes, video language English, thumbnail, pinned comment once live.
- Keep GitHub backup and this folder until PUBLIC.
- Studio: https://studio.youtube.com/video/pczKUEz6nj4/edit
