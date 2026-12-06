# Changelog

[![SemVer 2.0.0][📌semver-img]][📌semver] [![Keep-A-Changelog 1.0.0][📗keep-changelog-img]][📗keep-changelog]

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog][📗keep-changelog],
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html),
and [yes][📌major-versions-not-sacred], platform and engine support are part of the [public API][📌semver-breaking].
Please file a bug if you notice a violation of semantic versioning.

[📌semver]: https://semver.org/spec/v2.0.0.html
[📌semver-img]: https://img.shields.io/badge/semver-2.0.0-FFDD67.svg?style=flat
[📌semver-breaking]: https://github.com/semver/semver/issues/716#issuecomment-869336139
[📌major-versions-not-sacred]: https://tom.preston-werner.com/2022/05/23/major-version-numbers-are-not-sacred.html
[📗keep-changelog]: https://keepachangelog.com/en/1.0.0/
[📗keep-changelog-img]: https://img.shields.io/badge/keep--a--changelog-1.0.0-FFDD67.svg?style=flat

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.0.6] - 2026-12-05

- TAG: [v1.0.6][1.0.6t]
- COVERAGE: 90.00% -- 36/40 lines in 2 files
- BRANCH COVERAGE: 60.00% -- 6/10 branches in 2 files
- 36.36% documented

### Changed

- [kc] kettle-jem/template: updated 21 project files since the last release:
  - code and tests (1)
  - workflows (20)

## [1.0.5] - 2026-12-05

- TAG: [v1.0.5][1.0.5t]
- COVERAGE: 90.00% -- 36/40 lines in 2 files
- BRANCH COVERAGE: 60.00% -- 6/10 branches in 2 files
- 36.36% documented

### Changed

- [kc] kettle-jem/template: updated 63 project files since the last release:
  - code and tests (2)
  - configuration (1)
  - dependencies (25)
  - documentation (3)
  - other (9)
  - workflows (23)

- kettle-jem-template-20261203-002 - Updated `CODE_OF_CONDUCT.md` and README
  badges from Contributor Covenant 2.1 to Contributor Covenant 3.0.
- kettle-jem-template-20261203-004 - Development Gemfiles now pass
  `relative_paths: true` to `nomono` (`>= 1.1.20`) so sibling `Gemfile.lock`
  PATH remotes stay relative and checkout-independent.
- kettle-jem-template-20261203-006 - Trimmed generated `AGENTS.md` to ~4k
  characters by removing duplicate sections, a hardcoded local path, and
  IDE-specific tool names.
- kettle-jem-template-20261203-007 - Split non-Linux CI lanes (macOS and
  Windows) out of `.github/workflows/current.yml` into `.github/workflows/platforms.yml`
  (with `fail-fast: false` and `Jitujoshi71/soft-fail`) so macOS runner starvation does not turn the Current MRI badge red.

- kettle-jem-template-20261204-001 - Documented the `autoload` library-loading
  convention and the `kettle-jem`-managed `version.rb` `require_relative` exception in `AGENTS.md`.

- kettle-jem-template-20261204-002 - Gated the `AGENTS.md` `autoload` loading
  guidance on Ruby `>= 3.2` (and single-threaded CLIs), recommending eager `require_relative` (`require` on `< 1.9.2`) for multi-threaded `< 3.2` or TruffleRuby libraries.

### Removed

- kettle-jem-template-20261203-005 - Removed retired Tidelift funding links
  and badges; `SECURITY.md` now directs vulnerability reports to GitHub Private
  Vulnerability Reporting.

### Fixed

- kettle-jem-template-20261204-003 - Replaced safe navigation (`spec&.version`) in `gemfiles/modular/style_local.gemfile` with Ruby 2.0-compatible guard clauses so RuboCop-LTS no longer reports `Lint/Syntax` errors on projects targeting Ruby < 2.3.

## [1.0.4] - 2026-11-15

- TAG: [v1.0.4][1.0.4t]
- COVERAGE: 90.00% -- 36/40 lines in 2 files
- BRANCH COVERAGE: 60.00% -- 6/10 branches in 2 files
- 36.36% documented

### Changed

- [kc] kettle-jem/prepare: updated 25 project files:
  - configuration (2)
  - dependencies (23)

- [kc] kettle-jem/template: updated 48 project files:
  - code and tests (2)
  - dependencies (10)
  - documentation (2)
  - other (4)
  - workflows (30)

## [1.0.3] - 2026-10-01

- TAG: [v1.0.3][1.0.3t]
- COVERAGE: 90.00% -- 36/40 lines in 2 files
- BRANCH COVERAGE: 60.00% -- 6/10 branches in 2 files
- 36.36% documented

### Changed

- [kc] kettle-jem/prepare: updated 25 project files:
  - dependencies (25)
- [kc] kettle-jem/template: updated 48 project files:
  - code and tests (3)
  - dependencies (12)
  - other (3)
  - workflows (30)

### Added

- kettle-jem-template-20260913-001 - Templating now also surfaces a review
  entry in `dependency_conflicts.resolve` when a direct development
  dependency doesn't support one or more of this project's declared
  `engines:` and has no template-managed modular home (e.g. `sqlite3` on
  `jruby`). Review each entry and pick a resolution per the project's own
  engine support needs.

