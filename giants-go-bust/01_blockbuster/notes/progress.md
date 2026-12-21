# Progress: Blockbuster video #1 (resume notes)
Times are Israel time. Updated as work proceeds.

## Done
- [x] 76 images in frames/raw/S01-S76.jpg (1280x720). Prompts are in frames/prompts_final.json, and rejects are in frames/rejected/.
- [x] Real-ESRGAN CPU upscale (tools/upscale_all.sh, tools/esrgan_cpu.py) writes frames/hd (1920x1080) and frames/master (2560x1440). Partly done: 40/76 at 11:53. It was paused (SIGSTOP) because it slowed TTS about 25x. It is idempotent, so restart it and it skips existing files.
- [x] Thumbnail: final/thumbnail.jpg (tools/make_thumbnail.py, Anton OFL text). Background prompt is in thumbnail/thumb_bg.prompt.txt.
- [x] Music generator music/make_music.py (original numpy synth).
- [x] Scripts written:
  - tools/build_audio.py: per-shot trim plus gaps, giving audio/narration_raw.wav and build/timeline.json
  - tools/mix_audio.py: narration -15 LUFS, music bed, sidechain duck, final -14 LUFS, giving audio/mix_final.wav
  - tools/asr_words.py: faster-whisper word timestamps, giving build/asr_words.json
  - tools/make_subs.py: build/subs.ass (subtitles plus chapter title overlays), subs.srt, asr_report.json
  - tools/kenburns.py and tools/assemble.py: clips, chapter crossfades, burned subtitles, final/blockbuster_final.mp4
- [x] 11:55: hook reorder (S01/S04 text), see notes/script_changes.md.

## Pipeline order (to resume)
1. Chatterbox TTS of all shots into audio/shots (cd audio; tts_chatterbox.py tts_items.json, which skips existing files). Re-take S01 and S04 with --force via a 2-item JSON.
2. Resume the upscaler: `kill -CONT` its pids, or rerun tools/upscale_all.sh.
3. python3 tools/build_audio.py, then python3 tools/mix_audio.py.
4. chatterbox_venv python tools/asr_words.py audio/narration_norm.wav build/asr_words.json, then python3 tools/make_subs.py. Check the flagged shots.
5. python3 tools/assemble.py 4
6. QA (tools/qa.py), stills, notes/qa.md, notes/seo.md.

## Status log
- 11:53: TTS 70/76.
- 11:57: TTS 76/76 done (S01/S04 retaken). build_audio total 525.47 s; mix -14.0 LUFS TP -3.2. Upscaler resumed.
- 12:03: S04 re-take seed 8 chosen (onset). Rebuilding audio + ASR + subs.
- 12:12: S51 -> seed 8 take; S13 kept. Rebuilding audio/ASR/subs, then render.
- 12:16: render started (tools/assemble.py 5), log build/assemble.log
- 12:18: notes/seo.md written. Render in progress.
- 12:43: render done FINAL OK. Starting QA.
- 12:4x: QA found a subtitle defect: 3 orphan tail cues are too short ("nineteen eighty-five." 0.15 s; "to the neighborhood around it." 0.68 s; "late fees." negative, so invisible). The fix is to merge them into the previous cue, then re-burn the subtitles. Audio and Ken Burns are unchanged.
- 12:50: QA found whisper's first-word timestamps start early (S08 by 1.5 s, S11/S19/S23/... by about 1.3 s, and 0.4-0.6 s on most others). Fix: tools/fix_sub_timing.py anchors each shot's first cue to the measured speech onset (lead-in 0.08 s) and extends the previous cue's end. 69 cues adjusted; no short cues or overlaps remain.
- 12:51: subtitle-only re-render restarted (python3 tools/assemble.py subsonly; chapter clips and audio reused; log build/assemble_subsonly.log). The previous final was kept at final/prev/blockbuster_final_v1_subcue_defect.mp4.
- 12:55: subtitle-only re-render done FINAL OK. QA rerun on final file: -14.0 LUFS, no black frames, all sync offsets <=0.3 s.
- 12:57: notes/qa.md written; 4 stills in final/stills/. Production complete. Nothing uploaded or sent.
- 13:00: SEO review fixes: seo.md title/description/tags updated; thumbnail v2 (final/thumbnail.jpg, old = final/thumbnail_v1.jpg); notes/upload_plan.md written.
