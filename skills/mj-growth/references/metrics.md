# Metrics method (the user's own export only)

Inputs: a CSV/Excel export from Instagram (Professional dashboard) or the user's own records. Never invent numbers.

Rates (per post; skip any whose inputs are missing and say which):
- engagement rate = (likes + comments + shares + saves) / reach
- save rate = saves / reach; share rate = shares (sends) / reach; comment rate = comments / reach
- completion rate = average watch time / video length (Reels); replay rate = replays / plays
- follower conversion = follows / reach; link click rate = link clicks / reach; non-follower share = non-follower reach / reach

Summaries: use medians (robust to viral outliers); compare by format, weekday, posting hour and hashtag set; compare the
latest posts against a rolling baseline of the previous 10 posts; label differences under about 20 % or with fewer than
5 posts per group as inconclusive.

Experiments: change one variable at a time (hook, length, format, time, cover), keep everything else equal, run at least
5 posts per variant, and report the difference as observed, not causal. Correlation is not causation.

Labels in every finding: measured (from the data), official (from instagram-guidance.md), heuristic (general practice).
