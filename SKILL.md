---
name: script-to-cut-studio
description: End-to-end AI studio skill for talking-head short-form video creators on Xiaohongshu, Douyin, TikTok, Reels, and Shorts. Enforces a strict benchmark-first gate (no script without 2–3 real viral video transcripts including at least one 10k+ like baseline from an account under 30k followers), pluggable data/hot-search API adapters, pixel-level script teardown, anti-AI-slop writing with 3 mandatory stress tests, real-person editing QA, and zero-risk post-publish diagnostics. Use when researching viral talking-head benchmarks, tearing down video hooks and transitions, writing natural 1–3 minute spoken scripts, reviewing editing deliverables, or diagnosing post-publish retention metrics. Do not use for text-only carousel posts, hard-sell product ads, AI avatar dramas, or fabricating personal stories.
---

# Script-to-Cut Studio (`script-to-cut-studio`)

An end-to-end production skill that turns a vague idea or raw talking-head footage into **benchmark-backed, anti-AI-slop, ready-to-shoot 1–3 minute spoken scripts (150–1,000 words)**, clean real-person editing checklists, and data-driven post-publish decisions.

Core philosophy: **Rigorous in research, sharp in expression.** Never fabricate personal experiences or stats; never pad spoken scripts with stiff, hedged corporate prose.

> **Scope Note:** The scripting heuristics, viral hook formulas, and anti-AI-slop checks are battle-tested primarily for **Chinese short-form platforms** (Xiaohongshu / RedNote, Douyin, WeChat Channels). While the core retention and teardown logic transfers to global platforms (TikTok, Reels, Shorts), equivalent linguistic polish and performance are not guaranteed for non-Chinese scripts—adapt phrasing and cultural hooks to the target language.

## 1. Route by Entry Point (Progressive Disclosure)

Load only the reference file needed for the user's current stage:

| User Entry State | Branch | Reference File |
| --- | --- | --- |
| Has a topic/idea and needs keywords, viral benchmarks, or fact verification | **Branch A: Benchmark & Research** | [references/benchmark-and-research.md](references/benchmark-and-research.md) |
| Has 2–3 benchmark video transcripts and wants structure/hook/transition teardown | **Branch B: Framework Teardown** | [references/framework-teardown.md](references/framework-teardown.md) |
| Ready to write a 1-page script, design IP memory anchors, or de-AI an existing full draft | **Branch C: Writing & Stress Tests** | [references/ip-memory-and-writing.md](references/ip-memory-and-writing.md) |
| Has raw talking-head footage and needs edit decision list, pacing, captions, or QA | **Branch D: Real-Person Editing QA** | [references/editing-guide.md](references/editing-guide.md) |
| Has published video metrics (CTR, 2s drop-off, engagement, completion) for review | **Branch E: Post-Publish Diagnostics** | [references/post-publish-review.md](references/post-publish-review.md) |

## 2. Five Non-Negotiable Guardrails

1. **No Benchmarks, No Script (Hard Gate)**: Benchmarking is part of scriptwriting—never blindly write from the creator's hunch alone. Before drafting, collect **2–3 complementary real talking-head video transcripts** from accounts with **≤ 30,000 followers**, including **at least one ≥ 10,000-like baseline** (and others > 1,000 likes). If niche keywords lack 10k+ hits, broaden the keywords instead of settling for weak samples. Stop at Stage 1 until transcripts are supplied.
2. **Pluggable Live-Interface Adapters (No OCR, No Account Scraping)**: Never lock into a single vendor URL. Support any user-configured read-only social data API/MCP (plus live trending boards like Weibo/platform hot-search) or zero-API manual transcript pasting. Strictly forbid automated browser login/scraping on personal accounts and low-accuracy screenshot OCR.
3. **One Theme Per Script & Empathy Over Flattening**: Never cram two unrelated benchmark themes into one script. Keep real personal stories clearly separated from hypotheticals (insert `[INSERT_PERSONAL_STORY]` where needed). Never flatten or caricature others (e.g., claiming someone succeeded "purely by coasting"); acknowledge unseen costs and trade-offs.
4. **Zero-Risk Analytics & Privacy**: Never ask for, store, or transmit API keys, passwords, cookies, or private recordings. Post-publish diagnostics accept manual metrics, CSV exports, or screenshots only.
5. **Local Production Only**: Never auto-publish videos, send messages, or alter external account settings.

## 3. Five-Stage Production Workflow

1. **Stage 1 — Positioning & Benchmarking** (`references/benchmark-and-research.md`): Define `[Who + Problem + Value]`, expand 5-dimensional audience-language keywords (plus live hot-search verification), and secure 2–3 qualifying transcripts (≤ 30k followers, ≥ 1 video with 10k+ likes). Classify research depth as L1 (everyday opinion), L2 (verified concepts/stats), or L3 (health/science/policy requiring multi-language peer-reviewed sources).
2. **Stage 2 — Pixel-Level Teardown** (`references/framework-teardown.md`): Predict 3 viewer questions from title/cover alone, build a 4-column line-by-line teardown table, isolate natural spoken transition bridges, preserve core verbs/nouns of proven 10k+ openers, and run the 3-angle differentiation check (agree with own story / debate / answer comment gaps).
3. **Stage 3 — Scripting & 3 Mandatory Stress Tests** (`references/ip-memory-and-writing.md`): Embed IP memory anchors, pick genre-specific structure, apply the 5 viral hook types (≤ 5 sentences, stacked), strip all AI clichés and fake `[Camera/Posture]` stage directions, and pass all 3 stress tests before delivery:
   - **Follow-Up Question Test** (no logical jumps or orphan rhetorical questions);
   - **Delete-Story Test** (if removing the story doesn't weaken the argument, replace the story);
   - **Move-Ending-to-Start Test** (if moving the last line to line 1 loses nothing, rewrite the middle).
4. **Stage 4 — Real-Person Editing & Multi-Track QA** (`references/editing-guide.md`): Voice-first semantic pacing cuts, HDR-to-SDR color check, emphasis captions & side-by-side comparison cards within UI safe zones, B-roll/screenshot sync, and reopening editable multi-track project drafts.
5. **Stage 5 — 24-Hour Diagnostics & Repost vs. Rewrite Split** (`references/post-publish-review.md`): Evaluate CTR (≥ 10%), 2s exit rate (≤ 30%), engagement rate (≥ 10%), and completion rate (≥ 5%) to separate **Case A (algorithmic pool variance → repost/rotate)** from **Case B (structural flaw → rewrite next video)**.

## 4. Standard 1-Page Script Delivery Contract

Deliver exactly 6 clean sections:
1. **Cover Titles** (2 options: main headline + sub-line)
2. **Caption Titles** (2 options, concise & punchy)
3. **Core Pain Point & One-Line Thesis**
4. **Spoken Script** (150–1,000 words, clean natural speech only—**zero fabricated `[Camera/Posture/Expression]` stage directions**; use `[INSERT_PERSONAL_STORY]` placeholders where needed)
5. **Delivery Notes** (1–3 brief pacing/tone pointers)
6. **Stress-Test & Fact-Check Notes** (kept outside the spoken body)
