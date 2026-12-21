# Pont du Gard: lessons learned

## 2026-12-17: first build (pontdugard_v1)
- Pipeline copied from sacsayhuaman_v1 (tts_lines.py, join.py, words.py, build.py), paths changed. Kokoro runs only in /workspace/kokoro_venv/bin/python (system python3 has no kokoro module). build.py and faster-whisper run on system python3.
- Krea: sending 10 generate calls at once hit 429 CONCURRENCY_LIMIT_REACHED (limit 8 k2 jobs). Promise.all threw, so the 7 job ids that did succeed were lost from the result. Recovered them via list_files (scope drive) + read_files download URLs (the provenance id in the URL is the job id) and identified scenes by eye. Lesson: submit at most 6 at a time with Promise.allSettled, and save job ids right away.
- words.py: Kokoro gives "Pont du Gard" as one token; split it into words with times shared by letter count. Number words in subtitles ("50 km", "17", "49", "40,000") are mapped to their spoken forms for alignment. Added a no-break list so cards don't end on "the", "Pont", "du".
- QA (Whisper small.en float32, chunks of 2 to 3 lines): word match 0.952; all differences are spelling only ("km" vs "kilometers", "Neem" for Nîmes, "pond du gar" for Pont du Gard said the French way, "tons" vs "tonnes", "40 ,000").
- Final: 1080x1920, 30 fps, 1494 frames, 49.80 s, -16.0 LUFS, true peak -1.4 dBFS. First frame has no text. Cover and share files all under 300 KB.
- Krea units used: 22. Nothing uploaded, scheduled, pushed or deleted.
