---
name: ig-stats
description: Read Instagram insights and say what to make next. Use when the user pastes or screenshots reel views, reach, watch time or follower numbers and asks how they are doing or what is working.
---
# ig-stats

Before writing, look for `instagram-brand.md` in the working directory. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords. If it does not exist, ask the user for their audience and topic in one question, then continue. Suggest running `ig-setup` once.

Work only from numbers the user gives. Ask for at least the last 10 posts: views, likes, comments, shares, saves, plus each post's format, length and topic. Average watch time and followers gained help if they have them.

Compute and show in one table:
- Median views (not the mean; one viral post distorts it).
- Per post: views vs median, shares per 1,000 views, saves per 1,000 views, comments per 1,000 views.

Then answer in this order:
1. **What is working:** the top 3 posts by views, and what they share (topic, format, hook type, length, setting).
2. **What is not:** the same for the bottom 3.
3. **The pattern, stated as a rule.** "Outdoor talking reels under 30 s beat branded graphics 10 to 1."
4. **Next 3 posts** that follow the rule, each with a hook.
5. **One test** to run, changing one thing only.

Rules:
- Fewer than 10 posts, or all within 20% of each other: say the sample is too small to conclude anything, and suggest what to track.
- Views that do not turn into follows: say so, and point at the profile and call to action, not the content.
- Do not predict numbers.

Offer to add the findings to "What has worked / flopped" in `instagram-brand.md`.
