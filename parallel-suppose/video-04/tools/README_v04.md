# Video 04 tools (copied from video-03 on 2026-12-17, Stage 3A)
- All paths point to /workspace/parallel-suppose/video-04; final output: final/video-04.mp4.
- Chapter cards come from the shotlist.json "chapter" fields via tools/prep_shots.py -> work/shots.json -> tools/make_subs.py:
  0: Intro (S01) | CHAPTER 1: Day 1 (S07) | CHAPTER 2: Weeks to Months (S14) | CHAPTER 3: The First Year (S22) |
  CHAPTER 4: The Arctic Debate (S31) | CHAPTER 5: The Human Side (S41) | CHAPTER 6: The Twist (S49) | CHAPTER 7: What Now? (S58)
- Thumbnails: tools/make_thumb_v04.py -> thumbnail_634k.png ("634,000 / SAVED?"), thumbnail_pest.png ("NOT JUST / A PEST").
- Music: music/make_music.py (video-04 key: E minor, seed 64): python3 music/make_music.py DUR music/bed.wav 64
- frames/hd and frames/master are Lanczos upscales of frames/raw (Stage 3A). tools/upscale_all.sh (ESRGAN) is optional.
- TTS: run audio/tts_chatterbox.py from inside audio/ (it uses relative shots/ and k_am_eric.wav).
