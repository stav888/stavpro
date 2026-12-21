# Upload plan: video-01 (Parallel Suppose) — DRAFT, NOT EXECUTED
Prepared 2026-12-10 ~07:45 Israel time. Nothing uploaded. Waiting for upload approval.

| Setting | Value |
|---|---|
| Channel | **Parallel Suppose only**. In every Composio call set the per-tool `account` field to **youtube_strove-toman** (channel UCoWqtvjnUStrzXdiWK8L-9g, @parallelsuppose). The Composio default account is youtube_geon-center = Giants Go Bust, so never omit it. |
| File | final/video-01.mp4 (352,131,136 bytes ≈ 352 MB; 1920x1080, 30 fps, 8:41) |
| Title | What If Every Insect Vanished? From Hour 1 to 479 Million Years (63 chars) |
| Description | seo.md "Description" (chapters, sources, "Images created with Grok"), ending with #WhatIf #Insects #Science |
| Tags | seo.md "Tags" (452 chars) |
| Thumbnail | thumbnail.png (1280x720, 795 KB < 2 MB limit) |
| Category | Education = categoryId **27** |
| AI / altered content | **YES** |
| Audience | Not made for kids |
| Captions | work/subs.srt (burned-in subs already in video) |

## Composio tool capabilities (checked read-only)
- YOUTUBE_MULTIPART_UPLOAD_VIDEO / YOUTUBE_UPLOAD_VIDEO: title, description, tags, categoryId, privacyStatus, videoFile{name,mimetype,s3key} (file_uploadable). **No publishAt, no containsSyntheticMedia, no made-for-kids field.**
- YOUTUBE_UPDATE_VIDEO: title, description, tags, category_id, privacy_status. **No publishAt, no containsSyntheticMedia.**
- YOUTUBE_UPDATE_THUMBNAIL: videoId + thumbnailUrl (**public URL required**; channel must be phone-verified).
- COMPOSIO_PROXY_EXECUTE: raw YouTube API calls (could set status.publishAt and status.containsSyntheticMedia), but it authenticates with the session's active YouTube connection and has **no account selector**, so it could hit the default (Giants Go Bust). Don't use it unless the account can be pinned.
- Quota: a read-only YOUTUBE_LIST_CHANNELS (mine=true, account youtube_strove-toman) failed with 403 quotaExceeded at ~07:36 Israel time. Uploads cost ~1,600 units of the 10,000/day quota, which resets at midnight Pacific (10:00 Israel time).

## Schedule check (Buffer, read-only)
- Only one Buffer account is connected: stav2233 ("My Organization"), channels Daily Facts Arete, Smart History Knowledge, TAT_Mind. The second Buffer account (stav1718) is not reachable through this connector.
- Mon 14 Dec 2026: TAT_Mind Short "Atomic Habits", scheduled 18:22 Israel time.
- Wed 16 Dec 2026: TAT_Mind Short "The Alchemist", scheduled 18:16 Israel time.

---
## Research 2026-12-10 ~07:45 Israel time: safe Composio route for (a) file staging, (b) publishAt, (c) synthetic-media flag
Research only. Nothing uploaded, nothing written to YouTube or Buffer.

**Scheduled date (decided):** Sat 12 Dec 2026, 18:47 Israel time = **publishAt 2026-12-12T16:47:00Z**.

### Account pinning
| Composio meta tool | Can pin to youtube_strove-toman? |
|---|---|
| COMPOSIO_MULTI_EXECUTE_TOOL | **Yes**: per-tool `account` field ("account ID (e.g. ...) or alias"). |
| COMPOSIO_REMOTE_WORKBENCH `run_composio_tool(tool_slug, arguments, account=...)` | **Yes**: has an `account` parameter. |
| COMPOSIO_PROXY_EXECUTE | **No**: only toolkit_slug, endpoint, method, body, parameters. Uses "the session's active connection"; the default YouTube account is youtube_geon-center (Giants Go Bust). |
| Workbench `proxy_execute(method, endpoint, toolkit, ...)` | **No** account parameter. |
| COMPOSIO_MANAGE_CONNECTIONS | account_id only for rename/remove; no "set default" action. |
→ Any raw YouTube API call through a proxy **cannot be pinned**, so don't use the proxy route.

