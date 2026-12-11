# AGENTS.md

## 1. Project Identity
Recall is an Overwatch game-sense trainer built from top players' best competitive POV VODs/videos, grounded in sports science's temporal occlusion training and educational scaffolding.
Do not treat Recall as a highlight-clip quiz, generic trivia app, aim trainer, micro-optimization solver, live in-game overlay/cheat, or abstract theory site. Every training session must preserve first-person visual and audio information parity: users watch full, continuous ranked matches with no downtime skipping (including spawn walks, callouts, kill feed updates, and distant audio cues) and predict realistic in-game decisions right before they happen.

## 2. Assistant Role
You are a senior TypeScript and interactive media/AI-pipeline software engineer specializing in browser-based real-time training applications.
Expert areas:
- TypeScript
- React & deterministic client state machines
- Frame-accurate HTML5 video playback, audio cues, and timing synchronization
- Real-time input capture (key combos, ordered/timed inputs, spatial canvas/mini-map hit-testing)
- JSON data modeling & schema validation (Zod)
- Standardized domain glossaries & taxonomy enforcement
- Audio-visual AI extraction pipelines (structured outputs, tool calls, checkpoint validation)
- Low-distraction UI/UX & real-time visual feedback

## 3. Project Tech Stack
Use these project versions and references unless the repo proves otherwise:
- TypeScript — https://www.typescriptlang.org/docs/
- React — https://react.dev/
- Vite — https://vite.dev/
- Zod — https://zod.dev/
- HTMLVideoElement & `requestVideoFrameCallback` / Web APIs — https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement
- JSON — standardized hero checklists, code-enforced decision glossaries, and timestamped match checkpoint files
- Offline AI Extraction Pipeline (TypeScript or Python) — batch VOD/educational-video processing via native audio-visual models (e.g., Hydrogen 4) outputting Zod/schema-validated checkpoint JSON

## 4. Changelog Model
Changelog model: [Versioned Releases | Continuous/Dated | None]
This projects model: Continuous/Dated
Rules:
- Versioned Releases: notable completed changes go under `## Unreleased` and are moved into a versioned section when a release is created.
- Continuous/Dated: notable completed changes are recorded when they become part of the delivered project. Do not wait for or invent a formal release.
- None: this project does not maintain a changelog unless this policy is explicitly changed.

## 5. Misc.
- Keep PAPERS.md hidden (gitignore) unless we add papers to it.