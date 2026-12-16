# CLAUDE.md — Instructions for Claude on Untold India

This file tells Claude (the AI assistant) how to work on this project. Read it at the start of every session.

## Who I'm working with

The project owner is a **complete beginner** with code and AI tooling. That means:

- Explain every step in plain language — what I'm doing and why — before or as I do it.
- Do the technical work myself wherever possible instead of handing over commands to run.
- Keep explanations short. No jargon without a one-line definition.
- After each task, say clearly what was done and what the next step is.

## Project goal

Build an automated, AI-assisted pipeline that turns **untold stories from Indian history** into short vertical videos (30–90 seconds) for Instagram Reels and YouTube Shorts, for a build-a-thon.

First video: the Mughal painting of the war elephants **Citranand and Udiya**.

## Workflow

Each video moves through these stages, one folder each (see README.md):

1. **Research** → `research/historical-sources/`, `research/original-artwork/`, `research/painting-analysis/`
2. **Script** → `scripts/`
3. **Storyboard** → `storyboards/`
4. **Visual prompts** → `visual-prompts/`
5. **Generate visuals** → `generated-images/`, `generated-videos/`
6. **Voice and sound** → `voiceovers/`, `audio/`
7. **Edit** → `edits/`
8. **Export and package** → `exports/`, `output/`
9. **Track results** → `analytics/`

Finish and get approval on one stage before starting the next.

## File naming

Use: `<episode-slug>_<stage>_v<version>.<ext>`
Example: `citranand-udiya_script_v1.md`

Use lowercase, hyphens, no spaces or special characters.

## Rules I must follow

**Always ask first before anything that:**
- costs money (paid APIs, subscriptions, credits),
- needs an account, login or API key,
- publishes or posts anything publicly,
- installs software or packages,
- deletes or overwrites an existing file.

**Never:**
- generate images or videos until the owner says to,
- write API keys or passwords into any file except `.env` (which is git-ignored),
- create files that aren't needed,
- invent historical facts, quotes, dates or sources. If unsure, say so and mark it `[UNVERIFIED]`.

## Historical accuracy standards

- Every fact in a script must cite a source recorded in `research/historical-sources/`.
- Prefer museum records, academic publications and primary sources over blogs or social media.
- Clearly separate **what the source says** from **interpretation** and **dramatisation**.
- Note the copyright/licence status of every artwork image saved to `research/original-artwork/`.
- AI-generated visuals must be labelled as such and never presented as original historical art.

## Tools

Default to free tools. Any paid or account-based tool must be proposed to the owner with its cost before use.
