# Newgrange: lessons learned

## 2026-12-16: finishing the cut after the interrupted run
- The previous run had already built edit/video_noaudio.mp4 (1080x1920, 30 fps, 1566 frames, 52.2 s) with Ken Burns, watercolor dissolves and burned-in Montserrat Bold subtitles. The video stream was decoded fully and matched the sources, so it was reused as is. Only the audio mux was missing: final/newgrange_final.mp4 = video stream copy + narration.wav (AAC 192k stereo, padded with silence to the video end).
- Line 10 already said "It was never an accident. They built the tomb to catch the winter sunrise." (checked in script_en.txt, audio/script_tts.txt, lines.json and by whisper). No Kokoro regeneration was needed, and no Krea units were used.
- faster-whisper small.en with compute_type int8 gave unstable, garbled transcripts on this box (different output on each run, sometimes cut off mid-file). The same model with compute_type float32 was stable and matched the script line by line. Use float32 for transcript QA. "hid" is heard as "hit" and "O'Kelly" as "O'Kelley": these are spelling variants of homophones, not narration errors.
- share/cover.jpg still held the old "THE HIDDEN SLOT" cover. It was kept as share/cover_old_hidden_slot.jpg, and share/cover.jpg was rebuilt from thumbnail/cover.png ("1 DAY A YEAR").
- The last ~0.4 s fades to the paper colour (intentional ending in build.py). It is not a black frame, but the very last frame is nearly blank, so don't pick it as a thumbnail.
- QA frames at full 1080x1920 came out over 300 KB at quality 90. Quality 85 to 88 brings them under 300 KB.
