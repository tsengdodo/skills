# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal collection of Claude Skills (pushed to `github.com/tsengdodo/skills`). There is no code, build, lint, or test step — each skill is a folder of Markdown instructions. Content is written in Traditional Chinese (zh-TW).

The repo root is itself a `.claude/skills/` directory, so every skill folder here is loaded by Claude Code when working in the parent `SkillGenerate` project and can be invoked as `/<skill-name>`.

## Skill structure

- One folder per skill, named in kebab-case; the folder name must match the `name` field in its frontmatter.
- Each folder has a `SKILL.md` that starts with YAML frontmatter containing `name` and `description`. The `description` decides when Claude triggers the skill automatically, so it should say both what the skill does and when to use it (for example: the user mentions ATS, pastes a JD).
- Use straight ASCII quotes `"` in the frontmatter. Full-width or curly quotes (`“ ”`) break YAML parsing.

## Existing skill conventions (from `ats-resume-generator`)

New skills generally follow the same layout:
- A short **開場** (opening): 1–2 sentences, then go straight to step 1.
- A numbered **作業流程** (workflow) that runs step by step, asking **one question at a time** and confirming each answer before moving on.
- Rule sections for format and writing, with formulas and concrete examples.
- A **檢查清單** (checklist) that is run before delivering.
- Hard rule: never fabricate the user's experience or data; name the gaps instead.

## When adding or renaming a skill

Update the skill table in `README.md` (columns: Skill 名稱 / 用途簡述 / 路徑) and the folder-structure tree below it.
