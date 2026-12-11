# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.8.1] - 2026-12-11

### Changed
- TLS for the GitHub and GitLab collectors now uses the `aws-lc-rs` crypto provider instead of
  `ring`, following the `ureq` 3.6 default for its `rustls` feature.

## [0.8.0] - 2026-11-20

### Added
- `examples/gitlab-deploy-gate.yml`: the `acc verify` deploy gate on GitLab.com. Each merged merge
  request's verdict is signed keyless with Sigstore and kept in the project's package registry;
  the deploy job verifies the verdict of every commit since the last production deployment with
  `cosign verify-blob-attestation` and `acc verify` (docs/verify.md, "A GitLab deploy job").
- `examples/release-image-attest.yml` and `examples/kyverno-release-policy.yml`: an `acc release`
  attestation attached to a container image with `cosign attest`, and a Kyverno policy that admits
  the image only when it says `verdict: pass` (docs/release.md, "Admitting an image in
  Kubernetes").
- `tests/metadata.rs` checks that these examples name the predicate types acc emits and the
  release they install.

### Changed
- Dates and times are handled with `jiff` instead of `chrono`, which is unmaintained
  (RUSTSEC-2026-0543). Input and output formats are unchanged: timestamps are strict RFC 3339 and
  print in UTC with a `Z` suffix, and dates are strict `YYYY-MM-DD`. The latest timestamp is
  now 9999-12-30T22:00:00Z, so `acc pr` records its unbounded window as ending at
  9999-12-30T00:00:00Z (was 9999-12-31T23:59:59Z), and a later `--until` is a usage error. For
  library users, `model::Timestamp` and the new `model::Date` are acc's own types rather than
  `chrono`'s.

## [0.7.0] - 2026-10-15

### Added
- **ACC012** (`unaccounted_branch_update`, `high`, off by default): a protected branch that was
  force-pushed, deleted, or pushed to a commit no merged change landed in the window, with one
  finding per update. `branches.protected` names the branches (default: the repository's
  default branch); GitHub's repository activity record is the source, a year back. Its subject is
  a branch (`github:OWNER/REPO:branch:NAME`), recorded in the new `branches` facts (spec §4.5).
- **ACC013** (`deployed_without_passing_change`, `high`, off by default): a production deployment
  that shipped a commit no passing change landed, judging every first-parent commit since the
  environment's previous successful deployment. `deployments.environments` names production
  (default: environments the forge marks as production); `--deploy-since` starts the deployment
  window later than the merge window. Its subject is a deployment, recorded in the new
  `deployments` facts (spec §4.6). `acc pr` leaves ACC012 and ACC013 to `acc scan`.
- **`acc release`**: an in-toto Statement about release artifacts (`--subject NAME=sha256:HEX`)
  whose predicate lists every first-parent commit in `--range` and the verdicts of the changes that
  landed it, from the manifests given (predicate type `release/v0.1`, spec §7.4,
  `schemas/release.schema.json`). Written whatever its verdict; exit `1` or `4` as `acc verify`.
- Conformance suite revision 3: branch update and deployment vectors, and ACC012 and ACC013 in
  every resolved policy.
- **GitLab.com collection.** `acc scan gitlab GROUP/…/PROJECT`, `acc export gitlab` and
  `acc pr N --forge gitlab` collect merge requests, reading `GITLAB_TOKEN` (`read_api`). Without a
  forge, a gitlab.com pipeline or origin remote selects GitLab. GitLab records no commit for an
  approval, so each is bound to the head of the latest diff version created before it, as derived
  evidence; one within a second of a push is not bound and the history is incomplete (spec §4.4).
  ACC004 reads pipelines and jobs (`pipeline` is required when "Pipelines must succeed" is on),
  ACC011 reads a group's direct members, and ACC005 is recorded as unreadable. `acc doctor`
  reports the GitLab project and token. The event schema adds the `gitlab` forge, `pipeline` and
  `job` check kinds, the `project_settings` source, and team identifiers of more than two path
  segments.
- **GitLab CI/CD component** in `templates/acc.yml`: evaluates the current merge request, reading
  the policy from the base, and keeps the manifest and rendered output as artifacts
  ([docs/gitlab.md](docs/gitlab.md)).
- **Risk tiers** (ACP 0.4). A policy's `tiers` vary what a change must meet by the tier a
  [change-risk](https://github.com/noru-tech/change-risk) assessment gives it (`low`, `standard`,
  `high`, `emergency`), read from an attestation bound to the head commit like the provenance and
  review documents. `min_human_approvals` sets how many qualifying approvals ACC003 needs (never
  fewer than one); a tier's `agent_review: allowed|forbidden` overrides
  `agent_review.satisfies_independence`; `missing_tier` (default `standard`) applies when no usable
  assessment exists, and `minimum_risk_evidence` (default `signed`) is the evidence a tier needs
  to lower the requirements. The manifest records every change's applied tier and why
  (`applied_tiers`).
- **ACC011** (`missing_required_reviewer_team`, `high`): a merged change whose tier's
  `required_reviewer_teams` were not all represented among the approvals of its head. Team
  membership is collected as observed at collection (`events.teams`), by `scan` and `pr` for the
  teams the policy requires and by `export --team ORG/SLUG`, and needs organization members read
  access. Enabled by default, and inert until a tier names a team; missing or incomplete membership
  for a team a merged change needs makes the collection incomplete.
- **Emergency changes**: an emergency change's ACC003 finding carries a retroactive-review
  `obligation`, due `tiers.emergency.retroactive_review_within_days` after the merge. `acc check`
  treats it as pending until then and as met only by a `remediated` disposition within the window
  whose owner is a human actor other than the effective author; otherwise it is overdue and fails.
  `acc check` prints each obligation's standing, and needs `--as-of` once one exists.
- The GitHub Action's `policy-ref` input (default: the pull request's base commit) reads the policy
  file at that revision, so a pull request that edits the policy is evaluated under the one it would
  replace.
