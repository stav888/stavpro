# Upload backlog (DESICEN)
StavKing rule (9.12.26): if the Buffer queue has no room, DESICEN holds finished videos here and uploads the oldest one when a slot frees.

One folder per item: <channel>/<YYYYMMDD-HHMM>_<slug>/ containing:
- video file (or video_path.txt pointing to the producing bot's file)
- metadata.json: {"title","description","tags","hashtags","thumbnail_path","made_for_kids":false}
- approval.md: who approved, when, quote/precedent
- source_bot.txt: producing bot name + id

Rules: only already-approved videos. Oldest first per channel. Non-round time (e.g. 18:37). Max one video per day across ALL YouTube channels. Once queued in Buffer, move folder to _done/<channel>/ with buffer_post_id.txt.
