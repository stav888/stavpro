# Mohenjo-daro: lessons learned

## 2026-12-17: first build (mohenjodaro_v1)
- Pipeline and new card logic copied from yakhchal_v1. Krea in batches of 5 with Promise.allSettled.
- Bug: the TTS replace for "700" ran before "1700 BC" and produced "1seven hundred". Replace longer number strings first (or use whole-word regex). Caught by the words.py alignment assert.
- img04 (street) was regenerated twice: v1 had pitched tiled roofs, v2 a modern-looking metal drain grate, v3 a thin overhead line that reads like a power cable. Kept v1 (pitched roofs are a small style issue only). Lesson: for Indus streets say "flat rooftops with low parapets" and never mention drains in a street-wide prompt; ask for drains only in close views.
- img09 seal shows invented pictographic signs on purpose (Indus script look). They are part of the artwork, not an on-screen text overlay.
- QA (Whisper small.en float32, chunks): word match 0.966. All differences are number formatting ("4 ,500", "40 ,000", "B .C."). Mohenjo-daro phonemes /moʊhˈɛnʤoʊ dˈɑɹoʊ/ were heard correctly.
- Final: 1080x1920, 30 fps, 1547 frames, 51.57 s, -16.0 LUFS, true peak -1.5 dBFS. First frame has no text. Cover "4,500 YEARS / OF DRAINS." Share files under 300 KB.
- Krea units: 24 (10 scenes + 2 retries). Nothing uploaded, scheduled, pushed or deleted.
