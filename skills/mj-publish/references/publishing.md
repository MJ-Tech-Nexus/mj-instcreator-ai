# Publishing

Default: manual upload in the Instagram app. Prepare a package folder: the media, caption.txt, hashtags, alt text,
cover, a checklist and SHA-256 checksums. Check against platform-limits.md (caption length, hashtag cap: UNVERIFIED,
carousel size, 9:16 for Reels) and mj-compliance (rights, disclosures). The user posts.

Optional: the official Instagram Content Publishing API (developers.facebook.com/docs/instagram-platform/content-publishing).
Steps: POST /<IG_ID>/media (media_type REELS, STORIES or CAROUSEL, video_url or image_url (JPEG) at a public HTTPS URL,
caption) -> poll GET /<container_id>?fields=status_code until FINISHED (about once a minute, up to 5 minutes) ->
POST /<IG_ID>/media_publish with creation_id. Needs the user's professional account, a Meta app and their own access
token (keep it in an environment variable, never in files or chat). No ad spend is required.
This project has NOT tested these calls against the live API. Show the exact requests first (dry run) and only run them
when the user explicitly asks in this conversation; never post on your own initiative. Instagram limits API publishing
to 100 posts per 24 hours.
