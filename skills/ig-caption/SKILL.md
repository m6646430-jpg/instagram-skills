---
name: ig-caption
description: Write an Instagram caption and hashtags for a reel, carousel or photo. Use when the user asks for a caption, description or hashtags, or shares a video and asks what to write under it.
---
# ig-caption

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

If given a video file, read its on-screen text or transcript first. Say which one you used.

Write:
1. **First line (under 125 characters).** This is all people see before "more". It must make sense alone and add something the video's hook did not. Treat the script's first sentence as the hook.
2. **Body.** 3-6 short lines. A list if the content is a list. Blank lines between ideas.
3. **Call to action.** One line. Match the one in the video. If the video has more than one, use the comment keyword.
4. **Hashtags.** 5 to 8, on their own last line:
   - 2 topic tags (what the post is about)
   - 2-4 audience tags (who it is for; use region tags only for regions the brand profile names)
   - 1-2 broad tags
   Do not use tags that the brand profile bans, or that are misspelled or unrelated to the post.

Rules:
- Total under 1,000 characters unless asked for more.
- No "link in bio" unless the user has one.
- Emoji as bullets is fine. No emoji walls.

Never invent facts, numbers, results or personal stories. If the user has not given a number, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.

If asked, also give a YouTube Shorts version: a title under 60 characters written as a search phrase, and a 2-3 line description with the same hashtags.
