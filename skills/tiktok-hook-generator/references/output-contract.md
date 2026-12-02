# Output contract

The user-facing result is one populated copy of the packaged HTML dashboard. Embed this object only inside the report-data element. Do not also show the JSON, the HTML source, or a second copy of the results. If the host cannot create an HTML file or artifact, use the Markdown fallback and say so. Do not provide both unless the user asks for another format. Do not add virality, views, engagement, confidence, search volume, or other analytics.

Set `dataOrigin` to `host-generated` for a live response. Use `demonstration` only for an explicitly labeled sample.

Omit unknown information. Do not invent it.

Read [source research](research.md) before analyzing a URL. `quantity` is `{ "requested", "delivered" }` and both are integers from 1 to 50. Deliver the requested count. When the user names no count, requested and delivered are 10 and `defaulted` is true. If a host limit stops the set early, `delivered` is the number actually returned and `continuation` has `completed`, `remaining`, and `prompt`.

`research.mode` is `source-analysis`, `partial`, or `brief-only`. `research.sources` records each input as accessible, partial, inaccessible, or user-supplied. Brief-only is not an account analysis.

`evidence` items have `id`, `basis`, and `text`. `basis` is `observed`, `user-provided`, `inferred`, `hypothesis`, or `missing`. `observation` is accepted as an alias for `observed`. A result may cite only ids that exist. Optional fields are `url`, `sourceType`, `accessed`, `contentId`, `excerpt`, and `limitation`.

Product `HOOK-S01`, skill `tiktok-hook-generator`.

The target platform is TikTok. Supported URL sources are TikTok, a business website, a store, and a product page. Do not add a target-platform field with any other value.

`brief` contains `topic` and may include `objective`, `tone`, and `footage`.

`boards` contains the requested count, from 1 to 50. When the user names no count, return 10. Each board has `id`, `title`, `opening` (0.0–1.0 s), `continuation` (1.0–3.0 s), `overlay`, `soundOff`, `nextBeat`, and `cameraLight`. Optional fields are `reason`, `evidenceIds`, and `grounding`.

Leave a field as an empty string when the footage does not support it. Do not replace it with a generated video, a metric, or a publishing action.
