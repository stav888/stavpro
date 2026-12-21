
## 2026-12-16: Full QA of Sacsayhuamán (sacsayhuaman_v1)
- The final video from the earlier run was already complete and passed QA with no re-encode: 1080x1920, 30 fps, 1544 frames, 51.47 s, 36.2 MB, -16.0 LUFS integrated, true peak -1.4 dBFS.
- Lesson: transcribing the whole 51 s file in one pass with faster-whisper small.en is unreliable. It skipped lines 2 to 6 and gave timestamps that were off by about 25 s. The per-line script (qa/whisper_lines.py) also returned empty text for 4 lines, and its time offset is wrong by 0.5 s. Transcribing in chunks of 2 to 3 lines, split at the gaps between lines and padded with 0.5 s of silence, matched the script. Whisper sometimes adds a phantom repeat at the start of a chunk ("How did the?"), so check the waveform before calling it a real repeat.
- Lesson: check that the first word of each line is not clipped with the energy envelope (10 ms RMS). Every line starts from digital silence and rises gradually, so none is clipped. Line 2 starts at 4.13 s, before 5.0 s.
- The subtitles match notes/script_en.txt word for word, including "100-tonne" and "Sacsayhuamán:". The highlight color measured about RGB(0,227,251), which is #00E5FF after compression.
- The cover SEO fix (larger figure) was already applied before this QA. The original is kept as thumbnail/cover_v1_before_seo_fix.png and copied to thumbnail/cover_v1.png.
- Lesson: share/cover.jpg was 302 KB, just over the 300 KB limit. Re-exporting it at -q:v 4 brought it to 284 KB. Check the size of every share file.
- No Krea units were used. Nothing was uploaded or scheduled, and nothing was deleted.
