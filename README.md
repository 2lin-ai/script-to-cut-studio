# Script-to-Cut Studio

**By 2LIN** · [简体中文说明与示例](./README.zh-CN.md) · [Personal use & license](./LICENSE)

Turn a rough idea into a short talking-head video. This Agent Skill helps you find reference videos, study their openings, draft a script in your own voice, check the edit and review the first 24 hours of results.

### Try it with one sentence

> I keep staring at my script when I record. Help me plan a video for first-time creators who do this. Give me five search phrases before we write.

**Illustrative search phrases** — “talking-head delivery” · “I sound like I’m reading” · “eyes darting off camera” · “do teleprompters make it worse?” · “how to rehearse with keywords”

Bring back **2–3 real transcripts** from accounts with up to 30,000 followers, including one video with at least 10,000 likes. You can paste them manually without an API key. The Skill compares the openings and transitions before drafting.

The reference guides are in Chinese and focus on Xiaohongshu, Douyin and WeChat Channels. Adapt the phrasing for other audiences.

## Quick Start

Install into any Agent Skills–compatible client (Claude Code, Codex, Cursor, Antigravity, WorkBuddy, QClaw, etc.) by cloning or copying this directory into your skills folder:

```bash
git clone https://github.com/2lin-ai/script-to-cut-studio.git
```

## Repository Structure

```text
script-to-cut-studio/
├── SKILL.md                              # Core router, guardrails, workflow & delivery contract
├── LICENSE                               # Original copyright & anti-plagiarism notice
├── README.md                             # English overview (this file)
├── README.zh-CN.md                       # Simplified Chinese overview
└── references/
    ├── benchmark-and-research.md         # 5-dim keyword expansion, 10k+ gate, pluggable APIs & L1/L2/L3 verification
    ├── framework-teardown.md             # 4-column line-by-line teardown, hook retention & 11 spoken transitions
    ├── ip-memory-and-writing.md          # IP memory anchors, 5 viral hook types, anti-AI-slop rules & 3 stress tests
    ├── editing-guide.md                  # 5-step real-person editing workflow & multi-track QA checklist
    └── post-publish-review.md            # Manual analytics intake, 24h thresholds & repost-vs-rewrite triage
```

---

### Example Prompts
- *"I want to shoot a 2-minute talking-head video on 'why high-performers burn out in their late 20s'. Start with positioning and 5-dimensional search keywords."*
- *"Here are 2 viral talking-head transcripts (one 10k+ likes). Run a pixel-level teardown and extract the hook and spoken transitions."*
- *"De-AI this rough spoken draft, remove robotic transitions and stage directions, run all 3 stress tests, and give me a clean 1-page script."*
- *"My video has 12% CTR, 22% 2s exit rate, 13% engagement, and 8% completion after 24h, but only 35 likes. Should I repost or rewrite?"*

---

## Copyright & Anti-Plagiarism Notice

Copyright (c) 2026 2LIN. All Rights Reserved. See [LICENSE](./LICENSE).  
Free for personal learning and local AI Agent use. **Unauthorized re-uploading, stripping attribution, renaming for other Skill marketplaces, or commercial resale is strictly prohibited.**
