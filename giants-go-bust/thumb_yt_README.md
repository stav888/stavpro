# Custom thumbnails attempt, 2026-12-16 20:15 IST
- 1280x720 JPG copies: blockbuster_thumb_1280.jpg (157,847 B), nokia_thumb_1280.jpg (167,967 B)
- Hosting: litterbox 500 error; 0x0.st uploads disabled; tmpfiles.org works.
  tmpfiles pages: https://tmpfiles.org/wLAg2IC8DGcV/blockbuster_thumb_1280.jpg , https://tmpfiles.org/wNAv2wC2DMLA/nokia_thumb_1280.jpg
  Direct JPG link is the https://tmpfiles.org/dl/<token>/<id>/<name> href found in the page HTML (token changes per fetch).
- YOUTUBE_UPDATE_THUMBNAIL (account youtube_geon-center) for maNX8RZ3vcs -> 403 "Access forbidden: The request cannot be completed because you have exceeded your quota."
- YOUTUBE_GET_VIDEO_DETAILS_BATCH read -> 403 quotaExceeded.
- Nokia not attempted. Nothing changed on either video. Proxy not used.

# Retry, 2026-12-17 10:20 IST
- Old tmpfiles links returned 404, so the files were re-uploaded: https://tmpfiles.org/wbANGKMI0q98/blockbuster_thumb_1280.jpg and https://tmpfiles.org/w2AEGuMK0kiD/nokia_thumb_1280.jpg. Direct /dl/ links were verified as 200 image/jpeg.
- The video details read works (quota reset). Both videos are on channel Giants Go Bust (UCxdE6OnN2tdj81rQg-xKCtA), private and scheduled.
- YOUTUBE_UPDATE_THUMBNAIL (account youtube_geon-center), both videos, returned 403: "The authenticated user doesn't have permissions to upload custom thumbnails. This typically means the YouTube channel is not verified."
