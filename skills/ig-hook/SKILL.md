---
name: ig-hook
description: Write scroll-stopping first lines for an Instagram reel or carousel. Use when the user asks for hooks, an opening line, or says a reel's start is weak.
---
# ig-hook

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

Write 10 hooks for the topic. A hook is what is said and shown in the first 2 seconds.

Rules:
- 8 words or fewer, so it can be said in 3 seconds. A placeholder such as `[your number]` counts as one word.
- One idea. No greeting, no "in this video".
- Label each hook with its type. Use each type below once. One exception: if the user gave no numbers or results, skip types 1, 4 and 10 and write a second Contrarian, Question and Callout instead.
  1. Number ("60 interviews. 1 offer.")
  2. Contrarian ("Easy Apply is not working.")
  3. Mistake ("The resume line that gets you rejected.")
  4. Result first ("Laid off. Hired in 14 days.")
  5. Question the viewer is already asking
  6. Before/after
  7. Callout ("If you are applying to AI jobs, stop.")
  8. Secret or behind the scenes
  9. Comparison ("Trader vs investor.")
  10. Stakes ("This costs you $20K a year.")
- For each, add the on-screen text (5 words or fewer). It can differ from the spoken line.

Never invent facts, numbers, results or personal stories. General knowledge about the topic is fine; a personal result the user did not give is not. If a hook still needs a number the user has not given, write `[your number]` and say so at the end. For money, health or legal topics, write it as the creator's own plan or view ("what I do", "what I'd do"), not advice.

End with one line: which hook you would shoot first and why.
