---
name: ig-setup
description: Set up an Instagram brand profile that the other ig-* skills read. Use once, or when the user says their niche, audience or voice has changed.
---
# ig-setup

Create `~/.claude/instagram-brand.md`, so one copy works from every folder and in the desktop app. Every other ig-* skill reads it. If the user wants a separate profile for one project, write it in the working directory instead; that copy wins there. Tell the user the full path of the file you wrote. If the file already exists, show it and change only the lines the user updates; never overwrite it.

Ask these in one message, numbered, and accept short answers:

1. Your handle.
2. What the page is about, in one line.
3. Who is it for? (job, age range, country or region)
4. Three topics you post about.
5. How do you talk? (language, casual or formal, any words you always or never use)
6. What do you want viewers to do? (follow, DM a keyword, visit a link) If a keyword: what does it send?
7. Anything you never want mentioned? (old names, employers, clients)

Then write the file in this shape and show it to the user:

```markdown
# Instagram brand profile
Handle:
One line:
Audience:
Topics: 1. 2. 3.
Voice:
Call to action:
DM keywords: (keyword -> what it sends)
Never mention:
What has worked: (fill in after running ig-stats)
What has flopped: (fill in after running ig-stats)
```

Do not guess answers the user skipped. Leave those lines blank.