## [1.0.2] - 2026-08-06

- TAG: [v1.0.2][1.0.2t]
- COVERAGE: 90.00% -- 36/40 lines in 2 files
- BRANCH COVERAGE: 60.00% -- 6/10 branches in 2 files
- 36.36% documented

### Added

- kettle-jem-template-20260720-005 - README Support & Community links now
  include RubyForum.
- kettle-jem-template-20260726-001 - Projects now include YARD lint
  configuration and documentation dependencies so documentation issues fail
  before generated docs are refreshed.
- kettle-jem-template-20260727-001 - Spec harness documentation now lists the
  RSpec helpers provided by `kettle-test`.

### Changed

- kettle-jem-template-20260716-002 - Gemspecs now ship fewer repository-only
  files, reducing package noise for downstream packagers.
- kettle-jem-template-20260720-002 - Development Gemfiles now use the released
  `tree_sitter_language_pack` gem 1.13.3 or newer by default.
- kettle-jem-template-20260725-002 - Version specs now use `anonymous_loader` to
  cover `version.rb` without redefining constants, or are removed when version
  specs are not managed for the project.
- kettle-jem-template-20260728-001 - Generated Ruby workflows now use clearer
  setup-ruby-flash planning and can prepare appraisal-only jobs without
  installing the main Gemfile bundle.
- kettle-jem-template-20260801-001 - Generated README gem dashboard links now
  use ClickGems instead of BestGems.

### Fixed

- kettle-jem-template-20260720-003 - StructuredMerge Git diff driver config now
  uses the installed `smorg-rb` driver command.
- kettle-jem-template-20260725-001 - Release pull request branches beginning
  with `feature/release` now run JRuby and TruffleRuby workflows.
- kettle-jem-template-20260726-002 - Generated version files now document their
  version namespace and constants, reducing warning-only YARD lint output.
- kettle-jem-template-20260726-003 - Coverage upload steps now treat Coveralls,
  QLTY, and Codecov as optional, so provider outages do not fail CI when local
  coverage thresholds still pass.
- kettle-jem-template-20260728-002 - Generated RuboCop configs now ignore the
  same `gemfiles/vendor/bundle` tree as `.gitignore`, so vendored dependency
  installs are not reported as project lint debt.
- kettle-jem-template-20260728-003 - Generated dep-heads workflows now run
  TruffleRuby jobs with current RubyGems and Bundler, avoiding setup failures
  before the test suite starts.
- kettle-jem-template-20260728-004 - Generated dep-heads workflows now use the
  setup-ruby Bundler install path for direct appraisal Gemfiles, avoiding rv
  lockfile parser failures on Git and path dependencies.
- kettle-jem-template-20260728-005 - VersionGem bootstrap now creates the
  missing canonical version spec when a project only has shim namespace version
  specs.
- kettle-jem-template-20260729-003 - Old-Ruby gems below the VersionGem runtime
  floor now get managed minimal `version.rb` files and anonymous-loader version
  specs without adding `version_gem`.
- kettle-jem-template-20260730-001 - Gemspec package file enumeration now runs
  relative to the gemspec directory, so release package contents stay correct
  even when the gemspec is loaded from another working directory.
- kettle-jem-template-20260801-002 - Generated RSpec helpers now normalize
  managed configuration block bindings structurally, preventing mixed block
  parameter names from producing invalid configuration after a merge.
- kettle-jem-template-20260801-003 - Generated project metadata and
  documentation now normalize configured underscore hostnames to valid
  hyphenated hostnames.
- kettle-jem-template-20260801-004 - Generated organization README logos now
  use GitHub's stable organization avatar endpoint instead of assuming a
  matching Galtzo-hosted asset exists.

- kettle-jem-template-20260802-001 - Devcontainer JSON files now merge as JSONC,
  preserving comments and trailing commas during template updates.

- Restore the source version sequence after RubyGems 1.0.1 was published without a matching source version or tag.

[Unreleased]: https://github.com/galtzo-floss/month-serializer/compare/v1.0.6...HEAD
[1.0.6]: https://github.com/galtzo-floss/month-serializer/compare/v1.0.5...v1.0.6
[1.0.6t]: https://github.com/galtzo-floss/month-serializer/releases/tag/v1.0.6
[1.0.5]: https://github.com/galtzo-floss/month-serializer/compare/v1.0.4...v1.0.5
[1.0.5t]: https://github.com/galtzo-floss/month-serializer/releases/tag/v1.0.5
[1.0.4]: https://github.com/galtzo-floss/month-serializer/compare/v1.0.3...v1.0.4
[1.0.4t]: https://github.com/galtzo-floss/month-serializer/releases/tag/v1.0.4
[1.0.3]: https://github.com/galtzo-floss/month-serializer/compare/v1.0.2...v1.0.3
[1.0.3t]: https://github.com/galtzo-floss/month-serializer/releases/tag/v1.0.3
[1.0.2]: https://github.com/galtzo-floss/month-serializer/compare/b695d99e3ec49fedb1f3a50b3863956b58e7827b...v1.0.2
[1.0.2t]: https://github.com/galtzo-floss/month-serializer/releases/tag/v1.0.2
