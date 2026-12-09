# @developer-overheid-nl/don-checker

## 1.5.1

### Patch Changes

- 8ef142c: Update `@geonovum/standards-checker` to 1.5.2, a dependency maintenance release. The CLI and the web app behave exactly as before;
  the checked requirements and their results don't change.

## 1.5.0

### Minor Changes

- d44c6b4: Add publiccode.yml 0.8 support (now the default publiccode version)

### Patch Changes

- 44a8c1d: Update `@geonovum/standards-checker` to 1.5.1 and `@developer-overheid-nl/adr-rulesets` to 0.2.1. The CLI's top-level
  `--help` now describes the `validate` command and shows example invocations, and an unknown option ends with a hint to run
  `--help`. Both packages now depend on the same OpenLint releases, so one copy of each OpenLint library is installed; the
  checked rules and their results don't change.

## 1.4.0

### Minor Changes

- c75fe6d: Validate with [OpenLint](https://github.com/openlint/openlint) (the `openlint@1.1.2` release) instead of Stoplight
  Spectral, through `@geonovum/standards-checker` 1.5 and `@developer-overheid-nl/adr-rulesets` 0.2. OpenLint is the
  community fork of Spectral and reads the same rulesets, so the ADR requirements don't change. The rulesets and tests now
  import from `@geonovum/standards-checker/openlint/*` instead of the deprecated `spectral/*` subpaths.

  ADR 2.1.0 keeps the inherited OAS rules switched on, and those now come from OpenLint: they link to
  `https://docs.openlint.org/reference/openapi-rules`, and two rules change slightly (`operation-operationId-valid-in-url`
  has a reworded message, and `duplicated-entry-in-enum` matches fewer nodes).

  don-checker now requires Node `^22.18 || >=24.0`, which drops Node 23, matching OpenLint and adr-rulesets 0.2.

## 1.3.1

### Patch Changes

- e890247: Take the ADR versions (ids, status, conformance-class URIs and rulesets) from `adrVersions` in
  `@developer-overheid-nl/adr-rulesets` instead of maintaining them here. don-checker only adds the editor
  example per version and its own warnings; labels and legacy slugs are derived from the version id. The
  CLI and the web UI offer the same versions, labels and legacy slugs as before.

## 1.3.0

### Minor Changes

- 15ff618: Add API Design Rules 2.2.0. It is a final version, so it becomes the default for `--standard adr`
  without `--version` and in the web UI. Pass `--version 2.1.0` to keep validating against 2.1.0.

  The ADR rulesets now follow the linter files Logius publishes per version, so 2.0.2, 2.1.0 and the
  werkversie report different diagnostics than before. For example, 2.1.0 now requires a `/openapi.json`
  path and rejects OpenAPI 3.1 documents, 2.0.2 and 2.1.0 warn about rules that become errors in a later
  version, and werkversie rule codes carry an `nlgov:` prefix.

- f89b9c6: Added publiccode.yml examples to the readme.md
- 3ff156d: ADR rules are now imported from an external npm package.

### Patch Changes

- a595ef6: Add a `Dockerfile` with two targets: `cli` (the default) runs the `don-checker` CLI on a distroless,
  non-root Node image, and `web` serves the web UI with Caddy as a non-root user. See the README's
  "Docker" section for build and run commands.
- cc6d3a4: Update `@geonovum/standards-checker` to 1.4.1. It builds the CLI bundle with tsdown 0.23 and keeps its
  `spectral/rulesets` entry, which the CLI loads at runtime, importable in Node.

## 1.2.1

### Patch Changes

- 4ea2a6f: Update `@geonovum/standards-checker` to 1.4.0, which requires Vitest 5. The change is test tooling
  only. It moves the `toContainViolation` type augmentation onto Vitest 5's `Matchers` interface and
  drops Vitest from the package's own `dependencies`, so the peer range alone decides which Vitest a
  consumer runs. The CLI and the web app behave exactly as before.

## 1.2.0

### Minor Changes

- 276c28b: Drop Node 20 support: `engines.node` is now `>=22.18`, matching `@geonovum/standards-checker`.
  Node 20 reached end-of-life in April 2026. Use Node 22 or 24 to run the CLI.
- Update `@geonovum/standards-checker` to 1.3.0. The CLI now resolves relative external `$ref`s
  (e.g. `"$ref": "./schema.json"`) against the input document's own location instead of the
  working directory, for both file and URL inputs (fixes #82). JSON output gains a `ruleset`
  field carrying the conformance class per diagnostic; `source` now always refers to the file or
  URL the diagnostic lives in.

## 1.1.0

### Minor Changes

- 1ad5c02: Adopt the **Standard → Version** model from `@geonovum/standards-checker`.

  The specs are now version-less standards that each own an ordered list of versions: the ADR
  rulesets are grouped under a single `adr` standard (versions `2.0.2`, `2.1.0`, and the `werkversie`
  draft, defaulting to `2.1.0`), and `publiccode` is its own standard. A single `Standard[]` config
  drives both the web app and the CLI.

  - **CLI:** validate with `--standard <slug>` and optional `--version <id>` (default = the latest
    `final` version). The old `--ruleset <slug>` flag keeps working as a **deprecated** alias that
    warns on stderr and resolves to the equivalent standard/version.
  - **UI:** the header gains a standard selector and an always-visible version selector; the URL anchor
    is `/#/{standard}/{version}` and legacy single-slug URLs redirect to it.
  - Remove the ADR public-consultation (`consultatie` / "Consultatie 2026Q1") version — that
    consultation has finished.

- 1ad5c02: Add publiccode.yml **0.7** support: the `publiccode` standard now offers versions `0.5` and `0.7`
  (default = `0.7`, legacy slugs `publiccode-05` / `publiccode-07`). The 0.7 ruleset validates
  against the publiccode.yml 0.7 schema, including the new `supports` section (`alias:` identifiers
  and URI/URN references), and the 0.5 version-format detection has been tightened to the actual
  `0.2`–`0.5` version range.

### Patch Changes

- 100b2bd: Rename the werkversie draft's legacy slug from `adr` to `adr-werkversie`, so the bare `adr` slug no longer shadows the standard itself: `/#/adr` and `--standard adr` now consistently resolve to the ADR standard's default version (`2.1.0`), and the deprecated `--ruleset adr-werkversie` alias (previously `--ruleset adr`) selects the werkversie draft.
- b833f22: Ship the `publiccode` examples (all versions) as YAML instead of JSON, so opening the
  publiccode.yml standard starts the editor in YAML mode
  ([#55](https://github.com/developer-overheid-nl/don-checker/issues/55)). All examples
  now load verbatim from their checked-in fixture files, so the ADR/OAS examples render
  with the fixtures' own formatting (e.g. short arrays inline).
- 100b2bd: Update `@geonovum/standards-checker` to the final `1.2.0` release (back to a
  caret range now that the pre-release period is over).

## 1.1.0-beta.1

### Patch Changes

- 100b2bd: Rename the werkversie draft's legacy slug from `adr` to `adr-werkversie`, so the bare `adr` slug no longer shadows the standard itself: `/#/adr` and `--standard adr` now consistently resolve to the ADR standard's default version (`2.1.0`), and the deprecated `--ruleset adr-werkversie` alias (previously `--ruleset adr`) selects the werkversie draft.
- b833f22: Ship the `publiccode` examples (all versions) as YAML instead of JSON, so opening the
  publiccode.yml standard starts the editor in YAML mode
  ([#55](https://github.com/developer-overheid-nl/don-checker/issues/55)). All examples
  now load verbatim from their checked-in fixture files, so the ADR/OAS examples render
  with the fixtures' own formatting (e.g. short arrays inline).
- 100b2bd: Update `@geonovum/standards-checker` to the final `1.2.0` release (back to a
  caret range now that the pre-release period is over).

## 1.1.0-beta.0

### Minor Changes

- 1ad5c02: Adopt the **Standard → Version** model from `@geonovum/standards-checker`.

  The specs are now version-less standards that each own an ordered list of versions: the ADR
  rulesets are grouped under a single `adr` standard (versions `2.0.2`, `2.1.0`, and the `werkversie`
  draft, defaulting to `2.1.0`), and `publiccode` is its own standard. A single `Standard[]` config
  drives both the web app and the CLI.

  - **CLI:** validate with `--standard <slug>` and optional `--version <id>` (default = the latest
    `final` version). The old `--ruleset <slug>` flag keeps working as a **deprecated** alias that
    warns on stderr and resolves to the equivalent standard/version.
  - **UI:** the header gains a standard selector and an always-visible version selector; the URL anchor
    is `/#/{standard}/{version}` and legacy single-slug URLs redirect to it.
  - Remove the ADR public-consultation (`consultatie` / "Consultatie 2026Q1") version — that
    consultation has finished.

- 1ad5c02: Add publiccode.yml **0.7** support: the `publiccode` standard now offers versions `0.5` and `0.7`
  (default = `0.7`, legacy slugs `publiccode-05` / `publiccode-07`). The 0.7 ruleset validates
  against the publiccode.yml 0.7 schema, including the new `supports` section (`alias:` identifiers
  and URI/URN references), and the 0.5 version-format detection has been tightened to the actual
  `0.2`–`0.5` version range.
