---
title: 'Why I Was Spending Tokens Like They Were Free'
description: 'An audit of 155 Claude Code sessions and 47 devflow tasks: 64% of usage was in one project, 37% was context I was not using, and 83% was in 20 sessions over 150k tokens. This is what I changed.'
pubDate: '2026-11-26'
heroImage: '../../../assets/blog/tokens-cover.jpg'
heroImageAlt: 'A calculator, a notebook and glasses on a desk, like an expense audit'
tags: ['artificial_intelligence', 'devops']
lang: 'en'
---

I have a Claude subscription. I do not pay per token, so for months I lived in a comfortable lie: if I do not see an invoice, I am not spending. Then one day I opened the transcripts and added things up.

It was not an accounting exercise. It was an audit to understand why some sessions felt slow, why the context became dumb after three hours and why devflow looked expensive. Spoiler: devflow was not the problem.

## What I measured

I analysed 155 Claude Code transcripts, about 400 MB, from 71 main sessions and 83 subagents, between 12 October and 1 November. I also looked at devflow metrics on the server: 370 steps and 47 tasks.

To compare like with like, I weighted tokens by type and model:

- Normal input: 1.
- 5-minute cache write: 1.25.
- 1-hour cache write: 2.
- Cache read: 0.1.
- Output: 5.
- Opus: 1. Sonnet: 0.6. Haiku: 0.2.

It is not an exact invoice, because I have a subscription. It is a measure of quota and time. For what I wanted to know, it was enough.

## The surprise: the money was not where I thought

DeepSeek, the model devflow uses, had cost €2.88 across 47 tasks. Less than a coffee.

The expensive part was my interactive sessions on the laptop. Especially the server project, which took 64% of all usage. A design project took 13%, the laptop 8%, the VS Code extension 5%, and the rest was crumbs.

For weeks I thought devflow was the hole. The hole was me, opening a session for everything and leaving it alive for days.

## The three leaks

### 1. Context that was never cleared

37% of the cost was in dragged context that was no longer being used. 83% of the cost was concentrated in 20 sessions that went over 150k tokens. The longest session reached 668k.

And how many times had I used `/clear`? Three times in 71 sessions. One compaction in total.

Claude Code resends the entire history on every turn. With caching, what was already there is reread at 0.1x, but it still takes space and still costs. A 600k-token session costs about 60k base tokens per turn just to exist, even if you type "ok".

### 2. The 1M window

38% of the cost was in calls over 300k tokens. With the 1M window, auto-compaction almost never kicked in: you could reach 950k without the system forcing you to stop. I saw it as a feature. It was an open bar.

### 3. Eight-hour sessions and the coffee afterwards

25% of the cost was in seven sessions longer than eight hours. Again, sessions I left open while doing other things. Another 6% came from coming back after more than an hour: the 1-hour cache expires, it is rewritten from scratch and paid at 2x.

There was also 15% of output in Opus with `xhigh` effort by default, and 344 of 560 reads were images that were resent on every turn until I ran `/clear`.

## What I changed

### One task, one session

I now run `/clear` when I change topic. If I need continuity, I write the decisions into the project `.md` and start clean. If I really need the thread, I use `/compact` and say what to keep.

This is not a productivity trick. It is accounting. A session that lasts three days is not a session, it is a room full of things you no longer need.

### A hard context cap

I disabled the 1M window with `CLAUDE_CODE_DISABLE_1M_CONTEXT=1`. Auto-compaction kicks in again around 160k. If one day I need 1M for something specific, I remove the variable for that session and put it back afterwards.

### A stable prefix

I do not change models inside a session. Every `/model` invalidates the cache. I also do not edit `CLAUDE.md` or the MCP config while the session is open. If the prefix changes, you pay again.

### Close after an hour

If I am going to be away for more than an hour, I close the session or run `/clear` when I return. I added a hook, `context-guard.py`, that warns me when the context is getting fat or when I have been idle for a long time.

### Subagents for what I do not need to read

Logs, JSONL files and web pages go to a subagent. Only the summary comes back. Screenshots are analysed by a Haiku subagent and I run `/clear` afterwards. I do not need 20 images in the context to know that a button is misaligned.

### Default model, not inertia

I set Sonnet as the default model and Opus only when I am going to plan something big. Global effort went from `xhigh` to `high`. Subagents that do not specify a model use Haiku.

### Fewer skills and fewer MCPs

The fixed prefix of each session was about 41k tokens, with a median of 41k and a p90 of 43k. It is cached at 0.1x, so it was not the bulk of the problem, but it was not free either.

I removed `cv-mirror`, which failed on every startup. I moved `openings-mcp`, with 40 tools I had never used, to the project scope where I look for jobs. I disabled `agent-reach`, which added about 350 tokens per request and had been used once in three weeks. I kept only `chrome-devtools`, the only MCP with real use. The recommendation was to pin its version instead of `@latest`, which makes `npx` check the network on every startup, but that stayed pending.

None of this lowered the bill in a noticeable way. It made things cleaner. The big difference was in the context.

## What I changed in devflow

Devflow had its own leak, and it was not the one I thought.

The worker hit `max_turns=60`. 16 of its 18 failures ended exactly at turn 61 and 60 calls. That was 39% of DeepSeek's spend. The work was not lost, because changes stayed in the directory and went to QA, but it arrived half-done and forced correction cycles. Some tasks had the worker launched up to seven times.

The changes:

- If the worker ends with `error_max_turns`, it is not treated as a total failure: whatever exists goes to QA and a continuation is launched with a short prompt instead of retrying from scratch.
- The planner splits any N3 request with more than one feature into substeps of at most 35 turns.
- I tried lowering the worker to `medium` effort, but the benchmark was practically the same and it stayed at `high`. Output was the most expensive part, but the saving did not justify the risk.
- Visual review builds a single comparison image per width instead of reading screenshots one by one.
- The "before" QA is cached per base commit and project, so it is not repeated on every retry.

Reordering the reviewer prompt to improve caching did not work: Codex runs with `--ephemeral` and a new session per call, so there is no shared prefix between calls. I dropped it. Not everything that sounds like an optimisation is one.

## What I learned

**Context is the product.** The model remembers nothing between turns: you have to give it everything every time. The more you put in, the more you pay and the more the signal gets diluted.

**Cache is the lever.** A stable prefix, a stable model and stable instructions make 97-99% of what was already there read at 0.1x. Changing models or editing `CLAUDE.md` mid-session breaks that bar.

**The expensive model is not always the problem.** Opus with `xhigh` weighed, but dragged context weighed more. If you have to choose, clean before you downgrade.

**Measure before optimising.** I was convinced devflow was the hole. Devflow cost €2.88. The hole was the way I worked.

**One task per session.** It is the rule that has changed my day-to-day the most. Not because it is elegant, but because it forces me to decide when a task is over. And when it is over, it gets closed.

I have not looked at the invoice again. I look at the transcripts every month. It is the only way to know if the comfortable lie has come back.

*Cover photo: [Cht Gsml on Unsplash](https://unsplash.com/photos/desk-with-calculator-notebook-pencil-and-glasses-amZGVqf0cGw), under the [Unsplash license](https://unsplash.com/license).*
