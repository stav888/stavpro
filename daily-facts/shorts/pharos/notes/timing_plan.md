# Pharos timing plan (Kokoro af_heart 0.88, gaps 0.40 s, -16.4 LUFS, total 64.02 s)
| Pair | Lines | Line durations (s) | Segment (s) | Hold before | Clip | Hold after |
|---|---|---|---|---|---|---|
| 1 | 1+2 | 6.64 + 7.32 | 0.00-14.71 (14.71) | 3.39 | 7.92 | 3.39 |
| 2 | 3+4 | 5.65 + 5.70 | 14.71-26.86 (12.15) | 2.12 | 7.92 | 2.12 |
| 3 | 5+6 | 6.12 + 5.36 | 26.86-39.13 (12.28) | 2.18 | 7.92 | 2.18 |
| 4 | 7+8 | 4.91 + 5.87 | 39.13-50.72 (11.58) | 1.83 | 7.92 | 1.83 |
| 5 | 9+10 | 6.22 + 6.33 | 50.72-64.02 (13.30) | 2.69 | 7.92 | 2.69 |
Segment boundaries sit mid-gap between lines (0.15 s head/tail on the file). Holds = freeze of the clip's own first/last frame.
Clip length used: 7.92 s. Measured: all five clips (pairs 1–5) are 7.916667 s (24 fps, 190 frames, 720x1280). Timing holds above stay valid.
Line durations are the joined cores (150 ms pads trimmed, internal pauses capped at 0.20 s). Line 2 raw WAV with pads was 8.09 s; the speech core is 7.32 s, under 8 s.
Narration: `/workspace/arete/pharos/audio/narration.wav` (48 kHz, loudnorm I=-16, measured -16.4 LUFS, true peak -1.5 dBTP).
