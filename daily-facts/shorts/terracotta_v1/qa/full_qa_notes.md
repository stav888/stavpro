# Terracotta Army v1 — full edit QA (1 Dec 2026, Israel time)

File: `edit/terracotta_full.mp4`
- 1080x1920, 24 fps, H.264 + AAC mono 48 kHz, duration 68.375 s
- Muxed loudness: -16.4 LUFS, true peak -1.5 dBTP (matches narration.wav)
- Picture tail 0.6 s after narration. Paper fade in/out. No title card, no overlays.

Audio
- Flow clip audio is muted. Muxed sound matches `audio/narration.wav` (AAC rms diff ~0.0006).
- Inter-sentence gaps are 0.40 s and effectively silent (rms about -91 to -130 dB).
- Tail after the last line is silent (no flute or other Flow bed).
- All 10 line onsets have silence immediately before the word and clear energy on the first syllable. Start pad 0.15 s. First word "In" is not clipped.

Subtitles
- Montserrat Bold 78 px at 1080, spoken word in #00E5FF, English matches the approved script.
- "221 BC," and "Qin Shi Huang." display exactly as written. No extra on-screen text, no em dashes.

Timing
- Narration 67.76 s, video 68.375 s. Target was 55–62 s; this is long because Kokoro af_heart at 0.88 on the approved script ran long. Script was not rewritten.
- TTS-only pronunciation: "221 BC" was spoken as "two twenty-one B C". Subtitles still show "221 BC,".
- Holds are symmetric around each 7.92 s clip (about 2.7–3.8 s). No hold-timing change to hide Flow morphs.

Visual issues (kept, as approved)
- Pair 1: mid-clip cross-dissolve; the three blue-jacket farmers disappear, then return; some face/hair morph in the middle of the move.
- Pair 3: mid-clip ghosted close-up warrior, then the archer/cavalry end frame; a stray rider can appear on the pit rim.
- Pairs 2, 4 and 5 also have Flow cross-dissolves/ghosting at mid-clip (pair 5 rear ranks go sketched/bearded before settling).
- Pair-to-pair transitions are brush wipe / golden light / brush / golden as planned, ~1.2 s, no ink bloom.
