# Roadmap

The Writing Style Library is a composable catalog of writing instructions on four orthogonal axes: Voice, Tone, Style, and Format. As of v0.2.0 the catalog is public, the documentation site is live, the plugin is installable through the Product on Purpose marketplace, and the core mechanism is proven. A blind adherence test attributed 8 of 8 confusable composition pairs correctly (chance is roughly 0.4 percent), which means the per-entry instruction phrasings genuinely steer model output.

That result sets the direction. The catalog works, so the roadmap is about making it sharper and easier to find: depth and instructional leverage over raw breadth. We are deliberately not building a multi-surface product (SDKs, a composer app) that a catalog of this size does not need and a small team cannot maintain well.

## Now - surface and sharpen

- **Sharpen the "subtle" confusable pairs.** Done (2026-06-17). Full write-up of both tests, including the negative control and the honest limits, is published at [Does it actually work?](https://product-on-purpose.github.io/writing-style-catalog/concepts/adherence-evidence/). A blind gate pilot, confirmed cross-vendor (8/8 attribution by both an Anthropic and an OpenAI judge), re-rated the seams: `pragmatic-architect` vs `senior-consultant` came back "clear" and needs no work, while three pairs were genuinely subtle and have now been tightened from both sides - `narrative-case-study` vs `chronological-narrative`, `warm` vs `empathetic`, and `confident` vs `resolute`.
- **Recommend the right combination for a described situation.** Shipped (2026-07-03, v0.6.0). The `entry-recommender` skill scores the shipped catalog against a described writing situation and recommends a voice/tone/style/format combination with a reason quoting each entry's own field language, then composes the prompt in the same step - addressing the browsing friction that grew real at 97 shipped entries (52 Format alone), which did not exist when the catalog had 15 formats.
- **Add diff-pairs to the `service-database-choice` anchor topic.** Done (2026-07-29). The topic now carries 4 authored pairs, and every one of the 12 anchor topics is covered: the catalog holds 158 diff-pairs, each with authored commentary rather than generated filler.
- **Deepen existing entries toward the pedagogical bar.** Add tells, anti-patterns, failure modes, and before/after micro-examples to the entries that carry the most weight, rather than adding new entries to chase coverage.

## Next - make composition real

- **Make composition conflict-aware.** Shipped (2026-06-17, ADR 0016). The builder now reads each entry's `pairs_well_with` and `avoid_with`, flags incompatible selections with a symmetric rule, and applies voice -> tone -> style -> format precedence instead of concatenating strings. "Composable" is now a checked guarantee, which also clears the prerequisite for the MCP server below.
- **Repository legibility.** Done (2026-09-23). All three layers of [ADR 0013 (documentation legibility convention)](docs/internal/adr/0013-documentation-legibility-convention.md) are in place: `REPOSITORY.md` maps every top-level folder, each source directory carries a README (`taxonomy/`, `examples/`, `schemas/`, `tools/`, `scripts/` and `site/src/`), and every Python module in `tools/` and `scripts/` opens with a docstring. The map is hand-maintained rather than generated, which the ADR chose deliberately because folder structure is low-churn; it records generation and a drift guard as a later decision, not as roadmap work.

## Later - reach, not commitment

- **An MCP server** that exposes composition to any MCP-compatible agent. This is the one piece of new machinery worth considering, and only after composition is conflict-aware. It would reuse the proven pattern from the sibling `pm-skills-mcp` rather than start fresh.

## Hygiene (continuous)

- Keep CI runtimes current (Node 24).
- Resolve the `review_status` governance question: new entries should start at `draft`, not `stable`. Resolved - the validator enforces it. Of the original 57 Stream-B breadth format candidates, 37 have been promoted to `machine-verified` (Wave 1 + Wave 2, relabelled from `stable` by [ADR 0021 (the honest middle review status)](docs/internal/adr/0021-honest-middle-review-status.md)); the remaining 20 (the Hold-20: personal, ceremonial, and contemplative formats, deliberately off the current PM/builder beachhead) sit at `draft` awaiting a future audience-expansion decision (tracker: `docs/internal/release-plans/stream-b-breadth-status.md`). Three newer entries on Voice, Tone and Style also sit at `draft`, so the catalog carries 23 drafts in all.
- Reconcile the "three axes vs four directories" framing so the model is described consistently in the README, the taxonomy, and the contributor docs. Resolved 2026-07-29 - the model is now named four-axis everywhere (ADR 0018), matching the four directories, four schemas, and four composer parameters. Voice and Tone are documented as two closely related but separate axes rather than halves of one. The concepts page moved to `/concepts/four-axis-model/` with a redirect from the old path.

## Deliberately deferred

The first roadmap imagined a Composer single-page app, a TypeScript SDK, a Python SDK, and a community quality-scoring program. These are deferred indefinitely, for concrete reasons:

- The documentation site already lets people browse and compose from the catalog, so a separate composer app duplicates it.
- The SDK surfaces have no consumer yet. The empty `packages/` stubs that implied them have been removed; no `packages/` directory remains (recoverable from git if a real need appears).
- Generic skill-quality scoring and authoring machinery is already provided by sibling projects in the same family. This project should consume those rather than rebuild them.

What stays unique to this project is the catalog itself: a proven, conflict-aware, composable set of writing instructions that no sibling and no external tool provides.
