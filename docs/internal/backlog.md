# Working Backlog - Content + Skill

> Internal working tracker. The public, distilled version is [`ROADMAP.md`](../../ROADMAP.md)
> at the repo root; this file is the detailed companion: priorities, rationale, the source
> that justifies each item, the editable surface to change, and a rough effort. Living doc -
> update the snapshot date and check items off as they ship.

**Last updated:** 2026-11-29 (status-snapshot recount against the tree: the catalog-size,
axis-breadth, sample-depth, tests, ADR and GATE 1 rows, each tagged with that date in the
table; a leak-check defect recorded in S3).
Previous pass 2026-10-28 (maintainer decisions: GATE 3 framed with an at-a-glance summary
and closed; schema custom domain declined and the unused `reviewed` enum value kept; the
status snapshot's `stable` count corrected to `machine-verified` after ADR 0021). Previous
pass 2026-08-06: accuracy pass on the status snapshot and the gate table after v0.8.0 through
v0.12.0.
Originally written 2026-06-03, after the v0.2.0 marketplace launch and the comprehensive-catalog
vision; the foundation - taxonomy, adherence gate, anchor topics, conflict-aware composition -
is now designed in [`release-plans/plan_v0.3.0/`](release-plans/plan_v0.3.0/release-plan.md).
**Priority key:** P1 = highest leverage, do next; P2 = valuable, after P1; P3 = hygiene / opportunistic.

This doc holds two horizons: the **near-term, evidence-led work** (sharpen the proven core,
make composition a guarantee) and the **long-term ambition** (the world's most comprehensive
catalog, with a dozen-plus samples of everything). The Vision section below reconciles them so
the second does not erode the first.

---

## North star (why the near-term priorities are what they are)

The whole catalog rests on **one proven result**: a blind adherence test attributed 8 of 8
confusable composition pairs correctly (chance about 0.4 percent), which means the per-entry
`llm_instruction_phrasing` genuinely steers model output. Everything near-term either
**strengthens that result** (content) or **turns "composable" from a claim into a guarantee**
(skill). That proven core is also the *foundation* the comprehensive catalog gets built on:
you scale from a thing that demonstrably works, behind a gate that keeps every addition working.

---

## Vision: the world's most comprehensive catalog (and the tension to manage)

**The ambition (maintainer-stated, 2026-06-02):** the world's most comprehensive catalog of
voices, tones, styles, and formats, with **a dozen or more worked samples of every entry**.

**This is not new territory; it was designed and then parked.** Prior working docs already map
it: an aspirational inventory of roughly **180 format candidates and 70 voice candidates**
([`_working/catalog-inventory-aspirational_2026-05-16.md`](_working/catalog-inventory-aspirational_2026-05-16.md)),
a Phase 2 expansion spec targeting **120 entries (30 per axis) at a full pedagogical bar**
([`_working/phase-2-catalog-expansion_2026-05-15.md`](_working/phase-2-catalog-expansion_2026-05-15.md)),
and a **domain/family taxonomy** (5 domains: professional, public, personal, ceremonial,
contemplative; 17 format families; 5 voice families) to keep that breadth navigable
([`_working/domain-and-family-taxonomy_2026-05-15.md`](_working/domain-and-family-taxonomy_2026-05-15.md)).
After the adherence test passed, the ROADMAP deliberately deferred all of it ("ship it; do not
expand breadth to chase quality; defer Phase 2 behind a usage signal").

**The real tension.** "Most comprehensive" and "depth over breadth" look opposed, but they only
truly conflict under one failure mode: scaling breadth on a thin foundation, producing many
mixed-quality entries that dilute the one proven signal and pile on maintenance with no usage
validation. That is exactly the risk the ROADMAP was guarding against. It is avoidable.

**The reconciliation: comprehensiveness is the destination; a quality gate is the road.** The
first 60 entries work because each produces *measurably distinguishable* output. If every new
entry must clear that same bar, breadth stops trading against quality. The binding constraint
then is not ambition, it is **machinery**: 120 entries times 12 samples is about **1,440
samples** (versus roughly 195 today), which no one hand-authors at a uniform bar. So the path
to "most comprehensive" runs *through tooling*:

1. a **generation pipeline** (extend the existing `tools/diff-pair-generator.py` pattern) that
   produces samples and entry scaffolds at scale,
2. the **adherence test as an automated contributor gate** (an entry earns its place only by
   producing distinguishable output - the empirical wedge the project already validated),
3. the **domain/family taxonomy** codified (draft ADR 0010) so 180 formats stay legible, and
4. **conflict-aware composition** (S1) so the exploding combinatorial space is actually usable.

**Therefore the sequencing is:** build the machinery on the proven 60 first (the near-term
P1 items below are precisely that foundation), then scale breadth and sample-depth behind the
gate (the Expansion Program section). Done in that order, "most comprehensive" and "proven
quality" reinforce each other instead of fighting.

**One open scope decision for the maintainer.** The aspirational inventory deliberately scopes
*out* fiction, poetry, legal/medical/scientific writing, working journalism, government/policy,
children's writing, and translation (each a field with its own conventions). "World's most
comprehensive" may mean revisiting some of those boundaries. That is a maintainer call, not a
mechanical one; flagged here, not assumed.

---

## Status snapshot

Rows tagged **(re-checked 2026-11-29)** were counted from the repository at commit `2fa1116` on that date. Every other row carries its earlier 2026-08-06 or 2026-10-28 check and was not re-verified in this pass.

| Area | State |
|---|---|
| Catalog size | **121 entries**: 17 Voice, 16 Tone, 16 Style, 72 Format. 98 `machine-verified` + 23 `draft`, 0 `stable` ([ADR 0021](adr/0021-honest-middle-review-status.md)). The 23 drafts are the Hold-20 formats plus one new entry each on Voice, Tone and Style. **(re-checked 2026-11-29)** |
| Axis breadth | Uneven: Format is 72 while Voice is 17 and Tone and Style are 16 each. Counting only what ships, Format is 52 against 16 Voice and 15 each on Tone and Style, because the newest entry on each of those three axes is still `draft`. **(re-checked 2026-11-29)** |
| Adherence result | 8/8 blind; 2 "dramatic", 4 "clear", **2 "subtle"**, 0 "identical". The two "subtle" pairs now have written-up diff-pairs on `service-database-choice`. |
| Composition | **Conflict-aware since v0.3.0** (S1 / ADR 0016): cross-checks `avoid_with`/`pairs_well_with`, applies voice -> tone -> style -> format precedence, warns without hard-blocking. |
| Diff-pair coverage | **158 pairs across all 12 topics**, every one carrying authored commentary. async-standups 60, a-hard-year 32, thanking-a-mentor 32, morning-routine 6, and 3-4 on each of the remaining eight, which were covered 2026-07-31 on the reasoning that a first pair on an uncovered topic teaches more than the 61st on `async-standups`. |
| Sample depth | **1,212 vertical renders across 12 anchor topics**, from exactly 101 entries carrying exactly 12 each: 1,176 belong to the 98 shipped entries and 36 to the three new drafts. The Hold-20 formats have no renders. Beside them sit 29 horizontal renders (43 files in `examples/horizontal-slices` less 14 recipe `README.md` files) and 158 diff-pairs. Gate 2 in `tools/validate.py` requires all 12 topics of every entry at an admitted status (`machine-verified`, `stable` or `reference-quality`), not of `stable` alone. **(re-checked 2026-11-29)** |
| Skills | Three: `writing-instruction-builder`, `style-profile`, `entry-recommender`. |
| Adherence gate | Deterministic foundation done; judge architecture validated on free infra (`_agent-context/gate-pilot/CALIBRATION.md`). Not yet a CI gate. |
| Schema | **Frozen** as of ADR 0019 (6 of 7 schemas; `diff-pair` excluded and served from `/schemas/experimental/`). Change classes A/B/C defined. `$id` serves from a versioned contract path as of ADR 0020, so it no longer tracks `main`. The URIs stay tied to the org and the Pages path: a custom domain was **declined** on 2026-10-28 (see [`schema-custom-domain-brief.md`](schema-custom-domain-brief.md)), so copy says "versioned and pinnable", never "permanent". |
| Axis framing | **Four-axis, canonical** as of ADR 0018, with a 16-test regression guard. |
| Marketplace | Listed in `product-on-purpose/agent-plugins`, pinned to the latest release tag; install resolves. The pin is authoritative there, not here (re-pin is runbook step 15), because a version copied into this table has drifted five releases before. |
| Tests | 352 passing: 315 Python (`pytest`) + 37 node, which is 22 in `tests/gen-site.test.mjs` and 15 in `tests/agentic-harness.test.mjs`. The node suites run as named files, because `node --test tests/` fails on this layout. **(re-checked 2026-11-29)** |
| ADRs | 22, all Accepted. ADR 0022 (per-entry distinguishability) was accepted 2026-12-18; its field is not yet applied to the schema. **(re-checked 2026-12-18)** |
| CI | Node 24; validate + validate-plugin + build-site + CodeQL + release automation. Dependency provenance (`npm audit signatures`) enforced at PR time since 2026-07-29. |

### v1.0 readiness gates (launch trigger, from the marketing plan)

| Gate | State |
|---|---|
| GATE 1 - reviewed catalog (`review_status` honestly promoted) | **REFRAMED 2026-09-23 by [ADR 0021](adr/0021-honest-middle-review-status.md).** The launch condition is now "every entry carries a status that is true", which holds: 98 entries are `machine-verified` (every enforced check passes, not yet maintainer-read) and 23 are `draft` (the Hold-20 in [`stream-b-promotion-proposal.md`](release-plans/stream-b-promotion-proposal.md), plus one new entry each on Voice, Tone and Style). Counts re-checked 2026-11-29; the marketer voice joined the 98 in v0.15.0, and the three new entries were added as drafts afterwards. The reading itself continues as background work and is NOT done: 0 of the 98 rows in [`review-ledger.md`](review-ledger.md) carry a decision. Each read entry moves to `stable` via `python tools/promote.py --reviewed <id>`. |
| GATE 2 - schema frozen | **GREEN** 2026-07-29 (ADR 0019). |
| GATE 3 - proof captured (citable adherence artifact) | **GREEN** 2026-10-28. The citable artifact is published at [`concepts/adherence-evidence/`](https://product-on-purpose.github.io/writing-style-catalog/concepts/adherence-evidence/). The maintainer framing decision R5 assigns to the human was made on 2026-10-28: the page keeps its chronological body and opens with an at-a-glance summary of all three results (8 of 8, 18 of 18, and 3 of 3 caricatures rejected), so the negative control and its sample size sit above the fold without the page leading on a sample of three. The paid second generator tier buys cross-model robustness, which R5 calls the *ideally*, not the requirement. An earlier "blocked on a paid tier" reading of this row came from conflating these gates with the adherence gate's own Gate 1/2/3 measurement properties in `_agent-context/gate-pilot/CALIBRATION.md`; they are unrelated numbering. |
| GATE 4 - consistent model story | **GREEN** 2026-07-29 (ADR 0018). |
| GATE 5 - teaching surface complete | **GREEN** 2026-07-29. |
| GATE 6 - green pipes | **GREEN**, pending a release dry-run each cycle. |

### Earlier snapshot, superseded (the v0.2.0 era)

The rows below describe the repository before the v0.3.0 work, when the catalog held 60 entries.
They are kept so that the distance travelled stays visible. Every current figure is in the status
snapshot above, and nothing here should be read as the present state.

| Area | State (v0.2.0 era, superseded) |
|---|---|
| Catalog size | 60 entries, 15 per axis (Voice, Tone, Style, Format) |
| Adherence result | 8/8 blind; 2 "dramatic", 4 "clear", **2 "subtle"**, 0 "identical" |
| Composition | **Not conflict-aware** - `compose_instruction` concatenates phrasings; never reads `avoid_with`/`pairs_well_with` |
| Diff-pair coverage | async-standups + morning-routine have pairs; **`service-database-choice` has zero** |
| Sample depth | ~195 worked examples across **3 anchor topics** (~3 per entry); vision target is **12+ per entry** |
| Expansion design | Already drafted and parked: ~180 format / 70 voice aspirational inventory; Phase 2 = 120 entries; domain/family taxonomy (ADR 0010 draft) |
| Adherence gate | Run once as an audit; **not yet automated** (E1 prerequisite for scale) |
| Marketplace | v0.2.0 listed in `product-on-purpose/agent-plugins`; install live |
| Repository legibility | Done (REPOSITORY.md, folder READMEs, ADR 0013) |
| CI | Node 24; validate + validate-plugin + build-site + CodeQL; release automation |

---

## Near-term content backlog (sharpen the proven core)

> Phase A. Strengthen the proven result and raise the per-entry bar on the existing 60. This
> is the quality reference the Expansion Program then scales against.

### C1 (P1) - Sharpen the two "subtle" confusable pairs - DONE 2026-06-17
The adherence test rated exactly two pairs only "subtle" (the genuinely-close confusables):
- `pragmatic-architect` vs `senior-consultant` (voice; within the "expert voice" cluster)
- `narrative-case-study` vs `chronological-narrative` (style; within the narrative styles)

These are the **weakest seams in the one result the whole library rests on**, so tightening
their `confusable_with` distinctions from both sides is worth more than ten new entries.
- **Source:** `_LOCAL/audit/2026-05-31_adherence-smoke-test.md` (the distinguishability table +
  the "Where the signal points" section). Note: `_LOCAL/` is local-only / gitignored, not in
  the published repo; the committed distillation is `ROADMAP.md` line 9.
- **Editable surface:** the `confusable_with` blocks (and the surrounding language patterns) in
  - `taxonomy/voices/pragmatic-architect/ENTRY.md`
  - `taxonomy/voices/senior-consultant/ENTRY.md`
  - `taxonomy/styles/narrative-case-study/ENTRY.md`
  - `taxonomy/styles/chronological-narrative/ENTRY.md`
- **Effort:** small-medium. After edits run `python tools/validate.py` then
  `python tools/build-indexes.py`.

### C2 (P1) - Diff-pairs for the `service-database-choice` topic - DONE 2026-07-29
It currently has **zero** diff-pairs, despite being the best-isolated anchor topic; the other
two topics have several. Diff-pairs are the catalog's sharpest teaching tool because they hold
the topic constant and vary exactly one axis.
- **Why this is partly mechanical:** the single-entry renders already exist under
  `examples/vertical-slices/service-database-choice/` (every `style-*`, `tone-*`, `format-*`,
  and voice file), and diff-pairs are produced by `tools/diff-pair-generator.py` (named in each
  diff-pair's `generator:` frontmatter). Drafting a pair is: generate from the two existing
  renders, then author the "What to notice" prose.
- **Draft first (this doubles as C1):** the two subtle pairs *on this topic* -
  `style-narrative-case-study` vs `chronological-narrative` and
  `voice-pragmatic-architect` vs `senior-consultant`. Then a couple of dramatic/clear pairs
  (e.g. `format-adr` vs `whitepaper`) for teaching range.
- **Editable surface / model:** mirror `examples/diff-pairs/async-standups/voice-pragmatic-architect-vs-senior-consultant.md`
  (frontmatter -> "What to notice" -> "A:" render -> "B:" render). New pages are picked up by
  the site generator; rebuild with `cd site && npm run build` and the route/link guards.
- **Effort:** small per pair (generator + prose).

> **C1 closed 2026-06-17.** A blind gate pilot, confirmed cross-vendor, re-rated the seams:
> `pragmatic-architect` vs `senior-consultant` came back "clear" and needed no work, while
> three genuinely subtle pairs were tightened from both sides. Both original "subtle" pairs now
> also have written-up diff-pairs on `service-database-choice`. Evidence is published at
> [Does it actually work?](https://product-on-purpose.github.io/writing-style-catalog/concepts/adherence-evidence/).

> **C2 closed 2026-07-29.** Four pairs, one per axis, each with authored "What to notice"
> commentary rather than the generator's generic prompt. That standard was then applied to the
> whole corpus: all 134 diff-pairs now carry authored commentary.

### C4 (P2) - Diff-pairs for the seven uncovered anchor topics - DONE 2026-07-31

Diff-pairs exist on 5 of the 12 anchor topics. Seven have none: `roadmap-deprioritization`,
`onboarding-a-new-hire`, `remote-work-policy`, `product-launch-announcement`,
`retirement-send-off`, `team-milestone-celebration`, `daily-rest-practice`.

Every axis render already exists for each of them, so this is authoring the comparison and the
commentary, not generating new samples. Worth noting the distribution is lopsided rather than
thin: `async-standups` alone carries 60 pairs while seven topics carry zero, so the marginal
teaching value of a pair on an uncovered topic is much higher than the 61st pair on a covered
one.

- **Editable surface:** `tools/diff-pair-generator.py` to produce the file, then author the
  "What to notice" prose. Regeneration preserves authored commentary, so the two steps are safe
  to separate.
- **Effort:** small per pair. Suggest 3-4 per topic chosen to suit that topic's material rather
  than exhaustive coverage.

> **Closed 2026-07-31.** All 12 anchor topics now carry diff-pairs, up from 5. 24 pairs added
> across the 7 uncovered topics, 3-4 each, chosen to suit the material rather than for uniform
> coverage. 158 pairs total, every one with authored commentary. The distribution is still
> lopsided (`async-standups` carries 60) but no topic is now unrepresented, which was the
> teaching-surface concern.

### C3 (P2) - Deepen high-weight entries
Add tells, anti-patterns, failure modes, and before/after micro-examples to the entries that
carry the most composition weight, instead of adding new entries to chase coverage.
- **Editable surface:** the heaviest-used `taxonomy/**/ENTRY.md` files (start with the four in
  C1, then the entries that appear most in recipes).
- **Effort:** ongoing; size to appetite.

---

## Near-term skill / tooling backlog (build the foundation)

> Phase A. The machinery the comprehensive catalog is built on. S1 in particular is a
> prerequisite for scale, not just a feature.

### S1 (P1) - Make `compose-instruction` conflict-aware - SHIPPED 2026-06-17
**Done, via ADR 0016.** `build-instruction.py` now cross-checks each selection against the
others' `avoid_with`/`pairs_well_with` (symmetric rule), applies voice -> tone -> style -> format
precedence, and warns without hard-blocking. Kept below for the historical record; see
`ROADMAP.md` "Next - make composition real" for the shipped summary. It hardened the core promise
and was the stated gate before any MCP server (S2).

- **What it does today:** `skills/writing-instruction-builder/scripts/build-instruction.py`,
  function `compose_instruction` (lines 163-180), loads each selected entry, pulls only its
  `llm_instruction_phrasing`, and joins the blocks with `\n\n`. That is the whole algorithm -
  string concatenation. It never reads the relationship fields.
- **The data already there, unused:** every entry's frontmatter carries
  `pairs_well_with`, `avoid_with`, and `confusable_with` (e.g. `pragmatic-architect` has
  `avoid_with: [reverent, pastoral]`). The data is curated and `tools/validate.py` already
  enforces that every referenced ID exists. `_parse_simple_yaml` already parses these lists;
  the composer simply ignores them.
- **The concrete failure this allows:** composing `voice=pragmatic-architect` + `tone=reverent`
  staples together "lead with tradeoffs, no softening" and "approach with reverence and weight"
  - an incoherent instruction - even though `reverent` is literally in pragmatic-architect's
  `avoid_with`. No warning is emitted.
- **The change (three layers, increasing ambition):**
  1. **Detect + warn** - cross-check each selection against the others' `avoid_with` (decide:
     is `avoid_with` symmetric?), flag conflicts, and affirm `pairs_well_with` matches.
  2. **Precedence** - apply the order voice -> tone -> style -> format (already the iteration
     order at `build-instruction.py:161`, just not used to resolve anything) so the
     higher-precedence axis leads and a contradiction is annotated, not silently doubled.
  3. **(Optional) suggest** - recommend a compatible substitute from `pairs_well_with`.
- **Touches:** `build-instruction.py` (surface two already-parsed fields + a conflict pass),
  `skills/writing-instruction-builder/SKILL.md` (document the behavior), likely a new ADR for
  composition semantics, and tests under `tests/`.
- **Open design decisions (worth a short brainstorm before coding):** warn vs hard-block;
  `avoid_with` symmetry; how literally to "resolve" prose blocks (realistically: order +
  annotate, not programmatic merge).
- **Effort:** medium. Bounded - the data and parser exist.

### S2 (P2) - MCP server
Expose composition to any MCP-compatible agent, reusing the proven `pm-skills-mcp` pattern
rather than starting fresh. Explicitly **after** S1 (conflict-aware composition) lands, so the
server exposes the guaranteed behavior, not the naive concatenation.
- **Effort:** medium-large; new machinery, so gate it behind a real consumer signal.

### S3 (P3) - Tooling hygiene
- **`remark-resolve-links`** - the 4th pm-skills site validator (rewrites `.md` links to
  Starlight slugs at build time), deferred during the Astro conformance work. Until it lands,
  author internal cross-page links as relative-slug URLs. Source:
  `docs/internal/release-plans/astro-starlight-conformance/` + `scripts/README.md`.
- **Reconcile the "three axes vs four directories" framing** - DONE 2026-07-29
  ([ADR 0018](adr/0018-four-axis-framing.md)). The model is named four-axis everywhere,
  matching the four directories, four schemas, and four composer parameters. Voice and Tone
  are documented as two closely related but separate axes, not halves of one. The concepts
  page moved to `/concepts/four-axis-model/` with a redirect from the old path.
  The schema annotations that carried "Axis 1 / Axis 2 / Axis 3" wording were briefly left
  open pending a governance question, and were corrected the same day under
  [ADR 0019](adr/0019-schema-freeze-and-change-policy.md), which defined annotation-only
  edits as a class A change. Nothing remains open on this item.
- **Published schema `$id`** - DONE 2026-07-30
  ([ADR 0020](adr/0020-versioned-schema-ids.md)). Every `$id` now resolves to
  `.../schemas/v1/`, a contract-versioned path served by the docs site and independent of the
  plugin version, so the freeze is an external guarantee rather than internal discipline. Also
  removed a duplicated base-URL literal in `validate.py` that would have silently disagreed
  with the schemas on any future move.
- **Schema URIs are not portable across a rename or transfer** (raised by
  [ADR 0020](adr/0020-versioned-schema-ids.md), not fixed there). Schema identity is tied to
  the `product-on-purpose` org and the `writing-style-catalog` Pages path, and GitHub does not
  redirect a Pages site after a transfer, so a move would 404 every `$id`. Strictly better than
  the previous raw.githubusercontent URLs, which carried the same coupling plus branch
  mutability, but not durable. The fix is a project-controlled custom domain for canonical
  schema IDs, which is an infrastructure decision with real cost. **A v1.0 claim of a permanent
  contract should wait for this.** Reduced to a yes/no in
  [`schema-custom-domain-brief.md`](schema-custom-domain-brief.md) (2026-09-23). **DECIDED
  2026-10-28: no custom domain.** The exposure stays open and accepted: copy says "versioned
  and pinnable", never "permanent", and a future rename or transfer would need its own class C
  migration. The unused `reviewed` entry-enum value is also kept, because removing it narrows
  the enum and would force a v2 schema contract under ADR 0020.
- **CLOSED 2026-10-28: the `marketer` voice is shipped** (`machine-verified`, rendered on all 12
  anchor topics). The eval's `marketing-hero` case now qualifies `marketer` on the voice axis,
  where it previously returned nothing. The original gap note follows.
- **No marketer-adjacent voice exists** (surfaced by P-4 enrichment, 2026-07-31). None of the
  15 stable voices fits landing-page or hero copy, so the recommender returns an honest empty
  voice axis for that whole register. This is a **catalog gap needing a new entry**, not a
  vocabulary gap: the fix is authoring a voice, and stuffing marketing words into a
  non-marketing voice would make the tool look confident rather than be right. The register sits
  squarely inside the stated PMs-and-builders beachhead, which makes it the most defensible
  candidate for the next new Voice entry.
- **`review_status` governance** - new entries must start at `draft`, not `stable`; the
  60-entry seed set is the reviewed `stable` baseline (already documented in `CLAUDE.md` /
  `AGENTS.md`). Keep enforcing this on new contributions.
- **The band harness's leak check rejected common English words** - FIXED 2026-11-30 in
  PR #202 (heading leak check and hyphenated compounds). `_HEADING_TOKEN_MIN` is 5 in
  `tools/distinguishability.py`, so every token of five or more letters in an entry id counts
  as distinctive. The ordinary word "first" therefore identified
  `first-principles-derivation`, and any neighbor render whose first heading contained it was
  refused as a leak. The case came from the axis-rebalance run, where the `definitional`
  render on `async-standups` opens `# What an async-first standup is`. The fix ignores a match
  that sits directly against a hyphen, because one id word inside a hyphenated compound is
  ordinary prose rather than an entry naming itself. The repro
  `python tools/distinguishability.py prepare --entry first-principles-derivation --neighbor
  definitional --topics async-standups` now builds a packet instead of raising.
  **Keep the reasoning, because it generalises.** When this was logged on 2026-11-29 the
  proposed cure was a stop list or a token rarity test, and raising the minimum to 6 looked
  like the lazy alternative. It is worse than lazy: a floor of 6 also drops `elder`, `coach`,
  `toast`, `email`, `notes` and `study` from the check, which are the words a self-naming
  title actually uses. That trades a visible refusal for a silent leak, and a blinding guard
  should fail loudly rather than quietly. The floor stays at 5 and the code says why.

### S4 (P2) - Entry recommender skill - SHIPPED 2026-07-03 (v0.6.0)
Given a described writing situation, recommends a voice+tone+style+format combination from the
stable catalog, composing the final prompt in the same step. Addressed a gap S1-S3 did not:
neither existing skill (`writing-instruction-builder`, `style-profile`) helps a user who does not
yet know which axis values fit their situation, a gap that grew real at 97 stable entries (52
Format alone) - it did not exist when the catalog had 15 formats. Deprioritized the MCP server
(S2) as the next skill-layer investment: S2 is explicitly "reach, not commitment" per `ROADMAP.md`
with no waiting consumer, while this addressed live browsing friction directly.
- **What shipped:** `skills/entry-recommender/` (scorer + `SKILL.md`), registered as a third
  skill component; `build-instruction.py` gained `--json` support on the compose path so the new
  skill can reuse its conflict-detection and composition logic rather than duplicating it; a
  usage guide with real example outputs at `guides/recommend-entries.md`.
- **Source:** [`docs/internal/entry-recommender-spec.md`](../entry-recommender-spec.md) (spec,
  `status: fulfilled`, 14 revisions across design review and post-build hardening),
  [`release-plans/entry-recommender-implementation-plan.md`](release-plans/entry-recommender-implementation-plan.md)
  (8-phase build plan, all phases done), [`release-plans/entry-recommender-release-plan.md`](release-plans/entry-recommender-release-plan.md).
- **Hardening note:** the spec's own Revisions log (9 through 14) is worth reading before touching
  this skill again - it documents two genuine security fixes (a shell-injection risk in the
  original situation-text handling, and a path-traversal bug in the candidate-fetch helper) found
  by adversarial review of the real implementation, not just the design.

---

## Expansion Program (Phase B: the comprehensive catalog, sequenced behind the gate)

> The scale phase. Do **not** start the breadth/depth tracks (E2, E3) until the gate and
> generation machinery (E1) exist and the near-term P1 foundation has landed; otherwise this
> reintroduces the exact "120 mixed-quality entries" risk the ROADMAP named. E1 is the unlock.

> **Foundation designed (2026-06-03).** The machinery below is specified in the v0.3.0
> release plan: ADR [`0010`](adr/0010-domain-and-family-organization.md) (the frozen taxonomy
> for E2), [`adherence-gate-spec.md`](release-plans/plan_v0.3.0/adherence-gate-spec.md) (E1),
> [`anchor-topics.md`](release-plans/plan_v0.3.0/anchor-topics.md) (the 12-topic substrate for
> E3), and S1 conflict-aware composition. v0.3.0 builds the machinery on the proven 60; E2/E3
> content scale follow in v0.4.0+. See [`release-plans/plan_v0.3.0/`](release-plans/plan_v0.3.0/release-plan.md).

### E1 (P1 for scale) - The quality gate + generation machinery
Comprehensiveness is rate-limited by tooling, not appetite. Build this first; everything else
in Phase B depends on it.
- **Automate the adherence test as a contributor gate.** Today it is a one-off audit
  (`_LOCAL/audit/2026-05-31_adherence-smoke-test.md`). Turn it into a repeatable harness: render
  a candidate entry against its nearest neighbors on a fixed topic, have a blind judge attribute
  them, and **reject any entry whose output is not measurably distinguishable**. This is the
  rule that lets breadth scale without diluting the proven signal. Reuse the sibling
  family's eval patterns rather than build fresh.
- **Generation pipeline.** Extend `tools/diff-pair-generator.py` into a fuller generator:
  scaffold an entry from the schema, render its samples across the topic set, and emit the
  cross-reference and diff-pair stubs. Hand-authoring 1,440 samples is not viable; generation
  plus the gate is.
- **Validation at scale.** Extend `tools/validate.py` so the per-entry pedagogical bar is
  *checked*, not just hoped for (presence of tells, anti-patterns, failure modes, cross-refs,
  before/after pair, and the minimum sample count).
- **Effort:** medium-large. This is the highest-leverage Phase B item because it gates the rest.

### E2 (P2) - Breadth: toward the full inventory
Grow the catalog toward the aspirational inventory, organized so it stays legible.
- **Concrete next milestone (already designed):** Phase 2 target of **30 entries per axis
  (120 total)**, each at the full pedagogical bar. Source spec:
  [`_working/phase-2-catalog-expansion_2026-05-15.md`](_working/phase-2-catalog-expansion_2026-05-15.md).
- **Stretch toward "comprehensive":** the aspirational inventory of roughly **180 formats and
  70 voices** (plus proportional tone/style growth), drawn from
  [`_working/catalog-inventory-aspirational_2026-05-16.md`](_working/catalog-inventory-aspirational_2026-05-16.md).
- **Prerequisite - codify the organizing taxonomy.** At 30+ entries per axis a flat list gets
  noisy (an RFC next to a eulogy next to a wedding toast). Promote the draft domain/family
  taxonomy (5 domains, 17 format families, 5 voice families) to ADR 0010 and absorb it into the
  schema *before* mass-adding entries, so entries are born categorized. Source:
  [`_working/domain-and-family-taxonomy_2026-05-15.md`](_working/domain-and-family-taxonomy_2026-05-15.md)
  and the draft `_working/0010-domain-and-family-organization.md`.
- **Order within E2:** taxonomy codified -> exemplar entries per new family (catch bar drift
  early) -> fill out each family behind the E1 gate.
- **Effort:** large; the bulk of the program. Size by family, not all at once.

### E3 (P3 until E1 lands) - Sample-depth: a dozen-plus of everything
Take per-entry worked samples from ~3 to **12 or more**.
- **Today:** roughly 195 worked examples across **3 anchor topics** (async-standups,
  morning-routine, service-database-choice), about 3 renders per entry.
- **Target:** 12+ samples per entry. Mechanically this means expanding the **anchor-topic set**
  (from 3 toward ~12, chosen for spread across the domains so every entry has a natural home
  topic) and/or multiple samples per topic, all produced by the E1 generator and cleared by the
  E1 gate. At 120 entries this is on the order of **1,440 samples** - a tooling output, not a
  writing project.
- **Topic selection matters:** pick anchor topics that are well-isolated (like
  service-database-choice) so the single-variable teaching stays sharp at volume.
- **Effort:** large, but mostly compute + review once E1 exists.

### E4 (P3) - Meta-layer for scale
What a 120-to-180-entry catalog needs to stay usable: navigation aids, visual taxonomy
diagrams (per the family standard), per-axis curation rationale, and richer governance/
contributor docs (so external contributions can clear the E1 gate). Source: the meta-layer
scope in the Phase 2 spec.

### Definition of done (the comprehensive catalog)
- Every axis is filled out to its taxonomy (target 30/axis near-term; toward the full inventory
  long-term), organized by domain/family.
- Every entry meets the full pedagogical bar (tells, anti-patterns, failure modes, dense
  cross-references, mini-glossary, before/after pair).
- Every entry carries **12 or more** worked samples spanning multiple anchor topics.
- Every entry has **passed the automated adherence gate** (measurably distinguishable output).
- Composition across the whole space is conflict-aware (S1), so the catalog is navigable, not
  just large.

### Suggested sequencing (milestones, not dates)
1. **Foundation (Phase A):** C1 + C2 (sharpen + service-database-choice diff-pairs), S1
   (conflict-aware composition). Locks the quality reference and makes composition a guarantee.
2. **Unlock (E1):** automated adherence gate + generation pipeline + bar-checking validation.
3. **Structure (E2 prerequisite):** codify the domain/family taxonomy (ADR 0010) + schema.
4. **Scale (E2 + E3):** grow to 30/axis behind the gate, each entry with 12+ generated samples;
   then extend toward the full inventory family by family.
5. **Polish (E4):** meta-layer and contributor on-ramp so the catalog scales beyond one author.

---

## Deliberately deferred (not a backlog - a "no for now" with reasons)

From `ROADMAP.md` "Deliberately deferred":
- **Composer single-page app** - the docs site already lets people browse and compose; a
  separate app duplicates it.
- **TypeScript / Python SDKs** - no consumer yet; the empty `packages/` stubs were removed
  (recoverable from git if a real need appears).
- **Community quality-scoring / authoring machinery** - provided by sibling projects in the
  same family; consume those rather than rebuild.

What stays unique to this project is the catalog itself: a proven, (soon) conflict-aware,
composable set of writing instructions no sibling or external tool provides.

---

## Source map

| Topic | Where |
|---|---|
| Distilled public roadmap | [`ROADMAP.md`](../../ROADMAP.md) |
| Adherence test (the 8/8, the two subtle pairs) | `_LOCAL/audit/2026-05-31_adherence-smoke-test.md` (local-only / gitignored) |
| Content growth options | `_LOCAL/audit/2026-05-31_content-growth-strategy.md` (local-only) |
| Aspirational inventory (~180 formats / 70 voices) | `docs/internal/_working/catalog-inventory-aspirational_2026-05-16.md` |
| Phase 2 expansion spec (120 entries, pedagogical bar) | `docs/internal/_working/phase-2-catalog-expansion_2026-05-15.md` |
| Domain/family taxonomy (5 domains, families) | `docs/internal/_working/domain-and-family-taxonomy_2026-05-15.md`; draft ADR `_working/0010-domain-and-family-organization.md` |
| Recommender scorer quality (designed, deferred 2026-07-17) | [`docs/internal/recommender-scorer-quality-proposal.md`](recommender-scorer-quality-proposal.md); measured against `tests/eval/` |
| Composition code | `skills/writing-instruction-builder/scripts/build-instruction.py` |
| Skill contract | `skills/writing-instruction-builder/SKILL.md` |
| Entry schema + relationship fields | `schemas/*.schema.json`; any `taxonomy/**/ENTRY.md` |
| Diff-pair model | `examples/diff-pairs/async-standups/*.md`; generator `tools/diff-pair-generator.py` |
| Site generation architecture | ADR 0011; `scripts/gen-site.mjs`; `scripts/README.md` |
| Repository map / conventions | `REPOSITORY.md`; ADR 0013 |
| v0.2.0 marketplace launch | `docs/internal/release-plans/plan_v0.2.0/` |
