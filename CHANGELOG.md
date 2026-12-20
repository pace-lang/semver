# Changelog

All notable changes to `semver` will be documented in this file.

## [1.0.0] - 2026-12-20

First stable release of `semver` (pure Pace, zero native dependencies).

### Fixed
- Removed duplicate `export import extensions` in `src/lib.pace`.
- Support tab-separated (`\t`) AND comparators in `VersionReq.parse()` (e.g. `">=1.2.0\t<2.0.0"`).
- Report `"Missing version after operator"` when stripping `v`/`V` leaves an empty version (e.g. `"^v"`, `">=v"`).

### Changed
- **Performance:** Upgraded `SemVerListExt.sorted()` to a stable O(n log n) merge sort with an insertion-sort cutoff for small lists (`<= 16`).
- Documented exact `(major, minor, patch)` pre-release tuple scoping on `VersionReq`.

### Tests
- Added coverage for tab-separated comparators, bare operator + `v`/`V` prefix errors, overflow/leading-zero edge cases, and merge-sort stability on `> 16` items.

## [0.3.0] - 2026-12-19

### Fixed
- Validate build metadata identifier characters in `VersionReq` comparators (e.g. rejects `>=1.2.3+bad!char`), matching `SemVer.parse()`.

### Changed
- **Performance:** Eliminated per-call `SemVer` allocations in `_Comparator.matches()` by comparing `(major, minor, patch, prerelease)` tuples directly via `_cmpVersionTuple()` and reusing `_comparePrerelease()`.
- Updated `[environment].sdk` to `>=0.3.0` (and `example/pace.toml`), and updated `repository` to `https://github.com/pace-lang/semver`.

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
