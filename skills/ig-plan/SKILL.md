---
name: ig-plan
description: Build a weekly or monthly Instagram content plan. Use when the user asks what to post, for a content calendar, a posting schedule, or a batch of reel ideas.
---
# ig-plan

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

If the user has not said how many posts a week they can really make, plan 3 and say so.

Output a table:

| Day | Format | Topic | Hook | Goal | Keyword |
|---|---|---|---|---|---|

Rules:
- Rotate the brand's topics so no topic appears twice in a row.
- Each week has a mix of goals: reach (broad, shareable), trust (how-to, proof), convert (comment keyword or DM).
- At most one "convert" post in three.
- Every post gets a full hook, not a title.
- Spread the posts evenly across the week unless the user names days.
- Keyword column: only for convert posts, and only keywords listed in the brand profile. If none fits the topic, write `[new keyword]` and list it under "Needs before posting".
- A series (part 1, part 2) counts as one idea; plan no more than one series a week.
- If `instagram-brand.md` lists what has worked, plan more of that and say so. If it lists what has flopped, avoid it.

After the table:
- **Film together:** which posts can be shot in one session (same location or outfit).
- **Needs before posting:** DM reply texts, facts to verify, files to prepare.

Never invent facts, numbers, results or personal stories in a hook; write `[your number]` where one is needed. Do not promise growth numbers.
