# Routing: load only what the request needs

| Request mentions | Skills (in order) |
| --- | --- |
| a new Reel / video (create, plan, script, make) | mj-research, mj-hook, mj-script, mj-keyword, mj-seo, mj-hashtag, mj-caption, mj-compliance, mj-visual, mj-voice, mj-video, mj-publish |
| carousel, slides, static post | mj-research, mj-hook, mj-script, mj-keyword, mj-hashtag, mj-caption, mj-compliance, mj-carousel, mj-publish |
| hashtags for existing content | mj-keyword, mj-hashtag |
| SEO, keywords, search, discoverability | mj-keyword, mj-seo |
| caption | mj-caption (+ mj-hashtag) |
| edit, trim, resize, music, subtitles of an existing video | mj-editor (+ mj-audio, mj-subtitle) |
| logo, brand, watermark | mj-brand, mj-editor |
| repurpose, turn X into clips, cut down | mj-repurpose, mj-carousel, mj-hashtag, mj-publish |
| cover, thumbnail | mj-thumbnail |
| analytics, reach dropped, what worked | mj-analytics, mj-growth |
| calendar, schedule, series, campaign | mj-strategy, mj-calendar |
| algorithm, how ranking works | mj-algorithm |
| trends, competitors, audience | mj-trends / mj-competitor / mj-audience |
| translate, another language | mj-localize |
| publish, post, upload | mj-compliance, mj-publish |

Creation skills apply only when the user asks to create something; "hashtags for my reel" is a hashtag task.

Modes (the user may choose; default balanced for creation, economy for direct tasks):
- economy: skip strategy, audience, trends, competitor, storyboard, growth unless asked; keep research and compliance.
- balanced: as listed.
- premium (only when the user asks): add mj-storyboard and deeper research. Never switch to a paid service or model yourself.

Token use: open each SKILL.md only when its step starts; open references only when a step needs them; summarise tool
output (paths, checksums, verdicts, warnings) instead of pasting logs; keep media and logs on disk.
