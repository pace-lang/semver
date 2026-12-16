# Changelog

All notable changes to `semver` will be documented in this file.

## [0.1.0] - 2026-12-15

### Added
- Initial release of `semver` (pure Pace, zero native dependencies).
- `SemVer` type with strict SemVer 2.0.0 parsing (`SemVer.parse`), `parseLenient` (optional `v` prefix), precedence comparison (`compareTo`, `lt`, `le`, `gt`, `ge`, `equals`), `isPrerelease`, `isStable`, `bumpMajor`/`bumpMinor`/`bumpPatch`, and `toString()`.
- `VersionReq` type with `VersionReq.parse`, `matches(v: SemVer)`, `any()` (`*`), and `exact(v: SemVer)` supporting `=`, `>`, `>=`, `<`, `<=`, `^` (caret), `~` (tilde), `*` (wildcard), comma-separated AND clauses, and `||` OR clauses.
- Top-level convenience helpers: `parse(s)`, `parseReq(s)`, `satisfies(version, req)`, `compare(a, b)`, and `isValid(s)`.
