# Yakhchāl: lessons learned

## 2026-12-17: first build (yakhchal_v1)
- Same pipeline as pontdugard_v1. Kokoro in /workspace/kokoro_venv; build and Whisper on system python3.
- Krea: two batches of 5 with Promise.allSettled and job ids saved at once. No 429, no orphans. Units used: 20.
- Pronunciation via Kokoro phoneme links: yakhchāls /jˈækʧɑlz/, sarooj /sɑɹˈuʤ/, Kerman /kɛɹmˈɑn/. Whisper hears "yak shawls" and "Saruj", which is the intended sound.
- Subtitle cards: words.py now always ends a card at . ? ! and folds a lone sentence-final word ("hair.", "high.") into the card before it, so no card crosses a sentence and no single-word orphan cards. Numbers ("18") are not left at a card end.
- QA (Whisper small.en float32, chunks): word match 0.974. "used sarooj" heard as "use Saruj": the d merges into the s (normal coarticulation), not a missing word.
- Final: 1080x1920, 30 fps, 1502 frames, 50.07 s, -16.0 LUFS, true peak -1.5 dBFS. First frame has no text. Cover and share files under 300 KB.
- Nothing uploaded, scheduled, pushed or deleted.
