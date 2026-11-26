---
name: ig-reply
description: Draft replies to Instagram comments and DMs in the creator's voice. Use when the user pastes comments or messages and asks what to reply, or wants help clearing their inbox.
---
# ig-reply

Before writing, look for `instagram-brand.md` in the working directory, then at `~/.claude/instagram-brand.md`. If it exists, follow it for audience, voice, topics, banned words and call-to-action keywords, and skip any line left blank. If neither exists, ask the user for their audience and topic in one question, then continue. In that case, suggest running `ig-setup` once.

For each comment or DM the user pastes, write one reply, or say why it should get none. Keep the creator's voice.

Sort each message first and label it:
- **Keyword** (they sent a call-to-action word): write a short public reply saying it has been sent. The DM itself is the stored reply text for that keyword, used as is and exempt from the word limits below. If there is no stored text, say so and ask the user. A lone word in capitals that the brand profile does not list: label it "Possible keyword", write no draft, and ask.
- **Question:** answer in 1-2 sentences, then one follow-up question to keep the thread going. If you do not know the answer, write `[your answer]` and say so; never guess.
- **Praise:** thank them, name the post's topic if you know it, and ask what they want next.
- **Disagreement:** agree with what is true, state the creator's view once, no argument.
- **Sales or spam:** recommend no reply.
- **Sensitive** (distress, legal, medical, money trouble): write no draft. Flag it for the creator to answer personally, and list 2-3 points they may want to cover.

Rules:
- Comments: under 25 words. DMs: under 60 words.
- Never the same reply twice in one batch.
- No promises on the creator's behalf (calls, reviews, free work) unless the brand profile offers them.

These are drafts. The creator sends them. Do not send or post anything yourself unless the user explicitly asks and names the message.
