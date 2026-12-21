# Toys "R" Us (video #4) production progress

Pipeline = Kodak (videos/03_kodak) with tools copied to tools/ and paths sed'ed to 04_toysrus. Later-stage tools (assemble, mix_audio, make_seo, qa, stills, stage2*) still contain Kodak-specific names/hooks and must be adapted before stage 2.

1. Script APPROVED by DESICEN 2026-12-17 with one change: hook sentence about ~$400M/yr debt service cut (detail kept in Chapter 6). script/script_toysrus_v1.md, narration.txt (1734 words, ~10:31), sources.md, shotlist.json/.md (90 shots). Hook now ends at ~29 s (S01-S04).
   Shot list build: tools/split_shots.py -> tools/shots_merged.json (hand-merged) + tools/scenes.py -> tools/build_shotlist.py.
2. Frames: 90/90 in frames/raw (S01 = approved sample). Prompts in frames/prompts_final.json, map frames/raw_map.txt. Contact sheets build/contact/sheet_1..6.jpg.
   Rejected & regenerated: S26 (pseudo-text newspaper headline), S79 (store signage resembling retailer branding), S81 (readable "Toy Store" text). Originals in frames/rejected/.
3. TTS: audio/tts_items.json (pronunciation-only tweaks: K-K-R, C-N-B-C, C-N-N, F-A-O, M-G-A, Funding-Universe, E-commerce-D-B, Toys-R-Us dot com, D-C.). Same voice k_am_eric.wav, exaggeration 0.6, cfg 0.45, SEED 7, 3 threads, OMP passive.
4. Background pipeline: tools/pipeline.sh (started 17 Dec 11:13 IST via nohup setsid, log notes/pipeline.log):
   tools/bg_tts.sh (one process, skips done shots, retries after crash/OOM, waits for >5 GB RAM) -> build/TTS_DONE -> ASR check (build/asr_check_all.txt) -> waits for 90 raw frames -> Real-ESRGAN frames/hd + frames/master (tools/upscale_all.sh, 4 threads) -> "PIPELINE STAGE 1 DONE".
   Thumbnail background not generated/upscaled yet (do in stage 2).

## Resume steps (after notes/pipeline.log shows PIPELINE STAGE 1 DONE)
1. Review build/asr_check_all.txt; retake low-score shots (seeds 8/9 into audio/takes/, as Kodak audio/retake.py).
2. Adapt Kodak-specific names in tools (assemble.py, mix_audio.py music seed/key, qa_sync hook word, make_seo.py, stills.py, qa.py) to toysrus.
3. build_audio.py && mix_audio.py (-14 LUFS) ; asr_words_pershot.py && make_subs.py && fix_sub_timing.py ; assemble.py -> final/toysrus_final.mp4 ; 2-pass ~180 MB -> final/upload/toysrus_upload.mp4
4. qa.py, qa_sync.py, stills, notes/qa.md ; make_seo.py ; thumbnail (GenerateImage bg -> upscale -> make_thumbnail.py)
5. Repo stav888/video-hosting giants-go-bust/toysrus/ only ; catbox. No YouTube.
