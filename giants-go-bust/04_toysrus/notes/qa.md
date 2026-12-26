# QA report: final/toysrus_final.mp4 (Toys R Us, video #4)

Checked 26 Dec 2026, about 16:55 IST. Tools: ffprobe, ebur128, blackdetect, speech-onset detection on the narration stem (tools/qa_sync.py, tools/qa.py), faster-whisper (tools/asr_check2.py, tools/asr_words_pershot.py), visual review of stills and contact sheet. Raw results: build/qa.json, build/qa_sync.json.

## Pipeline note
- Stage 2 first launch (17 Dec 17:44 IST) died at once: `tools/stage2.sh: line 6: notes/pipeline.log: No such file or directory` (relative log path after `cd audio`). Fixed on 26 Dec so every log write uses an absolute path under the video folder (backup: tools/stage2.sh.bak_dec17). Rerun started 16:10 IST and finished 16:48 IST with `STAGE 2 DONE`; every step logged ok.
- Later-stage tools were checked for leftover Kodak names: assemble, mix_audio (music/make_music_toysrus.py, seed 41), qa, qa_sync (hook word "bicycle", which is in S04), make_seo, stills and make_thumbnail are all Toys R Us. No Kodak leftovers found.

## File
| Item | Value |
|---|---|
| Video | h264 1920x1080 30/1 yuv420p |
| Audio | aac 48000 Hz 2ch |
| Duration | 670.2 s (11:10). Narration ends at about 650.0 s, then about 20 s of end-screen space (last image, music fading, no subtitles). |
| Size | final/toysrus_final.mp4: 375,986,480 bytes. Upload copy final/upload/toysrus_upload.mp4: 185,396,654 bytes (2-pass, about 180 MB target), 670.2 s, 1920x1080. |
| Upload SHA-256 | 55f0ae914dc9412ef1a18f922c9136fde58ac097c26dccf5af9e91d0089db7f4 |

## Loudness
- Integrated loudness: **-14.0 LUFS** (target -14)
- LRA: 2.3 LU
- True peak: -3.0 dBFS (no clipping)
- Music: original numpy bed (music/make_music_toysrus.py, D minor, seed 41). Voice: Chatterbox TTS (MIT), same cloned reference and settings as Nokia/Kodak.

## Black frames
blackdetect found **no black segments**.

## Audio / subtitle sync (reference: speech onset on the narration stem)
| Checkpoint | Shot | Speech onset (s) | Subtitle start (s) | Offset |
|---|---|---|---|---|
| START (hook) | S01 | 0.41 | 0.33 | -0.08 s |
| CH1 | S05 | 30.04 | 29.96 | -0.08 s |
| CH2 | S13 | 83.28 | 83.20 | -0.08 s |
| CH3 | S22 | 151.19 | 151.11 | -0.08 s |
| CH4 | S31 | 219.44 | 219.36 | -0.08 s |
| CH5 | S44 | 319.26 | 319.19 | -0.07 s |
| CH6 | S54 | 394.60 | 394.52 | -0.08 s |
| CH7 | S59 | 431.35 | 431.27 | -0.08 s |
| CH8 | S67 | 489.17 | 489.09 | -0.08 s |
| CH9 | S78 | 569.50 | 569.42 | -0.08 s |
| END (last word ends) | S90 | 650.04 | 650.32 (subtitle end) | +0.28 s |
| END | S90 | 648.00 | 647.92 | -0.08 s |

- **Every checkpoint is within 0.3 s.** Across all 90 shots, subtitle start minus speech onset (qa_sync) ranges from -0.22 s to +0.08 s; the qa.py energy-onset check ranges from -0.22 s to +0.16 s. No shot exceeds 0.3 s. The -0.08 s is the deliberate lead-in applied by tools/fix_sub_timing.py.
- Whisper word times in tools/qa.py are unreliable on the first word after a chapter card (S01 shows -0.5 s because of the 0.5 s pad, S54 heard "it" instead of "More"); the energy onset is the reference, as in Kodak.
- 161 cues, none shorter than 0.8 s, no overlaps. Subtitle text matches the approved script narration for all 90 shots (normalized comparison). 9 chapter title cards.

