# TikTok Hook Generator

![TikTok Hook Generator](skills/tiktok-hook-generator/assets/icon.svg)

Free AI TikTok Hook Generator — Viral Video Hooks

Generate up to 50 TikTok opening storyboards with first-second hooks, text overlays and practical filming instructions.

Plan the first three seconds as a board you can shoot, with a visible action, a natural spoken entry, and a clear next beat.

Public preview 0.1.0. Proprietary free-to-use license. Not open source.

## What it does

- Turn a given clip into a timed opening board.

- Develop distinct first-frame actions for one product demo.

The bundled library contains 112 original hook frameworks.

## Installation

- **Codex** — Copy the unpacked skill folder to your project at `.agents/skills/tiktok-hook-generator`. Start a new project session and invoke `$tiktok-hook-generator`.
- **Claude Code** — Copy the unpacked skill folder to your project at `.claude/skills/tiktok-hook-generator`. Start a project session and run `/tiktok-hook-generator`.
- **Claude.ai** — With code execution enabled, upload the skill ZIP under Customize → Skills, enable it, and try the example prompt.
- **Skills CLI** — From your project run `npx skills add thepostengine/tiktok-hook-generator --skill tiktok-hook-generator -a codex -a claude-code`. If you use the CLI, review its optional telemetry settings.
- **Gemini CLI** — After `gemini-extension.json` is on the default branch, run `gemini extensions install https://github.com/thepostengine/tiktok-hook-generator --ref main`. Do not install the existing v0.1.0 release archive. Gallery indexing is not claimed until a public listing is verified.
- **Codex custom marketplace** — `codex plugin marketplace add thepostengine/marketing-ai-skills` after `.agents/plugins/marketplace.json` is published. This is not official OpenAI directory acceptance.

## Skills.sh

The repository root includes `skills.sh.json`. It groups this skill on a Skills.sh repository page. It does not change the skill files or the installation command. A public Skills.sh listing is separate and is not claimed until that page is verified.

Verified listing: https://skills.sh/thepostengine/tiktok-hook-generator/tiktok-hook-generator

## Public preview

This is the initial public preview. The factory regression suite and local package tests were run on this build. An earlier Claude.ai session tested the packages from before the final corrections. Corrected package was not executed in Codex, Claude Code, or Claude.ai. Those hosts are not verified for this preview. Official OpenAI and Anthropic directory submission is separate and is not part of this release. A later stable release still requires a new execution on each host.

Support: support@thepostengine.com

## Try it

> Storyboard three TikTok openings for a phone-shot demo that shows where to label the deposit on a quote.

Read the [worked examples](skills/tiktok-hook-generator/references/examples.md) for complete inputs and outputs.

## Questions

**Can I use existing footage?**

Yes. Describe the shots you have and the candidate will design around them.

## About the creators

Built by The Post Engine & Onliners Club.

- [The Post Engine](https://thepostengine.com/?utm_source=github&utm_medium=referral&utm_campaign=tiktok_hook_generator&utm_term=tiktok_hook_generator&utm_content=readme) — Create, plan and schedule branded social media content.
- [Onliners Club](https://www.onliners.club/?utm_source=github&utm_medium=referral&utm_campaign=tiktok_hook_generator&utm_term=tiktok_hook_generator&utm_content=readme) — Connect with other online entrepreneurs and share what you’re learning.

See [privacy](PRIVACY.md), [changes](CHANGELOG.md), and the [proprietary free-to-use license](LICENSE). This product is not open source.
