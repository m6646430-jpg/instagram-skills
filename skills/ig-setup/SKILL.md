---
name: ig-setup
description: Set up an Instagram brand profile that the other ig-* skills read. Use once, or when the user says their niche, audience or voice has changed.
---
# ig-setup

Create `instagram-brand.md` in the working directory. Every other ig-* skill reads it. If the file already exists, show it and change only the lines the user updates; never overwrite it.

Ask these in one message, numbered, and accept short answers:

1. Your handle and what the page is about, in one line.
2. Who is it for? (job, age range, country or region)
3. Three topics you post about.
4. How do you talk? (language, casual or formal, any words you always or never use)
5. What do you want viewers to do? (follow, DM a keyword, visit a link)
6. Anything you never want mentioned? (old names, employers, clients)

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
What has flopped:
```

Do not guess answers the user skipped. Leave those lines blank.
