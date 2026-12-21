# progress.md — video-01 (updated 2026-12-10 ~07:50 Israel time)
STATUS: production complete, awaiting StavKing's approval of the final video. Nothing uploaded.
- final/video-01.mp4 (521.1 s, 1920x1080 30 fps H.264 + AAC, -14 LUFS) — rendered with fixed subtitles.
- qa.md + qa_shots/*.jpg; seo.md (final title, real chapters, Images created with Grok); thumbnail.png / thumbnail_small.png / prompts/thumbnail.txt; licenses.md.
- Intermediates in work/ (timeline, subs.ass/srt, clips, ch_*.mp4). Rebuild: build_audio -> asr_words_pershot -> mix_audio -> make_subs -> fix_sub_timing -> assemble.py (or `assemble.py subsonly` for subtitle-only changes).
Next step (phase 6, needs approval): upload via Composio YouTube with account_id youtube_strove-toman, altered/AI content = yes, non-round time.

## Update 2026-12-10 ~07:45
- Video + thumbnail approved. SEO-review fixes applied: new title in seo.md, hashtags unified to #WhatIf #Insects #Science, tags edited (452 chars), thumbnail text moved 70px up / 30px left (prev kept as thumbnail_prev.png).
- Hook re-checked with whisper medium.en: "vanished overnight" OK (qa.md).
- upload_plan.md written (Composio capabilities, Buffer schedule). Nothing uploaded.

## Update 2026-12-10 ~07:50
- upload_plan.md extended with the research on staging / publishAt / synthetic flag and the Buffer check for Dec 12. Decided publish: Sat 12 Dec 2026 18:47 Israel time (16:47Z). Nothing uploaded.

## Update 2026-12-10 ~10:45 Israel time — UPLOADED (private)
- Uploaded via Composio MULTI_EXECUTE (account youtube_strove-toman, channel UCoWqtvjnUStrzXdiWK8L-9g verified by channels.list mine=true) → videoId **lash8cAy1DM**, privacyStatus private, category 27. https://www.youtube.com/watch?v=lash8cAy1DM  Studio: https://studio.youtube.com/video/lash8cAy1DM/edit
- Staging: file split in 3 parts (upload_parts/, catbox, sha256 of reassembled file matched), reassembled in Composio sandbox, upload_local_file -> s3key. Do NOT upload again (duplicate).
- Thumbnail catbox URL: https://files.catbox.moe/9ciehb.png
- Verified (videos.list, pinned): channelId UCoWqtvjnUStrzXdiWK8L-9g, title correct, privacyStatus private, category 27, madeForKids false, processingStatus succeeded. publishAt NOT set (no pinnable Composio tool supports it; proxy cannot pin account, so not used). containsSyntheticMedia NOT set (same reason; API doesn't return it anyway).
- Thumbnail NOT set: YOUTUBE_UPDATE_THUMBNAIL -> 403 "channel not verified" (needs phone verification at https://www.youtube.com/verify). Catbox URL unreachable from Composio fetcher; Composio S3 URL was fetched OK.
- REMAINING (manual, Studio, channel Parallel Suppose): set Visibility=Schedule Dec 21 2026 18:47 (16:47Z), Altered content=Yes, thumbnail (upload/thumbnail.png) after phone verification. Video stays PRIVATE until then.

- 2026-12-10 11:00 IL: Per StavKing instruction (via Main Bot, "תפרסם כציבורי") set lash8cAy1DM to PUBLIC via YOUTUBE_UPDATE_VIDEO pinned youtube_strove-toman. Verified: privacyStatus public, channel UCoWqtvjnUStrzXdiWK8L-9g, publishedAt 2026-12-10T09:00:35Z, metadata unchanged. Still pending: AI flag + thumbnail (needs phone verification) in Studio; pinned sources comment not posted.
- 2026-12-10 11:04 IL: Description replaced with YouTube SEO bot text (StavKing-approved), pinned youtube_strove-toman; verified in response. Title/tags unchanged. madeForKids=false confirmed earlier; selfDeclared not settable via Composio.
