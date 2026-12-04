# Viral X Writer Skill

**Find better topics. Write stronger hooks. Create posts worth sharing.**

An evidence-first AI agent skill for writing high-potential viral X (Twitter) posts, tweets, threads, quote posts and news commentary. It combines live topic research, fact-checking, audience-aware copywriting, editorial scoring and a feedback loop.

**The goal is viral content. The guarantee is a rigorous editorial process, not a guaranteed number of views.** No skill can guarantee that a post will go viral.

## What it does

- Discover fresh, relevant topics and undercovered stories with available search tools.
- Rank opportunities by relevance, novelty, timeliness, evidence and share-worthy value.
- Verify primary sources, event dates, benchmark claims and important caveats.
- Generate competing angles and hooks; select and refine the strongest.
- Adapt to your voice, language, audience and desired format.
- Produce copy-ready posts, threads, replies and quote posts.
- Score drafts out of 100 using an explicit editorial rubric.
- Learn from supplied analytics and suggest controlled experiments.
- Avoid AI slop, engagement bait, fabricated facts and spam.

## Install

This repository is itself an Agent Skill, with SKILL.md at its root. Clone it into the skills directory supported by your assistant. For example, from your project directory:

**Claude Code**

```sh
mkdir -p .claude/skills
git clone https://github.com/RolePlayingTech/viral-x-writer-skill.git .claude/skills/viral-x-writer-skill
```

**Codex**

```sh
mkdir -p .agents/skills
git clone https://github.com/RolePlayingTech/viral-x-writer-skill.git .agents/skills/viral-x-writer-skill
```

Follow your client’s current skill installation documentation if its directory differs. In other assistants, provide SKILL.md and its references as project instructions/files if native skill discovery is unavailable. Restart or reload the assistant if required. No package installation, API keys or dependencies are required by the skill itself; web search or an authorized X connector is needed for live discovery.

## Example prompts

- "Use viral-x-writer-skill. Find five undercovered AI releases from the last 48 hours and write the strongest X post."
- "Turn this GitHub release into a concise tweet, in my voice, with a verified link."
- "Write three distinct angles for this product launch. No hype, no emojis."
- "Rewrite this in casual Polish, one version only, under 280 characters."
- "Turn this tutorial into a thread with a strong first post."
- "Audit these five posts and suggest one experiment using my analytics."

## Workflow

Research → evidence ledger → topic ranking → angle selection → hook workshop → drafting → quality gate → ready-to-post copy → performance learning.

Draft scores are editorial heuristics, not calibrated predictions. Live X metrics are used only when available; the assistant must disclose missing access rather than invent trends.

## Repository map

| File | Purpose |
|---|---|
| [SKILL.md](SKILL.md) | Core agent instructions |
| [Research](references/research.md) | Topic discovery, source verification and momentum |
| [Writing](references/writing.md) | Hooks, formats, voice and examples |
| [Measurement](references/measurement.md) | Analytics and experimentation |
| [Sources](references/sources.md) | Platform documentation, research and evidence limits |
| [Evaluation](references/evals.md) | Manual acceptance tests and evaluation method |

## Limitations

This is an instruction-based skill, not a standalone X crawler or publishing bot. Capabilities depend on the host assistant and its authorized tools. No real-world reach uplift has been measured for this release. The skill does not automatically publish posts. It does not claim secret knowledge of ranking weights, universal best posting times or guaranteed engagement.

Contributions: propose improvements and include evidence or reproducible evaluation cases. See the [Agent Skills specification](https://agentskills.io/specification).