### (a) Staging the 352 MB video
- YOUTUBE_MULTIPART_UPLOAD_VIDEO `videoFile` and YOUTUBE_UPLOAD_VIDEO `videoFilePath`: object `{name, mimetype, s3key}`, `file_uploadable: true`. **No URL parameter.** Whether the MCP layer auto-stages a local path/URL into s3key is not documented for this connector (Composio's SDK docs mention auto file handling for local paths/URLs, but only for the SDK).
- No Composio tool uploads a local box file or public URL into Composio S3 and returns an s3key. Workbench `upload_local_file` only handles files already in the remote sandbox, and nothing moves box files there.
- GOOGLEDRIVE_DOWNLOAD_FILE stages a Drive file into Composio storage (returns a temporary s3url). Possible chain: cursor `UploadFile` → Google Drive (private) → GOOGLEDRIVE_DOWNLOAD_FILE → s3key → YouTube upload. **Unverified**: the s3url/s3key relationship, the size limit for 352 MB, and the 180 s workbench limit. Drive file would be private, so it isn't shared publicly.
- catbox.moe public URL (allowed by StavKing's rule): **not usable directly**, because the YouTube upload tools take no URL. It would only help if a URL→s3key staging step existed, and none does. Not uploaded.

### (b) status.publishAt + private, and (c) status.containsSyntheticMedia
- YOUTUBE_UPDATE_VIDEO accepts only video_id, title, description, tags, category_id, privacy_status. **No publishAt, no containsSyntheticMedia, no madeForKids.**
- Upload tools accept privacyStatus but **not** publishAt or containsSyntheticMedia.
- The only Composio way to send those raw fields is the proxy, which **cannot be pinned** to youtube_strove-toman → unsafe.
- YouTube API notes: publishAt only works with privacyStatus=private and only if the video was never published; on update, privacyStatus must be resent as private. containsSyntheticMedia is accepted on insert/update but not returned by videos.list (Google issue 581458347, "Won't Fix"), so it has to be verified in YouTube Studio.

### Buffer
- Buffer stav2233 channels: Daily Facts Arete, Smart History Knowledge, TAT_Mind. **None is Parallel Suppose** → no Buffer route for this video.
- Sat 12 Dec 2026 (Israel time): TAT_Mind Short "The Untethered Soul", scheduled 18:14 Israel time (16:14Z). Same day as the planned Parallel Suppose publish (18:47).
- Buffer create_post YouTube options include privacy (default **public**), madeForKids, isAiGenerated, categoryId, type regularVideo; upload_asset from disk is limited to **100 MB** (352 MB video wouldn't fit).

### Recommendation
1. Upload privately through Composio only if file staging can be confirmed: COMPOSIO_MULTI_EXECUTE_TOOL → YOUTUBE_MULTIPART_UPLOAD_VIDEO with `account: "youtube_strove-toman"`, privacyStatus "private", categoryId "27", title/description/tags from seo.md. The staging route is unconfirmed.
2. (b) and (c) **cannot be done safely via Composio** (no pinnable tool exposes publishAt / containsSyntheticMedia). Do them **by hand in YouTube Studio** on the Parallel Suppose channel: set Visibility = Scheduled, 12 Dec 2026 18:47, and Altered/synthetic content = Yes; audience = not made for kids. Thumbnail too, if YOUTUBE_UPDATE_THUMBNAIL can't get a public thumbnail URL.
3. Alternative: manual upload in YouTube Studio from the start (file, metadata, thumbnail, schedule, AI flag in one flow).
Never set public without a schedule.
