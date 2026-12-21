# Carnac stones: lessons learned

## 2026-12-17: first build (carnac_v1)
- Same pipeline as yakhchal_v1, Krea batches of 5.
- img02: "stone axes" in the prompt gave metal-looking axe heads twice, which contradicts "No metal tools" on screen at that moment. Fixed by asking for empty hands and no tools at all. Lesson: Krea draws any axe or pick as metal; show prehistoric tools only in close views, or not at all.
- Phonemes: Carnac /kɑɹnˈæk/, Ménec /mˈeɪnɛk/, Kermario /kɛɹmˈɑɹioʊ/. Whisper hears "Mayneck" and "Keir Mario", which is the intended sound.
- QA (Whisper small.en float32, chunks): word match 0.947. Differences: number formatting (3,000, eleven vs 11, four vs 4), the two place names above, and "rows" heard as "rose" in line 9 (the same word is heard as "rows" in lines 1 and 2, so this is ASR, not a narration error).
- Final: 1080x1920, 30 fps, 1560 frames, 52.00 s, -16.1 LUFS, true peak -1.5 dBFS. First frame has no text. Cover "3,000 / STONES." Share files under 300 KB.
- Krea units: 24 (10 scenes + 2 retries). Nothing uploaded, scheduled, pushed or deleted.
