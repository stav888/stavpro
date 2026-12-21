# progress.md — video-02 (updated 2026-12-17 09:32 Israel time)
STATUS: PRODUCTION + FINAL QA COMPLETE (2026-12-17 09:32 Israel time). final/video-02.mp4 = 1920x1080, 30fps, 9:01.7, -14.0 LUFS, 408 MB. QA PASS (see qa.md). READY FOR: SEO review (YouTube SEO bot, seo.md + thumbnail.png), GitHub backup (stav888/video-hosting/parallel-suppose/; 408 MB > 100 MB file limit), scheduling (slot Tue Dec 29 18:53 Israel time, fallback Dec 31 18:47). Nothing uploaded, nothing pushed, nobody messaged.

## Done (this session)
- build_data.py = source of truth (60 scenes, 1444 words, est. ~11:26) -> script.md, shotlist.md/json, audio/tts_items.json (TTS text: years spelled, NOAA->"Noah", zooxanthellae/scleractinian/rugose respelled).
- Approval conditions:
  - 84% claim VERIFIED: NOAA NESDIS 2 Jun 2026 ("From early-2023 to mid-2025, bleaching-level heat stress impacted 84% of the world's coral reef area… at least 83 countries and territories"); corroborated by ICRI 23 Apr 2025 (1 Jan 2023–30 Mar 2025, 84% of reefs, 82 countries). Narration says "From early 2023 to mid-2025, NOAA says…"; on-screen caption "Source: NOAA (June 2026). Bleaching-level heat stress, early 2023 to mid-2025".
  - Erosion line RESOLVED: now Leggat et al. 2019 Current Biology (biofilm within days, accelerating carbonate loss) + Glynn & Manzello 2015 (growth vs bioerosion balance), worded qualitatively (sources.md C8, C8b).
  - On-screen source captions for every number/study shot (shotlist 'source_caption', rendered as ASS style Src, top-left).
