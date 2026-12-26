# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Diff-pair pages flip the varied axis.** A diff-pair holds the topic constant and varies one
  axis, so the page now offers a Flip mode that swaps the two passages in place, in the same
  position, under a toggle labelled with the axis and the two entry ids - the one reading the
  static two-column layout cannot give. Side by side stays the default, arrow keys step through the
  pair while the toggle has focus, and both passages are still rendered at build time, so with no
  JavaScript the page is exactly the two columns it was before and no dead buttons appear. Each
  page also links the same contrast on the other anchor topics, which is how a reader varies the
  second variable; 35 of the 92 distinct pair identities exist on more than one topic.
- **`tools/distinguishability.py`, a band harness for one entry against its declared neighbor.**
  `prepare` builds blind, leak-checked judge packets from the renders already committed under
  `examples/vertical-slices/`, and `record` scores the returned verdicts into an inspectable run
  record. It generates nothing and calls no API: both passages come from the repository and the
  judge is a free cross-vendor in-session subagent, so a band costs one subagent call. It reports
  the four bands the 2026-05-31 smoke test produced (`dramatic`, `clear`, `subtle`, `identical`)
  and refuses to emit a packet whose passages name either entry, because a blind test that states
  its own answer measures nothing. `tools/gate_pilot.py` is unchanged: it stays the calibrated
  three-band instrument for admission against several neighbors at once.
- **The three generation harnesses now take an axis.** `tools/agentic/generate.js`,
  `promote.js`, and `dedup.js` each carry an `AXIS` setting covering `format`, `voice`,
  `tone`, and `style`, so the breadth loop that grew the Format axis from 15 to 72 runs
  unchanged on the other three. Each axis selects its own taxonomy directory, template
  entry, schema, and axis-specific frontmatter, and `promote.js` writes samples under the
  `<axis>-<id>.md` key `tools/promote.py` already reads. `generate.js` also resolves a
  cross-axis confusable neighbor, written as `{ id, axis }`, to the right directory. The
  Format path is byte-for-byte what it was, pinned by a new `tests/agentic-harness.test.mjs`
  against goldens captured from the pre-change harnesses.
- **A candidate slate for the three thin axes.**
  `docs/internal/release-plans/stream-c-axis-rebalance-slate.md` proposes the 44 entries that
  would take Voice, Tone, and Style from 16, 15, and 15 to the Phase 2 target of 30 each,
  each with its ADR 0010 placement, a rationale, and the existing entry it will be gated
  against. It also records 15 candidates rejected as too close to an existing entry to pass a
  distinguishability gate, and 9 rejected on the ADR 0010 scope boundary, so neither ruling
  has to be made twice.
- **Three exemplar entries open the Voice, Tone, and Style rebalance.** The `elder` voice, the
  `grateful` tone, and the `first-principles-derivation` style each ship at the full ADR 0009
  pedagogical bar and each renders on all twelve anchor topics, which adds 36 worked examples.
  The elder voice draws its standing from elapsed time rather than expertise, so it can decline
  to advise where a mentor cannot. The grateful tone names what one person did for another and
  what it made possible, where the celebratory tone marks an achievement. The
  first-principles-derivation style withholds its conclusion and refuses to support any step with
  a cited authority, where classical argument states its claim first and may cite one. All three
  start at `review_status: draft`, so they are invisible to the recommender and exempt from Gate 2.
  Per ADR 0021, `python tools/promote.py` moves a fully rendered draft to `machine-verified`, and
  only the maintainer moves an entry on to `stable`, after reading it. Their six confusable
  neighbours gained the reciprocal edge and a disambiguation paragraph.
- **Two docs pages for first-time readers.** "How It Compares" sets the catalog beside prompt
  libraries, house style guides, and tone presets, including where each of those is the better
  tool. "Questions and Objections" answers the skeptical questions directly, including that every
  worked example is LLM-written and what the blind tests do and do not show.
- **An entry-proposal issue form.** Anyone can suggest a missing voice, tone, style, or format
  without writing code. The form asks which axis it belongs on and which existing entry it is most
  easily confused with.

### Changed

- **Dependency bumps:** `@astrojs/starlight` 0.41.7 to 0.43.3, `@astrojs/mdx` 7.0.5 to 8.2.0,
  `astro` 7.3.5 to 7.5.2, `@astrojs/markdown-remark` 7.3.1 to 7.3.10, `astro-mermaid` 2.1.0
  to 2.2.2, and `sharp` 0.35.5 to 0.35.6, all in `/site`; the `softprops/action-gh-release`
  action 3.0.3 to 3.0.6 in the release workflows; and the `pytest` dev requirement to `>=9.2.0`. Starlight 0.42
  requires mdx 8, so the two moved together. The only visible change on the docs site is a
  "Menu" label on the mobile navigation button.
- **The docs site needs Node.js 22.23.4 or later to build.** `site/package.json` now declares
  the same floor as `astro` 7.4.4 through 7.4.12, replacing the stale `>=22.12.0`. CI already builds on
  Node.js 24, the version `.nvmrc` pins, so only local builds on an older Node.js are affected.
- **The README and the docs home lead with the positioning and the evidence.** Both now say the
  catalog holds 121 entries, 98 of them shipped as `machine-verified` and 23 still draft, and both
  summarise the three blind-test results with a link to their limits.
- **CONTRIBUTING.md explains the entry bar and the review ladder.** It now covers the ADR 0009
  fields every entry needs, the distinctness test against `confusable_with`, and who may set each
  `review_status`. The PR template checks the same things.
- **The schema change policy now says what class an additive property is on an open schema.**
  ADR 0019's class B promised that "the accepted set only grows", which is false of every new
  property on every schema here, because none of them restricts additional properties: a
  document squatting an undeclared key validates today and stops once the key is declared. Read
  strictly, that made the new-property limb of class B unreachable and contradicted ADR 0019's
  own worked example. An amendment dated 2026-11-30 decides it explicitly - declaring a key the
  schema never defined is class B, and only key-squatting documents are affected - with three
  stated boundaries and a test pinning the open-schema premise over all six frozen schemas.
  Changing the shape of a key the schema already declares is still class C.
- **ADR 0022 fixes the contract for a per-entry `distinguishability` measurement, without
  applying it.** The accepted ADR defines an optional frontmatter object recording one blind,
  dated measurement of an entry against one declared neighbor on one anchor topic: score, trial
  count, floor band, judge, generator and date. Tooling writes it from a run record and it is
  never hand-set. It gates no `review_status` tier, but an entry whose recorded floor is `subtle`
  must be read against that neighbor before it can be `stable`. Publishing hand-produced bands
  does not fire the factory's paid-automation trigger; only CI that recomputes scores through a
  vendor API would. No schema or entry changes yet: the sub-schema is added in a later class B
  change, when the first measurement is ready to record. A costed note on the paid half of the
  measurement layer ships alongside it.

### Fixed

- **The band harness's leak check exempted every three-letter entry id.** `_terms_for` dropped
  terms shorter than four characters to avoid false positives, which silently excused `adr`,
  `bio`, `faq`, `prd` and `rfc` from the check that refuses a blind packet naming its own answer.
  That was not theoretical: the `adr` render on `service-database-choice` opens
  `# ADR-0023: Use Postgres for the Notification Service`, and the entry's name ("Architecture
  Decision Record") does not appear in that heading, so neither the strip rule nor the leak check
  caught it. The floor is gone, because the two errors are not symmetric: a false positive refuses
  a packet and is visible, while a false negative produces a number that looks like evidence and
  is not.
- **The leak check matched only whole ids, so a title naming half of one got through.** The
  `daily-standup` render opens `# Standup - Ana, 2026-05-14`, which is neither `daily-standup`
  nor `daily standup`. A second check now scans a passage's first heading for the distinctive
  single words of either entry's id and name, five characters or longer. It looks at the title
  only: self-naming lives there, while `notes` and `letter` occur throughout ordinary prose and
  scanning for them everywhere would refuse most of the catalog for no gain.
  Together the two fixes make the check stricter, and honestly so: across the catalog, 92 of the
  121 entries have at least one anchor topic on which their declared pair can be judged blind,
  and 972 of the 1,452 (pair, topic) cells are usable. The 29 entries that have none are mostly
  ceremonial, contemplative and document formats, which name themselves in their own titles.
