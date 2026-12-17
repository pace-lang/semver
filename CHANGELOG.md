# Changelog

All notable changes to `semver` will be documented in this file.

## [0.2.0] - 2026-12-17

### Added
- **Dart-Style Extensions (`src/extensions.pace`):**
  - `SemVerStringExt` on `string`: `toSemVer()`, `toSemVerLenient()`, `toVersionReq()`, `isValidSemVer()`, `satisfies()`, `satisfiesReq()`, `compareSemVer()`.
  - `SemVerExt` on `SemVer`: `satisfies()`, `satisfiesStr()`.
  - `SemVerListExt` on `List<SemVer>`: `sorted()`, `sortedDesc()`, `maxVersion()`, `minVersion()`, `matching()`, `maxMatching()`, `minMatching()`.
- `SemVer.core()` to strip pre-release and build metadata while keeping `MAJOR.MINOR.PATCH`.
- Support for space-separated AND comparators in `VersionReq.parse` (e.g. `">=1.2.0 <2.0.0"` and `">= 1.2.0 < 2.0.0"`).

### Changed
- **Pace 0.2.0 Compatibility:** Added explicit `export` on public declarations (`SemVer`, `VersionReq`, top-level helpers, and extensions), removed top-level `private` modifiers, and migrated `show` imports to `{ ... }` brace imports.

## [0.1.0] - 2026-12-15

### Added
- Initial release of `semver` (pure Pace, zero native dependencies).
- `SemVer` type with strict SemVer 2.0.0 parsing (`SemVer.parse`), `parseLenient` (optional `v` prefix), precedence comparison (`compareTo`, `lt`, `le`, `gt`, `ge`, `equals`), `isPrerelease`, `isStable`, `bumpMajor`/`bumpMinor`/`bumpPatch`, and `toString()`.
- `VersionReq` type with `VersionReq.parse`, `matches(v: SemVer)`, `any()` (`*`), and `exact(v: SemVer)` supporting `=`, `>`, `>=`, `<`, `<=`, `^` (caret), `~` (tilde), `*` (wildcard), comma-separated AND clauses, and `||` OR clauses.
- Top-level convenience helpers: `parse(s)`, `parseReq(s)`, `satisfies(version, req)`, `compare(a, b)`, and `isValid(s)`.