- Frames: 60/60 generated, prompts/scene01–60.txt saved (S01 = approved sample). Contact-sheet QA (work/sheets/): S58 regenerated (malformed snorkeler; reject in frames/rejected/S58_203325.jpg). Upscaled with Lanczos (box CPU saturated by other agents' jobs) -> frames/hd (1920x1080) + frames/master (2560x1440).
- Thumbnail: thumbnail.png (1280x720) + thumbnail_small.png; text "84% / ALREADY HIT"; prompt + rationale in prompts/thumbnail.txt; tools/thumb_v02.py.
- Tools copied to tools/ and adapted: paths -> video-02; prep_shots uses shotlist chapters + src captions; build_audio CH_GAP=2.6 s; chapter titles now live ONLY inside the chapter pause (a_start-2.45 .. a_start-0.12) and cues are clamped to end before each title (make_subs + fix_sub_timing) -> no subtitle/title overlap by construction; assemble chapter boundary a_start-2.45.

## Done (2026-12-17 resume)
- Narration TTS (Chatterbox, Kokoro am_eric ref audio/k_am_eric.wav, seed 7, exag 0.6, cfg 0.45) started in background ~20:31: cd audio && THREADS=3 SEED=7 /workspace/chatterbox_venv/bin/python tts_chatterbox.py tts_items.json > tts_full.log. VERY slow (~2.3 it/s) because another agent's Chatterbox job (giants-go-bust/03_kodak) and a whisper job share the 8 CPUs. Script skips finished shots, so it can simply be re-run if it dies. Check: ls audio/shots | wc -l (target 60).

## RESUME HERE list from 2026-12-16 (all steps below completed on 2026-12-17; kept for reference)
1. When audio/shots has 60 WAVs: score takes: /workspace/chatterbox_venv/bin/python tools/score_takes.py 'audio/shots/S*.wav' ; re-render any slurred/mismatched shot with another SEED into audio/cand and copy over (as video 1).
2. python3 tools/prep_shots.py && python3 tools/build_audio.py
3. /workspace/chatterbox_venv/bin/python tools/asr_words_pershot.py (faster-whisper small)
4. python3 tools/mix_audio.py   (music/make_music.py original bed, -36 LUFS ≈ 21 dB under -15 LUFS voice, sidechain duck, final -14 LUFS)
5. python3 tools/make_subs.py && python3 tools/fix_sub_timing.py
6. python3 tools/assemble.py plan && python3 tools/kenburns.py work/plan.json 3 && python3 tools/assemble.py   -> final/video-02.mp4
7. /workspace/chatterbox_venv/bin/python tools/qa.py ; tools/qa_sync.py ; tools/asr_hook.py ; screenshots to qa_shots/ ; write qa.md (check: no cue overlaps titles, hook first sentence < 5 s, -14 LUFS).
8. seo.md (title "What If Every Coral Reef on Earth Vanished? From Day One to 500 Million Years", chapters from work/titles.json real times, sources, tags <500 chars, #WhatIf #CoralReefs #Science, "Images created with Grok" + AI narration), licenses.md (copy video-01's + thumbnail/Leggat notes), update this file.

- Narration: 60/60 shots rendered, scored, assembled (prep_shots, build_audio, asr_words_pershot).
- Music mix done (music_mix at -14 LUFS). Subtitles: make_subs + fix_sub_timing (work/subs.ass last updated 09:18).
- Ken Burns + assembly: final/video-02.mp4 encoded 09:18-09:25 (work/asm.log FINAL OK).
- Final QA on the new mp4 (09:26-09:32): qa.py, qa_sync.py, asr_hook.py, decode check, loudness -14.0 LUFS, TP -3.3 dBFS. qa_shots/ refreshed and inspected. qa.md written.
- seo.md checked: chapters match titles.json, tags 438 chars, hashtags + Grok/AI disclosure present. Fixed: added NOAA Ocean Service "How stony corals grow" to the description sources (it is cited on screen).
- licenses.md checked, OK.

## NEXT
1. Send title/description/tags/thumbnail from seo.md to the YouTube SEO bot.
2. DESICEN approval.
3. GitHub backup to stav888/video-hosting/parallel-suppose/ (handle the 408 MB size).
4. Upload pinned to account_id youtube_strove-toman for the Dec 29 18:53 slot; mark altered/AI content.

## Dec 17 ~09:40 — SEO final + GitHub backup
- Applied YouTube SEO bot review: final title "What If Every Coral Reef Vanished? Day 1 to 500M Years" (54 chars), short approved description, upgraded tags (457 chars).
- work/srcs.json check: on-screen captions cite Great Barrier Reef Foundation and British Geological Survey; both added to the Key sources line. Old seo.md kept at work/seo_before_seo_review.md.
- seo.md is now the final SEO-approved package. Settings: cat 27, English, not for kids, altered/AI = yes, account_id youtube_strove-toman, slot Tue Dec 29 2026 18:53 Israel time.
- Nothing uploaded to YouTube.
- GitHub backup done: release https://github.com/stav888/video-hosting/releases/tag/parallel-suppose-video-02 with asset video-02.mp4 (408,076,233 B, SHA256 1902e9d9...4cac, matches local). Folder https://github.com/stav888/video-hosting/tree/main/parallel-suppose/video-02 has README.md (links asset, SHA256, duration, slot), seo.md, thumbnail.png, qa.md; blob SHAs verified identical to local. Other bots' folders untouched.
- NEXT: DESICEN approval of final package, then upload pinned to youtube_strove-toman for Tue Dec 29 18:53 Israel time.

## Dec 20 2026 ~10:40 Israel time — UPLOADED (private)
- Uploaded via Composio MULTI_EXECUTE (account youtube_strove-toman, channel UCoWqtvjnUStrzXdiWK8L-9g / Parallel Suppose) → videoId **q2Luiz6aQqw**, privacyStatus private, category 27, madeForKids false, uploadStatus processed, processingStatus succeeded, duration PT9M2S, HD.
- Staging: downloaded the GitHub release asset (public) into the Composio sandbox /home/user, SHA256 1902e9d9...4cac matched, upload_local_file -> s3key. Do NOT upload again (duplicate).
- Title/description/tags = seo.md (SEO-approved).
- Thumbnail NOT set: YOUTUBE_UPDATE_THUMBNAIL -> 403 "channel is not verified" (phone verification at https://www.youtube.com/verify).
- publishAt and containsSyntheticMedia NOT set (no pinnable Composio tool; proxy forbidden). Manual in Studio: schedule Tue Dec 29 2026 18:53 IL, Altered content = Yes, thumbnail.
- GitHub backup kept (not public yet).
- Studio: https://studio.youtube.com/video/q2Luiz6aQqw/edit
