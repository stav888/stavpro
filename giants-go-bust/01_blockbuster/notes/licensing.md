# Licensing / pipeline notes (2026-12-09) - nothing bought, no sign-ups
Checked existing StavKing pipelines: /workspace/stavpro-backup/history-storyteller (docs/narration.md, requirements/system-deps.md), /workspace/qa-arete-femvoice, /workspace/qa-arete-petra-kokoro20, /workspace/arete/femvoice, /workspace/chatterbox_venv, /workspace/kokoro_venv, /workspace/final_music_info.json, /workspace/flowkit.

## Narration voice (reuse what exists)
- **Chatterbox TTS (Resemble AI, MIT) voice-cloned from a Kokoro-82M `am_eric` reference clip (Apache-2.0)** - the locked "Smart History Knowledge" pipeline, approved by StavKing 2026-11-07. Entire chain is commercially licensed (StavKing forbids LibriVox/unknown-licence reference voices). Installed on this box: /workspace/chatterbox_venv (chatterbox-tts 0.1.7, resemble-perth) and /workspace/kokoro_venv.
  Locked settings: seed 7 before every take, exaggeration 0.6, cfg_weight 0.45, CPU, one take per PARAGRAPH, plain concatenation (no atempo), breath gate, loudnorm I=-16 TP=-1.5, 48 kHz. Scripts: /workspace/stavpro-backup/history-storyteller/scripts/voice/ (make_kokoro_reference.py, chatterbox_paragraphs.py, join_paragraphs.py, process_narration.py, asr_words.py).
  Long-form caveat: that pipeline was proven on <90 s Shorts. A ~10 min narration = ~35 paragraphs on CPU; expect a slow render (not benchmarked yet) - test 2-3 paragraphs first and measure real-time factor. Fallback: plain Kokoro-82M (Apache-2.0) voices (e.g. am_michael / bm_george / am_fenrir; samples in /workspace/voice-samples/) - fast on CPU and already QA'd as clean in /workspace/qa-arete-*.
- **Not viable for commercial use / retired**: edge-tts (retired 2026-11-07 in the shorts pipeline; unofficial use of Microsoft's online service), LibriVox-derived references, anything needing a paid key (ElevenLabs, Suno API key in flowkit's fk-gen-music skill = paid, do NOT use without StavKing approval).
- Proposed voice for this channel: male documentary narrator (Kokoro am_eric-based Chatterbox, as above) -> **needs StavKing/DESICEN approval of a sample** (generate after script approval).

## Music
- Precedent on this box: **original ambient pad synthesized in Python (numpy)**, mixed ~-47 dB mean, 2 s fade in / 3 s out (/workspace/final_music_info.json, /workspace/bg_music_raw.wav) - zero licensing risk because it is our own work. Recommended default for this channel: synthesize a darker, slower documentary bed (minor-key pad + low pulse), ~11 min, with a few variations per chapter.
- Third-party options if wanted (licence must be re-checked on the day of download and the licence text saved in the project): Kevin MacLeod / incompetech (CC BY 4.0, attribution required in the description), YouTube Audio Library tracks flagged for commercial use (needs the signed-in YouTube Studio - no browser on box), Pixabay Content License tracks. I did NOT download or verify any of these yet.
- Avoid: Suno/Udio outputs (paid keys; ToS), any "free" track without a written commercial licence, Content-ID-flagged tracks.

## Images / fonts / assets
- Stills via GenerateImage (cursor.studio). Output is 1280x720 JPEG -> upscale to 1920x1080 with Real-ESRGAN (already the box approach for shorts) before Ken Burns. Commercial-use terms of the GenerateImage provider were NOT independently verified here - flag for StavKing/DESICEN. Prompts forbid real logos/likenesses.
- Subtitle font: use an OFL font already on the box, e.g. Roboto / Noto Sans in /usr/share/fonts/truetype/sand-box/google/ (Patrick Hand is the Shorts hand-drawn font - wrong look for this channel).
- ffmpeg 7.x + faster-whisper (MIT) for word-timed subtitles and the audio/subtitle sync QA step.
- No real photos/footage of Blockbuster/Netflix planned (avoid trademark/copyright issues); if archival pictures are ever wanted, only Wikimedia Commons files with a clear free licence and saved attribution.

## Image generator commercial terms (checked 2026-12-09)
- Images were made with Grok Bot's built-in GenerateImage tool (xAI / Grok image generation).
- xAI Consumer Terms of Service (https://x.ai/terms-of-service), "User Content": "as between you and xAI, you retain your ownership rights to the User Content" (Output is included). No commercial-use restriction is stated. xAI gets a broad license to use the content.
- Attribution: the terms "ask that when using Output, you attribute the Service as having generated the Output" per the Brand Guidelines (e.g. "Created with Grok"). Action: add "Images created with Grok" to the video description.
- The Acceptable Use Policy forbids removing watermarks or metadata from outputs. Our raw frames were upscaled and recompressed but not edited to remove any visible mark.
- Outputs may not be unique, so other users may get similar images.
