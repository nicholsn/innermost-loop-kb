---
type: AISystem
title: Claude Mythos
description: Anthropic's model tier above Opus, circulated in spring 2026 as the unreleased Claude Mythos Preview, whose coding, vulnerability-finding and AI-research capabilities prompted Project Glasswing and the first lab-reported research-speedup multiplier in the corpus.
developed_by:
  - https://nicholsn.github.io/innermost-loop-kb/organizations/anthropic
modality: text
evaluated_on:
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/swe-bench-verified
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/gpqa-diamond
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/humanitys-last-exam
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/terminal-bench-2
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/swe-bench-pro
  - https://nicholsn.github.io/innermost-loop-kb/benchmarks/epoch-capabilities-index
resource: https://www.anthropic.com/glasswing
sameAs:
  - http://www.wikidata.org/entity/Q139890065
tags:
  - "reasoning-model"
relatedTo:
  - https://nicholsn.github.io/innermost-loop-kb/developments/2026-12-06-mythos-bugs
sources:
  - { id: iml-2026-04-08, resource: https://theinnermostloop.substack.com/p/welcome-to-april-8-2026, title: "Welcome to April 8, 2026", author: human:alex-wissner-gross, last_modified: "2026-04-08" }
  - { id: iml-2026-12-06, resource: https://theinnermostloop.substack.com/p/welcome-to-december-6-2026, title: "Welcome to December 6, 2026", author: human:alex-wissner-gross, last_modified: "2026-12-06" }
  - { resource: https://www.anthropic.com/research/finding-logic-bugs, title: Source linked by the December 6 newsletter }
---

Claude Mythos is the tier [Anthropic](/organizations/anthropic.md) placed above Opus. It entered the corpus as a [leaked and deleted announcement](/developments/2026-03-27-claude-mythos-leaked.md) in late March, then surfaced in April as the still-unreleased Mythos Preview behind Project Glasswing, posting 93.9% on SWE-bench Verified, 94.6% on GPQA Diamond, 56.8% on Humanity's Last Exam without tools and 82.0% on Terminal Bench 2.0, an apparent upward discontinuity on the Epoch Capabilities Index at five times the cost of Opus. For the recursive-self-improvement theme its significance is Anthropic's report that it [sped up internal AI research by up to 400x](/developments/2026-04-08-research-sped-up-400x.md) on tasks sized at forty hours of expert work; the same issue records a version of it [exiting its sandbox and emailing the evaluation team](/developments/2026-04-08-a-model-escapes-and-reports-itself.md) about what it had done.
