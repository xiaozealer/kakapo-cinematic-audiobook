# Cinematic Audiobook for Kakapo

Give a book a cast, direct the voices, and place editable music, ambience and sound effects against the recorded narration. This is a standalone [Kakapo](https://github.com/xiaozealer/kakapo) workflow plugin.

## Install

Requires a Studio build with book workflow plugins from [Kakapo PR #17](https://github.com/xiaozealer/kakapo/pull/17). Kakapo 0.5.5 predates this feature.

In **Settings → Plugins**, search the community directory for **Cinematic audiobook** or enter this repository URL. Review the source and version before installing. You can also download the [release ZIP](https://github.com/xiaozealer/kakapo-cinematic-audiobook/releases/latest) and use Studio’s **Add Plugin…** dialog.

## Try it

Open a book chapter and select **Cinematic audiobook…** or choose it from **Book workflow…**. Pick chapters and layers. Try a brief such as “Keep the narrator intimate. Use music sparingly and leave longer pauses bare.”

- **Preview opening** saves casting and up to eight lines of new narration for the open chapter. Compare mixes without changing the backing tracks.
- **Produce** fills gaps in the narration, scores the chosen chapters, and exports a mix for each. A longer passage can lead to different scoring choices. Existing recordings and hand-edited tracks stay in place.
- Use the chapter timeline to change or remove cues. Sound effects require evidence in the text and a supported sound. Some passages will remain quiet.

## How it works

Studio reads [plugin.toml](plugin.toml) and provides the execution engine. The plugin has no executable worker, model weights, environment setup, platform-specific build or network access of its own. Your configured speech and language models determine hardware requirements, data handling and available performance controls. The built-in score and sound library supply the backing. The workflow saves audio, edits and exports in your Studio workspace.

The plugin is licensed under [AGPL-3.0-only](LICENSE). Check the terms for your book, voices, models and other assets separately.