## Hook
"When Toys R Us closed its last American stores in two thousand eighteen, it was easy to blame one villain: Amazon, and shopping online. But that story skips something huge. In two thousand five, the toy giant was bought in a leveraged buyout, and its interest bill jumped from one hundred thirty million dollars a year to three hundred ninety-four million. So what really killed Toys R Us? The answer starts in a bicycle shop, with a backwards letter R." Speech starts at 0.41 s. The last hook cue (S04) ends at 29.94 s, so the hook finishes inside the first 30 s. The ~$400M debt-service sentence is not in the hook (DESICEN's trim); it is in Chapter 6 (S57). Pass.

## First word of each sentence audible
Each shot WAV is trimmed with pre-roll. The loudest discarded head audio is -45.3 dB relative to peak (noise floor). **No clipped first words.**

## Narration content (TTS)
Retakes with seeds 8 and 9 for S29, S45, S60, S70, S75, S81 (audio/retake.json, takes in audio/takes/):
- S29: seed 7 garbled the end ("stepped up executive ... ürlich") -> replaced by seed 9 (1.00, "Lazarus had stepped down as chief executive in 1994").
- S70: seed 7 dropped the opening "There were attempts" -> replaced by seed 9 (1.00).
- S75: seed 7 repeated "Vornado, Vornado" -> replaced by seed 9 (0.927, no repeat).
- S81: seed 7 heard as "nearly $6 dollars of death" -> replaced by seed 8 (1.00, "nearly six billion dollars of debt").
- S45: kept seed 7. Retakes scored lower; the difference is ASR spelling of "Kohlberg Kravis Roberts", and the per-shot word pass hears the full line including "$6.6 billion".
- S60: kept seed 7. The first no-prompt check heard "five million dollars in long term", but the per-shot word pass on the assembled narration hears "five billion dollars in long-term debt" (17/17 tokens). Retakes also correct (0.909). Kept.
- Other low scores in the first ASR pass (S03, S40-S42, S50, S51, S57, S65, S73, S82, S84, S85) are number formatting or name spellings.
- Per-shot word pass doubled tokens in S67 ("of of", second token 0.04 s) and S33 ("gift -gift"); the stage-1 no-prompt check of the same files scored 1.00 and 0.958 with no repeat, so these are ASR artifacts.
- Pronunciation-only respellings in the TTS input (K-K-R, C-N-B-C, C-N-N, F-A-O, M-G-A, Funding-Universe, E-commerce-D-B); subtitles keep the approved script wording.

## Frames
90 frames, contact sheet notes/contact_sheet.jpg. Rejected and regenerated before upscaling: S26 (pseudo-text newspaper headline), S79 (store signage resembling retailer branding), S81 (readable "Toy Store" text). Reviewed the contact sheet and a close look at S11, S19, S26, S40, S46, S56, S70, S79, S81: no readable logos or trademarks, no realistic faces of real people. Prompts: frames/prompts_final.json, frames/sample_hook_prompt.txt, thumbnail/thumb_bg.prompt.txt.

## Review stills (1920x1080, from the final file)
final/stills/: hook 3.0 s, hook 15.0 s, Chapter 1 title card, Chapter 3, Chapter 8, mid, end-screen space (clean, no subtitles). Combined: notes/review_stills.jpg. Subtitles are legible and sit in the lower third; chapter card "CHAPTER 1 / THE BICYCLE SHOP" renders correctly.

## Thumbnail
final/thumbnail.jpg, 1280x720, 222,761 bytes (<2 MB); 1920x1080 render final/thumbnail_1920.jpg. Text "IT WASN'T / JUST AMAZON" is fully legible; background is an unmarked toy store under a stack of documents and chains, no logos.

## Result
All checks pass. No fixes needed after the final render. Not uploaded to YouTube.
