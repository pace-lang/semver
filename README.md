# semver

Pure-Pace **SemVer 2.0.0** parsing, precedence comparison, bumping, and version requirement (`VersionReq`) matching — zero native dependencies.

## Installation

```bash
pace add semver
```

## Quickstart

```pace
import semver { SemVer, VersionReq, SemVerStringExt, SemVerListExt }

fn main() {
    let v = "1.4.2-rc.1+build.42".toSemVer()!
    println("major=${v.major}, prerelease=${v.isPrerelease()}")

    let req = ">=1.2.0 <2.0.0".toVersionReq()!
    println("matches=${req.matches("1.5.0".toSemVer()!)}")

    let ok = "1.5.0".satisfies("^1.2.0")!
    println("satisfies=${ok}")

    let best = ["1.0.0".toSemVer()!, "1.5.0".toSemVer()!, "2.0.0".toSemVer()!].maxMatching(req)!
    println("best=${best.toString()}")
}
```

## API Overview

### Top-Level Helpers (`import semver`)

- `parse(input: string) -> Result<SemVer, string>` — Strict SemVer 2.0.0 parse.
- `parseReq(input: string) -> Result<VersionReq, string>` — Parse a version requirement expression.
- `satisfies(versionStr: string, reqStr: string) -> Result<bool, string>` — Parse both and test whether `versionStr` satisfies `reqStr`.
- `compare(a: string, b: string) -> Result<int, string>` — Compare two SemVer strings (`-1`, `0`, or `1`).
- `isValid(input: string) -> bool` — Returns `true` if `input` is a valid SemVer 2.0.0 string.

### `SemVer`

- **Construction & Parsing:**
  - `SemVer(major, minor, patch, prerelease = [], build = [])`
  - `SemVer.parse(input: string) -> Result<SemVer, string>` (strict SemVer 2.0.0)
  - `SemVer.parseLenient(input: string) -> Result<SemVer, string>` (trims whitespace and strips optional leading `v`/`V`)
- **Inspection & Comparison (SemVer 2.0.0 §10–11):**
  - `isPrerelease() -> bool`, `isStable() -> bool` (`major > 0` and no pre-release)
  - `compareTo(other: SemVer) -> int` (`-1`, `0`, `1`; build metadata is ignored)
  - `equals(other)`, `lt(other)`, `le(other)`, `gt(other)`, `ge(other)`
  - `toString() -> string`
- **Bumping & Builders:**
  - `bumpMajor()`, `bumpMinor()`, `bumpPatch()` (clear pre-release and build metadata)
  - `core()` (strip pre-release and build metadata, keeping `MAJOR.MINOR.PATCH`)
  - `withPrerelease(ids: List<string>)`, `withBuild(ids: List<string>)`

### `VersionReq`

- `VersionReq.parse(input: string) -> Result<VersionReq, string>`
- `VersionReq.any()` (`*`) and `VersionReq.exact(v: SemVer)` (`=x.y.z`)
- `matches(v: SemVer) -> bool`
- `toString() -> string`

**Supported requirement syntax:**
- **Operators:** `=` (or bare `1.2.3`), `>`, `>=`, `<`, `<=`, `^` (caret: compatible within major, or minor when `0.x`, or patch when `0.0.x`), `~` (tilde: patch-level updates), and `*` wildcards (`*`, `1.*`, `1.2.*`).
- **Combinators:** Comma-separated or space-separated AND clauses (`>=1.2.0, <2.0.0` or `>=1.2.0 <2.0.0`) and `||`-separated OR clauses (`^1.0.0 || ^2.0.0`).
- **Pre-release rule:** Pre-release versions only match an AND clause if at least one comparator in that clause specifies a pre-release tag on the same `(major, minor, patch)` tuple.

### Extensions (`import semver { SemVerStringExt, SemVerExt, SemVerListExt }`)

- **`SemVerStringExt` on `string`:**
  - `toSemVer()`, `toSemVerLenient()`, `toVersionReq()`, `isValidSemVer()`
  - `satisfies(reqStr: string)`, `satisfiesReq(req: VersionReq)`, `compareSemVer(other: string)`
- **`SemVerExt` on `SemVer`:**
  - `satisfies(req: VersionReq) -> bool`, `satisfiesStr(reqStr: string) -> Result<bool, string>`
- **`SemVerListExt` on `List<SemVer>`:**
  - `sorted()`, `sortedDesc()`, `maxVersion()`, `minVersion()`
  - `matching(req: VersionReq)`, `maxMatching(req: VersionReq)`, `minMatching(req: VersionReq)`

## Local Development

Run the unit tests:
```bash
pace check
pace test
```

Run the local example project:
```bash
cd example && pace run
```
