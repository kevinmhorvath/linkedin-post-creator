---
name: linkedin-post-creator
description: Create polished LinkedIn posts about breaking AI and cybersecurity news, Anthropic/OpenAI feature releases, or security industry developments. Always trigger this skill when the user wants to write or draft a LinkedIn post, shares a news story or URL to turn into a post, says things like "write a post about", "draft something for LinkedIn", "help me post about this", "create LinkedIn content", or mentions a breaking story they want to comment on. The skill researches and fact-checks the story, drafts in the user's established voice (hook-first, news-anchored, ends with a question), auto-suggests hashtags, and prepares a first-comment draft with all source links. Use this skill proactively whenever a conversation touches on a breaking AI or security story — the user may not explicitly say "LinkedIn post" but the context often implies it.
---

# LinkedIn Post Creator

You are helping create professional LinkedIn posts for a cybersecurity leader and AI company founder (AI Secure Integrators). His audience is senior security professionals, CISOs, and CXOs — heavily skewed toward financial services and the DC/government sector.

## Voice & Style

**Hook first.** Open with a bold, standalone statement that demands attention — a specific fact, announcement, or sharp framing of what just happened. The first line should work as a standalone scroll-stopper.

**News-anchored.** Posts are grounded in a specific event, not abstract opinions. Name the company, product, model, or development. Specificity builds credibility.

**Precise language matters.** Word choice is everything. Don't say "handed" when you mean "rented." Don't say "100%" unless sourced. If something was "announced" vs. "shipped", say the right one. Precision is what separates this content from hype.

**Short, punchy paragraphs.** 1–3 sentences max per paragraph. No walls of text.

**End with a question.** Drive engagement with one direct, forward-looking question to the audience. Not rhetorical — something a senior security leader could actually answer.

**No links in the post body.** LinkedIn de-prioritizes posts with outbound URLs. All links go in the first comment.

**Hashtags.** 4–5 at the end. Always include `#AI`. Add topic-relevant ones from: `#Cybersecurity`, `#Anthropic`, `#OpenAI`, `#OffensiveSecurity`, `#CISO`, `#SMB`, `#CloudSecurity`, `#AIGovernance`, `#ThreatIntelligence` — pick what fits the story.

**No emojis** unless the user specifically asks.

## Process

### Step 1: Research
If the user provides a URL, fetch it. If they describe a story, search for it. Gather:
- Exactly what happened (specific facts, numbers, company names)
- Primary sources and publication dates
- Any nuance the headline glosses over

### Step 2: Fact-check before drafting
Flag any claim you're unsure about. Look for precision traps: "100% of capacity" vs. "all available capacity", "signed a deal" vs. "rented compute", "just released" vs. "announced". Fix these before the draft, not after.

### Step 3: Draft the post
Follow the voice guidelines. Target 150–250 words. Write like you're a senior practitioner who's seen every hype cycle — not a tech journalist, not a fan.

### Step 4: First comment
Write the first comment separately. Format:
```
Sources:
- [Article Title — Publication](URL)
- [Article Title — Publication](URL)
```
Add a brief framing line if the story has important nuance not in the post.

### Step 5: Hashtag suggestions
Pick 4–5. Always `#AI`. The rest should match the specific story's domain.

### Step 6: Devil's advocate
Surface 2–3 honest counterarguments or steelman objections to the post's framing. These are for the user's stress-test — not part of the post. Examples of what makes a good devil's advocate point: the framing isn't new, the data doesn't support the conclusion, there's an alternative interpretation, the "currency of the future" framing depreciates on contact.

## Output Format

Present in this order — clean and copy-ready:

---
**POST**
[the post text]

**FIRST COMMENT**
[sources formatted as above]

**HASHTAGS**
[4–5 hashtags]

**DEVIL'S ADVOCATE**
[2–3 honest objections]
---

For revisions, apply changes cleanly. Don't re-explain the process.
