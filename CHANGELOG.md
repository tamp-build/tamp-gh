# Changelog

All notable changes to `Tamp.GitHubCli` are documented in this file.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/), and the project follows [Semantic Versioning 2.0.0](https://semver.org/).

Pre-1.0 versions may break public API freely between minor versions.

## [Unreleased]

## [0.2.1] - 2026-12-28 - SetLatest works

### Fixed

- **`GhRelease.Create` with `SetLatest(true)` or `SetLatest(false)` no longer fails, or marks the wrong release as Latest** (#18). The value was passed as a separate argument (`--latest false`). gh takes a value for this flag only in the form `--latest=false`; it read `--latest` as "yes" and the word after it as the name of a file to attach.

  - Normally the target failed with ``no matches found for `false` `` and no release was created. This affected every use of `SetLatest`, also through the `Latest` property.
  - If the working directory had a file named `false`, `SetLatest(false)` created the release **marked Latest**, with that file attached. `SetLatest(true)` with a file named `true` attached that file.

  The wrapper now passes `--latest` or `--latest=false`, as one argument. Builds that do not set `Latest` run the same command as before.

  **After upgrading:** nothing to change in your build script. If you worked around this by leaving `SetLatest` out, you can put it back. If a `SetLatest` build did succeed before, look at that release on GitHub: remove the stray `true` or `false` asset, and for `SetLatest(false)` correct the Latest mark.

### Changed

- **`Tamp.Core` pinned to 1.21.2** (was 1.21.0).

## [0.2.0] - 2026-11-20 - .NET 11 in, .NET 8 and .NET 9 out

### Changed

- **Multi-targets `net10.0;net11.0`** instead of `net8.0;net9.0;net10.0` ([ADR 0015](https://github.com/tamp-build/tamp/blob/main/docs/adr/0015-target-framework-strategy.md)). .NET 11 shipped 2026-11-10 and .NET 8 and .NET 9 reached end of support the same day; the rule is to add a TFM the day a release ships and drop one the day Microsoft ends its support. `global.json` pins SDK 11.0.100.

  **If you target `net8.0` or `net9.0`, stay on the previous version** — this one carries no assets your project can resolve.

- **`Tamp.*` pinned to 1.21.0**, which carries a SARIF fix worth knowing about if this project's output is read as evidence: before 1.21.0, a SARIF result whose scanner omitted `level` was read as `none` — the least severe value — instead of the declared `warning`, on every runtime before net11 ([tamp#166](https://github.com/tamp-build/tamp/issues/166)).

- **Publishing moved to nuget.org trusted publishing (OIDC).** The `tamp_nuget_api_key` org secret expired 2026-11-01 along with every other pre-2026-08-17 nuget.org key. The publish job now mints a short-lived key from its own OIDC token, so there is no long-lived credential to rotate or leak.

## [0.1.2] — 2026-09-27

- Package now ships XML documentation files (`.xml`) alongside the assembly, so consumers get IntelliSense and API docs. (Mirrors [tamp-build/tamp#3](https://github.com/tamp-build/tamp/pull/50).)

## [0.1.1] — 2026-05-11

### Added

- Object-init overloads on every gh CLI wrapper (TAM-161 satellite fanout).
