# Progress: Nokia video #2 (resume notes). Times are Israel time (IST).
Working dir for every command: /workspace/giants-go-bust/videos/02_nokia (tools copied from ../../tools, not edited in place).

## Pipeline order (to resume)
1. TTS: cd audio; SEED=7 /workspace/chatterbox_venv/bin/python tts_chatterbox.py tts_items.json (skips existing shots). Log audio/tts_full.log.
2. Images: GenerateImage per shot (prompts in scripts/shotlist.json) -> frames/raw/Sxx.jpg; review; rejects -> frames/rejected/.
3. Upscale ONLY AFTER TTS FINISHES: bash tools/upscale_all.sh (idempotent).
4. python3 tools/build_audio.py; python3 tools/mix_audio.py
5. chatterbox_venv python tools/asr_words_pershot.py; python3 tools/make_subs.py; python3 tools/fix_sub_timing.py
6. python3 tools/assemble.py 4 -> final/nokia_final.mp4
7. QA: chatterbox_venv python tools/qa.py; python3 tools/qa_sync.py; stills; notes/qa.md
8. Thumbnail, notes/seo.md.

## Status log
- 13:14: folders + tools copied; tts_items.json (5 pronunciation tweaks); TTS started (note: two other agents' TTS jobs are also running on the box, so it will be slower).
- 13:20: S30 verified from full InfoWorld page; line kept (notes/script_changes.md).
- 07:43 (Dec 10): resumed after interruption/box restart. TTS restarted at 8 threads (box idle); S01,S02 already done.
- 07:46: images complete 74/74 (S73,S74 retried after Aborted). Rejects: S24_v1 (modern notch phone), S35_v1 (visible screaming face). Next: prompts_final.json, wait TTS.
- 07:55: tools adapted (paths, nokia_final.mp4, TAIL=20 s, qa_sync 8 chapters + hook 'on its own', new music bed make_music_nokia.py Dm-Bb-F-C/Dm-Bb-Gm-A seed 23, thumbnail text). frames/prompts_final.json written. Thumbnail bg generated (prompt in thumbnail/thumb_bg.prompt.txt). TTS running fast (~20 it/s).
- 07:50: ASR check found S01 truncated ('not on its own' missing), S02 dropped a number, S03 dropped 'burning' (takes from earlier contended run). Moved to audio/takes/, restarted full TTS run (log audio/tts_run2.log). Will ASR-check every shot and retake bad ones with seeds 8/9 (Blockbuster practice).
- 07:53: another agent's ffmpeg encode (blockbuster re-encode) took most CPU; TTS at 8 threads crawled (3 s/it). Restarted TTS at 4 threads -> ~14 it/s.
- 08:08: TTS 37/74.
- 08:25: TTS 74/74 done. Robust ASR check (tools/asr_check2.py, build/asr_check2.jsonl): all >=0.95 except S53 (tail unclear), S63 (maybe 'point two' dropped); S33 names/S66 normalization only. Retaking S53,S63 with seeds 8,9.
- 08:28: retakes: S53 keep seed 7 (re-check 1.00), S63 -> seed 8 (seed 7 had a 'total total' stutter). TTS final. Starting upscale (TTS no longer running).
- 08:31: build_audio total 565.94 s (incl. 20 s end tail); mix -14.0 LUFS, TP -3.1, new bed (make_music_nokia.py, seed 23). Upscale running in background.
- 08:32: resumed after 2nd interruption. Upscale still running (17/74). Running asr_words_pershot in background (build/asr.log).
- 08:45: upscale 74/74 done (hd+master). First asr_words pass: many shots truncated by whisper; patched asr_words_pershot (peak-normalize, 3 pads, number-aware score via tools/numnorm.py). Re-running.
- 08:45: Ken Burns clips rendering (build/clips, atomic .tmp->mp4) in parallel with ASR.
- 08:46: thumbnail done: final/thumbnail.jpg (+_320x180.png, _246x138.png); bg upscaled thumbnail/hd+master; prompt in thumbnail/thumb_bg.prompt.txt.
- 08:47: notes/seo.md written (chapters from real render timeline).
- 08:53: ASR words done (1416 words; S17 re-run, all shots matched >=0.90). KB clips 74/74. Next: subs.
- 08:53: subs built (139 cues, 8 chapter titles; fix_sub_timing re-anchored 71 shot-first cues to speech onset; no short/overlap cues). Rendering final (build/assemble.log).
- 09:04: FINAL rendered final/nokia_final.mp4 (319 MB). Running QA.
- 09:05: QA done -> notes/qa.md (all sync checkpoints within 0.09 s; -14.0 LUFS; no black; hook 'own' at 3.22 s), 4 stills in final/stills, contact sheet notes/contact_sheet.jpg. Production complete; awaiting approval. Nothing uploaded.
