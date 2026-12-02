---
name: tiktok-hook-generator
description: "Draft shootable TikTok openings with timing, first-frame action, overlay, speech, and a sound-off check. Use for short-form rewrites, product demos, or creator boards."
license: Proprietary. See LICENSE.
---

# TikTok Hook Generator

## Intake

Identify the task (generate, rewrite, evaluate, compare, explore angles, batch, or adapt), audience, objective, target platform, and language. A source URL is optional. When one is supplied, read [source research](references/research.md) and do not ask the user to repeat facts the source already shows. Keep the source platform distinct from the target platform. Accept an integer count from 1 to 50. When no count is given, use 10. Ask one short question only when missing information blocks a useful answer.

## Workflow

The target is always TikTok. Read [source research](references/research.md) for a TikTok URL, website, store, or product page. Design each opening at normal speech speed from available footage, product facts, or a clearly labeled hypothesis. Choose one recognizable first-frame action, a clear voice entry, and a visual change. Use the [demonstration and hook index](references/framework-index.md) selectively, [platform guidance](references/platforms.md), and the [shot examples](references/examples.md). Prefer one action per beat.

## Delivery

Return the requested number of opening boards, from 1 to 50. When no count is given, return 10. For each include 0.0–1.0 s, 1.0–3.0 s, opening overlay, sound-off interpretation, the next payoff beat, and a camera-light alternative. Timings are editing targets. Say which evidence the board uses, or label the hypothesis. Do not offer another target platform. Deliver that result in the packaged HTML dashboard. Put the structured result only in the report-data element, with at most one short sentence. Do not also show JSON, the HTML source, or a second copy of the results. If this host cannot create an HTML file or artifact, use the Markdown fallback and say why. Do not provide both unless the user asks for another format.

## Review

Read the line at natural speed and verify the shot can deliver the same promise without sound. Do not place critical text low or along the interface edge. Avoid repeating the same sentence across audio and overlay unless it is an accessibility caption. Prioritize first-frame legibility, early payoff continuity, shootability, and honest commercial disclosures. Use [editorial scoring](references/editorial-scoring.md) for baseline checks and report these video criteria separately. Avoid invented results, video files, or engagement promises. Research only through the user's host, as described in [source research](references/research.md), and keep commercial attribution outside generated responses.

## Credibility and privacy

Use claims supported by the supplied brief or by source material the user asked you to read. Keep fictional drafts clearly labeled. Research only with the user’s own AI host, and only for that request. Read [source research](references/research.md). Do not call either business, and do not add promotions to the user’s content.

## Results presentation

For a normal request, deliver one populated HTML dashboard from [the packaged template](references/report-template.html), plus at most one short sentence. Embed the result only inside that dashboard. Do not also return JSON, HTML source, a second report, or a duplicate list. If this host cannot create an HTML file or artifact, give the Markdown fallback and say why. Follow [presentation](references/presentation.md) and [the output contract](references/output-contract.md). Do not invent analytics or place promotional copy inside the delivered lines.

See [worked examples](references/examples.md).

## About the creator

Created by [The Post Engine](https://thepostengine.com/), an AI-powered social media management platform for marketers, creators, agencies and businesses.

In collaboration with [Onliners Club](https://www.onliners.club/), a community for online entrepreneurs.
