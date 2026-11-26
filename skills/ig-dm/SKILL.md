---
name: ig-dm
description: Write the automatic DM that is sent when someone comments or messages a keyword. Use when the user sets up a comment-keyword call to action, a lead magnet, or a ManyChat or DM-bot reply.
---
# ig-dm

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

Turn the user's material (a document, notes, a checklist) into one DM.

Hard limits:
- 1,000 characters maximum. Instagram rejects longer text. Count with a tool, not by eye, and print the count.
- One message. Instagram allows only one automatic reply per comment.

Shape:
1. One friendly line that names what they asked for.
2. The value itself, in the message. A numbered or bulleted list. Do not make them click to get what was promised. If the promised thing is a file or a download, put the steps in the message and the link after them.
3. One optional link, only if the user gave one.
4. A last line that invites a reply ("Questions? Reply here."). A reply reopens the conversation, which is the only way the creator can message them again.

Rules:
- If the material is too long, keep the most useful 20% and offer the full version on reply.
- No actual key values, passwords, file paths that contain a username, or personal data. Naming a requirement such as "an API key" is fine.
- Money topics: include "This is my own system, not financial advice."

Never invent facts, numbers, results or personal stories. If the user has not given a number, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.

If the user runs a keyword bot that reads reply files, offer to save the text as `KEYWORD.txt` in the replies folder named in the brand profile. If that file already exists, show what would change and ask before overwriting.
