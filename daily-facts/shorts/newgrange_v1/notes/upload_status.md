# Newgrange upload status (17 Dec 2026)

## Route
- Buffer permission was still pending, so DESICEN chose a direct YouTube upload through Composio (account youtube_skel-largen, passed explicitly on every tool call). Buffer was not touched.

## Pre-check
- Account youtube_skel-largen = channel Daily Facts Arete, UC3T4I2Zv5zhmOP1vRw_lCBg. The uploads list had 36 videos and no Newgrange video.
- Source file final/newgrange_final.mp4: 32,975,589 B, sha256 f5751d347362e24c4bf7423ab1a75e1c8a10bdc60dbf082484e158cceeb129fb. The copy fetched from the stav888/video-hosting raw URL has the same sha256.

## Upload
- 11:41 IST (09:41:33Z): uploaded ONCE with YOUTUBE_MULTIPART_UPLOAD_VIDEO, account youtube_skel-largen, privacyStatus private.
- videoId: j9XBlaHCiGA
- URL: https://www.youtube.com/watch?v=j9XBlaHCiGA (Shorts: https://www.youtube.com/shorts/j9XBlaHCiGA, Studio: https://studio.youtube.com/video/j9XBlaHCiGA/edit)
- Title, description (current metadata.json, "Each year, around the winter solstice...") and all 16 tags were sent from notes/metadata.json; categoryId 27.

## Scheduling: NOT DONE (blocked)
- Wanted: proxy PUT videos?part=status with privacyStatus private, publishAt 2026-12-17T16:37:00Z (18:37 IST), containsSyntheticMedia true, selfDeclaredMadeForKids false.
- Blocker: the Composio proxy cannot pick an account. A read-only proxy GET channels?mine=true returned the default account, channel TAT_Mind (UCJKXCxgPHE2lmizyJcHJrtw), not Daily Facts Arete. Neither composioProxyExecute nor the workbench proxy_execute has an account parameter. A PUT through the proxy would run as TAT_Mind, so it was NOT sent.
- YOUTUBE_UPDATE_VIDEO accepts an account, but it has no publishAt or containsSyntheticMedia field, so it cannot schedule.
- Result: the video is private with NO publishAt. It will not go public at 18:37 unless publishAt is set.
- Possible fixes (need a decision): set the schedule in YouTube Studio by hand (Visibility: Schedule, 17 Dec 2026 18:37, and tick the altered or synthetic content disclosure); or make youtube_skel-largen the default Composio YouTube connection (this changes the default for other bots, so it needs approval); or use Buffer once its permission is granted.

## Thumbnail
- thumbnail/cover.jpg (1080x1920, 272,771 B, the "1 DAY A YEAR" cover) was staged at a Composio file link and set with YOUTUBE_UPDATE_THUMBNAIL, account youtube_skel-largen. Result: success (thumbnailSetResponse).

## Verification (videos.list via YOUTUBE_GET_VIDEO_DETAILS_BATCH, account youtube_skel-largen, after the thumbnail)
- title: How Did a 5,200-Year-Old Tomb Catch the Winter Sun? ☀️ (matches)
- description: matches metadata.json
- privacyStatus: private
- publishAt: not present (not scheduled)
- containsSyntheticMedia: not returned by this tool, and not set
- madeForKids: false
- uploadStatus: processed; processingStatus: succeeded; duration PT53S; definition hd
- hasCustomThumbnail: true
- categoryId: 27

## Follow-ups
- Set publishAt 2026-12-17T16:37:00Z and containsSyntheticMedia true (see the blocker above).
- After the video is public, post and pin this comment:
  "Newgrange is more than 5,000 years old, and its chamber still lights up around the winter solstice. Would you have waited in the dark to see it? Follow for one forgotten story a day."
- Nothing was deleted from stav888/video-hosting.