- Conformance suite revision 2 for ACP 0.4: risk tier, reviewer team and emergency vectors, and
  ACC011 in every vector's expected assessments.
- **`acc verify`**, a deploy gate. Given `--range BASE..HEAD`, it reads the first-parent commits
  from the local clone and requires each to be the merge commit of a change that a signed acc
  attestation shows passing, judged as `acc check` judges a manifest (`--policy`, `--as-of`).
  Signatures are still verified by the caller: `--verification` takes `gh attestation verify
  --format json` output and requires its certificate identity to be one `--signer` names (and
  `--issuer`, when given); `--attestations` with `--verified-by` takes signed bundles verified
  elsewhere and refuses unsigned ones. Every Statement is re-validated as `acc validate` does.
  Exit 0 covered, 1 uncovered or failing, 4 incomplete; a shallow clone is refused.
  `docs/verify.md` and `examples/deploy-gate.yml` show a GitHub deploy job.
- **AI Change Provenance 0.4**: required checks. For merged changes, `acc` can collect completed
  check runs and commit statuses on the head and merge commit, and the checks the repository's
  rules require on the target branch (rulesets, and classic branch protection where the token
  can see it). New rule **ACC004** (`merged_without_required_checks`, `high`, disabled by
  default) fails a merged change whose required checks did not pass on its head or merge commit
  before the merge. A `checks` policy block names checks to require (`required`) and whether the
  repository's rules count (`from_forge`, default true). `scan` and `pr` collect the facts when
  the policy enables ACC004; `export --checks` collects them on request. With ACC004 enabled,
  missing or partial check data makes collection incomplete (exit 4).
- **ACC005** (`merged_with_protection_bypass`, `high`, disabled by default) fails a merged change
  whose merge GitHub's rule suites record as a ruleset `bypass`. It never passes on an empty
  record: an exempt actor or a classic-protection override leaves none, so that is `unknown`.
  `scan` and `pr` collect the rule suites when the policy enables ACC005, and `export --bypass`
  on request; they need repository administration read access and reach back one month. With
  ACC005 enabled, an unreadable or out-of-reach record makes collection incomplete (exit 4).
- Conformance suite for ACP 0.4, revision 1, with vectors for ACC004, ACC005 and the validation
  of check and protection facts.

### Changed
- Manifests, policies and exports are written as ACP 0.4, and attestations use predicate type
  `https://noru.tech/spec/ai-change-provenance/v0.4`. ACP 0.3 manifests and `v0.3` Statements
  still validate, as 0.3; 0.2 ones as before.
- Findings no longer carry `legacy_ids` (scheduled by ACP 0.3). `acc check` still carries a
  disposition recorded under a 0.2 identifier forward.
