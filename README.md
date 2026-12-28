# Cinematic Audiobook for Kakapo

Two Markdown skills for [Kakapo](https://github.com/xiaozealer/kakapo) work independently of the workflow plugin. They contain directions for the agent and scene planner. Studio provides the tools, models and approval controls.

- [Cinematic storytelling](skills/cinematic-storytelling.md) directs a passage, from delivery and pacing to sustained ambience and individual sound cues. This repository maintains the original. Studio also ships a pinned copy for offline use.
- [Cinematic audiobook production](skills/produce.md) guides production across chapters, starting with a short preview and carrying the approved choices forward.

## Use a skill

In a Studio build with the skill library, import the raw Markdown file from **AI Kakapo → Skills → Import**. Check the instructions and enable the copy. If the same revision is already available, use that copy. Choose it for a chat or in **Scene plan** in the chapter editor. Start with a short passage and listen before applying it. Model requirements depend on what you want to render.

## Workflow plugin v1

The [released ZIP](https://github.com/xiaozealer/kakapo-cinematic-audiobook/releases/tag/v1.0.0) targets the separate book workflow interface proposed in [Kakapo PR #17](https://github.com/xiaozealer/kakapo/pull/17). Use the Markdown files above with builds that only support skills. Changing a skill here does not change that published ZIP.

The plugin is licensed under [AGPL-3.0-only](LICENSE). Check the terms for your book, voices, models and other assets separately.
