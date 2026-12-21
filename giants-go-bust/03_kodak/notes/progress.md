# Kodak (video #3) production progress

Pipeline = Nokia (videos/02_nokia) with tools copied to tools/ and adapted (script/shotlist_final.json, kodak_final.mp4, music seed 31 / A-minor bed, qa_sync hook word "anyway" in S04).

1. Script final: script/script_kodak_final.md, narration_final.txt, shotlist_final.json/.md (80 shots). Cash comparison 2001 vs 2011 removed (DESICEN condition); replaced with the sourced line "By two thousand eleven, Kodak was rapidly using up its cash reserves." [S2]. v1 drafts in script/drafts_v1 (scrubbed). finalize_script.py reproduces it.
2. Frames: 79 generated + approved sample for S01. frames/raw, frames/raw_map.txt, frames/prompts_final.json. Contact sheets build/contact/. Rejected & regenerated: S25 (modern compact camera in a 1970s scene), S30 (modern DSLR for 1989) -> frames/rejected/.
3. TTS: background runner tools/bg_tts_then_upscale.sh (waits for free RAM; first run OOM-killed 16 Dec 20:33 because other bots' TTS jobs filled RAM). Pronunciation-only tweaks in audio/tts_items.json: I.D.C., Easy-Share, Fuji-film, Koda-chrome, Super-Eight (same token count; subtitles keep script wording).
   Throughput: 16 Dec evening with 3 chatterbox jobs on the box: 350-1250 s per shot (~0.01x realtime). 17 Dec 06:15 with the box mostly free: ~23 s per ~7.8 s shot (~0.33x realtime), 6 threads, one process.
4. tools/bg_after_tts.sh waits for build/TTS_DONE, then ASR check -> upscale -> audio -> subs -> assemble -> QA.

## State 17 Dec 07:13 IST (paused by parent to save usage)
- TTS: 40/80 shots done. Runner tools/bg_tts2.sh (PID 261030 -> python 261041, 3 threads, OMP passive). Old 6-thread runner (122851/129824) killed by me at 07:09 (ours; it crawled at 2.4 s/token). PID 111284/257176 = another bot (parallel-suppose), untouched.
- Throughput: uncontended ~23 s per 7.8 s shot; contended 6-thread 113-476 s/shot; 3-thread first shot S40 93.5 s for 7.5 s audio.
- tools/pipeline_after_tts.sh (PID 263743, log notes/pipeline.log): waits for build/TTS_DONE + no Kodak TTS process -> ASR check (build/asr_check_all.txt) -> Real-ESRGAN frames/hd + frames/master + thumbnail master.
- Old tools/bg_after_tts.sh killed (replaced by the above).

## Resume steps (after notes/pipeline.log says PIPELINE STAGE 1 DONE)
1. Review build/asr_check_all.txt; retake bad shots (seeds 8/9 into audio/takes/, as Nokia) incl. S13 (generated across the overnight pause).
2. python3 tools/build_audio.py && python3 tools/mix_audio.py   (music bed seed 31, -14 LUFS)
3. /workspace/chatterbox_venv/bin/python tools/asr_words_pershot.py && python3 tools/make_subs.py && python3 tools/fix_sub_timing.py
4. python3 tools/assemble.py 4  -> final/kodak_final.mp4 ; 2-pass x264 ~180 MB -> final/upload/kodak_upload.mp4 (as Nokia final/upload/pass*.log)
5. /workspace/chatterbox_venv/bin/python tools/qa.py ; python3 tools/qa_sync.py ; stills/contact sheet ; notes/qa.md
6. python3 tools/make_seo.py (notes/seo.md, final/upload_description.txt, upload_tags.txt)
7. python3 tools/make_thumbnail.py thumbnail/master/thumb_bg.jpg final/thumbnail.jpg  (1280x720 JPG)
8. GitHub stav888/video-hosting giants-go-bust/kodak/ only (LFS or split); catbox mp4 + thumbnail.
- 17 Dec 11:01 IST: stage 2 done. Repo commit ea3ca94 (split parts). catbox failed: TLS to catbox.moe reset (Send failure: Broken pipe); files.catbox.moe reachable.
- 11:02 IST: catbox retried (direct and proxied): TLS connection to catbox.moe/litterbox.catbox.moe reset every time. Not uploaded. Responses empty in final/upload/*catbox_response.txt.