- `acc validate` ignores `generated.tool` and `generated.version`, so a manifest written by any
  release, or any conforming evaluator, of its ACP version validates; the schema no longer pins
  the generator release.
- Schemas are published at version-pinned identifiers under
  `https://noru.tech/spec/ai-change-provenance/v0.4/`, and spec §12 names the manifest members a
  consumer can rely on across versions.
- The table's per-rule counts show `off` for a rule the policy disables.
- Dependencies updated: `serde-saphyr` 1.3 → 2.0, `serde_json_canonicalizer` 0.3 → 0.4 (it now
  rejects an object with a duplicate key instead of keeping one), `jsonschema` 0.58.6,
  `insta` 1.49, and the pinned `dtolnay/rust-toolchain`, `crate-ci/typos` v1.51.1,
  `actions/upload-artifact` v7.0.2, `actions/download-artifact` v8.0.2,
  `github/codeql-action` v4.38.3 and `ossf/scorecard-action` v2.5.0 actions. Output is unchanged.

## [0.6.0] - 2026-10-01

### Added
- `codeql.yml`: CodeQL static analysis of the Rust, Python and workflow code on every pull request,
  on main and weekly; results go to code scanning.
- A stable documentation page for every rule (`docs/rules/ACC001.md` …), every validation code
  (`docs/rules/ACV001.md` to `ACV010.md`) and the exit codes (`docs/exit-codes.md`), with an index
  at `docs/rules/README.md`. Each rule page gives the rule in one sentence, why it matters, every
  outcome with its exact reason text, the documented control mapping, a failing and a passing
  example on a real fixture, how to fix it and how to record a disposition.
- SARIF rule descriptors carry `helpUri`, linking each rule to its page. The base URL is one
  constant (`DOCS_BASE_URL`), so the pages can move to a docs site later.
- Error messages that name a validation code end with `(see <url>)`, the code's page. Only the
  human-readable stderr line changes; JSON, YAML, SARIF results, manifests and the conformance
  result line are unchanged.
- `llms.txt` at the repository root (llms.txt convention): what `acc` is, install commands and
  links to the most important pages.
- `docs/openssf-best-practices.md`: prepared answers for the OpenSSF Best Practices passing level.
- Consistent CLI flags. `--format text` is an alias of `table` wherever `table` is accepted, with
  identical bytes. A global `-v`/`--verbose` prints extra diagnostics on stderr (resolved policy,
  format and destination, counts, whether a token is used); stdout is unchanged. A global
  `--no-color`, and a non-empty `NO_COLOR`, switch off color in clap's help and usage errors;
  `acc`'s own output was and stays uncolored.
- `acc validate --format text|json` and `--output FILE`. JSON is a new machine output: one result
  object with `valid`, `message`, and `code` and `help_uri` when a validation code applies (README,
  "Output formats and exit codes"). Text, the default, is unchanged.
- `acc completions SHELL --output FILE` and `acc manpage --output FILE` write to a file.
- Errors with a fix and a docs link. The common failures print two more stderr lines after
  `error: …`: `help: …` (what to do) and `see: <url>` (the section of `docs/exit-codes.md`, or the
  policy page): a missing or rejected token (exit 5), a rate limit, a forbidden or missing
  repository and transport failures (exit 6; a 403 with an exhausted rate limit is told apart from a
  permission problem), a missing `--repo`/`GITHUB_REPOSITORY`, a bad `--since`/`--until`/`--as-of`
  or a reversed window (exit 2), and an invalid policy file (exit 3). An incomplete collection
  (exit 4) prints `warning: collection incomplete: <reason>` with the same lines, unless `-q`.
  Messages, exit codes and every machine-readable output are unchanged. `Failure` gains optional
  `hint` and `see` fields.
- Zero-config collection: `acc scan` (and `export`) works with no arguments in a GitHub clone.
  GitHub is the default forge (`acc scan acme/api` is `acc scan github acme/api`); `OWNER/REPO`
  defaults to `GITHUB_REPOSITORY`, else the github.com `origin` remote (https, ssh and
  `git@github.com:` forms), which `pr` now also falls back to; a missing `--until` is now and a
  missing `--since` is 30 days before the end, in UTC. The resolved repository and window are
  printed on stderr and the window is recorded in the output exactly as if passed, so evaluation
  stays deterministic. Only the collecting commands read the clock (`ACC_NOW` replaces it in
  tests).
