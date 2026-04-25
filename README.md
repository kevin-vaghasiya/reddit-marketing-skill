# reddit-marketing-skill

A Claude skill for writing Reddit posts and replies that don't read as AI-generated marketing copy.

## What it does

This skill writes Reddit content for SaaS founders who want to use Reddit as a distribution channel without getting their posts removed for self-promotion or downvoted for sounding like ChatGPT wrote them.

It handles two jobs:

- **Authoring mode** — writes a new Reddit post from a founder's experience. Outputs 3 title variations, 2 full body variations, 2-4 subreddit suggestions with fit notes, and a first-comment seed for the early-engagement window.
- **Reply mode** — writes a comment that responds to an existing Reddit post or thread, where the founder's product is potentially relevant. Outputs a one-line read of what the OP is asking, a fit assessment (with permission to recommend skipping the thread), and 2-3 reply variations using different approaches.

## Why it exists

Most LLM-generated Reddit posts get destroyed in the comments. The pattern is always the same: em dashes used for drama, "it's not just X, it's Y" constructions, vocabulary like "leverage" and "seamless" leaking into casual contexts, paragraphs that all flow at the same rhythm. Reddit users have gotten very good at spotting this and any post that smells of it gets buried.

The skill encodes about 30 specific AI-writing tells across four categories (punctuation, vocabulary, sentence shape, structure) and an equal-weight section on what real Reddit writing actually looks like — tangents, sentences that just stop, mild crankiness, acknowledging gaps in knowledge.

The most important rule in the skill is the self-audit step: after writing a draft, the model has to re-read it, list the tells it can still find, and rewrite. First drafts still read as AI. The rewrite is where it gets human.

## Installation

Drop `SKILL.md` into your Claude skills directory. The exact path depends on how you're running Claude:

- **Claude.ai (with skills enabled)**: upload through the skills settings UI
- **Claude Code**: place in `~/.claude/skills/reddit-marketing/SKILL.md`
- **Custom integrations**: load `SKILL.md` as part of your system prompt or skill loader

The skill is a single file. No dependencies.

## Usage

Once loaded, the skill triggers automatically when you ask Claude for Reddit content. Examples:

**Authoring:**
```
Write a Reddit post about my SaaS [Product]. We hit 1000 paying customers in
3 years. Started by cold-emailing 10K people manually before we built any
product; 3 of those became design partners at $500/mo. Spent $0 on paid ads
in year 1. [Product] is a [one-line description].
```

**Reply:**
```
Help me reply to this Reddit post: [paste post text or URL]

My SaaS is [Product], a [one-line description]. It's potentially relevant
because [reason].
```

If you don't give the skill enough specifics — actual numbers, what failed, timelines — it will stop and ask before drafting. Generic Reddit posts get zero traction, so the skill refuses to write hand-wavy content.

## What's in the skill

- Two modes (authoring + reply) with separate workflows and output formats
- ~30 specific AI-writing tells to avoid, organized by category
- A "what human Reddit writing looks like" section covering the positive patterns
- Voice rules (first person, contractions, short varied sentence rhythm, no hype words)
- Promotion handling rules (strip test, no CTAs, no links in post bodies, sparse product mentions)
- Subreddit guidance for common SaaS-relevant subs
- A non-negotiable self-audit step before any output is delivered
- An 8-point final checklist

## Status

The rules are based on pattern-matching against Reddit posts that worked vs ones that flopped, not on A/B data from running the skill itself. If you use it and find tells the skill misses, or rules that produce bad output, open an issue or PR.

## Credits

The original idea for this skill came from a Reddit post by [u/Capable_Document3744](https://www.reddit.com/user/Capable_Document3744/), a SaaS founder who wrote up their experience using Reddit as a distribution channel — generating 273K impressions in 4 weeks from a 5-year-old account, after ignoring Reddit for years in favor of LinkedIn. Their post broke down what actually works on Reddit: account age, the first 30-minute window, posting to fewer subreddits at a time, and writing from genuine experience instead of thought leadership.

Several of the rules in this skill are direct lessons from that post — particularly around subreddit selection, the early-engagement window, and the principle that Reddit "rewards genuine experience" because "you can't fake having lived something." Full credit to them for the original observations.

This skill takes those lessons and adds the layer they didn't need to write about (because they're a human posting their own story): the AI-writing tells that get LLM-generated posts buried, and the self-audit step needed to remove them.

## License

MIT