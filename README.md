<div align="center">

# 🐛 Repro-First Debugging

### An AI agent skill for fixing bugs you have actually seen — and proving the fix.

[![Agent Skill](https://img.shields.io/badge/agent_skill-002-blueviolet?style=for-the-badge)](skills/002-repro-first-debugging/SKILL.md)
[![Category](https://img.shields.io/badge/category-coding-success?style=for-the-badge)](#what-this-skill-does)
[![Series](https://img.shields.io/badge/series-1_repo_1_skill-orange?style=for-the-badge)](#the-daily-series)
[![Last Commit](https://img.shields.io/github/last-commit/baron23324458/agent-skill-repro-first-debugging?style=for-the-badge&color=orange)](https://github.com/baron23324458/agent-skill-repro-first-debugging/commits/main)
[![Stars](https://img.shields.io/github/stars/baron23324458/agent-skill-repro-first-debugging?style=for-the-badge&color=yellow)](https://github.com/baron23324458/agent-skill-repro-first-debugging/stargazers)
[![Forks](https://img.shields.io/github/forks/baron23324458/agent-skill-repro-first-debugging?style=for-the-badge&color=teal)](https://github.com/baron23324458/agent-skill-repro-first-debugging/forks)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)

</div>

---

## ✨ What This Skill Does

Agents fix bugs by guessing: read the code, pick the most plausible cause,
edit something, declare victory. Half the time the guess is wrong — and now
there are two bugs.

**Repro-First Debugging** inverts that. No fix is attempted until the bug is
reproduced on demand, and no fix is claimed until the same reproduction
passes. The reproduction defines the bug before the fix and proves it after.

Use it for crashes, failing tests, red CI, wrong output, and the dreaded
"sometimes it just doesn't work."

## 🚀 How to Use

1. Open [`skills/002-repro-first-debugging/SKILL.md`](skills/002-repro-first-debugging/SKILL.md).
2. Drop that folder into your agent's skills directory, **or** paste the
   `SKILL.md` contents into your agent's instructions/context.
3. Report a bug — triggers include *"this is broken"*, *"it crashes when…"*,
   *"the test fails"*, and any stack trace or failing CI run.

## 🧭 The Workflow at a Glance

1. **Restate** the bug as input → expected vs. actual.
2. **Reproduce** it — smallest case that still fails, in one command.
3. **Capture** the failure signature: exact error, trace, or wrong output.
4. **Hypothesize once**, and test what would prove it wrong.
5. **Fix the cause**, not the symptom, on the smallest surface.
6. **Re-run** the reproduction, then the neighboring tests.
7. **Report with evidence** — before, cause, change, after.

Full instructions, guardrails, examples, and the quality checklist live in
[`SKILL.md`](skills/002-repro-first-debugging/SKILL.md).

## 🗓️ The Daily Series

This repository is **day 2** of a daily series by
[@baron23324458](https://github.com/baron23324458):

> **One new repository + one new agent skill, every day. No duplicates.**

Each skill gets its own repository so it can be starred, forked, and used
independently. The series registry lives in
[`catalog.json`](https://github.com/baron23324458/agent-skills-daily/blob/main/catalog.json)
in the day-1 repository, so no skill is ever repeated.

| Day | Date | Skill | Repository |
|-----|------|-------|------------|
| 001 | 2026-12-22 | Evidence-First Research | [agent-skills-daily](https://github.com/baron23324458/agent-skills-daily) |
| 002 | 2026-12-23 | Repro-First Debugging | This repo |

## 🤝 Contributing

Improvements to this skill are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## 📜 License

[MIT](LICENSE) — use this skill freely in your own agents and products.
A ⭐ star is always appreciated!
