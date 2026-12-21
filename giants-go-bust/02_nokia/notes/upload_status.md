# Nokia upload status (10 Dec 2026)

## Re-encode (upload copy)
- Source: final/nokia_final.mp4 (319,092,093 B, 565.967 s, 1920x1080@30, H.264 + AAC 48 kHz stereo).
- Upload copy: final/upload/nokia_upload.mp4 (180,765,961 B = 172.4 MiB / 180.8 MB), two-pass libx264 medium, -b:v 2350k -maxrate 4700k -bufsize 9400k, audio copied (-c:a copy).
- QA: same duration 565.966667 s, same frame count (16,979), loudness -14.0 LUFS and peak -3.1 dBFS on both, video SSIM 0.9925 (All). Frame comparison sheet: final/upload/qa/sheet.png (original on top, encode below, 6 timestamps) - no visible difference.
- catbox: https://files.catbox.moe/682m5w.mp4 (catbox upload API returned 502 / broken pipe several times; succeeded on retry). Re-downloaded: size 180,765,961 B, md5 d262efd1dbefcbd393e7449a63899e28 matches local.
- Thumbnail (not set on YouTube): staged at https://files.catbox.moe/vxrz7l.jpg (final/thumbnail.jpg, 336,801 B).

## Upload
- Pre-check (account youtube_geon-center): channel Giants Go Bust @giants_go_bust, UCxdE6OnN2tdj81rQg-xKCtA; uploads list = only Blockbuster maNX8RZ3vcs. No existing Nokia.
- 11:26 IST (09:26:46Z): uploaded ONCE via Composio YOUTUBE_MULTIPART_UPLOAD_VIDEO, account youtube_geon-center, privacy private.
- Video ID: aD75-zRIGWk  https://www.youtube.com/watch?v=aD75-zRIGWk  (Studio: https://studio.youtube.com/video/aD75-zRIGWk/edit)
- Title: Why Nokia Really Collapsed: 38% of All Phones to a $7.2B Sale
- Description (4,903 chars, from final/upload_description.txt), 17 tags, category 27: echoed back by API.
- 11:26 IST: proxy channels?mine=true -> Giants Go Bust (verified before proxy write). Then proxy PUT videos?part=status: privacyStatus=private, publishAt=2026-12-27T17:23:00Z (= 19:23 IST), selfDeclaredMadeForKids=false, containsSyntheticMedia=true.
- Language (en): no defaultLanguage field present in snippet after upload; not set (would require re-sending the full snippet).
- 11:31 IST check 1 (~4.5 min after upload): uploads playlist has 2 items (Nokia aD75-zRIGWk, Blockbuster maNX8RZ3vcs), both private. Nokia: processingStatus=succeeded, uploadStatus=processed, duration PT9M26S, private, publishAt=2026-12-27T17:23:00Z, madeForKids=false, hasCustomThumbnail=false, caption=false.
- 11:39 IST check 2 (~13 min after upload): uploads playlist still 2 private items. Nokia aD75-zRIGWk: found, processingStatus=succeeded, uploadStatus=processed, private, publishAt=2026-12-27T17:23:00Z, madeForKids=false, hasCustomThumbnail=false, caption=false. Blockbuster maNX8RZ3vcs also still there, private, publishAt=2026-12-19T16:47:00Z. Not deleted.
- Not set: custom thumbnail (channel not phone-verified; skipped per instruction), captions, end screen, language=en (no language field in upload tool / snippet returned).
- containsSyntheticMedia=true: returned by the proxy PUT response; the batch details tool does not echo this field.
