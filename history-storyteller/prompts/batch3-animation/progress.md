# SHK batch 3 — progress
- 2026-12-09 13:07 IST: both scripts approved (StavKing direct + DESICEN). Meucci title -> safer version. Reis description gets Bank of Portugal source line for the 20 years.
- Phase 1 DONE: 14 start images (meucci/partN/start.jpg, reis/partN/start.jpg; earlier tries kept as start_vN.jpg),
  sample frames frames/{meucci,reis}_part{1,4}_sample.png, thumbnails thumbs/{meucci,reis}_thumbnail.png,
  contact sheets frames/*_starts_sheet.png. Redone: meucci p4 (letter-like mark on cap), reis p3 (figure small), reis p6 (odd objects in window), reis thumb (figure small).
- Overlay = shk-batch2/tools/compose_part.py layout; art cropped to drawing bbox (as up_rife.py does) and ESRGAN x4.
- Prompts: prompts/antonio-meucci.md, prompts/alves-reis.md (local; push to stavpro history-storyteller/prompts/ in phase 2).
- NEXT (phase 2, only after DESICEN approves frames): anim prompts, Grok Imagine 480p (<=v3), ESRGAN 720p, RIFE 2x, Chatterbox narration, compose, assemble.
- 2026-12-10 07:40 IST: ON HOLD per StavKing (via DESICEN): no new clips until he says otherwise. All files kept.
- 2026-12-16 20:2x IST: hold lifted. QA of existing clips: meucci p1,p3-p7 v1 OK; p2 v1 rejected (wall line draws itself in), p2 v2 chosen; caps already identical in current starts (p2 v3, p3 v2 regenerated before hold). reis p1-p4 v1 OK. Generated reis p5-p7 v1 with existing anim_prompt.txt.
- 2026-12-16 ~21:15 IST: Reis p5-p7 QA + retries (existing anim_prompt.txt verbatim, no new prompts):
  p5 v1 (left foot curls/morphs) -> v2 CHOSEN (figure led right; policeman's hand recedes as he reaches the right edge).
  p6 v1/v2/v3 ALL push-in zoom (~18%/8%/15%) -> cap reached. Fixed in post with destab.py (ECC affine registration to frame 0, inverse warp, borders filled from static frame 0): v2s CHOSEN (bbox now constant, slump action kept). Fault to note: zoom removed by post-stabilisation, not by generation.
  p7 v1 slight push-in -> v2 CHOSEN (no zoom, pile grows one way).
  Meucci chosen: p1 v1, p2 v2, p3-p7 v1; caps checked identical on first frames of all 7 (qa/tmp/meucci_first.jpg); bbox stats show no zoom. Note meucci p4 v1 has a ~1.5 s near-still stretch (maxstill 37 frames) - check vs part_dur when trimming.
  Reis chosen: p1-p4 v1, p5 v2, p6 v2s, p7 v2.
- Audio: TTS raws (made 12-13) all present. Whisper small.en is erratic on these files; meucci p3 raw dropped "1860" -> re-recorded with p.txt "By eighteen sixty, ..." (same seed/settings; old kept as p_raw_v1.wav/p_v1.txt). prep_audio.py now trims end by energy (not last ASR word) and picks best of 4 ASR passes. Re-run of prep_audio started ~21:00 (background, slow: box CPU shared with other agents' Chatterbox jobs).
- New SEO targets (parent, 20:38): final 38-43 s; hook must land before 4 s (part-1 lines end ~3.4 s Meucci / ~3.7 s Reis in raw audio); keep titles.
- tools/ copied from batch2 (up_rife, compose_part, assemble) - still need ROOT/scripts.json path edits + plan.json (part_dur = audio + pause, total 38-43 s).
- STOPPED 2026-12-16 ~21:15 IST: Grok Bot weekly usage at 89.6% (resets Thu Dec 17 05:35 IST). NEXT: finish prep_audio check, plan.json, up_rife (ESRGAN 720p + RIFE 2x), compose, assemble, QA, push prompts.
- 2026-12-17 06:1x-07:35 IST: resumed after weekly reset.
  Audio: previous prep_audio run had crashed (Whisper returned no words). Re-prepped all 14 parts with prep3.py (loudnorm, energy trim: 80 ms before onset, up to 250 ms tail), word timings by forced alignment (torchaudio MMS_FA, align.py; numbers spelled out for alignment), breaths muted in word gaps (breath.py). Old ASR-trimmed n.wav had cut off meucci p6/p7 ends; fixed. Heads/tails checked: no clipped first words, endings intact. Meucci p3 = re-recorded "By eighteen sixty, ..." take; captions still show "By 1860".
  plan.json: part_dur = audio + pause; meucci pause 0.349 s, reis 0.656 s -> both 40.6 s.
  Reis p6: earlier v2s (destab.py) filled exposed borders with frame 0 -> dark edge lines at ~0.1-0.6 s and a wrong full-frame crop. Re-stabilised with destab2.py (white border fill) -> v2s2, re-ran ESRGAN+RIFE. Fault note: zoom removed by post-stabilisation.
  ESRGAN 720p + RIFE 48fps done for all 14 parts (chosen clips as planned, reis p6 = v2s2). Compose + assemble done.
  Finals: final/antonio-meucci.mp4 40.70 s (video 40.605), hook line ends 3.30 s; final/alves-reis.mp4 40.70 s, hook line ends 3.54 s. LUFS -16.0, TP -1.5.
  Prompts pushed: stavpro fdb1001 (history-storyteller/prompts/antonio-meucci.md, alves-reis.md only). Not hosted, not scheduled.
- 2026-12-17 ~07:40 IST: SEO + DESICEN approved hosting/scheduling. video-hosting commit f63015f217ea263f61c32e65e85a9d94678cd443 (history-storyteller/antonio-meucci/, history-storyteller/alves-reis/); both pinned raw URLs HTTP 200, md5 match.
  Buffer: 9 of 10 scheduled-post slots used (all TAT_Mind) -> only 1 free slot for 2 videos. upload_asset failed: Buffer needs an extra permission (connect card shown to user). Nothing scheduled yet, backlog not used.
- 2026-12-30 ~15:14 IST: DESICEN assigned new slots: Meucci Thu Dec 31, 2026 22:41 IST; Reis Fri Jan 8, 2027 18:41 IST. Both pinned raw URLs (f63015f) returned HTTP 200. Buffer queue: 3 of 10 scheduled (TAT_Mind Dec 30, Jan 1, Jan 3); nothing on Dec 31 or Jan 8. create_post accepts only Buffer asset IDs, so upload_asset was used for Meucci and failed: "Buffer needs one more permission to Upload Asset. Permissions: channels:write, notes:read, notes:write and 2 more. The user grants it by approving the Buffer sign-in again; an admin may need to approve it first. Do not retry this call until they have." Stopped; neither Short scheduled.
