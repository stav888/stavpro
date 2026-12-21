# Script changes after approval (v1 -> v1.1)

Approved script: `scripts/script_blockbuster_v1.md`, left untouched. Production script: `scripts/script_blockbuster_v1.1.md`. `scripts/narration.txt`, `scripts/shotlist.json` and `audio/tts_items.json` are updated to match.

## 1. Hook reorder (SEO guidance: open with the contradiction and finish it before 0:05)
**Problem:** In v1 the contradiction "But that story is only half true" was the 4th sentence and was spoken at about 0:17-0:20 (S01 6.9 s + S02 6.4 s + S03 5.9 s). The first sentence, "In 2004, Blockbuster ran more than nine thousand stores...", is a plain statement that takes about 6.9 s.

**S01**
- Before: "In 2004, Blockbuster ran more than nine thousand stores and employed about eighty-four thousand people."
- After: "The Blockbuster and Netflix story everyone knows is only half true. In 2004, Blockbuster ran more than nine thousand stores and employed about eighty-four thousand people."

**S04**
- Before: "But that story is only half true. The man accused of laughing says he was not even in that meeting."
- After: "But the man accused of laughing says he was not even in that meeting."
- Why: the "only half true" claim moved to the opening line, so I removed the duplicate here.

**Facts and quotes:** unchanged. "Only half true" is the approved script's own claim, moved earlier. Nothing was added. No numbers, names, dates or quotes changed.

**Narration regenerated:** only S01 and S04, with the same Chatterbox settings (seed 7, exaggeration 0.6, cfg 0.45). The old takes are kept as `audio/shots_v1_replaced/S01.wav` and `audio/shots_v1_replaced/S04.wav`.

**Measured timing:** see notes/qa.md, "Hook timing".

## 2. TTS-only pronunciation tweaks (subtitles keep the script wording)
- S21: "Warner Bros." -> "Warner Brothers"
- S51: "7-Eleven" -> "Seven-Eleven"
- S60: "Chapter 11" -> "Chapter Eleven"

## 3. S52 wording (already in v1 at approval)
"According to later accounts..." was already in the approved v1.

## 4. Narration take selection after QA
- S04 (new text): the seed-7 take starts its first word ("But") right at sample 0 and runs fast. I made seeds 8 and 9 and **used seed 8**, which has a clean onset ("But" at about 0.10 s) and natural pace. All takes are in audio/takes/.
- S51: on the seed-7 take, ASR heard "as **his** new chief executive" where the script says "its". I re-took it with seeds 8 and 9 and **used seed 8**, where ASR hears "its". (S13 was flagged too, but re-checking showed that was an ASR error, so I kept the seed-7 take.)
