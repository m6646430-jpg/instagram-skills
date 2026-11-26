---
name: ig-profile
description: Audit and rewrite an Instagram profile: name, bio, link, highlights and pinned posts. Use when the user asks to improve their bio or profile, or asks why visitors do not follow.
---
# ig-profile

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

Ask the user to paste their name field, bio, link, highlight names and what their three pinned posts are. A screenshot works too. Mark anything they did not give as NOT CHECKED instead of guessing.

Check each and mark it OK or FIX:
- **Name field** (searchable, 64 characters): does it contain what people search for, not just a name?
- **Bio line 1:** who you are, for whom.
- **Bio lines 2-3:** what they get by following. Concrete topics.
- **Bio last line:** one action. A DM keyword or a link.
- **Link:** does it match the last line? If the action is a DM keyword, the link should not compete with it: mark FIX, or say why both stay.
- **Pinned posts:** one intro, one best performer, one that shows the offer.
- **Highlights:** named for what a visitor wants (Start here, Results, Free), not dates.

Then write:
1. Three bio options, each 150 characters or fewer and 4 lines at most. Line breaks count as characters. Count with a tool, not by eye, and print the count for each. If the brand profile lists several DM keywords, ask which one the bio should use.
2. One name-field option.
3. The three posts to pin, and what to make if one is missing.

Rules: no claims the user has not given (follower counts, income, employers). If the user has YouTube or Facebook too, say which bio option to reuse there so the wording matches.

Do not change the live profile yourself unless the user explicitly asks.