- **The heading leak check refused a title that named nothing.** A single id word inside a
  hyphenated compound is ordinary prose, not an entry naming itself, so the heading check now
  ignores a match that sits directly against a hyphen. The case that found it: the `definitional`
  render on `async-standups` opens `# What an async-first standup is`, where `first` is a token of
  `first-principles-derivation`, which made that whole topic unmeasurable for the new style entry.
  Across declared pairs the exemption recovers two cells and loses none, both on
  `blog-post-long-form` against `customer-story`, whose render is titled "Zero Customer-Facing
  Incidents" - a weaker false positive than `async-first`, and still a compound rather than a
  format naming itself. Both shapes that have actually leaked still fail: `# Standup - Ana,
  2026-05-14` writes its dash with spaces, and `# ADR-0023` is caught by the whole-id check, which
  is separate and stays strict. The five-character token floor is unchanged on purpose - raising it
  to six would also drop `elder`, `coach`, `toast`, `email`, `notes` and `study`, which are the
  words a self-naming title uses, trading a visible refusal for a silent leak.
- **CONTRIBUTING.md showed frontmatter the schema rejects.** Its example used `version`,
  `created`, `author`, and plural axis values, and omitted `tells`, `anti_patterns`, and
  `failure_modes`. It now matches `schemas/entry.universal.schema.json`.
- **The README catalog table said 15 Voice and 52 Format entries.** Each row now gives the total
  with its shipped and draft split: 17 Voice (16 shipped), 16 Tone (15), 16 Style (15), and
  72 Format (52).
- **The Add an Entry guide said promotion goes from `draft` to `stable`.** Tooling promotes a
  draft to `machine-verified`; only the maintainer moves an entry to `stable`.

- **The README version is now checked.** The badge said 0.12.0 through three releases, and 0.15.1
  corrected it. `scripts/validate-plugin-manifest.mjs` now fails when the badge, the
  "Early and experimental" callout, or the Project status line differs from the version in
  `library.json`, so the required `validate` CI job catches the next miss.

## [0.15.1] - 2026-12-25

A patch release that removes the plugin's quality tier. `agent-skills-toolkit`, the tool that
checks the plugin's structure, is retiring its Bronze, Silver, and Gold tiers. This release was cut
from 0.15.0. Its only other change is the README version badge, which still said 0.12.0.

### Removed