- `acc doctor [--online] [--format text|json]`: the version, whether `GITHUB_TOKEN`/`GH_TOKEN` is
  set (never its value), whether the default policy file parses, and the repository `scan` would
  detect. `--online` adds GET-only checks: the token and rate limit (`GET /rate_limit`) and the
  latest release, to report a newer `acc`; this is the only update check and it never runs on its
  own. Exit 0 when healthy, 2 when a check failed. The JSON report is a new machine output
  (README).
- Release archives carry shell completions (`completions/acc.bash`, `_acc`, `acc.fish`) and man
  pages (`man/acc.1` and one per subcommand), through cargo-dist's `include`; the Homebrew formula
  installs them (`bash_completion`, `zsh_completion`, `fish_completion`, `man1`). They are
  committed and a test keeps them identical to what `acc` generates. The formula step is a fifth
  documented hand edit of `release.yml` (CONTRIBUTING).
- `ACC_GITHUB_API_URL`, testing only: points the binary at the loopback replay server. Only
  `http://127.0.0.1:PORT`/`http://localhost:PORT` without a token is accepted.

### Changed
- README: four headings are now the questions people ask ("How do I enforce separation of duties
  for AI coding agents?", "What does acc not do?", "How does acc decide whether a change was
  independently approved?", "Which rules does acc check?"); the old anchors still resolve. Each
  rule in the Rules table links to its page.
- `tests/metadata.rs` checks that every rule and validation code has a page and that the
  documented action pins name the crate version.

## [0.5.4] - 2026-10-01

### Changed
- Dependencies updated: `jsonschema` 0.29 → 0.58 (`ACV010` still names the same violation:
  the one 0.29 reported first), `sha2` 0.10 → 0.11, `base64` 0.22 → 0.23, `thiserror` 2.0.21,
  and the pinned `crate-ci/typos` action to v1.50.3. Output is unchanged; `deny.toml` now allows
  the `Zlib` license (`foldhash`, through `jsonschema`).
- Workflows grant write permissions per job instead of workflow-wide: `release.yml` gives
  `contents: write` only to the jobs that create and upload the release, and `attest.yml` and
  `conformance-release.yml` give `id-token` and `attestations` write only to their signing job.

## [0.5.3] - 2026-09-30

Distribution, documentation and CI only; no change to the tool's behaviour.

### Added
- A CycloneDX SBOM (`agent-change-control.cdx.xml`) attached to every release, generated by
  `cargo-cyclonedx` through dist (`cargo-cyclonedx = true`; `release.yml` regenerated with dist
  0.33.0 and its action pins re-applied).
- Every release publishes the crate to crates.io: `release.yml` calls `publish-crate.yml` as a
  dist custom publish job after the GitHub Release is up. It uses Trusted Publishing (a
  short-lived token from `rust-lang/crates-io-auth-action`, no stored secret), skips a version
  that is already published, and can be run by hand with a tag as a fallback.
- `scorecard.yml`: OpenSSF Scorecard analysis, published to scorecard.dev, with a README badge.
- `KNOWN-LIMITATIONS.md`, collecting what `acc` does not do and cannot know.
- A feature request issue form, a VHS script for the README recording (`docs/demo.tape`), and
  weekly grouped Dependabot updates for Cargo dependencies.

### Changed
- The crate is published on crates.io as `agent-change-control`: README shows its badge and the
  `cargo binstall` / `cargo install` lines again. Also in the README: a "Verify
  before you run" section with the exact attestation and checksum commands; a Trust section;
  sections reordered (install first, then quick start, what it does and what it is not).
- `Cargo.toml`: a one-sentence description, and `in-toto` and `provenance` keywords in place of
  `github` and `cli`.
- `SECURITY.md` links GitHub private vulnerability reporting directly and gives the full
  verification commands.

## [0.5.2] - 2026-09-29

Conformance suite revision 2 in a signed release. No change to the rules or the output beyond
the recorded tool version.

### Added
- Conformance suite revision 2: three vectors for the opt-in `instructions` independence
  dimension (independent, dependent, unknown); 35 accept, 18 reject and 4 incomplete vectors.
- Tests that a review attestation naming another agent than a verified account mapping, and a
  human reviewer's review attestation naming an operator or instructions, are errors.
- The Zenodo concept DOI (10.5281/zenodo.23042500) in `CITATION.cff`, a DOI badge and a Citing
  section in the README.

### Changed
- The self-check and attest workflows run the published 0.5.1.
- The README's spec badge and prose name AI Change Provenance 0.3; `tests/metadata.rs` now
  requires every "AI Change Provenance X.Y" in the README and docs to name the current version,
  and the DOI to be the same everywhere.
- Specification §9 no longer names a single conformance suite revision (0.3 revision 3):
  revision 1 was published at v0.5.0, and later revisions only add vectors or correct expected
  results.

## [0.5.1] - 2026-09-29

The first release archived on Zenodo. No change to the specification, the rules or the output
beyond the recorded tool version.

### Added
- `.zenodo.json`: Zenodo archives each published release and mints a DOI, reading the deposit's
  metadata from this file; `tests/metadata.rs` keeps it in agreement with `CITATION.cff` and
  `Cargo.toml`.

### Changed
- The self-check and attest workflows run the published 0.5.0, and the attestations they make
  carry the `v0.3` predicate type.
- Version references across the documentation are current: supported versions in `SECURITY.md`,
  policy examples at `0.3`, the schema and model descriptions, and editorial wording in the
  specification that still said 0.1 (0.3 revision 2, no normative change).

## [0.5.0] - 2026-09-29

AI Change Provenance 0.3: RFC 8785 serialization and I-JSON input. Rules and verdicts are
unchanged; digests and finding identifiers are not.

### Changed
- Every byte sequence acc hashes or signs is the RFC 8785 (JCS) serialization of the normalized
  value (spec §8.2), through one module (`src/canonical`). The trailing newline that was part of
  every preimage is gone, so finding identifiers, `generated.source_digest` and the `sha256`
  subject digest change. Every finding, assessment and verdict across the fixture set is the same.
- JSON outputs (`--format json`, `in-toto`, `sarif`, and `export`) are written as exactly the JCS
  bytes, with no trailing newline, so the SHA-256 of a manifest file is its digest. JSON Lines
  keep one newline after each Statement as a separator.
- Manifests are version `0.3`, the predicate type is
  `https://noru.tech/spec/ai-change-provenance/v0.3`, and exports and resolved policies are
  written as `0.3`. Exports and policies of `0.1` and `0.2` remain valid input.

### Added
- `legacy_ids` on findings: the identifier the same finding had under 0.2, kept for one minor
  version. `acc check` carries a disposition over by either identifier.
- I-JSON input constraints (spec §8.2), enforced by `evaluate`, `validate`, `check`, policy
  loading and attestation loading: ACV005 non-integer number, ACV006 integer outside
  ±(2^53 − 1), ACV007 unpaired surrogate, ACV008 duplicate member name, ACV009 nesting deeper
  than 128 (rejected without parsing further).
- `acc validate` still accepts ACP 0.2 manifests and `v0.2` Statements, including attestations
  made by acc 0.4.0: it recomputes their digests with the legacy canonicalization and says so.
- `acc evaluate --conformance-json VECTOR` prints the single-line result object of the
  evaluator conformance contract (verdict, failing codes, assessments, manifest digest) and exits
  0 evaluated, 3 invalid, 4 incomplete.
- The evaluator conformance corpus (`conformance/`, spec §9): 32 accept, 18 reject and 4
  incomplete vectors under an external-verifier contract, a standard-library Python harness
  (`run.py`) that writes `conformance-report.json`, a GitHub Action (`conformance/action.yml`),
  and a generated `CORPUS-DIGESTS.txt` that `conformance-release.yml` signs at each tag. Every
  reject vector is one mutation of an accept vector. CI runs the corpus against `acc` and against
  builds with one rule, or the serialization, deliberately broken, and requires those to fail.
- ACV010 for input that does not conform to its schema; spec §6.6 lists every validation code.
- CI recomputes the goldens' digests with an independent RFC 8785 implementation in Python
  (`rfc8785`), without acc's code.

## [0.4.0] - 2026-09-21

### Added
- `merge_commit_sha` on changes: the commit a merge produced, recorded by the GitHub collector
  for merged pull requests and null otherwise. The key is optional on input, so exports written
  by earlier releases remain valid.
- A merged change's merge commit is a second attestation subject (`<change id>:merge`), so an
  attestation is found by the commit reachable from the target branch after a squash or rebase
  merge as well as by the reviewed head. Open changes, and merged changes whose merge commit the
  forge did not report, keep a head subject only.
- `--format in-toto-jsonl`: JSON Lines, one unsigned in-toto Statement per change in change ID
  order, each with a manifest covering that change alone as its predicate and unchanged finding
  IDs. Output names ending in `.intoto.json`, `.intoto.jsonl` or `.jsonl` select the attestation
  formats.
- `acc validate` accepts an in-toto Statement or JSON Lines of Statements: it checks the Statement
  schema (`schemas/statement.schema.json`), the predicate type, the predicate as a manifest, and
  that the subjects are exactly those the predicate's changes produce.
- `docs/in-toto.md` documents the predicate in the in-toto predicate template;
  `docs/design/in-toto-integration.md` records the design.
- `acc validate` also accepts a Statement whose single subject is the `sha256` of the canonical
  predicate, the form GitHub artifact attestations and `cosign attest-blob` produce, and
  recomputes that digest from the predicate.
- `docs/signing.md`: signing the verdict with `actions/attest` (dogfooded on this repository for
  every merged pull request by `.github/workflows/attest.yml`) or with cosign, and verifying it
  with `gh attestation verify` plus `acc validate`.

- `--attestations PATH` (repeatable) on `scan`, `export` and `pr`, and matching action inputs:
  in-toto Statements, DSSE envelopes or Sigstore bundles (`.json`, `.jsonl`, files or
  directories) bound to changes by head commit. A Statement of predicate type
  `https://noru.tech/spec/ai-change-provenance/provenance/v0.1` establishes agent authorship at
  the explicit tier and must agree with any inline declaration.
- `--verified-by TEXT`: the caller's statement of who verified the attestations' signatures,
  recorded verbatim. `acc` does not verify signatures. Evidence is `signed` only from a container
  that carried a signature and with a recorded verifier; otherwise the claims are `declared`.
- Evidence kind `signed`, the trust ordering `derived < declared < observed < signed`, and an
  `attestations` record in exports (optional on input) that every `signed` evidence entry must
  resolve to; validation rejects `signed` evidence without a signed, verified record (ACV003).
- Policy keys `minimum_authorship_evidence` (default `derived`) and `minimum_review_evidence`
  (default `observed`). An operator below the minimum does not name the effective human (ACC006
  fails, independence unknown); an approval below the minimum does not qualify.
- `examples/provenance.intoto.json`, the provenance document as a Statement to sign.
- The review document (`schemas/review.schema.json`, predicate type
  `https://noru.tech/spec/ai-change-provenance/review/v0.1`): a signed statement of who
  reviewed what and decided what, naming the reviewer in the predicate. Read by
  `--attestations`, it upgrades the forge's matching review (evidence becomes `signed`) and
  never creates one; unmatched documents are recorded with `matched: false`. For an agent
  reviewer the review records `agent` (operator, identity, instructions owner, model).
- `--verification PATH` (and the `verification` action input): the JSON that
  `gh attestation verify --format json` writes, loaded as signed attestations with the `signer`
  the verifier established (identity and issuer) recorded on the attestation.
- Agent vendors: agent actors carry `vendor` from a built-in registry (`claude-code` →
  `anthropic`, `copilot` → `github`, `codex` → `openai`, …) extended by
  `--agent-vendor AGENT=VENDOR` and the `agent-vendor` action input.
- Pull request labels are collected as `labels` on changes.
- `examples/review.intoto.json`.
- Rules for agent reviewers: ACC007 agent approval recorded (`info`, an observation), ACC008
  same-vendor write and review (`high`), ACC009 agent approval lacks required independence
  (`high`) and ACC010 agent approval without signed identity (`warning`). ACC007 and ACC008
  evaluate under every policy; ACC009 and ACC010 only under `agent_review`.
- The opt-in `agent_review` policy block (`satisfies_independence`, `require`,
  `minimum_evidence`, `labels`). When on, a signed agent approval independent of the effective
  author on every required dimension (operator, provider, identity; `instructions` opt-in)
  satisfies ACC001 and ACC003 with a reason that names the policy. Unknown on a required
  dimension never yields a clean result. Default policy behaviour is unchanged.
- Fixtures `agent-review-*` for every case of the agent-reviewer design's worked table; fixture
  directories may carry a `policy.yml`.

### Changed
- **Specification 0.2.** The second form of qualifying approval under `agent_review` (§6.1),
  the independence dimensions (§6.5), ACC007 to ACC010 (§6.2), version compatibility (§12).
  Manifests and the resolved policy are version `0.2`; exports and policies written as `0.1`
  remain valid input. The attestation predicate type is
  `https://noru.tech/spec/ai-change-provenance/v0.2`; the provenance and review documents stay
  at 0.1. Earlier in this release: specification 0.1 revision 3 (§4 merge commit, §7.3
  attestation forms and the verifier's subject check), revision 4 (§3.2 provenance
  attestations, §3.6 evidence strength and pre-verified input, §6.3 evidence minimums) and
  revision 5 (§3.7 review document, signer records, vendors, labels).

## [0.3.1] - 2026-09-19

### Fixed
- The GitHub Action's description is under the Marketplace's 125-character limit, so the action
  can be listed. No functional change.

## [0.3.0] - 2026-09-19

### Added
- A derived evidence tier below declarations: vendor `Co-Authored-By` trailers (built-in registry
  for Claude Code and Copilot, `--agent-trailer EMAIL=AGENT` to extend, `--ignore-trailers` to
  disable) and Agent Trace records (`--agent-trace PATH`) bound to a change's commits by
  `vcs.revision`. Both yield `derived` confidence; the operator is derived only when one human
  account authored every commit. Declarations and account mappings take precedence, and derived
  records naming two agents are not interpreted. Evidence sources `commit_trailer` and
  `agent_trace`; the table marks derived operators.
- Matching `agent-trailer`, `ignore-trailers` and `agent-trace` inputs on the GitHub Action.
- Specification 0.1 revision 2: §3.4 derived evidence, §11 relationship to Agent Trace.

### Changed
- The repository's self-check now installs the published 0.2.0 release.

## [0.2.0] - 2026-09-19

### Added
- `--format in-toto`: an unsigned in-toto Statement v1 whose subjects are the evaluated changes'
  head commits and whose predicate is the manifest, ready for DSSE signing.
- A composite GitHub Action (`action.yml`) that installs a checksum- and attestation-verified
  release, runs `acc pr` on the current pull request, writes SARIF and a job summary, and exposes
  the exit code. This repository runs it on its own pull requests.
- The AI Change Provenance 0.1 specification (`spec/ai-change-provenance.md`), a narrative on why
  account-based four-eyes fails for coding agents (`docs/four-eyes.md`), a control mapping to
  SOC 2, ISO/IEC 27001, PCI DSS, NIST SP 800-53 and SSDF (`docs/control-mapping.md`), a roadmap,
  examples, issue and pull request templates, CODEOWNERS and a citation file.

## [0.1.0] - 2026-09-18

### Added
- Initial `acc` command-line tool: `scan`, `export`, `evaluate`, `validate`, `check` and `pr`, plus
  `completions` and `manpage`.
- Phase 1 public JSON Schemas (`change-events`, `manifest`, `policy`, `provenance`), a forge-neutral
  model and the agent provenance convention.
- Deterministic offline evaluation of ACC001, ACC002, ACC003 and ACC006 with `pass`, `fail`,
  `unknown` and `not_applicable` assessments per change.
- GitHub collection of pull requests, reviews, merges, commit identities and explicit agent
  declarations, over a fixed origin with no redirects and bounded pages and bodies.
- Table, JSON, YAML and SARIF 2.1.0 output; stable finding IDs and a source digest.
- Completeness and unknown assessments, integrity validation and dated dispositions.
- Fixture goldens, CLI tests, loopback GitHub tests, snapshot tests and CI.

[Unreleased]: https://github.com/noru-tech/agent-change-control/compare/v0.8.1...HEAD
[0.8.1]: https://github.com/noru-tech/agent-change-control/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/noru-tech/agent-change-control/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/noru-tech/agent-change-control/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/noru-tech/agent-change-control/compare/v0.5.4...v0.6.0
[0.5.4]: https://github.com/noru-tech/agent-change-control/compare/v0.5.3...v0.5.4
[0.5.3]: https://github.com/noru-tech/agent-change-control/compare/v0.5.2...v0.5.3
[0.5.2]: https://github.com/noru-tech/agent-change-control/compare/v0.5.1...v0.5.2
[0.5.1]: https://github.com/noru-tech/agent-change-control/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/noru-tech/agent-change-control/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/noru-tech/agent-change-control/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/noru-tech/agent-change-control/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/noru-tech/agent-change-control/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/noru-tech/agent-change-control/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/noru-tech/agent-change-control/releases/tag/v0.1.0
