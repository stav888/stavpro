# Sacsayhuamán upload status (17 Dec 2026)

Route: direct YouTube upload via Composio, decided by DESICEN because the Buffer permission is still pending. Buffer was not touched.
Account: youtube_skel-largen, checked before upload: Daily Facts Arete, @daily_facts_arete, UC3T4I2Zv5zhmOP1vRw_lCBg.
Pre-check: the channel uploads list had no Sacsayhuamán video before the upload.

## Upload
- Source: final/sacsayhuaman_final.mp4 (36,217,958 B). Staged from the GitHub raw URL into the Composio sandbox, then into Composio storage (s3key). The sandbox copy's sha256 matched the local file (ec44888e...a84d).
- 11:41 Israel time (09:41:19Z): uploaded ONCE with YOUTUBE_MULTIPART_UPLOAD_VIDEO, account youtube_skel-largen, privacyStatus private.
- Video ID: xXqE2jqxHnY
- URL: https://www.youtube.com/watch?v=xXqE2jqxHnY (Shorts: https://www.youtube.com/shorts/xXqE2jqxHnY)
- Studio: https://studio.youtube.com/video/xXqE2jqxHnY/edit
- Set at upload: title "How Did the Inca Fit 100-Tonne Stones Without Mortar? 🏔️", the description from notes/metadata.json including "#sacsayhuaman #inca #peru #shorts", all 17 tags, categoryId 27, private.
- selfDeclaredMadeForKids: the upload tool has no such field. videos.list returns madeForKids=false.

## Scheduling and AI flag: NOT SET
- publishAt 2026-12-21T15:43:00Z (Mon 21.12, 17:43 Israel time) was NOT set.
- containsSyntheticMedia=true was NOT set.
- Reason: the Composio proxy (COMPOSIO_PROXY_EXECUTE and the workbench proxy_execute) has no account selector. A read-only proxy GET channels?mine=true returned TAT_Mind (UCJKXCxgPHE2lmizyJcHJrtw), the default YouTube account. Per the parent's steering, no proxy PUT or write was sent.
- videos.list status now: privacyStatus=private, uploadStatus=processed, madeForKids=false. There is no publishAt field.
- To do: set the schedule (private + publishAt 2026-12-21T15:43:00Z) and Altered/synthetic content = Yes in YouTube Studio, or through a route that can be pinned to youtube_skel-largen.

## Thumbnail
- File: share/cover.jpg (283,811 B, 1080x1920 JPEG of thumbnail/cover.png, "NO WHEELS. / NO IRON.").
- Staged in Composio storage. The staged URL downloaded as image/jpeg, 283,811 B, sha256 matching share/cover.jpg.
- YOUTUBE_UPDATE_THUMBNAIL, account youtube_skel-largen: SUCCESS (thumbnailSetResponse returned, including a shortsAspectRatio thumbnail).
- The public i.ytimg thumbnail URLs return 404 while the video is private, so the image could not be checked visually. Confirm in Studio.

## Verification (videos.list via YOUTUBE_GET_VIDEO_DETAILS_BATCH, account youtube_skel-largen)
- id xXqE2jqxHnY, channel UC3T4I2Zv5zhmOP1vRw_lCBg (Daily Facts Arete)
- title: How Did the Inca Fit 100-Tonne Stones Without Mortar? 🏔️
- categoryId 27, 17 tags, description matches metadata.json
- privacyStatus private, uploadStatus processed, processingStatus succeeded, madeForKids false
- publishAt: not present (not set). containsSyntheticMedia: not returned by this tool (not set).
- The channel list also shows Newgrange j9XBlaHCiGA, uploaded by the other worker. Not touched.

## Follow-ups
- Set the schedule for 21.12.2026 17:43 Israel time and the AI/altered flag (see above).
- Pinned comment, not posted yet: "How do you think the Inca moved and fitted these giant stones? Follow for one forgotten story a day."
- stav888/video-hosting: nothing deleted. daily-facts-arete-style/ still holds the hosted files.