- **The quality tier.** `library.json` no longer declares a `tier` for the plugin or for any skill,
  because `agent-skills-toolkit` is retiring its tiers. The plugin now passes the toolkit's 13 core
  rules, and the new `askit.config.json` keeps U4 (a skill's name equals its folder name) as a
  blocking rule. `scripts/validate-plugin-manifest.mjs` no longer requires a tier, and it fails if a
  `tier` field comes back. The Standard edition pin moves from 0.17 to 0.18. The skills behave
  the same.

## [0.15.0] - 2026-10-28

The marketer release. The catalog gains its first voice for writing that sells: landing pages,
launch copy, and outreach to a reader deciding whether to buy or try something. The adherence
evidence page now leads with all three of its results, including the size of the negative
control.

### Added

- **The `marketer` voice ships.** It moves from `draft` to `machine-verified`, rendered on all
  twelve anchor topics, so the catalog now has 98 shipped entries (16 Voice) and 1176
  vertical-slice worked examples. It fills the one register no voice covered: landing pages,
  launch copy, and other writing for a reader deciding whether to buy or try something.
  Before promotion its wording was tightened. The `columnist` confusable note on both entries
  no longer says both voices use a first-person claim, the body gained the paragraph on
  brevity that its description already carried, and the one-liner was trimmed.

### Changed

- **Recommender eval baselines re-recorded for four cases.** `marketing-hero`, `conflict-bait`,
  and `noisy-rambling` now qualify `marketer`. `headline-feature-cut` gains `executive` and
  `proposal` and loses `operator`, because the scorer's corpus-wide IDF weights shift whenever
  an entry is added. Round-trip stays 10 of 10.
- **The adherence evidence page opens with an at-a-glance summary.** "Does it actually work?"
  now leads with all three results side by side: 8 of 8 blind attributions, 18 of 18 under a
  different vendor's judge, and 3 of 3 deliberate caricatures rejected. The negative-control
  section now states its sample size, which it previously omitted.
- **Dependency bumps:** `astro` 7.2.2 to 7.3.3 and then 7.3.5, `@astrojs/markdown-remark`
  7.2.2 to 7.3.1, and `sharp` 0.35.4 to 0.35.5, all in `/site`; the pinned
  `softprops/action-gh-release` action 3.0.2 to 3.0.3 in the release workflows; and the
  `pre-commit` dev requirement to `>=4.7.0`. Recorded individually because they ride in the
  next tag.
- **Standard edition 0.11 to 0.17:** `library.json` now pins edition 0.17 of the Advanced
  Skill Library Standard, the edition every plugin in the product-on-purpose marketplace is
  moving to. Graded with `agent-skills-toolkit` 1.21.0, the catalog stays Universal (Bronze)
  with 0 errors. The three remaining warnings are `U5` (description score) advice on the
  three skill descriptions, not blockers.

## [0.14.0] - 2026-09-23

The honest-status release. Every shipped entry now carries a review status that says what has
actually happened to it: `machine-verified` means it passes every automated check and has not
yet been read line by line by the maintainer. What ships does not change; what the catalog
claims about it does.

### Added

- **A `machine-verified` review status** ([ADR 0021](docs/internal/adr/0021-honest-middle-review-status.md)).
  It means an entry passes every enforced automated check (schema, cross-references, taxonomy
  membership, the pedagogical bar, and worked examples on all twelve anchor topics) and has not
  yet been read line by line by the maintainer. Entry pages at this status carry a notice saying
  exactly that. Schema change class B: the `review_status` enum in
  `entry.universal.schema.json` only grows, so every document valid before is still valid, and
  the published `v1` schema contract does not move.
- **A maintainer rung in `tools/promote.py`.** By default it still promotes a fully rendered
  draft, now to `machine-verified`. `--reviewed <id>` moves an entry the maintainer has read from
  `machine-verified` to `stable`; it takes named entries only and refuses `--all-ready`, because a
  bulk flip would claim a reading that did not happen.
- **Recommendation rows carry `review_status`,** so the entry-recommender skill can say whether
  a pick has been maintainer-read. `entry-recommender` goes to 0.3.0 for the added field and the
  widened admitted set.

### Changed

- **The 97 shipped entries move from `stable` to `machine-verified`.** The repository's rule is
  that `stable` means the maintainer read the entry, and that reading had not happened, so the
  label overstated. Nothing about what ships changes: the same 97 entries are admitted, the
  recommender scores them identically, and each one still has to render on all twelve anchor
  topics. Each moves back to `stable` as it is read.
- **`stable` now means maintainer-reviewed in the schema too.** The enum's description said
  "in active use", which disagreed with the governance rule.
- **"97 curated entries" becomes "97 entries"** in the README, the plugin manifests, and the site
  landing page, since "curated" implied a reading still in progress.

- **Dependency bumps:** `astro` 7.1.6 to 7.2.2, `@astrojs/starlight` 0.41.6 to 0.41.7, and the
  `pre-commit` dev requirement to >=4.6.2. Recorded individually because they ride in the tag,
  so a reader diffing releases sees `site/package.json` and the pre-commit pin move.

## [0.13.0] - 2026-08-07

The accuracy release. Diff-pair coverage closes across all twelve anchor topics, and every
count this project publishes about itself is re-grounded in the files it describes rather
than in another document that was describing them.

### Added

- **Diff-pairs on the seven anchor topics that had none.** Coverage goes from 5 of 12 topics to
  all 12; 158 pairs total, every one carrying authored commentary. Three or four per topic,
  chosen to suit that topic's material rather than for uniform coverage, since the marginal
  teaching value of a first pair on an uncovered topic is far higher than that of the 61st pair
  on `async-standups`.

  Two of them are worth calling out because the render pair itself makes the point. On
  onboarding, the encouraging and instructional renders are not addressed to the same person:
  given one prompt, encouragement reached for the new hire who needs heart and instruction
  reached for the manager who needs a sequence. Neither addressee was specified in the topic, so
  the tone selected its own reader. On the retirement send-off, the chronological narrative
  opens in 1998 because that is when things started and the case study opens in 2011 because
  that is when things went wrong, which is the clearest demonstration in the catalog that
  chronology chooses the first moment while a case study chooses the load-bearing one.

### Changed

- Backlog status corrected. C1 and C2 were still listed as open P1 items after both had shipped,
  C1 back in June. Both are now marked done with their closing evidence, and the genuinely
  remaining gap was written up as C4 and then closed in the same pass.

- **Every published counter re-grounded in the actual file count.** README and both manifests
  advertised 130 diff-pairs against a tree holding 158, and the manifests advertised 1164 worked
  examples against 1193 (1164 vertical-slice plus 29 horizontal-slice). That second number had
  regressed silently in v0.6.0: the manifest description was rewritten to introduce the
  entry-recommender skill and the count was copied across from README, which by its own
  convention counts vertical slices only. The draft accounting now names what the 21st draft
  actually is, the `marketer` voice, rather than implying a 21st format.

- **`docs/internal/backlog.md` re-verified against the repo.** The status snapshot still
  described a 117-entry catalog with 134 diff-pairs on 4 of 12 topics, an `$id` that tracks
  `main`, 223 tests, and 19 ADRs. The GATE 3 row still said the gate was waiting on a paid
  second generator tier, a reading retracted on 2026-07-30 once it was clear it came from
  conflating the marketing plan's GATE 1-6 with the adherence gate's own Gate 1/2/3 measurement
  properties. The GATE 1 row now carries the number that matters: 0 of 97 ledger rows decided.
  The marketplace row no longer repeats a version at all, because the copy in this table had
  drifted five releases behind the registry it was describing.

- **The counter-update instruction in the runbook and the generation spec no longer hardcodes a
  diff-pair count.** It told a future agent to find the line reading "130 diff-pairs" in a file
  where that string had already changed. It now describes the shape of the line instead.

- `@astrojs/starlight` 0.41.5 to 0.41.6. Documentation site build only; no catalog, schema, or
  skill surface is affected.

### Fixed

- **README header markup.** The `align="center"` attributes on the title, tagline, badge rows,
  and nav were removed and a rule added below the experimental warning.

## [0.12.0] - 2026-07-31

### Security

- **Three CodeQL findings closed; zero alerts now open on `main`.**

  A `js/xss-through-dom` in a UI mockup read a chip label with `textContent` and interpolated
  it into `innerHTML`, which reinterprets page text as markup. The labels there are hardcoded
  so it was not exploitable, but the pattern is the bug. It predates this work by two months;
  adding a new `.mjs` file appears to have widened the JavaScript analysis enough to surface
  it.

  Two `js/incomplete-sanitization` findings were genuinely introduced here, both in the new
  reference generator. The schema page puts each field's description into a Markdown table
  cell and the first version escaped pipes but not backslashes, so a description ending in a
  backslash before a pipe still broke out of its cell: the backslash escaped the escape. Order
  is the whole fix, backslashes first. The second was in the test written to prove that,
  which defined a deliberately incomplete escape to demonstrate the failure. Static analysis
  cannot tell a sanitiser that exists to be shown failing from a real one, and a standing
  alert on test code masks the next genuine finding, so the old output is now asserted as a
  literal instead.

### Added

- **A `marketer` voice entry**, at `review_status: draft`. This closes a catalog gap the P-4
  work surfaced: none of the fifteen stable voices was marketer-adjacent, so the recommender
  returned an honest but empty voice axis for every landing-page, hero-copy, or launch
  situation, a register squarely inside the stated audience. Being a draft it is invisible to
  the recommender until reviewed and promoted, and exempt from the twelve-anchor-topic sample
  requirement until then. Scored directly against the marketing eval situation it would
  qualify at 26.52 on three distinct matches, so what is outstanding is the review, not the
  fit.

  Its family is `principal`, chosen against ADR 0010's grounding rather than by resemblance:
  the families name a communicative action, and this voice speaks on behalf of a product to a
  market. The distinguishing claim is stated inside the entry so it can be argued with, which
  is that the voice is specific and falsifiable or it is nothing. Its first failure mode is
  enthusiasm outrunning the evidence until no sentence is checkable.

- **A generated schema reference and scripts reference** (audit finding F-6, "the expert trail
  dead-ends"). To learn every frontmatter field, a reader was previously sent to raw JSON Schema
  files, and the two skill scripts' operational flags, including the security-critical
  `--ephemeral-input-file`, lived only in argparse strings inside a thousand-line script.

  Both pages are generated rather than written, for the same reason the catalog pages are: a
  hand-maintained field list is wrong the first time a schema changes. The schema page reads
  `schemas/*.schema.json` and reports each schema's published URL and freeze status; the scripts
  page shells out to each script's own `--help`, so it cannot describe a flag the script does not
  have. `--check` fails if the committed pages have gone stale.

- **Error-keyed troubleshooting** in the install and add-entry guides (F-5). Both previously
  documented only the happy path, or described failure categories in prose while the reader was
  staring at an actual error string. The new sections are keyed to the exact text the code
  prints, covering the dependency abort, `python` versus `py -3` on Windows, a slash command that
  does not appear, the schema and cross-reference failures, the Gate 2 sample-count error that
  catches people who set `stable` before rendering, and the case where an entry validates
  cleanly but the recommender still never surfaces it.

  A test asserts every quoted string still exists in the code that prints it, because
  troubleshooting keyed to a string the code does not emit is worse than none: the reader
  searches, finds nothing, and concludes the docs do not cover their problem. Writing the first
  draft produced exactly that failure, quoting a dash-check message from memory that the script
  does not print.

## [0.11.0] - 2026-07-31

### Added

- **`recommend.py --verbose`**, a per-candidate score trace on stderr (audit finding D-7). The
  JSON payload already reported which tokens matched; what it could not show was what those
  matches were worth, or which of the two independent gates rejected a candidate. The trace
  prints every situation token's IDF weight, each candidate's per-field matches with their
  weighted contribution, and for a rejected candidate the failing comparison by name.

  The distinction earns its keep immediately. A candidate can match a distinctive word, score
  well over the relevance threshold, and still be rejected for having only one distinct match,
  which from the JSON alone reads as an inexplicable miss. That is not hypothetical: it is
  exactly what happened while closing the P-4 vocabulary gaps, where `friendly-mentor` matched
  "child" for 10.43 against a 3.0 threshold and did not qualify.

  stdout stays clean JSON, since the skill parses it; three tests guard that specifically and
  fail if the trace is ever routed to the wrong stream.

### Changed

- **Nine entries gained register vocabulary they were missing** (P-4). The recommender was
  returning an empty axis on whole registers not because the catalog lacked the right entries
  but because those entries never said the words a user types. Across the three affected eval
  cases, qualifying entries went from 1 to 12. Every entry enriched already applied to its
  situation; only the vocabulary was absent.

  Two axes were deliberately left empty rather than filled. No stable voice is
  marketer-adjacent, which is a catalog gap needing a new entry rather than more words, and no
  tone is genuinely about pitching to a novice. Filling either would have made the tool look
  confident rather than be right.

  Recorded in `docs/internal/recommender-scorer-quality-proposal.md`: enrichment has to use the
  inflection a user types, because the scorer has no stemmer by design, and it has to use words
  that discriminate rather than words that co-occur. Putting the bare word "announcement" into
  two entries bought two false positives on a cheerful product-launch situation.

## [0.10.0] - 2026-07-31

The teaching-surface release. Everything here is catalog quality rather than new
machinery, and two long-standing gaps are closed completely.

### Added

- **Authored commentary on every diff-pair.** All 134 now name a specific tell the reader can
  verify in the two renders directly below; none carry the generator's generic prompt, which
  asked "where does the framing change?" and answered nothing. That prompt left a diff-pair as a
  side-by-side dump, which is a poor return on the catalog's sharpest teaching device.

  Parity claims are deliberately narrow throughout. Renders were generated independently per
  entry, so no pair is a controlled single-variable experiment, and each write-up says so where
  its two sides diverge on substance rather than implying the axis caused it.

  The most useful thing this surfaced was only visible because the topic was held constant:
  handed the same prompt, `adr` and `prd` did not write about the same object. The ADR decides
  whether a team adopts async standups; the PRD specifies a bot somebody would build and ship.
  That is not a defect in either render. A PRD has no way to represent a decision that produces
  no software, which demonstrates what a format constrains better than any amount of prose about
  tone.

- **A published evidence page**, `concepts/adherence-evidence/`. The 8/8 blind adherence result
  had lived in a gitignored local audit file since 2026-05-31, which made the project's
  "proven, not asserted" claim rest on a document nobody outside the repository could read. It
  now records both experiments, the same-vendor 8/8 and the cross-vendor 18/18, and leads its
  credibility on the negative control, because a measurement that can only come back positive is
  a demonstration rather than an experiment. The limits are stated in the open: attribution was
  description-assisted, forced choice is easier than open identification, generation was
  single-tier, n is small, and no human rated anything.

- **`tools/review_packet.py`**, which prepares the per-entry packets for the catalog review. It
  pre-answers everything `validate.py` already enforces and asks only what needs judgment, so
  the scarce resource is spent on distinguishability rather than on re-checking schema
  conformance.

### Changed

- **`confusable_with` is now symmetric across the whole catalog**, 101 one-way links closed.
  Confusability is mutual, so a one-way declaration left a reader arriving from the other side
  with no warning. Each back-reference is an authored "Often confused with" block written from
  the gaining entry's own side, because which entry is explaining changes what the sentence can
  lead with.

### Fixed

- Two entries declared a `confusable_with` id with nothing written about it, `decision-log`
  listing `executive-summary` and `technical-reference` listing `readme`. Both links were
  mutual, so only the prose was missing, which is why the symmetry analysis could never have
  found them. A test asserting the glossary's own rule caught both.

## [0.9.0] - 2026-07-30

Makes the schema freeze real for anyone outside this repository.

### Changed

- **Schemas are served from a contract-versioned URL** ([ADR 0020]):
  `https://product-on-purpose.github.io/writing-style-catalog/schemas/v1/<name>.schema.json`.
  Previously every `$id` resolved to `raw.githubusercontent.com/.../main/`, so the "frozen"
  contract tracked the tip of a branch and there was nothing to pin. v0.8.0 froze the schema
  and said so in writing; this is what makes the promise deliverable.

  The version in that path is the **schema contract version**, not the plugin version. Tying
  them would make every catalog release rewrite every `$id`, which is a breaking change under
  the policy shipped last release, so routine releases would become breaking ones. It bumps
  only when the contract breaks, and `v1` will keep being served alongside a future `v2`.

  This also fixes a subtler bug. The four per-axis schemas compose the shared one with a
  relative `$ref`, which resolves against the containing document's base URI. With every `$id`
  on `main`, fetching `voice.schema.json` from a tag would still pull `entry.universal` from
  `main`: the axis schema pinned, its parent not. A version-scoped base makes that
  structurally impossible rather than a thing to remember.

  Done now specifically because it is class C under the freeze policy: pre-1.0 that costs a
  minor bump, post-1.0 a real major plus every pinned consumer. This was the last cheap moment.

- `tools/validate.py` builds its schema registry from each file's own `$id` instead of
  rebuilding the URI from a hardcoded base. That base was a second copy of the URL, in a
  different file from the one declaring it; any move would have left the registry mapping
  documents under URIs that no longer matched their identity, and `$ref` resolution would have
  failed with nothing pointing at the cause.

## [0.8.0] - 2026-07-29

The v1.0 readiness release. Three of the six launch-readiness gates closed: the schema is
frozen, the axis model is named consistently, and the last anchor topic without teaching
material has it.

### Added

- **Diff-pairs for `service-database-choice`.** The topic had zero despite being the
  best-isolated anchor topic and having all 97 axis renders on hand. Four now, one per axis:
  `pragmatic-architect` vs `senior-consultant`, `narrative-case-study` vs
  `chronological-narrative`, `adr` vs `whitepaper`, and `candid` vs `diplomatic`. The first
  two are the pairs a blind adherence test rated only "subtle", so writing them up also
  sharpens the catalog's weakest confusable seams.

  These are the first diff-pairs with authored "What to notice" commentary. The other 130
  carry a generic prompt that asks "where does the framing change?" and answers nothing.
  Parity claims are deliberately narrow, because renders were generated independently per
  entry and no pair is a controlled single-variable experiment. The style pair says outright
  that its two sides reach opposite verdicts. The tone pair turned up the better finding:
  `candid` and `diplomatic` assemble the same four-part plan, but candid decides it ("you
  will have the decision by Friday") and diplomatic only proposes it ("regardless of where we
  land"). The register carried a commitment change nobody asked for.

- **A change policy for `schemas/`**, replacing a rule that could not be followed. The old
  rule required a version bump, an ADR, and updates to every referencing file for any schema
  edit, which meant fixing a typo in a `description` string cost an ADR and a migration of all
  117 entries. Three classes now: annotation (allowlist only, normal PR), additive-optional
  (minor bump), and breaking-or-unclear (ADR, major bump, full migration). The default is the
  expensive one.

- **Dependency provenance is enforced at PR time.** `npm audit signatures` runs wherever
  `npm ci` does, so an unsigned or unattested package cannot reach `main`. Currently 468 of
  468 packages verify, 99 with SLSA attestations. The lockfile's SRI digests prove the bytes
  match what was committed; they say nothing about who published them, and the repo had no
  reproducible way to answer that.

- `tests/eval/`: a regression corpus for the recommender's scorer, plus a runner. Ten
  situations covering the phenomena a 2026-07-10 quality probe found (negation blindness,
  the distinct-match gate rejecting a maximally topical single word, vocabulary gaps in
  whole registers, noise dilution, and stopword candidates), each recording which one it
  exists to catch. The scorer had no way to tell a fix from a regression; now any change
  to it can be measured against a fixed baseline instead of argued about. Deliberately
  not in CI, because deciding whether a shifted result is better or worse is a judgment
  call, not a gate: it runs from the release runbook. The probe's original situation text
  was lost, so the corpus reconstructs each one to tokenize identically to the recorded
  tokens, which the runner asserts on every run; all ten reproduce the probe's qualifying
  sets exactly.

### Changed

- **The model is named four-axis, not three-axis** ([ADR 0018]). Every mechanical surface
  already said four (four directories, four per-axis schemas, four `axis` enum values, four
  composer parameters), and so did the marketplace listing and QUICKSTART. Only the design
  docs said three, grouping Voice with Tone, so a reader arriving from the marketplace was
  told four and a reader who clicked through to understand the design was told three.

  Both founding ADRs predicted this in their own Negative consequences and proposed the same
  mitigation: a parenthetical in every document mentioning the model. That required perpetual
  discipline and failed. A 16-test guard now replaces it. Voice and Tone are documented as two
  closely related but separate axes, with the rule stated plainly: voice is what does not
  change, tone is what changes per piece.

  The concepts page moved to `/concepts/four-axis-model/`; the old URL redirects, so external
  links still resolve.

- **The entry schema is frozen** ([ADR 0019]). Six of seven schemas, `diff-pair` excepted
  because its generator is still evolving. Worth being precise about what this buys: it is an
  internal engineering discipline, not yet an external guarantee. Every schema `$id` still
  resolves to `main` and the per-axis schemas reference the shared one relatively, so there is
  no versioned artifact to pin. Versioned schema IDs are a prerequisite before any claim of a
  stable published contract.

- **Regenerating a diff-pair no longer destroys authored commentary.** The generator rebuilt
  the whole file every run, so a single re-run would have reverted hand-written teaching text
  to boilerplate. Regeneration is now byte-identical on a pair somebody has written up;
  `--reset-notice` discards deliberately.

- Site dependencies: astro 7.1.0 to 7.1.6, `@astrojs/starlight` 0.41.3 to 0.41.5,
  `@astrojs/markdown-remark` 7.2.1 to exactly 7.2.2. That last one is pinned exactly rather
  than by caret because astro declares a peerOptional on one exact version, so a caret range
  lets a lockfile regeneration resolve a version that no longer satisfies the peer.
  `actions/setup-python` 6 to 7, `pre-commit` floor to 4.6.1.

- Site framework: astro 6.4.8 -> 7.1.0, `@astrojs/starlight` 0.39.2 -> 0.41.3,
  `@astrojs/mdx` 5.0.6 -> 7.0.3, plus `@astrojs/markdown-remark` as a new direct
  dependency. Astro 7 replaced its default markdown processor, so `markdown.remarkPlugins`
  is gone and remark now goes through `markdown.processor: unified({...})`. That matters
  here because remark-gfm is load-bearing: without it, GFM tables in `.mdx` pages render
  as literal text. Verified they did not: 42 pages carry real tables before and after,
  with no pipe-table leakage. Also unblocks two dependency updates that could not resolve
  against astro 6.

### Fixed

- **The deploy workflow granted deployment-capable credentials to the build job.**
  `build-site.yml` set `pages: write` and `id-token: write` at the workflow level, so the job
  running `npm ci` and `astro build`, which executes several hundred transitive dependencies,
  inherited them. Now scoped to the deploy job. Pre-existing, inherited from the GitHub Pages
  starter workflow, which grants them workflow-wide.

### Security

- **No action needed on GHSA-hpcx-pg6g-x697.** `npm audit` reported 1 critical against the
  pinned `astro@7.1.0`, "Malicious code in astro", citing `piccolore`, `obug`, and
  `@astrojs/markdown-satteri` as typosquatted dependencies. It is a false positive. Every
  astro 7.x release from 7.0.0 through 7.1.6 declares that same dependency set, published by
  the real maintainers, and the packages belong to Astro core and known ecosystem authors,
  predating astro 7 by months. They are Astro 7's deliberate replacements for `picocolors`,
  `debug`, and `@astrojs/markdown-remark`, which this changelog documented last release as
  "Astro 7 replaced its default markdown processor". No install scripts, network callouts, or
  exfiltration primitives were found in any of them.

  Recording it because the advisory is still live and unwithdrawn, so anyone auditing this
  repo will meet it. The cheap disproof: check whether the known-good latest version declares
  the same dependencies. Note this is the mirror of last release's lesson, where an advisory
  went unfixed for a month because nobody rechecked whether its blocker was still true. Both
  are the same failure, inheriting a security claim without testing its premise.

  Moving to 7.1.6 clears the audit regardless, since the advisory pins `= 7.1.0` exactly.

- The site is on astro 7, which clears the last open advisory: `npm audit` in `site/`
  goes from 4 low to **0**. All four were the same esbuild dev-server advisory counted
  once per hop up the chain (esbuild -> astro -> mdx -> starlight); esbuild moves 0.27.7
  to 0.28.1, past it.

  Worth recording why this sat unfixed: v0.7.0's notes said the fix path was "the
  astro@7 beta, a breaking upgrade deliberately not taken". Astro 7.0.0 stable had
  actually been published on 2026-06-22, three weeks before that was written. The
  upgrade was declined on a belief that was already false, and the advisory outlived
  its own blocker by a month. Declining a beta is sound; the failure was not
  re-checking whether it was still a beta.

## [0.7.0] - 2026-07-16

The audit release. A six-dimension repository audit (2026-07-10) produced 45 findings; 41
are closed here, including every confirmed high-severity one.

The headline is the `entry-recommender` payload. It returned full field text for every
qualifying candidate on every call, which on a real situation meant 106,847 bytes, roughly
27,000 tokens, in a single response - past the tool-response cap the skill has to fit
inside. Its own documented headline example was unusable as written. Full text now loads
only for candidates that clear the relevance bar, and a situation where nothing qualifies
no longer pays full price for near-misses nobody asked about.

Around that: the three skills' documented commands now work in marketplace and ZIP
installs rather than only in a repo checkout; where a profile may be written is enforced
by code instead of by instructions an LLM was asked to follow; the test suites that
existed but never ran now run in CI, and the suite grew from 111 to 178 tests; the dual
license ADR 0003 ratified is finally declared to machines; and the code of conduct names
a reporting channel instead of asking people to contact "the project maintainers" and
then telling them nothing.

No catalog entries were added, removed, or re-scored. Two format entries had broken
canonical-template code fences repaired.

### Fixed

- All three `SKILL.md` files now anchor their script commands to `${CLAUDE_SKILL_DIR}`
  instead of CWD-relative paths, so the documented commands work in marketplace and ZIP
  installs (where the plugin does not live in the user's project directory), not only in
  a repo checkout. The scripts themselves were already install-location independent; the
  invocation paths were not.
- `tests/gen-site.test.mjs` asserted the v0.1.0 page count (92) as an exact value and
  failed against the current catalog; it now asserts the floor, and the test runs in CI.
- `entry-recommender/SKILL.md` Usage no longer suggests passing situation text "as
  `--situation`", which contradicted the temp-file mechanism Step 1 mandates for exactly
  that text; Step 1 now also names `--stdin` as an avoided path.
- Documentation drift: AGENTS.md and CONTRIBUTING.md no longer describe a per-entry
  `examples/` subdirectory (worked examples live under the top-level `examples/` tree);
  README.md and AGENTS.md no longer mislabel `docs/` as the Astro site (the site lives in
  `site/`); the add-entry guide and contribution-process page no longer reference the
  retired `docs/reference/index.md` output; the "seven checks" validator claim is gone
  from CLAUDE.md, REPOSITORY.md, and the add-entry guide; the compose guide's nonexistent
  `--list <axis>` filter is corrected to the real bare `--list`; the builder READMEs no
  longer describe an unshipped `resources/taxonomy.json` index; REPOSITORY.md lists all
  three skills and drops the removed `packages/` and `recipes/` stub rows.

### Changed

- `writing-instruction-builder` skill version 0.2.0 -> 0.3.0, recording the `--json`
  compose mode and the `load_entry` path-containment hardening that shipped with plugin
  v0.6.0 while the component version stayed still.
- `entry-recommender` skill version 0.1.0 -> 0.2.0: the payload it returns is now tiered.
  Every invocation previously emitted full `when_to_use`/`tells`/`when_not_to_use` text
  for every qualifying candidate, which on a real situation meant 106,847 bytes (roughly
  27,000 tokens) in a single response, past the documented tool-response cap. Full text
  now loads only for candidates that clear the relevance threshold, capped at
  `short_list_size`; every other row is lean and carries a `"fields": "fetch"` marker.
  The same situation now costs 32,370 bytes, and a situation where nothing qualifies
  costs 8,667 rather than 36,302 - it was previously paying full price for near-misses
  nobody asked about. Nothing is hidden: every above-threshold candidate is still present
  and eligible, which the tests now enforce. The read-before-pick rule is stronger than
  before rather than weaker, because a lean row physically lacks the fields a
  justification has to quote. `--response-format detailed` restores the old behavior.
- `writing-instruction-builder/SKILL.md` now carries a safety note for `topic`/`audience`:
  shell-quote them, and never pass externally-sourced text through the bare flags.
- Composer "Entry not found" errors now teach recovery: they name `--list` and detect
  a valid id passed on the wrong axis flag ("'candid' exists as a tone, not a voice").
- `list_entries()` raises a clear install-diagnosis error when a taxonomy axis
  directory is missing entirely, instead of silently reporting an empty axis.
- `recommend.py` guards its importlib interface to the composer: a missing symbol now
  fails at startup with a version-sync message instead of a mid-run AttributeError.
- The `readme` and `technical-reference` format entries wrap a canonical template in a
  code fence, but the templates themselves contain code fences, so the outer block closed
  early and the template rendered on the site as several fragments with prose escaping
  between them. The outer fences are now four-backtick.
- The four `tools/agentic/` scripts hardcoded the maintainer's absolute checkout path as
  ROOT and injected it into agent prompts, naming a directory that exists on one machine.
  ROOT is now derived from the script's own location.
- markdownlint-cli2 pinned to 0.23.0 in CI (was an unpinned latest install), and the
  markdown gate now blocks instead of advising. It had no configuration at all, so it
  ran stock defaults and reported 25,261 errors across 1,552 files, 78 percent of them
  the default 80-column line limit that this repository's prose violates by design.
  `.markdownlint-cli2.jsonc` now records which rules this project actually holds itself
  to, and why, in the file itself. Baseline is 156 files and 0 errors.
- The `license` field in `library.json`, `.claude-plugin/plugin.json`, and
  `site/package.json` is now the SPDX expression `Apache-2.0 AND CC-BY-4.0`. It declared
  `Apache-2.0` alone, which understated the dual license ADR 0003 ratified and left the
  content license invisible to any tool reading the manifest.
- `style-profile` skill version 0.1.0 -> 0.2.0: where a profile may be written is now
  enforced by code rather than by instructions. The task-key format check and the
  path-containment check were prose in SKILL.md asking the model to verify them itself,
  and they were bypassable: a task key of `../../.gitconfig` resolved outside the
  profiles directory, and `/etc/passwd` resolved outside the project entirely, both
  confirmed against the shipped code. `scripts/validate-profile-path.py` now decides,
  and SKILL.md calls it before any write. Two independent layers: a strict key format
  (blocking separators, dots, null bytes, drive letters, UNC prefixes, homoglyphs, and
  case) and a containment check on the resolved path, so neutering either one still
  leaves the other standing.
- All three skills now split their frontmatter into `description` (what the skill does)
  and `when_to_use` (when to reach for it). The platform appends the two and reads both
  when selecting a skill, so trigger phrasing belonged in the second field and had been
  sitting in the first. Each skill's `when_to_use` now also points at its two siblings
  for the cases that are not its own, so the three stop relying on inference to be told
  apart: the builder composes from ids you already know, the recommender finds them when
  you only have a situation, and style-profile is for a durable default rather than a
  one-situation answer. Combined text stays well inside the 1,536-character listing cap
  (422, 642, and 769 characters).
- CODE_OF_CONDUCT.md names a reporting channel. It asked people to report to "the
  project maintainers" and then gave no address, form, or link, which left a reporter
  with nowhere to go. It now routes to GitHub's abuse reporting, warns against reporting
  in a public issue, and states plainly that a single-maintainer project has no
  impartial internal route for a concern about the maintainer.

### Added

- CI (`validate.yml`): the pytest suite and the site-generator test now run on every
  push/PR - both previously existed but were never executed in CI; `coverage.json` gets
  the same freshness gate `taxonomy.json` already had.
- `tests/test_recommend.py`: first regression coverage for the entry-recommender scorer -
  tokenization, IDF weighting, the all-qualifying short-list guarantee, `--fetch`
  stable-membership and path-traversal rejection, and all three `--ephemeral-input-file`
  safety conditions.
- `.github/dependabot.yml`: weekly update PRs for GitHub Actions, the site's npm
  dependencies, and the Python dev dependencies.
- `tests/test_promote.py`: regression coverage for the promotion tool's transactional
  guards (the exactly-one-draft-line rule, CRLF preservation, block-scalar lookalikes,
  preflight classification), plus a golden-output test freezing the composed
  instruction text for a fully-affirmed stack and coverage for the new composer
  error hints.
- Issue forms (bug report, feature request) and a pull-request template carrying the
  CONTRIBUTING.md checklist; `.github/ISSUE_TEMPLATE/` previously held only a
  `.gitkeep`.
- A weekly scheduled CI run (validate job plus the non-deploying site build) so link
  rot and toolchain drift surface between code changes.
- A local pre-commit hook running the plugin-manifest validator; the dash hook now
  covers the same file types as the CI check instead of markdown only.
- `LICENSE-CC-BY-4.0`: the full content-license text, staged into the release ZIP
  next to LICENSE and NOTICE.
- ZIP-path verification steps in the install guide and QUICKSTART (the previous
  "verify it loaded" check only worked in Claude Code).
- AGENTS.md documents the `metadata: version:` frontmatter convention. It is not part of
  the Claude Code skills specification, but it is not inert either: the manifest
  validator fails the build when it drifts from the skill's version in `library.json`.
- `entry-recommender`: `--fetch-many AXIS ID [ID ...]` retrieves full text for any number
  of lean candidates in one call, through the same stable-membership gate as `--fetch`;
  `--debug` restores `full_ranked`, which is otherwise no longer emitted (it was returned
  on every call while SKILL.md declared it debug-only); `--pretty` opts into indented
  JSON, which the model never needed.

### Security

- `softprops/action-gh-release` is pinned to a full commit SHA in both release workflows
  instead of the mutable `v3` tag (a third-party action holding `contents: write`).
- `validate.yml` now declares least-privilege `permissions: contents: read`; it was the
  only workflow inheriting the repository default.
- SECURITY.md routes reports through GitHub private vulnerability reporting instead of an
  email instruction that listed no address. That reporting channel is now actually
  enabled on the repository: the policy had been advertising a form that was switched
  off, so the documented link led nowhere. Secret scanning, push protection, and
  Dependabot security updates are enabled alongside it.
- `npm audit fix` in site/ cleared the vite server.fs.deny bypass, launch-editor NTLM
  hash disclosure, Astro SSRF, and DOMPurify advisories (a lockfile-only change,
  verified by a full site build plus the link checks). One low-severity esbuild
  dev-server advisory remains in this release; clearing it requires the astro 7
  major upgrade, which this release does not take.

## [0.6.0] - 2026-07-03

A new skill: `entry-recommender`. Describe a writing situation and it scores the stable
catalog, reads the strongest candidates, picks a voice/tone/style/format combination with a
reason quoting each entry's own field language, and composes the final prompt in the same
step - addressing the gap that neither `writing-instruction-builder` (assumes you already
know your picks) nor `style-profile` (a durable personal default, not a per-situation search)
covers. Full spec: `docs/internal/entry-recommender-spec.md`; usage guide with real example
outputs: [Recommend Entries for a Situation](https://product-on-purpose.github.io/writing-style-catalog/guides/recommend-entries/).

### Added

- `skills/entry-recommender/` - a third skill, registered in `library.json`/`plugin.json`.
  `scripts/recommend.py` scores every stable/reference-quality candidate per axis (draft
  entries, including all of Hold-20, are never even read) using IDF-weighted keyword/facet
  overlap - a word rare across the stable corpus counts far more than a common one, which is
  what lets the scorer tell a genuine topical match from an incidental word coincidence
  without a hand-maintained blocklist. `SKILL.md` reads the strongest candidates in full and
  picks based on genuine fit, not raw score alone; reports low confidence rather than
  force-picking when nothing genuinely fits; and resolves conflicts between picks by trying
  every reasonable alternative before falling back to a warning, reusing
  `writing-instruction-builder`'s existing conflict-detection and composition logic rather
  than reimplementing either.
- `site/src/content/docs/guides/recommend-entries.md` - detailed usage guide with real,
  verified example outputs, including the low-confidence and conflict-resolution paths.

### Changed

- `skills/writing-instruction-builder/scripts/build-instruction.py` - added `--json` support
  to the compose path (previously `--list` only), so `entry-recommender` can get structured
  conflict/affirmation data via subprocess instead of parsing warning text. Also closed a
  pre-existing path-traversal gap in `load_entry` (not introduced this release, but confirmed
  reachable and fixed because `entry-recommender` now depends on this exact function) - see
  Security below. All 7 existing tests in `tests/test_compose_instruction.py` still pass.
- `scripts/build-release.sh` / `build-release.ps1` - the release ZIP now ships `taxonomy.json`
  alongside `taxonomy/`, closing a gap found while hardening `entry-recommender`: the file was
  never staged, which briefly would have made the new skill see zero candidates for a
  ZIP-installed user (the skill's own loader no longer depends on it either, as defense in
  depth - see the spec's Revision 10).

### Security

- `entry-recommender`'s design went through eight rounds of Codex adversarial review before
  the spec was approved, then eight more against the real implementation once built - full
  detail in the spec's Revisions section (`docs/internal/entry-recommender-spec.md`). Four
  findings against the implementation were security-relevant, all fixed before this release:
  - An earlier draft of `SKILL.md` would have interpolated arbitrary user situation text
    directly into a shell command (command injection - ordinary punctuation like an
    apostrophe is enough to break naive quoting, no ill intent required).
  - An intermediate fix would have hand-substituted that text into a JSON template without
    escaping (malformed JSON from a single embedded quote) or piped it through a shell
    heredoc with a fixed, predictable delimiter (which situation text containing that exact
    line could use to terminate the heredoc early and reintroduce shell execution).
  - A `--fetch` helper, and separately `build-instruction.py`'s own pre-existing `load_entry`
    (which `writing-instruction-builder` has always used, and which `entry-recommender` now
    also depends on), both built filesystem paths from an unvalidated id with no containment
    check - confirmed live in both, returning one axis's entry mislabeled as another's.
  - The situation-text cleanup step was only an agent-followed instruction, not enforced by
    the script - an interrupted run could leave sensitive prose on disk indefinitely.

  Final design: situation text is properly JSON-escaped, written via a file-write tool (never
  a shell command or heredoc) to a scratchpad location outside the project directory, read
  via `recommend.py --ephemeral-input-file`, which deletes the file itself in a `finally`
  block immediately after reading - guaranteed regardless of whether anything downstream
  succeeds. `--fetch` and `build-instruction.py`'s `load_entry` both now validate an id
  against the real stable catalog / real directory listing before ever touching the
  filesystem.

## [0.5.2] - 2026-07-03

A second content-accuracy and documentation-hygiene patch, no new entries. A full read-through
of every hand-authored Astro page - not just a stale-count sweep - found real, user-facing bugs
beyond the previous release, plus a repo-governance gap surfaced while drafting an unrelated
skill proposal.

### Fixed

- **Fictional entry IDs used as copy-pasteable examples**, verified against the real `taxonomy/`
  directory before fixing - none of these ever existed in the catalog: `ops-realist`,
  `technical-educator`, `skeptical-analyst`, `optimistic-realist`, `mentoring` (as a tone),
  `narrative-arc`, `step-by-step` (as a style id), `slack-thread`, `technical-rfc`,
  `bullet-brief`. Corrected in `three-axis-model.md` (4 seed-entry tables plus 2 prose examples),
  `compose-instruction.md` (the Common Combinations table plus 2 standalone command examples),
  and `AGENTS.md`'s Voice/Tone example lines. Replacements are real ids picked for semantic fit,
  not just nearest-available substitution - for example `postmortem` instead of the fictional
  `technical-rfc` for an "incident post-mortem" row.
- **Stale promotion-criteria description** in `voice-and-tone.md` and `contribution-process.md`:
  both described a "two of three criteria" model that has been fully superseded by the real
  Gate 2 system (render across all 12 anchor topics, `tools/promote.py`) the v0.4.0/v0.5.0
  promotion waves were built on. `contribution-process.md` did not mention Gate 2 at all.
- **Stale single-anchor-topic framing** in `glossary.md` and `add-entry.md`, both describing the
  catalog as if only `async-standups` exists; there are twelve.
- **`AGENTS.md`'s `docs/internal/` rule corrected at the source.** The file (and the project
  `CLAUDE.md`) stated a blanket "read-only" rule for `docs/internal/` that never matched this
  repo's own demonstrated practice - `docs/internal/adr/` and `docs/internal/release-plans/`
  have been living, maintainer-directed documents since v0.3.0. Both files now state the actual
  rule, with `docs/internal/_working/` and `_LOCAL/` as the genuinely frozen exceptions.
- **`AGENTS.md`'s skill count corrected.** The Project Purpose paragraph said "this project stays
  a catalog plus the one skill," a claim introduced in this same release's Astro-accuracy pass
  that was already wrong at the time (`style-profile` shipped as a second skill in v0.3.0).
  Corrected to describe the two skills that exist today, pointing to `docs/internal/` for any
  in-flight proposals rather than hardcoding a count that will drift the next time a skill ships.

## [0.5.1] - 2026-07-02

A content-accuracy and documentation-hygiene patch, no new entries. Fixes content bugs
surfaced during Wave 2 review and a repo-wide audit of every release-facing doc against the
current catalog state.

### Fixed

- **Date and duration bugs across 13 already-stable files** (team-milestone-celebration and
  retirement-send-off topics): a "first peak weekend" labeled June 14-15 (a Sunday-Monday in
  2026) corrected to June 13-14 across five files including the topic's own scenario seed; a
  "30-day archive window" from the June 13 cutover to the July 14 decommission (actually 31
  days) corrected across every file making that explicit day-count claim; a stable
  `retirement-send-off` announcement calling June 27, 2026 a "Friday" (it is a Saturday)
  corrected to match the fix already applied to the newer newsletter and open-letter samples
  on the same topic.
- **Documentation drift across every release-facing doc**, caught by a full audit against the
  current catalog state (97 stable entries, 52 Format, 20 draft, 1193 worked examples,
  v0.5.0): the docs site homepage (`index.mdx`) still advertised "60 curated entries... three
  anchor topics"; `QUICKSTART.md` said "60 entries (15 per axis)"; `ROADMAP.md` said "57
  Stream-B breadth format candidates" still awaiting promotion (37 have since been promoted,
  leaving the Hold-20); `REPOSITORY.md`'s taxonomy folder count was stale at 60. `AGENTS.md`
  (the instructions every agent working in this repo reads first) had three real bugs: a
  nonexistent example format id (`slack-thread`, corrected to `slack-message`), a false claim
  that the catalog has no draft entries (it has 20, the Hold-20), and an intro paragraph
  promising a future TypeScript/Python SDK and Composer SPA that `ROADMAP.md` had already
  deliberately deferred indefinitely.
- **The README axes table, the peak-weekend and archive-window content bugs, and the
  promotion-and-release runbook's missing link/route-parity checks** - these shipped to `main`
  unreleased (PR #88) before this release captured them in a tagged, published version.

## [0.5.0] - 2026-07-02

Wave 2 completes the Stream-B promotion program. The 23 remaining professional and public format candidates - marketing copy, correspondence-at-work, opinion pieces, and the rest of professional communication - are promoted into the stable catalog, each rendered across all 12 anchor topics and date-gated against the real calendar. Format axis growth: 29 to 52 stable. Only the Hold-20 (personal, ceremonial, contemplative - deliberately off the current PM/builder beachhead) remain as drafts, staged for a future audience-expansion release. Rolls up everything merged since v0.4.0.

### Added

- **10 more stable format entries (Wave 2A)**, taking the Format axis from 29 to 39 and the catalog from 74 to 84 curated entries: `user-manual`, `resume`, `bio`, `performance-review`, `memo`, `cold-outreach`, `cover-letter`, `recommendation-letter`, `support-reply`, and `review-response`. These are the rest of the professional formats (correspondence-at-work, appraisal, and response), promoted from the Stream-B breadth drafts. Each was rendered across all 12 anchor topics and date-gated against the real calendar, adding 120 worked examples (888 to 1008 vertical-slice samples).
- **13 more stable format entries (Wave 2B)**, taking the Format axis from 39 to 52 and the catalog from 84 to 97 curated entries: `press-release`, `newsletter`, `listicle`, `customer-story`, `landing-page`, `ad-copy`, `product-description`, `testimonial`, `op-ed`, `editorial`, `manifesto`, `open-letter`, and `public-statement`. These are the rest of the public formats (marketing, opinion, and outward-facing copy), completing Wave 2. Each was rendered across all 12 anchor topics and date-gated against the real calendar, adding 156 worked examples (1008 to 1164 vertical-slice samples). The library now ships 97 curated entries and 1193 worked examples. This closes Stream-B Wave 1 + Wave 2: 57 draft candidates down to 20, all off the PM/builder beachhead and held for a future audience-expansion release.

### Fixed

- **Six date and internal-consistency slips**, surfaced by a per-format date gate against the real calendar (one checker per dated format across Wave 2A and Wave 2B): a `memo` and several other samples were checked clean; two `retirement-send-off` samples independently mislabeled a Saturday as a Friday; a `team-milestone-celebration` newsletter's stated start date contradicted its own fourteen-month span; an onboarding `listicle` miscounted a 32-day gap as six weeks; and a `customer-story` headline contradicted its own body on how long a manual process took.
- **Three fabricated internal links** in an onboarding-a-new-hire `newsletter` sample, caught by the PR-time rendered-link checker: `../`-prefixed links pointed at a fictional team's documentation with no corresponding site page. Corrected to the bare-relative convention already used elsewhere in the same file for illustrative, non-navigational example links.

## [0.4.0] - 2026-06-27

The Format axis nearly doubles. A gated Stream-B breadth program produced 57 new format candidates; the strongest 14 - the documents PMs and builders reach for most - are promoted into the stable catalog this release, each rendered across all 12 anchor topics. A whole-corpus de-duplication audit hardened the catalog, and the docs site now marks draft candidates. Rolls up everything merged since v0.3.0.

### Added

- **14 new stable format entries**, taking the Format axis from 15 to 29 and the catalog from 60 to 74 curated entries: `design-doc`, `rfc`, `postmortem`, `retrospective`, `incident-report`, `runbook`, `how-to-guide`, `faq`, `meeting-agenda`, `proposal`, `project-brief`, `pitch-deck`, `announcement`, and `release-notes`. Each was produced by the gated Stream-B breadth program - a per-entry cross-vendor distinguishability gate plus a whole-corpus de-duplication audit - and then rendered across all 12 anchor topics, adding 168 worked examples (720 to 888 vertical-slice samples). The library now ships 74 curated entries and 917 worked examples.
- **43 further format candidates under review** (`review_status: draft`), spanning all five domains (professional, public, personal, ceremonial, contemplative) so every format family now has at least two members and the previously-empty `response` and `copy` families are filled. Each carries the full pedagogical bar (tells, anti_patterns, failure_modes). The inventory and the draft-to-stable promotion proposal live under `docs/internal/release-plans/`.
- **Draft marking on the docs site** (`scripts/gen-site.mjs`): generated reference and template pages render a "Draft - under review" callout for any entry whose `review_status` is `draft`, so the live site distinguishes the candidates from the stable catalog.

### Fixed

- **Stale "Often confused with" sections on baseline entries**, surfaced by a whole-corpus de-duplication audit (all 72 formats reviewed by family cluster, not just against each entry's one declared neighbor). Three stable entries had a body disambiguation that contradicted their own `confusable_with` frontmatter: `blog-post-long-form` now contrasts `whitepaper` instead of adr/prd, `slack-message` now contrasts `email` instead of prd/adr, and `devotional-entry` now contrasts `sermon`. `technical-reference` had its `confusable_with` reconciled with the neighbors its body actually discusses. The audit also sharpened `op-ed` vs `editorial` so their output diverges on substance rather than byline, and added five missing reciprocal `confusable_with` links.

## [0.3.0] - 2026-06-25

A personal `style-profile` skill, a first batch of agentic recipes, a pedagogical bar on every entry (each one now teaches its own tells and failure modes), the v2 taxonomy with domain and family facets, and the deterministic substrate of the adherence gate that will govern the catalog's gated expansion. Rolls up everything merged since v0.2.0.

### Added

- **`style-profile` skill** - guides a user to a personal writing-style profile: a saved selection across the Voice, Tone, Style, and Format axes, confirmed with a generated A/B-tested sample and saved to gitignored local user state. Four intake modes (infer from your writing via paste or file globs, recognize from examples, interview, or fill a template). It is selection-only: it composes existing catalog entries via the writing-instruction-builder and never authors new style text. Invoke with `/writing-style-catalog:style-profile`.
- **Five new recipes** under `examples/horizontal-slices/`: `product-candid-prd`, `consultant-diplomatic-one-pager`, `techwriter-plain-readme`, `researcher-confident-whitepaper`, and `storyteller-celebratory-announcement`. Each is a coherent multi-axis stack with two worked outputs, bringing the recipe count from 5 to 10.
- **A pedagogical bar on every entry** (ADR 0009): all 60 entries now carry `tells` (spottable markers), `anti_patterns`, and `failure_modes` (the caricature the register tips into when overdone). These render on each entry's reference page and are required by the schema, so every entry now teaches its distinction rather than only steering toward it.
- **Adherence-gate tooling** (`tools/adherence_gate.py`, `tools/anchor_topics.py`, `tools/gate_pilot.py`): a deterministic neighbor lookup, a two-tier anchor-topic pool, and a blind cross-vendor judge pilot harness - the quality machinery that gates the catalog's expansion. Developer-facing; not part of the runtime skill path.
- **Conflict-aware composition** in the writing-instruction builder (see ADR 0016). The builder now reads each selected entry's `avoid_with` and `pairs_well_with` relationships instead of blindly concatenating phrasings: it warns (without blocking) when a selected pair is marked `avoid_with`, using a symmetric rule so the warning never depends on which entry recorded the link; it confirms good pairings; and it assembles the instruction in a deterministic voice -> tone -> style -> format precedence. Warnings and notes print to stderr so stdout stays a clean, pipeable prompt. The skill's `metadata.version` is bumped to 0.2.0.
- Canonical `library.json` at the repository root, the plugin manifest required by the family Standard (`agent-skills-toolkit/STANDARD.md` Section 5). It pins `standard: "0.11"`, declares `tier: "universal"`, and indexes the single skill component. This moves the repo from "loose components" to a conformant universal-tier (Bronze) plugin and is the source of truth `.claude-plugin/plugin.json` is kept consistent with. The release ZIP now ships `library.json` at the archive root.
- The skill frontmatter now carries `metadata.version: 0.2.0` (Standard 3.7: every component carries a `version` at every tier).

### Changed

- **The v2 taxonomy facets** (ADR 0010): every entry now carries a `domain` and a `family`, both required and shown on its reference page. The `relational` domain is renamed `personal`, and the Voice axis is organized into five families (the former `pastoral` voice becomes a member of the `care` family). These facets make the catalog's neighbor structure explicit and drive the adherence gate's neighbor selection.
- **Two style ids are renamed** to keep document-type vocabulary off the Style axis (taxonomy decision A1, register item Q9): `how-to-tutorial` becomes `procedural` and `frequently-asked-questions` becomes `question-and-answer`. User-facing: select `--style procedural` or `--style question-and-answer`. The rename avoids a name collision with the planned `tutorial` / `how-to-guide` / `faq` instruction formats. The corresponding reference URLs change (`/reference/styles/procedural/`, `/reference/styles/question-and-answer/`); no redirect is provided for the old paths, since the catalog is pre-1.0 and the rename ships within the v0.3.0 taxonomy work.
- **The skill slug is renamed from `compose-instruction` to `writing-instruction-builder`** (see ADR 0015), completing the rename its directory already carried and satisfying the Standard's name == directory rule. User-facing: the invocation is now `/writing-style-catalog:writing-instruction-builder ...`. All current install and usage surfaces (README, QUICKSTART, docs site, release notes) are updated; historical documents keep the old name as a point-in-time record.
- The plugin description in `plugin.json` is canonicalized to the `library.json` wording (one shared string, per the manifest consistency rule). The registry listing in `product-on-purpose/agent-plugins` picks the new string up at its next re-pin.
- `scripts/validate-plugin-manifest.mjs` now validates `library.json` (required fields, SemVer, component entries against disk), asserts `plugin.json` agrees with it (name/version/description), enforces skill name == directory plus `metadata.version`, and fails if an embedded self-listing marketplace reappears.

### Removed

- The embedded self-listing marketplace (`.claude-plugin/marketplace.json`), the family Standard's Section 12 anti-pattern (packet decision D4). The plugin is listed solely in the external Product on Purpose registry: install with `/plugin marketplace add product-on-purpose/agent-plugins` then `/plugin install writing-style-catalog@product-on-purpose`. The direct-from-repo fallback install path is retired with it; the Claude.ai / Claude Desktop ZIP path remains.

## [0.2.0] - 2026-06-02

First release under the `writing-style-catalog` name. Headline: the plugin is now genuinely installable through the Product on Purpose marketplace, and every install surface reflects it. Rolls up the rename and the Astro Starlight migration merged since v0.1.0.

### Added

- Marketplace listing: `writing-style-catalog` is listed in the Product on Purpose marketplace (`product-on-purpose/agent-plugins`), installable with `/plugin marketplace add product-on-purpose/agent-plugins` then `/plugin install writing-style-catalog@product-on-purpose`. The self-hosted single-plugin marketplace and a direct-from-repo path remain as fallbacks.
- Standardized plugin CI: a zero-dependency plugin-manifest validator (`scripts/validate-plugin-manifest.mjs`) wired into the required `validate` job and a dedicated `validate-plugin` workflow; a tag-driven `release` workflow that builds the plugin ZIP and publishes the GitHub Release; a `release-zips` rebuild helper; and CodeQL for JavaScript and Python.
- A reproducible release artifact (`scripts/build-release.sh` / `scripts/build-release.ps1`) that bundles the plugin manifest, the `compose-instruction` skill, and the `taxonomy/` catalog the skill reads at runtime, for the Claude.ai / Claude Desktop upload path.
- An installation guide on the docs site (`guides/install`) and a root `QUICKSTART.md`.
- Build-aware link and route integrity checks for the docs site (family astro-sites standard, clause 14.11): a rendered-link checker with `#anchor` enforcement and a route-parity guard against a committed route manifest, run in both the PR build and the deploy build. A CI em/en-dash check (`scripts/check-no-dashes.mjs`) now enforces the no-dash house rule in CI, not just the pre-commit hook.

### Changed

- Documentation site migrated from MkDocs Material to Astro Starlight (Pattern S): the Astro app lives in `site/`, and catalog pages (entries, examples, diff-pairs, recipes, templates) are generated from `taxonomy/` and `examples/` by a zero-dependency Node generator and rendered by the stock Starlight `docsLoader()`. Every entry page embeds its examples and cross-reference links. The validator's YAML parsing moved to PyYAML (see ADR 0012). The site deploys to GitHub Pages (see ADR 0011).
- Repository renamed from `writing-style-library` to `writing-style-catalog` (see ADR 0014). The slug, GitHub Pages base path, package/plugin/marketplace identifiers, and the `compose-instruction` skill namespace change accordingly; the display title "Writing Style Library" is retained. The old GitHub URL auto-redirects; the published install path becomes `writing-style-catalog@product-on-purpose`.
- Plugin manifest descriptions de-versioned to a single canonical string shared by `plugin.json`, the self-hosted marketplace, and the registry listing, so they no longer drift each release.
- The self-hosted `marketplace.json` source now pins the released tag (`ref: v0.2.0`) instead of tracking `main`, so the direct fallback matches its declared version.
- Mermaid diagrams in the docs site branded to the family accent (`#5C7CFA`).

### Fixed

- A divergent, likely non-working install command (`claude plugin install ...`) on the `compose-instruction` docs page, replaced with the canonical marketplace flow.
- 16 broken internal links on the documentation site. Hand-authored cross-page links used file-relative `.md` paths that 404'd on the live site (Starlight serves extensionless directory URLs one level deeper than the source file); rewritten to relative-slug URLs. The new 14.11 rendered-link guard prevents regressions.

## [0.1.0] - 2026-05-31

First catalog release, distributed through the Product on Purpose marketplace (`product-on-purpose/agent-plugins`).

### Added

- Three-axis composable model (Voice and Tone, Style, Format) with four catalog directories under `taxonomy/`
- 60 taxonomy entries, 15 per axis, each with frontmatter, language patterns, cross-references (`pairs_well_with`, `avoid_with`, `confusable_with`), `when_to_use` / `when_not_to_use`, and an `llm_instruction_phrasing` block
- `compose-instruction` skill (`skills/writing-instruction-builder/`) that assembles a prompt prefix from selected axis entries
- 195 worked examples across three anchor topics (async-standups, morning-routine, service-database-choice), 12 diff-pairs, and 5 horizontal-slice recipes
- JSON Schemas for all entry types and a 9-check validation suite (`tools/validate.py`) plus an index builder (`tools/build-indexes.py`), both wired into CI
- Dual license: Apache-2.0 for code, CC-BY-4.0 for content (see `NOTICE`)
- Repository scaffold, root documentation, contribution guide, and eight Architecture Decision Records

### Notes

- Distributed via the Product on Purpose marketplace registry and a self-hosted single-plugin marketplace in `.claude-plugin/marketplace.json`
- This is an early catalog release; see `ROADMAP.md` for what is planned next
