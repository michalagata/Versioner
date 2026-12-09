# Versioner - Automatic Git-Based Version Management Tool

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**Versioner** is a powerful, Git-history-based versioning tool that automatically manages versions across multiple project types (.NET, Docker, npm, Python, Go, Rust, Java, Helm, and more). It eliminates manual version management by calculating versions from your repository's commit history and timestamps.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Installation](#installation)
- [Version Format](#version-format)
- [Versioning Logic - How It Works](#versioning-logic---how-it-works)
- [Operating Modes](#operating-modes)
  - [Classic Mode (Default)](#classic-mode-default)
  - [MonoRepo Mode](#monorepo-mode)
- [Command-Line Parameters - Complete Reference](#command-line-parameters---complete-reference)
- [Quick Start Examples](#quick-start-examples)
- [Version Override System](#version-override-system)
- [Supported Project Types](#supported-project-types)
- [Extending Versioner: Ecosystem Plugins](#extending-versioner-ecosystem-plugins)
- [Self-Verification, Constellation Mode & Provenance Embedding](#self-verification-constellation-mode--provenance-embedding)
- [Configuration Files](#configuration-files)
- [Troubleshooting](#troubleshooting)

---

## Overview

Versioner automatically generates semantic versions based on:
- **Git commit history** - Build number from commit count in directory or repository
- **Current date/time** - Minor (YYMM) and Patch (day-of-year) from system timestamp
- **Calculated major version** - From year offset (year - 1998) or preserved from existing files
- **Override files** - Manual control via `ProjectOverride.json` when needed

### Why Versioner?

- ✅ **Zero manual version management** - Versions calculated automatically from Git history
- ✅ **Deterministic versioning** - Same commit history = same version, always
- ✅ **Multi-project support** - .NET, Docker, npm, Python, Go, Rust, Java, Helm
- ✅ **Flexible modes** - Per-artifact versions (Classic) or unified versions (MonoRepo)
- ✅ **Override support** - Manual control via `ProjectOverride.json` when needed

---

## Key Features

### Automatic Version Generation
- **Date-based versioning**: Minor from year/month (YYMM format), Patch from day-of-year (DDD format)
- **Commit-based build numbers**: Automatically count commits for build (W) component
- **Timestamp-driven**: Versions reflect when code was written, not manually set
- **No manual intervention**: Just commit code, versions update automatically

### Two Operating Modes
1. **Classic Mode** (default): Each artifact gets its own independent version
   - Version calculated from artifact's directory commit history
   - If `Directory.Build.props` has a version, it serves as read-only base (Major/Minor preserved for all `.csproj`)
   - If no `.props`, each `.csproj` preserves its own Major/Minor from its existing `<Version>` tag
   - If no version exists in a file, all segments are calculated from the algorithm

2. **MonoRepo Mode** (`-m`): All artifacts share one global version
   - Version calculated from repository root commit history
   - Base version priority: `Directory.Build.props` > highest version from `.csproj` files > full calculation
   - Major/Minor from the base are preserved; Patch and Hotfix are calculated
   - One version is written to ALL versioned files
   - `Directory.Build.props` is never modified (read-only base)

### Multi-Platform Support
- **.NET**: `.csproj`, `.nuspec`, `AssemblyInfo.cs` (`Directory.Build.props` is a read-only version base, never modified)
- **Docker**: `Dockerfile`, `docker-compose.yml`
- **JavaScript/TypeScript**: `package.json`
- **Python**: `setup.py`, `pyproject.toml`, `__init__.py`
- **Go**: `go.mod`, version constants
- **Rust**: `Cargo.toml`
- **Java**: `pom.xml`, `build.gradle`
- **Kubernetes/Helm**: `Chart.yaml`, YAML manifests

### Docker ImageTag Generation (NEW)
- **Automatic Docker tag creation** based on git branch and commit
- **Branch-aware tags**: Distinguishes Release (R), Development (D), and Feature (FB) branches
- **Deterministic format**: `(FB|D|R)_REV_(date)_(hour)_(hash)` - same commit = same tag
- **CI/CD ready**: Outputs TeamCity parameters for pipeline integration
- **Traceable**: Includes commit hash and timestamp for easy identification
- **Example**: `FB_REV_20260209_1058_b1f60c67` for feature branches

---

## Installation

### As .NET Global Tool (Recommended)

```bash
# Install
dotnet tool install -g Versioner.Cli

# Update existing installation
dotnet tool update -g Versioner.Cli

# Verify installation
versioner --help
```

### From Source

```bash
git clone https://github.com/anubisworks/Versioner.git
cd Versioner
dotnet build --configuration Release
dotnet pack --configuration Release
dotnet tool install --global --add-source ./DEPLOYMENT/packages Versioner.Cli
```

---

## Version Format

Versioner supports two version formats depending on artifact type:

### 4-Component Format: `X.Y.Z.W` (.NET, NuGet, Java)

```
28.2601.023.114
│  │    │   └─── W (Build): Commit count (114 commits)
│  │    └─────── Z (Patch): Day of year (023 = January 23)
│  └──────────── Y (Minor): Year-Month as YYMM (2601 = January 2026)
└──────────────── X (Major): Year offset (2026 - 1998 = 28) or preserved
```

**Component Calculation:**
- **X (Major)**: Year offset (2026 - 1998 = 28) OR preserved from existing version
- **Y (Minor)**: YYMM format - 4 digits representing year and month (January 2026 → `2601`)
- **Z (Patch)**: Day of year in DDD format (001-366, zero-padded) - January 23 → `023`
- **W (Build)**: Commit count in directory (Classic mode) or repository root (MonoRepo mode)

### 3-Component Format: `X.Y.W` (Docker, npm, Python, Go, Rust)

```
28.2601.114
│  │    └─────── W (Build): Commit count (114 commits)
│  └──────────── Y (Minor): Year-Month as YYMM (2601 = January 2026)
└──────────────── X (Major): Year offset (year - 1998) or preserved
```

**Note**: The Z (Patch/Day) component is **omitted** in 3-component format for compatibility with semantic versioning used by npm, Docker, etc.

**Why different formats?**
- **.NET/Java** use 4-component versions (X.Y.Z.W) natively
- **Docker/npm/Python** use semantic versioning 3-component (X.Y.W) standard
- Versioner automatically adapts format based on artifact type

---

## Versioning Logic - How It Works

### Core Calculation Algorithm

Versioner calculates each version component based on a **priority system**. Understanding this priority is key to controlling how versions are generated.

### Classic Mode - Version Calculation

In Classic Mode, each artifact is versioned **independently** based on its directory's Git history.

#### X (Major) Component Priority:

1. **HIGHEST**: Existing `<Version>` tag value in the file being versioned
   ```xml
   <!-- If this exists, Major=5 is used -->
   <Version>5.1.19.30</Version>
   ```

2. **LOCAL OVERRIDE**: Local `ProjectOverride.json` in artifact directory
   ```json
   // Cli/ProjectOverride.json
   { "Major": 2, "Minor": 0, "Patch": 0, "Hotfix": 0 }
   ```

3. **GLOBAL OVERRIDE**: Global `ProjectOverride.json` in repository root
   ```json
   // /ProjectOverride.json
   { "Major": 1, "Minor": 0, "Patch": 0, "Hotfix": 0 }
   ```

4. **CALCULATED**: Year offset (year - 1998)
   ```
   2026 → 2026 - 1998 = 28
   ```

#### Y (Minor) Component Priority:

1. **HIGHEST**: Existing `<Version>` tag value in file
2. **LOCAL OVERRIDE**: Local `ProjectOverride.json`
3. **GLOBAL OVERRIDE**: Global `ProjectOverride.json`
4. **CALCULATED**: YYMM format from current date
   ```
   January 2026 → 26 (year) + 01 (month) = 2601
   ```

#### Z (Patch) Component Priority:

1. **HIGHEST**: Existing `<Version>` tag value in file
2. **LOCAL OVERRIDE**: Local `ProjectOverride.json`
3. **GLOBAL OVERRIDE**: Global `ProjectOverride.json`
4. **CALCULATED**: Day of year in DDD format
   ```
   January 23 → Day 23 of 365 → 023 (zero-padded)
   March 15 → Day 74 of 365 → 074
   ```

#### W (Build) Component Priority:

1. **ABSOLUTE HIGHEST**: CLI `--definedpatch` parameter
   ```bash
   versioner -w . -z 999
   # Forces W=999, ignoring all other sources
   ```

2. **LOCAL OVERRIDE**: Local `ProjectOverride.json` `Hotfix` field
3. **GLOBAL OVERRIDE**: Global `ProjectOverride.json` `Hotfix` field
4. **CALCULATED**: Commit count in artifact's directory
   ```bash
   # For Cli/Versioner.Cli.csproj:
   git log --oneline -- Cli/ | wc -l
   # → 31 commits in Cli/ directory
   ```

**⚠️ IMPORTANT**: 
- CLI `--definedpatch` sets the **W (Build)** component, NOT Z (Patch)
- This is the **highest priority** override - it ignores all other sources for W component

### Version Preservation Logic

Versioner respects existing version values in project files. The rules apply to **both Classic and MonoRepo modes**.

#### Preservation Rules (X.Y.Z.W = Major.Minor.Patch.Hotfix):

| Existing version in file | Behavior |
|---|---|
| `1.0.0.0` (all segments numeric) | Preserve Major=1, Minor=0; calculate Patch+Hotfix |
| `1.2.0.0` (Major+Minor numeric) | Preserve Major=1, Minor=2; calculate Patch+Hotfix |
| `1.*.*.*` (Major numeric, rest `*`) | Preserve Major=1; calculate Minor+Patch+Hotfix |
| `*.*.*.*` or no version | Calculate all 4 segments from algorithm |

#### Priority Chain:
```
ProjectOverride.json > Directory.Build.props > .csproj own version > full algorithm
```

#### Classic Mode — Base Version Resolution:

1. If `Directory.Build.props` has `<Version>` → used as read-only base for ALL `.csproj` files
   - Major/Minor from `.props` are preserved in every `.csproj`
   - Patch (Z=dayOfYear) and Hotfix (W=commitCount) calculated per `.csproj` directory
2. If no `.props` → each `.csproj` uses its own `<Version>` for preservation
3. If a `.csproj` has no version → all 4 segments calculated from algorithm
4. `Directory.Build.props` is **never modified**

#### MonoRepo Mode — Base Version Resolution:

1. **PRIORITY 1**: `Directory.Build.props` — if it has `<Version>`, use as base
2. **PRIORITY 2**: Highest `<Version>` across all `.csproj` files in the repository
3. **FALLBACK**: No base → calculate everything from repository root git history
4. One version is calculated and written to **all** versioned files
5. `Directory.Build.props` is **never modified** (read-only base)

**Why preserve Major/Minor?**
- Maintains version consistency when a project has an established version line (e.g., v5.x.x)
- Prevents Major from being recalculated each year when it was intentionally set
- Allows teams to control their version scheme via `Directory.Build.props` or per-project `<Version>`

### Commit Counting Logic

#### Classic Mode:
```bash
# Each artifact counts commits in its directory only
git log --oneline -- Cli/ | wc -l      # → 31 commits
git log --oneline -- Core/ | wc -l     # → 59 commits
git log --oneline -- docker/ | wc -l   # → 12 commits

# Results:
# Cli artifact  → X.Y.Z.31
# Core artifact → X.Y.Z.59
# Docker image  → X.Y.12 (3-component format)
```

#### MonoRepo Mode:
```bash
# All artifacts count commits in repository root
git log --oneline | wc -l   # → 114 commits (entire repository)

# Results:
# ALL artifacts → X.Y.Z.114 (or X.Y.114 for 3-component)
```

### version.txt File Behavior

#### Classic Mode:
- **Multiple `version.txt` files**: One in each artifact directory + one in repository root
- **Content**: Each file contains that artifact's calculated version
```
/version.txt                → 28.2601.023.114  (main/solution)
Cli/version.txt             → 1.2601.023.31    (Cli artifact)
Core/version.txt            → 28.2601.023.59   (Core artifact)
docker/version.txt          → 28.2601.12       (Docker image)
```

#### MonoRepo Mode:
- **Single `version.txt` file**: Only in repository root
- **Content**: Global version applied to all artifacts
```
/version.txt  → 28.2601.023.114  (all artifacts use this)
```

**⚠️ IMPORTANT**: `version.txt` is **OUTPUT ONLY** - it's never read as input for version calculation.

### Calculation Examples

#### Example 1: Classic Mode, No Overrides

**Setup:**
- Date: January 23, 2026
- Repository structure:
  ```
  /MyRepo/
    Cli/Versioner.Cli.csproj  (no <Version> tag)
    Core/Versioner.csproj     (no <Version> tag)
  ```
- Commits: Cli/ has 31, Core/ has 59

**Calculation:**
```
X (Major):  2026 - 1998 = 28 (year offset)
Y (Minor):  January 2026 → 2601 (YYMM)
Z (Patch):  January 23 → 023 (day-of-year)
W (Build):  git log count in directory

Result:
  Cli/Versioner.Cli.csproj  → 28.2601.023.31
  Core/Versioner.csproj     → 28.2601.023.59
```

#### Example 2: Classic Mode, With Local Override

**Setup:**
- Date: January 23, 2026
- `Cli/ProjectOverride.json`: `{ "Major": 1, "Minor": 0, "Patch": 0, "Hotfix": 0 }`
- Commits: Cli/ has 31, Core/ has 59

**Calculation:**
```
Cli artifact:
  X (Major):  1 (from local ProjectOverride.json)
  Y (Minor):  2601 (calculated - override has 0)
  Z (Patch):  023 (calculated - override has 0)
  W (Build):  31 (calculated - override has 0)
  Result: 1.2601.023.31

Core artifact:
  X (Major):  28 (calculated - no override)
  Y (Minor):  2601 (calculated)
  Z (Patch):  023 (calculated)
  W (Build):  59 (calculated)
  Result: 28.2601.023.59
```

#### Example 3: MonoRepo Mode, Version Preservation

**Setup:**
- Date: January 23, 2026
- `Directory.Build.props` has `<Version>5.0.0</Version>`
- Repository commits: 114

**Calculation:**
```
X (Major):  5 (preserved from Directory.Build.props)
Y (Minor):  2601 (calculated)
Z (Patch):  023 (calculated)
W (Build):  114 (repository root commit count)

Result: ALL artifacts → 5.2601.023.114
```

#### Example 4: CLI Override

**Setup:**
- Any mode, any date
- Command: `versioner -w . -z 999`

**Calculation:**
```
X, Y, Z: Calculated normally
W (Build): 999 (FORCED by --definedpatch, ignoring all other sources)

Result: X.Y.Z.999
```

---

## Operating Modes

### Classic Mode (Default)

**Characteristics:**
- Each artifact versioned **independently**
- Commit count from **artifact's directory**
- Supports **local** and **global** `ProjectOverride.json`
- Different artifacts can have different versions

**Use when:**
- Components have independent release cycles
- You want commit counts to reflect per-component activity
- Each artifact needs its own versioning strategy
- Repository contains truly independent projects

**Command:**
```bash
versioner -w /path/to/repo -s -l I
```

**Example output:**
```
Cli/Versioner.Cli.csproj  → 1.2601.023.31
Core/Versioner.csproj     → 10.2601.023.59
package.json              → 10.2601.114
Dockerfile                → 10.2601.12
```

### MonoRepo Mode

**Characteristics:**
- All artifacts share **one global version**
- Commit count from **repository root**
- **"Preserve Major"** logic applies
- Only **global** `ProjectOverride.json` used
- Version consistency across all artifacts

**Use when:**
- All components release together as unified product
- Version consistency across artifacts is critical
- Simplified release management is desired
- Single version number represents entire system state

**Command:**
```bash
versioner -w /path/to/repo -m -s -l I
```

**Example output:**
```
All artifacts → 5.2601.023.114
```

### MonoRepo Mode — Independent Per-Artifact Versioning (`--independent-versioning`)

**Opt-in (default OFF, requires `-m`/`--ismonorepo`) — does not affect default MonoRepo behavior.**

**Description**: Changesets-style independent versioning inside MonoRepo mode. Instead of the single
shared repository-wide version, every artifact discovered by the same MonoRepo artifact discovery
(`ArtifactDiscoveryService`) receives its **own** version, computed from the commit history scoped to
**that artifact's own subtree/directory only** — the same per-directory git-height logic Classic mode
already uses, applied per artifact within a MonoRepo-discovered artifact list.

**Characteristics:**
- Each discovered artifact still goes through MonoRepo discovery (one artifact list for the whole repo)
- But each artifact's Build (commit-count) component is computed from **its own directory's** git log,
  not the repository root
- An artifact whose own subtree has no new commits since the last run keeps a **stable** version
- No single repo-root `version.txt` is written (there is no single version to store); instead a
  `version.txt` is written beside each artifact's own directory when `-s`/`--storeversionfile` is used
- `--consistency-check` is skipped (with a warning) in this mode — divergent per-artifact versions are
  the intended behavior, so a single-shared-version consistency check is not meaningful here

**Use when:**
- Repository artifacts are discovered/released together via MonoRepo tooling, but you only want to bump
  the version of the artifact(s) that actually changed (like Changesets in the JS ecosystem)

**Command:**
```bash
versioner -w /path/to/repo -m --independent-versioning -s -l I
```

**Example output** (only `PackageB` changed since its own last commit):
```
PackageA/PackageA.csproj → 28.2608.226.12   (unchanged — no new commits in PackageA/)
PackageB/PackageB.csproj → 28.2608.226.47   (bumped — PackageB/ received new commits)
```

**Notes:**
- Ignored with a warning if passed without `-m`/`--ismonorepo` (harmless no-op, not an error).
- Reuses the existing per-directory git-log scoping (`git log -- "<dir>"`) already used by Classic mode
  for per-directory commit counting — no new git-scanning logic.

---

## Command-Line Parameters - Complete Reference

### Core Parameters (Required and Recommended)

#### `-w, --workingfolder <path>` (REQUIRED)

**Description**: Full path to Git repository root directory.

**Purpose**: Specifies where Versioner should operate. Must be a valid Git repository.

**Usage:**
```bash
# Absolute path
versioner -w /Users/user/projects/MyRepo -s

# Relative path
versioner -w . -s

# Windows path
versioner -w "C:\Projects\MyRepo" -s

# Alternative syntax (colon separator)
versioner -w:/path/to/repo -s
versioner --workingfolder:/path/to/repo -s
```

**Requirements:**
- Path must exist
- Path must be a Git repository root (contains `.git` directory)
- User must have read/write permissions

**Common errors:**
```bash
ERROR: Working folder is not a git repository
→ Solution: Run 'git init' or provide correct repository path

ERROR: WorkingFolder path does not exist
→ Solution: Check path spelling and existence
```

---

#### `-s, --storeversionfile` (RECOMMENDED)

**Description**: Write `version.txt` file(s) to disk containing calculated versions.

**Purpose**: Enables version tracking and is **required for GitHub releases**.

**Usage:**
```bash
# Enable version file storage
versioner -w . -s

# Without this flag, versions are calculated but not saved to disk
versioner -w .
```

**Behavior:**
- **Classic Mode**: Creates `version.txt` in each artifact directory + repository root
- **MonoRepo Mode**: Creates single `version.txt` in repository root only

**When to use:**
- ✅ **Always in production/CI/CD**: Required for release automation
- ✅ **GitHub releases**: Needed to create tags from version.txt
- ✅ **Version tracking**: Provides audit trail of versions
- ❌ **Development testing**: Can be omitted during local testing

**Example version.txt content:**
```
28.2601.023.114
```

**Best practice**:
- Use `-s` in CI/CD pipelines
- Commit `version.txt` to track version history
- Use for GitHub releases, Docker tags, deployment tracking

---

#### `--produceimagetag`

**Description**: Generate Docker ImageTag based on git branch and commit information.

**Purpose**: Create deterministic, traceable Docker image tags for CI/CD pipelines.

**Default value**: `false` (disabled)

**Usage:**
```bash
# Enable ImageTag generation
versioner -w . --produceimagetag

# Combined with other options
versioner -w . --produceimagetag -s
```

**ImageTag Format:**
```
(FB|D|R)_REV_(date)_(hour)_(short_hash)
```

**Branch Type Prefixes:**
- **R** - Release branches (`master`, `main`)
- **D** - Development branches (`devel`, `develop`, `development`)
- **FB** - Feature branches (all other branches)

**Output:**
- TeamCity parameter: `##teamcity[setParameter name='ImageTag' value='...']`
- Environment variable: `VERSIONER_IMAGETAG` is set to the generated tag
- Can be used in Docker build commands

**Examples:**

*Feature Branch:*
```bash
# Branch: feature/new-feature
# Commit: 2026-02-09 10:58:34 (b1f60c67)
versioner -w . --produceimagetag

# Output: ##teamcity[setParameter name='ImageTag' value='FB_REV_20260209_1058_b1f60c67']
# Docker usage: docker build -t myapp:FB_REV_20260209_1058_b1f60c67 .
```

*Development Branch:*
```bash
# Branch: devel
# Commit: 2026-02-09 14:23:45 (a3e5f2d9)
versioner -w . --produceimagetag

# Output: ##teamcity[setParameter name='ImageTag' value='D_REV_20260209_1423_a3e5f2d9']
# Docker usage: docker build -t myapp:D_REV_20260209_1423_a3e5f2d9 .
```

*Release Branch:*
```bash
# Branch: master
# Commit: 2026-02-10 09:15:22 (c8b4a1e3)
versioner -w . --produceimagetag

# Output: ##teamcity[setParameter name='ImageTag' value='R_REV_20260210_0915_c8b4a1e3']
# Docker usage: docker build -t myapp:R_REV_20260210_0915_c8b4a1e3 .
```

**CI/CD Integration:**
```bash
# TeamCity, Jenkins, GitHub Actions
versioner -w . --produceimagetag -s

# Use VERSIONER_IMAGETAG environment variable directly
versioner -w . --produceimagetag -s
docker build -t myapp:${VERSIONER_IMAGETAG} .
docker push myapp:${VERSIONER_IMAGETAG}

# Alternative: extract ImageTag from console output
IMAGE_TAG=$(versioner -w . --produceimagetag | grep 'ImageTag' | cut -d"'" -f4)
docker build -t myapp:${IMAGE_TAG} .
docker push myapp:${IMAGE_TAG}
```

**Benefits:**
- **Deterministic**: Same commit = same tag, always
- **Traceable**: Tag includes commit hash for easy tracking
- **Branch-aware**: Immediately identifies branch type (release/dev/feature)
- **Chronological**: Date and time embedded in tag
- **CI/CD friendly**: Works with TeamCity, Jenkins, GitHub Actions, GitLab CI

**Notes:**
- ImageTag generation uses repository root git information
- Sets `VERSIONER_IMAGETAG` environment variable for downstream use
- Non-fatal errors (continues if git operations fail)
- Case-insensitive branch name matching (`MASTER` = `master` = `Master`)
- Branch names are trimmed (whitespace removed)

---

#### `--produceimagetag-only`

**Description**: Standalone mode — generate Docker ImageTag and set the `VERSIONER_IMAGETAG` environment variable, then exit immediately. No file versioning is performed.

**Purpose**: Quickly obtain an ImageTag for CI/CD pipelines without running the full versioning process.

**Default value**: `false` (disabled)

**Allowed parameters**: Only `-w` (`--workingfolder`) is permitted alongside this flag. Any other parameter causes an immediate exit with code **406**.

**Usage:**
```bash
# Generate ImageTag only (short form)
versioner --produceimagetag-only -w /path/to/repo

# Generate ImageTag only (long form)
versioner --produceimagetag-only --workingfolder=/path/to/repo
```

**Behavior:**
1. Validates that no parameters other than `-w` are present (exit 406 if violated)
2. Validates that `-w` is provided (exit 406 if missing)
3. Resolves the git repository root from the working folder
4. Generates ImageTag using the same logic as `--produceimagetag`
5. Sets the environment variable `VERSIONER_IMAGETAG` to the generated tag
6. Prints the ImageTag to stdout
7. Exits with code **0** (success) — no version files are created or modified

**Output:**
```
ImageTag: FB_REV_20260219_1437_b1ce59f
Environment variable VERSIONER_IMAGETAG set to: FB_REV_20260219_1437_b1ce59f
```

**Exit Codes:**
| Code | Meaning |
|------|---------|
| 0 | Success — ImageTag generated and environment variable set |
| 1 | Error — git operations failed (invalid path, not a repository, etc.) |
| 406 | Parameter violation — forbidden parameters used or `-w` missing |

**Examples:**

*Basic usage:*
```bash
versioner --produceimagetag-only -w .

# Output:
# ImageTag: FB_REV_20260219_1058_b1f60c67
# Environment variable VERSIONER_IMAGETAG set to: FB_REV_20260219_1058_b1f60c67
```

*CI/CD pipeline — use ImageTag directly:*
```bash
# Generate tag and capture from environment variable
versioner --produceimagetag-only -w .
docker build -t myapp:$VERSIONER_IMAGETAG .
docker push myapp:$VERSIONER_IMAGETAG
```

*Invalid usage (rejected with exit 406):*
```bash
# ERROR: -s is not allowed with --produceimagetag-only
versioner --produceimagetag-only -w . -s

# ERROR: -m is not allowed with --produceimagetag-only
versioner --produceimagetag-only -w . -m

# ERROR: missing -w
versioner --produceimagetag-only
```

**Differences from `--produceimagetag`:**

| Feature | `--produceimagetag` | `--produceimagetag-only` |
|---------|---------------------|--------------------------|
| Generates ImageTag | Yes | Yes |
| Sets `VERSIONER_IMAGETAG` env var | Yes | Yes |
| Performs file versioning | Yes (if other params set) | Never |
| Allows other parameters | Yes | Only `-w` |
| Output format | TeamCity service message | Plain text |

**Notes:**
- Uses the same ImageTag generation logic as `--produceimagetag` (branch prefix + date + commit hash)
- The environment variable is set in the current process scope
- No `version.txt` files are created or modified
- No project files (.csproj, package.json, etc.) are touched

---

#### `--add-output-parameters`

**Description**: Switch console output format from `##teamcity` (default) to `##outputparameters` format.

**Purpose**: Enable broader CI/CD compatibility by using generic output parameters format instead of TeamCity-specific Service Messages format.

**Default value**: `false` (disabled - only `##teamcity` format is output)

**Behavior:**
- **`false` (default)**: Only `##teamcity[setParameter ...]` format is output (backward compatible)
- **`true`**: Only `##outputparameters[setParameter ...]` format is output (replaces ##teamcity)

**Usage:**
```bash
# Use generic output format (non-TeamCity CI/CD)
versioner -w . --add-output-parameters

# Combined with other options
versioner -w . --add-output-parameters -s --produceimagetag
```

**Output Format Comparison:**

*Without `--add-output-parameters` (default - TeamCity format):*
```bash
versioner -w .

# Output:
##teamcity[setParameter name='Version.Core' value='1.2026.10.5']
##teamcity[setParameter name='VersionInfo.Core' value='1.2026.10.5+abc1234']
##teamcity[setParameter name='VersionFile.Core' value='1.2026.10.5']
```

*With `--add-output-parameters` (generic format):*
```bash
versioner -w . --add-output-parameters

# Output:
##outputparameters[setParameter name='Version.Core' value='1.2026.10.5']
##outputparameters[setParameter name='VersionInfo.Core' value='1.2026.10.5+abc1234']
##outputparameters[setParameter name='VersionFile.Core' value='1.2026.10.5']
```

**Affected Output Parameters:**

All version-related outputs will use the selected format:
- `Version.*` - Assembly version
- `VersionInfo.*` - Informational version (with metadata)
- `VersionFile.*` - File version
- `env.BuildLabel` - Build label
- `env.ArtifactVersion` - Artifact version
- `env.DockerBuildLabel` - Docker version
- `env.BuildNuspecVersion` - NuGet package version
- `ImageTag` - Docker ImageTag (when using `--produceimagetag`)

**CI/CD Integration Examples:**

*TeamCity (standard - no flag needed):*
```bash
# TeamCity automatically parses ##teamcity format
versioner -w . -s
# Uses: ##teamcity[setParameter name='Version.Core' value='...']
```

*Generic CI/CD (with ##outputparameters format):*
```bash
# Use generic format for non-TeamCity systems
versioner -w . -s --add-output-parameters

# Parse ##outputparameters format
VERSION=$(versioner -w . --add-output-parameters | grep '##outputparameters.*Version\.Core' | cut -d"'" -f4)
echo "Extracted version: ${VERSION}"
```

*GitHub Actions (using both formats):*
```yaml
- name: Calculate Version
  id: version
  run: |
    versioner -w . --add-output-parameters -s
    
    # Parse either format (TeamCity or OutputParameters)
    VERSION=$(grep '##teamcity.*Version\.Core' output.log | cut -d"'" -f4)
    echo "version=${VERSION}" >> $GITHUB_OUTPUT
```

*Jenkins Pipeline:*
```groovy
pipeline {
    stages {
        stage('Version') {
            steps {
                script {
                    // Enable dual-format output
                    sh 'versioner -w . --add-output-parameters -s'
                    
                    // Parse ##outputparameters format
                    def version = sh(
                        script: "grep '##outputparameters.*Version' output.log | cut -d\"'\" -f4",
                        returnStdout: true
                    ).trim()
                    
                    env.BUILD_VERSION = version
                }
            }
        }
    }
}
```

**Use Cases:**

1. **Non-TeamCity CI/CD systems**: Use generic format for CI/CD tools that don't natively support TeamCity Service Messages format (GitHub Actions, Jenkins, GitLab CI, etc.)

2. **Custom tooling**: Organizations with custom build scripts that parse generic output parameter formats

3. **Migration from TeamCity**: Teams migrating from TeamCity to other CI/CD platforms can switch to generic format

4. **Multi-platform builds**: Projects building across multiple CI/CD platforms can choose appropriate format per platform

**Backward Compatibility:**

- **Default behavior unchanged**: Without `--add-output-parameters`, only `##teamcity` format is output (100% backward compatible)
- **TeamCity integration preserved**: Default behavior maintains TeamCity compatibility
- **No breaking changes**: Existing scripts and pipelines continue to work without modification
- **Opt-in only**: Generic format is only used when explicitly requested via CLI flag

**Performance Impact:**
- No performance impact (same number of output lines, just different format prefix)
- No impact on version calculation or file operations
- Safe for all use cases

**Best Practices:**
- Use default behavior (no flag) if working exclusively with TeamCity
- Enable `--add-output-parameters` when:
  - Using non-TeamCity CI/CD systems (GitHub Actions, Jenkins, GitLab CI)
  - Building custom tooling that parses generic parameter format
  - TeamCity-specific format is not required
- Always combine with `-s` flag in CI/CD pipelines for version.txt generation

**Notes:**
- Both formats contain identical values (only the prefix changes: `##teamcity` vs `##outputparameters`)
- Choose based on your CI/CD platform requirements
- Format: `##outputparameters[setParameter name='...' value='...']` (follows same structure as TeamCity format)
- Non-breaking: existing code that parses `##teamcity` format continues to work unchanged

---

#### `--generate-changelog`

**Opt-in (default OFF) — does not affect default CLI behavior.**

**Description**: After a successful versioning run, generate/update `CHANGELOG.md` at the repository root from native [Conventional Commits](https://www.conventionalcommits.org/) since the last commit that touched `CHANGELOG.md` (full history if the file does not exist yet).

**Purpose**: Produce a human-readable, categorized changelog entry automatically, without any external tooling or Node/npm dependency.

**Default value**: `false` (disabled — `CHANGELOG.md` is never created or modified unless this flag is passed)

**Behavior:**
- **`false` (default)**: No changelog is generated. Behavior is 100% identical to running Versioner without this flag.
- **`true`**: After the version calculation completes successfully, Versioner:
  1. Finds the last commit that touched `CHANGELOG.md` (or uses full history if none / file doesn't exist).
  2. Parses each commit subject/body as a Conventional Commit (`type(scope)!: description`, with `BREAKING CHANGE:` / `BREAKING-CHANGE:` body markers).
  3. Groups commits into `### Breaking Changes`, `### Features`, `### Fixes`, `### Other` (only non-empty groups are emitted, in that order).
  4. Inserts a new `## [<version>] - <yyyy-MM-dd>` entry as the newest entry in `CHANGELOG.md` (creating the file with a standard boilerplate header if it doesn't exist yet).
  5. If there are no commits since the last changelog entry, the step is skipped silently (no file write, no error).
- Never crashes the run: if changelog generation fails for any reason, a warning is logged and the process exit code is unaffected (this step runs strictly after the main versioning work has already succeeded).
- Unparseable commit subjects are never dropped — the full raw subject line is preserved under `### Other`.

**Usage:**
```bash
# Generate/update CHANGELOG.md after versioning
versioner -w . -s --generate-changelog
```

**Example generated entry:**
```markdown
## [1.2026.10.5] - 2026-01-15

### Breaking Changes
- **api:** remove legacy v1 endpoints (`a1b2c3d`)
  the /v1/* routes have been removed; use /v2/* instead

### Features
- **auth:** add OAuth2 device-code flow (`e4f5a6b`)

### Fixes
- correct off-by-one error in pagination (`c7d8e9f`)

### Other
- update CI pipeline configuration (`f0a1b2c`)
```

**Notes:**
- Does not use Node.js, npm, or any external changelog-generation package — commits are read via `git log` (the same seam used elsewhere in Versioner) and parsed/formatted with pure, dependency-free C# code.
- Combine with `--stage-for-review` to preview the changelog change together with the version bump before it is applied to the real repository (see below).

---

#### `--stage-for-review` / `--apply-staged`

**Opt-in (default OFF) — does not affect default CLI behavior.**

**Description**: Release-PR-style staging workflow. `--stage-for-review` runs the full versioning pipeline (and, if combined with `--generate-changelog`, the changelog step) against a temporary, throwaway copy of the working tree, then writes only the *changed* files into `<repoRoot>/.versioner-staged/` instead of the real repository — so you can review exactly what would change before committing to it. `--apply-staged` is the companion flag that replays the staged files onto the real repository on explicit request.

**Purpose**: Let CI/CD pipelines or operators preview a version bump (and changelog update) as a reviewable diff — similar to a "release PR" — without any risk of writing to the real repository until explicitly approved via `--apply-staged`.

**Default value**: `false` (disabled — the real repository is versioned directly, exactly as before)

**Behavior:**
- **`false` (default)**: No staging occurs; `versioner` runs exactly as it always has.
- **`--stage-for-review true`**:
  1. Resolves the real repository root, then copies the entire working tree (including `.git`, excluding only build-artifact directories: `bin`, `obj`, `node_modules`, `.vs`, `.vscode`, `.idea`, `TestResults`, `.versioner-staged`) into a temporary directory.
  2. Runs the real, unmodified versioning engine against that temporary copy only — the real repository is never written to by this step.
  3. Diffs every file in the temporary copy against the real repository; any file that is new or has different content is copied into `<repoRoot>/.versioner-staged/<relative-path>`.
  4. Writes `<repoRoot>/.versioner-staged/MANIFEST.json` listing every staged file and whether it was `added` or `modified`, plus the calculated version and a UTC timestamp.
  5. Prints a console summary of every staged file and the exact `--apply-staged` command to run next.
  6. The temporary copy is always deleted afterward, regardless of success or failure.
- **`--apply-staged`** (standalone mode — only `-w`/`--workingfolder` may be combined with it):
  1. Reads `<repoRoot>/.versioner-staged/MANIFEST.json`.
  2. Copies each staged file from `.versioner-staged/<relative-path>` onto the real repository at `<relative-path>`, overwriting as needed.
  3. Prints a summary of applied files. `.versioner-staged/` is left in place afterward for audit/re-apply purposes.
  4. If no staged changes exist (`.versioner-staged/MANIFEST.json` missing), prints a clear error and exits with code `1`.
- `--stage-for-review` and `--apply-staged` are mutually exclusive (exit code `406` if both are passed together).

**`.versioner-staged/` directory layout:**
```
<repoRoot>/
  .versioner-staged/
    MANIFEST.json              # generatedAtUtc, repoVersion, and the list of staged files + action
    TestProject.csproj         # only the files that actually changed, mirroring their real repo path
    version.txt
    CHANGELOG.md                # present only if --generate-changelog was also passed
```

**Usage:**
```bash
# Preview a version bump (and, optionally, the changelog) without touching the real repo
versioner -w . -s --stage-for-review
versioner -w . -s --stage-for-review --generate-changelog

# Review the console summary and the files under .versioner-staged/, then apply:
versioner -w . --apply-staged

# --apply-staged only accepts -w/--workingfolder alongside it (all other flags: exit code 406)
versioner --apply-staged -w /path/to/repo
```

**Notes:**
- The real repository (outside `.versioner-staged/`) is never written to by `--stage-for-review`.
- The versioning engine itself is not duplicated or reimplemented — the exact same `PrimalPerformer` execution path runs against the temporary copy, so the staged preview is byte-for-byte what a real run would produce.
- Combine with `--generate-changelog` to preview the `CHANGELOG.md` update as part of the same staged review.
- **Special files are skipped, never opened.** The working-tree copy (and every other file enumeration: `--verify`, constellation, artifact discovery) copies regular files only. Unix domain sockets, FIFOs (named pipes), character/block devices and dangling symlinks are skipped with a `Skipping <reason>: <path>` warning line; symlinks to directories or special files are skipped too, while live symlinks to regular files are followed and copied. The real entries are left untouched. On Unix this uses an `lstat`/`stat` probe (no `open`), so a FIFO can no longer hang the run. `.versionerignore` still applies only to artifact discovery, not to the copy.

---

#### `-l, --loglevel <level>` (Recommended)

**Description**: Set logging verbosity level.

**Purpose**: Control how much information Versioner outputs during execution.

**Available levels:**
- `V` - **Verbose**: Maximum information (every operation logged)
- `D` - **Debug**: Debugging information (useful for troubleshooting)
- `I` - **Info**: Standard information (default for production)
- `W` - **Warning**: Warnings only
- `E` - **Error**: Errors only
- `F` - **Fatal**: Critical errors only

**Usage:**
```bash
# Info level (recommended for production)
versioner -w . -s -l I

# Verbose (troubleshooting)
versioner -w . -s -l V

# Errors only (silent mode)
versioner -w . -s -l E
```

**Default**: `V` (Verbose) if not specified

**When to use each level:**
- **V (Verbose)**: Troubleshooting issues, understanding what Versioner does
- **D (Debug)**: Development, debugging Versioner itself
- **I (Info)**: Production builds (recommended)
- **W (Warning)**: When you only care about potential problems
- **E (Error)**: Silent mode, only show failures
- **F (Fatal)**: Absolute minimum output

---

### Mode Selection

#### `-m, --ismonorepo`

**Description**: Enable MonoRepo mode (global version for all artifacts).

**Purpose**: Switch from Classic mode (independent versions) to MonoRepo mode (unified version).

**Usage:**
```bash
# Enable MonoRepo mode
versioner -w . -m -s -l I

# Classic mode (default, no flag needed)
versioner -w . -s -l I
```

**Effects when enabled:**
1. All artifacts get **same version number**
2. Commit count from **repository root** (not per-directory)
3. **"Preserve Major"** logic activates
4. Only **global** `ProjectOverride.json` applies
5. Single `version.txt` in repository root

**Incompatible with:**
- Local `ProjectOverride.json` files (ignored in MonoRepo mode)
- `-u` / `--customprojectconfig` when explicitly provided by user

**Example comparison:**

**Classic Mode:**
```bash
versioner -w . -s -l I
# Cli  → 1.2601.023.31
# Core → 10.2601.023.59
```

**MonoRepo Mode:**
```bash
versioner -w . -m -s -l I
# All → 5.2601.023.114
```

---

#### `--independent-versioning`

**Opt-in (default OFF) — does not affect default CLI behavior. Requires `-m`/`--ismonorepo`.**

**Description**: Within MonoRepo mode, compute an independent version per discovered artifact, scoped
to that artifact's own subtree's Git history, instead of one shared repository-wide version. See the
"MonoRepo Mode — Independent Per-Artifact Versioning" subsection under Operating Modes above for full
details.

**Default value**: `false` (disabled — MonoRepo mode computes one shared version, exactly as before)

**Usage:**
```bash
versioner -w . -m --independent-versioning -s -l I
```

**Notes:**
- Has no effect (prints a warning and is ignored) when `-m`/`--ismonorepo` is not also passed.

---

### Version Override Parameters

#### `-z, --definedpatch <number>`

**Description**: Override W (Build) component with specific number.

**Purpose**: **HIGHEST PRIORITY** override for build number, ignoring all other sources.

**Usage:**
```bash
# Set build number to 999
versioner -w . -s -z 999

# Use CI/CD build number
versioner -w . -s -z $BUILD_NUMBER

# TeamCity example
versioner -w . -s -z %build.counter%
```

**Priority:**
```
CLI --definedpatch (HIGHEST)
    ↓ (overrides)
ProjectOverride.json Hotfix field
    ↓ (overrides)
Calculated commit count
```

**⚠️ IMPORTANT**: 
- Sets **W (Build)** component, NOT Z (Patch) - name is historical
- Overrides **everything**: ProjectOverride.json, commit count, existing values
- Use when you need absolute control over build number

**Common use cases:**
- CI/CD integration: Use build server's build number
- Manual release: Set specific build number for release
- Reset build counter: Start from specific number

---

#### `-x, --prereleasesuffix <suffix>`

**Description**: Append suffix to version for pre-release versions.

**Purpose**: Create alpha, beta, or release candidate versions.

**Usage:**
```bash
# Alpha release
versioner -w . -s -x alpha
# Result: 28.2601.023.114-alpha

# Beta with number
versioner -w . -s -x beta.2
# Result: 28.2601.023.114-beta.2

# Release candidate
versioner -w . -s -x rc.1
# Result: 28.2601.023.114-rc.1

# Custom suffix
versioner -w . -s -x preview
# Result: 28.2601.023.114-preview
```

**Valid characters:** Letters, numbers, dots (`.`), hyphens (`-`)

**Common suffixes:**
- `alpha` - Early development
- `beta` - Feature complete, testing phase
- `rc.1`, `rc.2` - Release candidates
- `preview` - Preview releases
- `dev` - Development builds

**SemVer compliance:** Follows semantic versioning pre-release syntax

---

### MonoRepo-Specific Parameters

#### `-p, --projectfile <path>`

**Description**: **MonoRepo only** - Specify .csproj file for base version calculation.

**Purpose**: Enable "Preserve Major" logic using specific project file.

**Usage:**
```bash
# Use specific project as version source
versioner -w . -m -p Cli/Versioner.Cli.csproj -s

# MonoRepo mode required
versioner -w . -m -p Core/Versioner.csproj -s
```

**Behavior:**
- Extracts Major version from specified `.csproj` file
- Preserves that Major for all artifacts
- Only works in MonoRepo mode (`-m` required)

**Incompatible with:**
- `-a` / `--allslnlocations` (mutually exclusive)
- Classic mode (has no effect without `-m`)

**Example:**
```xml
<!-- Cli/Versioner.Cli.csproj -->
<Project>
  <PropertyGroup>
    <Version>1.1.19.30</Version>  <!-- Major=1 preserved -->
  </PropertyGroup>
</Project>
```

```bash
versioner -w . -m -p Cli/Versioner.Cli.csproj -s
# All artifacts → 1.2601.023.114 (Major=1 from Cli project)
```

---

#### `-a, --allslnlocations`

**Description**: **MonoRepo only** - Search for .sln files recursively and select highest version.

**Purpose**: Automatically find and use project with highest existing Major version.

**Usage:**
```bash
# Enable recursive .sln search
versioner -w . -m -a -s

# MonoRepo mode required
versioner -w . -m --allslnlocations -s
```

**Behavior:**
1. Searches repository recursively for `.sln` files
2. Finds all `.csproj` files referenced in solutions
3. Extracts Major version from each project
4. Selects **highest** Major version found
5. Preserves that Major for all artifacts

**Incompatible with:**
- `-p` / `--projectfile` (mutually exclusive)
- Classic mode (has no effect without `-m`)

**Example:**
```
Repository structure:
  Cli/Versioner.Cli.csproj     → Version 1.1.19.30 (Major=1)
  Core/Versioner.csproj        → Version 5.0.0 (Major=5)
  Legacy/Old.csproj            → Version 2.3.4 (Major=2)
```

```bash
versioner -w . -m -a -s
# Selects Major=5 (highest), all artifacts → 5.2601.023.114
```

---

### Parameter Format Support

**All command-line parameters** support both `=` and `:` as value separators:

```bash
# Both formats are equivalent and fully supported:
--parameter=value
--parameter:value

# With quotes (for values containing spaces or special characters):
--parameter="value with spaces"
--parameter:"value with spaces"

# Short form parameters:
-u=config.json
-u:config.json
-u="config.json"
-u:"config.json"
```

**Examples across different parameters:**

```bash
# Configuration repository (all equivalent):
--configuration-repository=https://git.example.com/config.git
--configuration-repository:https://git.example.com/config.git
--configuration-repository="https://git.example.com/config.git"
--configuration-repository:"https://git.example.com/config.git"

# Project file path (all equivalent):
--projectfile=/path/to/project.csproj
--projectfile:/path/to/project.csproj
-p=/path/to/project.csproj
-p:/path/to/project.csproj

# Custom config file (all equivalent):
--customprojectconfig=config.json
--customprojectconfig:config.json
-u=config.json
-u:config.json
```

**Implementation**: The tool automatically normalizes `:` to `=` internally, ensuring consistent behavior across all parameter formats.

---

### Configuration File Parameters

#### `-u, --customprojectconfig <path>`

**Description**: Path to custom project settings configuration file.

**Purpose**: Define which directories contribute to commit count for each project.

**Default value**: `customprojectconfig.json` (in current directory)

**Usage:**
```bash
# Use custom config file
versioner -w . -s -u /path/to/config.json

# Use default location
versioner -w . -s
```

**File format:**
```json
{
  "ProjectSettings": [
    {
      "ProjectName": "Versioner.Cli",
      "Directories": [
        "Cli",
        "Cli/Helper",
        "Shared/Common"
      ]
    },
    {
      "ProjectName": "Versioner.Core",
      "Directories": [
        "Core",
        "Core/Services",
        "Shared/Common"
      ]
    }
  ]
}
```

**Purpose of configuration:**
- Control which directories count toward commit history
- Share code between projects (e.g., "Shared/Common" affects both)
- Fine-tune commit counting for complex repository structures

**⚠️ Behavior in MonoRepo Mode:**
When using MonoRepo mode (`--ismonorepo`), the `-u` parameter is **automatically ignored**:
```bash
versioner -w . -m -u config.json
# WARNING: CustomConfigurationFile (-u/--customprojectconfig) is ignored in MonoRepo mode (--ismonorepo).
#          MonoRepo mode uses per-project configuration discovery. The -u parameter has been cleared.
```

**Note**: MonoRepo mode uses per-project configuration files (ProjectCustomSettings.json) discovered automatically. Global `-u` configuration is incompatible with this approach, so it's silently cleared with a warning.

---

#### `-f, --projectsguidconfig <path>`

**Description**: Path to ProjectGuids.json configuration file.

**Purpose**: Maintain stable project GUIDs across builds (required for SonarQube).

**Default value**: `projectguids.json` (in current directory)

**Usage:**
```bash
# Enable GUID management with custom file
versioner -w . -s -g -f /path/to/projectguids.json

# Use default location
versioner -w . -s -g
```

**File format (auto-managed):**
```json
{
  "Entities": [
    {
      "ProjectHash": "abc123...",
      "ProjectGuid": "{12345678-1234-1234-1234-123456789012}"
    }
  ],
  "StateChanged": false
}
```

**How it works:**
1. Versioner calculates hash of each project file path
2. Looks up corresponding GUID in `projectguids.json`
3. If not found, generates new GUID and saves it
4. Injects GUID into `.csproj` file
5. Updates `projectguids.json` if changed

**Why needed:**
- **SonarQube** requires stable project GUIDs for analysis consistency
- Without this, GUIDs change on every build
- SonarQube treats changed GUID as new project

**⚠️ Must use with `-g` flag:**
```bash
# Correct
versioner -w . -s -g -f projectguids.json

# Incorrect (file ignored)
versioner -w . -s -f projectguids.json  # Missing -g flag
```

---

#### `-g, --setprojectguid`

**Description**: Enable project GUID management in .csproj files.

**Purpose**: Inject and maintain stable GUIDs (required for SonarQube analysis).

**Usage:**
```bash
# Enable GUID management
versioner -w . -s -g

# With custom GUID config file
versioner -w . -s -g -f /path/to/projectguids.json
```

**What it does:**
1. Scans all `.csproj` files
2. Checks if `<ProjectGuid>` exists
3. If missing, generates new GUID or loads from `projectguids.json`
4. Injects `<ProjectGuid>` into `.csproj` file
5. Saves GUID mapping to `projectguids.json`

**Example modification:**
```xml
<!-- Before -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <Version>1.0.0</Version>
  </PropertyGroup>
</Project>

<!-- After (with -g flag) -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <ProjectGuid>{12345678-1234-1234-1234-123456789012}</ProjectGuid>
    <Version>1.2601.023.31</Version>
  </PropertyGroup>
</Project>
```

**When to use:**
- ✅ **SonarQube analysis**: Required for consistent project tracking
- ✅ **Multi-developer teams**: Ensures everyone uses same GUIDs
- ❌ **Simple projects**: Not needed if not using SonarQube

---

### Advanced Parameters

#### `--versionitems <types>`

**Description**: Comma-separated list of artifact types to version.

**Purpose**: Selectively version only specific artifact types, ignoring others.

**Supported types:**
- `dotnet` - .csproj files
- `props` - .props files (e.g., Directory.Build.props)
- `nuget` - .nuspec files
- `npm` - package.json files
- `docker` - Dockerfile, docker-compose.yml
- `python` - setup.py, pyproject.toml, __init__.py
- `go` - go.mod files
- `rust` - Cargo.toml files
- `java` - pom.xml, build.gradle files
- `helm` - Chart.yaml files
- `yaml` - YAML manifest files

**Usage:**
```bash
# Version only .NET projects
versioner -w . -s --versionitems="dotnet"

# Version .NET and Docker
versioner -w . -s --versionitems="dotnet,docker"

# Version npm and Docker
versioner -w . -s --versionitems="npm,docker"

# Multiple types
versioner -w . -s --versionitems="dotnet,nuget,npm,docker,python,go"
```

**Default behavior (no flag):** Versions ALL artifact types found

**Use cases:**
- **Faster builds**: Skip unnecessary artifacts
- **Selective releases**: Version only what you're releasing
- **Testing**: Test versioning of specific artifact types
- **Mixed repositories**: Control which artifacts get versioned

**Example:**
```bash
# Repository contains: .csproj, package.json, Dockerfile, Chart.yaml
# But only version .NET and Docker:
versioner -w . -s --versionitems="dotnet,docker"

# Result: .csproj and Dockerfile versioned, package.json and Chart.yaml untouched
```

---

#### `--versiononlyprops` / `-n`

**Description**: Version only `.props` files, skip `.csproj`.

**Purpose**: Central version management via `Directory.Build.props`. When enabled, Versioner writes the calculated version to `.props` files instead of `.csproj` files. All `.csproj` files then inherit the version from `Directory.Build.props` via MSBuild.

**Usage:**
```bash
# Version only Directory.Build.props, leave .csproj untouched
versioner -w . -s -n

# Combine with other flags
versioner -w . -s -n -l I
```

**Default**: `false` (version `.csproj` files, use `.props` as read-only base)

---

#### `--errors-as-warnings`

**Description**: Treat file validation errors as warnings and continue execution.

**Purpose**: Allow Versioner to continue even if some files are missing or invalid.

**Usage:**
```bash
# Enable error tolerance
versioner -w . -s --errors-as-warnings

# Without flag (default: strict mode)
versioner -w . -s
```

**Behavior difference:**

**Strict mode (default):**
```bash
versioner -w . -s -u nonexistent.json
# ERROR: CustomConfigurationFile (-u) does not exist: nonexistent.json
# Application will exit. Use --errors-as-warnings to treat this as a warning and continue.
# Exit code: 406
```

**Tolerant mode:**
```bash
versioner -w . -s -u nonexistent.json --errors-as-warnings
# WARNING: CustomConfigurationFile (-u) does not exist: nonexistent.json. Ignoring this parameter and continuing.
# Continues with versioning...
# Exit code: 0
```

**When to use:**
- ✅ **Optional config files**: When config files are optional
- ✅ **Development**: Testing without all files present
- ✅ **Gradual migration**: Migrating configuration incrementally
- ❌ **Production**: Should fail fast on errors

**Affected parameters:**
- `-u` / `--customprojectconfig`
- `-f` / `--projectsguidconfig`

---

#### `--configuration-repository <url>`

**Description**: External Git repository URL for centralized configuration files.

**Purpose**: Load `ProjectGuids.json` and `ProjectCustomSettings.json` from external repository.

**Usage:**
```bash
# SSH URL
versioner -w . -m -s \
  --configuration-repository ssh://git@repo.com:7999/config.git

# HTTPS URL
versioner -w . -m -s \
  --configuration-repository https://github.com/org/config.git
```

**How it works:**
1. Clones configuration repository to temporary directory
2. Loads `ProjectGuids.json` from cloned repo
3. Loads `ProjectCustomSettings.json` from cloned repo
4. Uses these configurations for versioning
5. Commits any changes back to configuration repository
6. Cleans up temporary directory

**Additional parameters:**
- `--configuration-branch <branch>` - Branch to use (default: `master`)
- `--default-commit-message <msg>` - Commit message for changes

**Example:**
```bash
versioner -w . -m -s \
  --configuration-repository ssh://git@repo.com:7999/config.git \
  --configuration-branch production \
  --default-commit-message "Updated from build"
```

**Use cases:**
- **Multi-team environments**: Centralized GUID management
- **Shared configurations**: Team-wide versioning policies
- **Audit trail**: Git history of configuration changes
- **Consistency**: Ensure everyone uses same configurations

**⚠️ Effect on -u and -f:**
When `--configuration-repository` is used, `-u` and `-f` parameters are **automatically overridden** with paths from cloned repository. No error occurs even if `-u` or `-f` are explicitly provided.

---

#### `--configuration-branch <branch>`

**Description**: Git branch to use in configuration repository.

**Purpose**: Select which branch to load configurations from.

**Default**: `master`

**Usage:**
```bash
# Use production branch
versioner -w . -m -s \
  --configuration-repository ssh://git@repo.com/config.git \
  --configuration-branch production

# Use development branch
versioner -w . -m -s \
  --configuration-repository ssh://git@repo.com/config.git \
  --configuration-branch develop
```

**⚠️ Requires:** `--configuration-repository` must be specified

---

#### `--default-commit-message <message>`

**Description**: Commit message for configuration repository changes.

**Purpose**: Customize commit message when Versioner updates configuration files.

**Default**: `Auto Commit {timestamp}`

**Usage:**
```bash
versioner -w . -m -s \
  --configuration-repository ssh://git@repo.com/config.git \
  --default-commit-message "Updated by CI/CD build"
```

**⚠️ Requires:** `--configuration-repository` must be specified

---

#### `--webhookurl <url>`

**Description**: Optional webhook URL for notifications.

**Purpose**: Send versioning notifications to external systems (e.g., Slack, Teams, custom endpoints).

**Usage:**
```bash
# Send notifications to webhook
versioner -w . -s --webhookurl https://hooks.example.com/versioning

# With HMAC authentication
versioner -w . -s \
  --webhookurl https://hooks.example.com/versioning \
  --webhooktoken "secret-hmac-key"
```

**Payload example:**
```json
{
  "event": "version_updated",
  "version": "28.2601.023.114",
  "repository": "/path/to/repo",
  "mode": "monorepo",
  "artifacts": 12,
  "timestamp": "2026-01-27T10:30:00Z"
}
```

**Security:** Use `--webhooktoken` for HMAC-SHA256 signature verification

**Behavior:**
- **Success**: Notification sent, Versioner continues normally
- **Failure**: Warning logged, Versioner continues normally (not blocking)

---

#### `--webhooktoken <token>`

**Description**: HMAC secret for webhook signature verification.

**Purpose**: Secure webhook calls with HMAC-SHA256 signature.

**Usage:**
```bash
versioner -w . -s \
  --webhookurl https://hooks.example.com/versioning \
  --webhooktoken "my-secret-hmac-key"
```

**How it works:**
1. Versioner generates HMAC-SHA256 signature of payload
2. Adds signature to `X-Hub-Signature-256` header
3. Webhook receiver verifies signature using same secret
4. Only processes requests with valid signature

**⚠️ Requires:** `--webhookurl` must be specified

---

### Parameter Format Support

Versioner supports multiple parameter formats for flexibility:

```bash
# Equal sign (=)
--workingfolder=/path/to/repo
-w=/path/to/repo

# Colon (:)
--workingfolder:/path/to/repo
-w:/path/to/repo

# Space (short parameters only)
-w /path/to/repo
-l I

# All formats are equivalent and automatically normalized
```

---

## Quick Start Examples

### Example 1: Basic Classic Mode

```bash
cd /path/to/repo
versioner -w . -s -l I
```

**What happens:**
- Each artifact versioned independently
- Versions calculated from directory commit history
- `version.txt` written to each artifact directory
- Info-level logging

**Output:**
```
[INFO] Classic Mode - Independent artifact versioning
[INFO] Cli/Versioner.Cli.csproj → 10.2601.023.31
[INFO] Core/Versioner.csproj → 10.2601.023.59
[INFO] package.json → 10.2601.114
```

---

### Example 2: MonoRepo Mode

```bash
versioner -w . -m -s -l I
```

**What happens:**
- All artifacts get same version
- Version calculated from repository root
- Single `version.txt` in root
- "Preserve Major" logic applies

**Output:**
```
[INFO] MonoRepo Mode - Global repository versioning
[INFO] All artifacts → 5.2601.023.114
```

---

### Example 3: Pre-release Version

```bash
versioner -w . -m -s -x beta -l I
```

**Result:**
```
All artifacts → 28.2601.023.114-beta
```

---

### Example 4: Custom Build Number

```bash
versioner -w . -m -s -z 1234 -l I
```

**Result:**
```
All artifacts → 28.2601.023.1234
```

---

### Example 5: Version Only .NET Projects

```bash
versioner -w . -s --versionitems="dotnet" -l I
```

**What happens:**
- Only `.csproj` files versioned
- Skips `package.json`, `Dockerfile`, etc.

---

### Example 6: With SonarQube GUID Management

```bash
versioner -w . -s -g -f projectguids.json -l I
```

**What happens:**
- Versions all artifacts
- Maintains stable GUIDs in `.csproj` files
- Updates `projectguids.json` with GUID mappings
- Required for consistent SonarQube analysis

---

### Example 7: Tolerant Mode (Continue on Errors)

```bash
versioner -w . -s -u config.json --errors-as-warnings -l I
```

**What happens:**
- If `config.json` doesn't exist: WARNING instead of ERROR
- Continues with versioning using defaults
- Useful for optional configuration files

---

## Version Override System

### ProjectOverride.json Format

A damaged/unparseable copy of this file aborts the run unless `--resilient` is passed (see
[`--resilient`](#--resilient)).

```json
{
  "Major": 1,      // Override X component (0 = don't override)
  "Minor": 0,      // Override Y component (0 = don't override)
  "Patch": 0,      // Override Z component (0 = don't override)
  "Hotfix": 0      // Override W component (0 = don't override)
}
```

**Rules:**
- Value `0` → **Don't override** (use calculated value)
- Value `!= 0` → **Override** with this value
- Wildcard `"*"` → Same as `0` (don't override)

### Override Locations

#### Classic Mode:
1. **Local override**: `<artifact-directory>/ProjectOverride.json`
   - Highest priority for that artifact
   - Used exclusively if exists (global ignored)
2. **Global override**: `/ProjectOverride.json` (repository root)
   - Fallback if no local override
   - Applies to all artifacts without local override

#### MonoRepo Mode:
- **Only global**: `/ProjectOverride.json` (repository root)
- Local overrides **ignored**

### Common Scenarios

#### Scenario 1: Fix Major Version

```json
{
  "Major": 5,
  "Minor": 0,
  "Patch": 0,
  "Hotfix": 0
}
```
**Result**: `5.2601.023.114` (Major=5, rest calculated)

---

#### Scenario 2: Fix Major and Minor

```json
{
  "Major": 2,
  "Minor": 1,
  "Patch": 0,
  "Hotfix": 0
}
```
**Result**: `2.1.023.114` (Major=2, Minor=1, rest calculated)

---

#### Scenario 3: Different Majors per Artifact (Classic Mode)

```bash
# Create local overrides
echo '{"Major": 1, "Minor": 0, "Patch": 0, "Hotfix": 0}' > Cli/ProjectOverride.json
echo '{"Major": 2, "Minor": 0, "Patch": 0, "Hotfix": 0}' > Core/ProjectOverride.json

versioner -w . -s -l I
```

**Result:**
```
Cli/Versioner.Cli.csproj  → 1.2601.023.31
Core/Versioner.csproj     → 2.2601.023.59
```

---

## Supported Project Types

### .NET Projects

**Files**: `.csproj`, `.nuspec`, `AssemblyInfo.cs` (`Directory.Build.props` is read-only version base)

**Version Properties Updated:**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <Version>28.2601.023.114</Version>
    <AssemblyVersion>28.2601.023.114</AssemblyVersion>
    <FileVersion>28.2601.023.114</FileVersion>
    <InformationalVersion>28.2601.023.114+abc123</InformationalVersion>
  </PropertyGroup>
</Project>
```

**NuSpec:**
```xml
<package>
  <metadata>
    <version>28.2601.023.114</version>
  </metadata>
</package>
```

---

### Docker

**Files**: `Dockerfile`, `docker-compose.yml`

**Format**: 3-component (`X.Y.W`)

**Image tags:**
```
my-image:28.2601.114
my-image:28.2601.114-alpha
my-image:latest
```

---

### npm / JavaScript

**Files**: `package.json`

**Format**: 3-component (`X.Y.W`)

```json
{
  "name": "my-package",
  "version": "28.2601.114"
}
```

---

### Python

**Files**: `setup.py`, `pyproject.toml`, `__init__.py`

**Format**: 3-component (`X.Y.W`)

```python
# __init__.py
__version__ = "28.2601.114"

# setup.py
setup(
    name="my-package",
    version="28.2601.114",
)
```

---

### Go

**Files**: `go.mod`, version constants in `.go`

```go
// version.go
const Version = "28.2601.114"
```

---

### Rust

**Files**: `Cargo.toml`

```toml
[package]
name = "my-crate"
version = "28.2601.114"
```

---

### Java

**Files**: `pom.xml`, `build.gradle`

**Format**: 4-component (`X.Y.Z.W`)

```xml
<!-- pom.xml -->
<project>
  <version>28.2601.023.114</version>
</project>
```

---

### Kubernetes / Helm

**Files**: `Chart.yaml`, YAML manifests

**Format**: 3-component (`X.Y.W`)

```yaml
# Chart.yaml
apiVersion: v2
name: my-chart
version: 28.2601.114
appVersion: "28.2601.114"
```

---

## Extending Versioner: Ecosystem Plugins

The 5 built-in ecosystem versioners (Go, Java, Python, Rust, and YAML/Helm — see
[Supported Project Types](#supported-project-types)) all implement a single formal contract:
`IEcosystemVersioner`. At startup, Versioner registers the built-in implementations and then discovers
additional ones by reflection in an optional `plugins/` directory placed next to the `versioner`
executable. This means third parties can add support for a new
ecosystem simply by dropping a compiled `.dll` into that folder — **no registration code, no
recompiling Versioner, no configuration changes required.**

Plugins are unavailable in trimmed builds (`PublishTrimmed=true`): the `plugins/` directory is ignored there.

### The `IEcosystemVersioner` contract

```csharp
namespace AnubisWorks.Tools.Versioner.Interfaces
{
    public interface IEcosystemVersioner
    {
        /// Short, stable identifier for the ecosystem (e.g. "Go", "Python"). Used for logging/registry lookup.
        string EcosystemName { get; }

        /// True when this versioner recognizes the given project file by name and can process it.
        bool CanHandle(string filePath);

        /// Applies the given version (plus build label / git hash context) to the project file at filePath.
        void ApplyVersion(string filePath, string version, string buildLabel, string gitHash);

        /// Reads the current version from the given project file, or null if absent/unparsable.
        string? GetCurrentVersion(string filePath);
    }
}
```

### Example: adding Swift Package Manager support

Below is a minimal, complete, compilable implementation that adds support for `Package.swift`
files. Package it as a class library referencing `AnubisWorks.Tools.Versioner` (for the
`IEcosystemVersioner` interface), build it, and copy the resulting `.dll` into the `plugins/`
folder next to the `versioner` executable — that's the entire integration step.

```csharp
using System.IO;
using System.Text.RegularExpressions;
using AnubisWorks.Tools.Versioner.Interfaces;

namespace MyCompany.Versioner.Plugins.Swift
{
    /// <summary>
    /// Adds Swift Package Manager (Package.swift) support to Versioner.
    /// Drop the compiled DLL into the "plugins/" folder next to the versioner
    /// executable — it is auto-discovered at startup, no registration needed.
    /// </summary>
    public class SwiftPackageVersioner : IEcosystemVersioner
    {
        public string EcosystemName => "Swift";

        public bool CanHandle(string filePath)
            => Path.GetFileName(filePath).Equals("Package.swift", System.StringComparison.OrdinalIgnoreCase);

        public void ApplyVersion(string filePath, string version, string buildLabel, string gitHash)
        {
            var content = File.ReadAllText(filePath);

            // Package.swift does not have a native "version" field, but many projects
            // track one via a marker comment: "// version: X.Y.Z"
            var pattern = @"(//\s*version:\s*)([^\r\n]+)";
            var replacement = $"$1{version}";

            content = Regex.IsMatch(content, pattern)
                ? Regex.Replace(content, pattern, replacement)
                : $"// version: {version}{System.Environment.NewLine}{content}";

            File.WriteAllText(filePath, content);
        }

        public string? GetCurrentVersion(string filePath)
        {
            var content = File.ReadAllText(filePath);
            var match = Regex.Match(content, @"//\s*version:\s*([^\r\n]+)");
            return match.Success ? match.Groups[1].Value.Trim() : null;
        }
    }
}
```

Once the DLL is in `plugins/`, Versioner's `EcosystemVersionerRegistry` picks it
up automatically on the next run, alongside the 5 built-in ecosystem versioners — no further
configuration is required.

---

## Self-Verification, Constellation Mode & Provenance Embedding

Three additional, additive/opt-in capabilities layered on top of the core versioning engine —
none of them change the behavior of a default `versioner` invocation. All three are deterministic,
rule-based, code-only (no LLM/AI-inference component anywhere in Versioner).

---

#### `--verify`

**Opt-in (default OFF) — does not affect default CLI behavior.**

**Description**: Read-only self-verification. Recomputes the version that *should* exist for the
current git HEAD — using the exact same calculation engine as a normal run (`PrimalPerformer`,
run against a throwaway temporary copy of the repository, never the real one) — and compares it
against the version actually recorded in `.versioner-result.json`. Reports a clear PASS/MISMATCH
result and exits accordingly.

**Purpose**: Catch drift or tampering between what git history implies the version should be and
what is actually checked in — e.g. a hand-edited `.versioner-result.json`, a stale result file
from before the last commit, or an out-of-band modification to a version-bearing file.

**Default value**: `false` (disabled — passing `--verify` runs *only* the verification check; no
normal versioning occurs in that invocation)

**Behavior:**
- **`false` (default)**: No verification occurs; `versioner` runs exactly as it always has.
- **`true`**: Instead of versioning the real repository, Versioner:
  1. Resolves the git repository root from `-w`/`--workingfolder`.
  2. Reads `.versioner-result.json` at the repository root. If it does not exist, exits with a
     clear error and code `9` — `--verify` needs a prior recorded run to compare against.
  3. Copies the entire working tree (including `.git`, same exclusions as `--stage-for-review`:
     `bin`, `obj`, `node_modules`, `.vs`, `.vscode`, `.idea`, `TestResults`, `.versioner-staged`)
     (regular files only: sockets, FIFOs, devices and dangling symlinks are skipped with a warning)
     into a temporary directory and runs the real, unmodified versioning engine against that copy
     only — the real repository is **never** written to.
  4. Compares the recomputed version against `.versioner-result.json`'s `rootVersion`.
  5. Prints `VERIFY: PASS — ...` and exits `0` on a match, or `VERIFY: MISMATCH — ...` and exits
     `8` on a mismatch.
  6. The temporary copy is always deleted afterward, regardless of outcome.
- Recomputation reuses the same `-m`/`--versionitems`/`--projectfile`/`--allslnlocations`/
  `--prereleasesuffix`/`--definedpatch`/`--versiononlyprops` flags passed alongside `--verify`, so
  pass `--verify` with the same flags you normally version that repository with.
- For safety, `--setprojectguid` and `--configuration-repository` are always disabled during
  recomputation (they have side effects outside the versioned repository itself — a shared
  project-GUID file or an external config repo — and must never fire during a read-only check);
  neither affects the computed version number.
- **Known scope limit, inherited from Versioner's own preservation design**: the Major.Minor
  (`X.Y`) segments are preserved-from-file by design once set (see
  [Version Preservation Logic](#version-preservation-logic)) — they are not independently
  re-derived from git. The Patch.Hotfix (`Z.W`) segments are **always** recalculated purely from
  git commit history and can never be silently tampered with undetected. `--verify` inherits this
  existing, protected behavior rather than altering it.
- `--verify` cannot be combined with `--stage-for-review`, `--apply-staged`, or
  `--produceimagetag-only` (exit code `406` if combined).

**Usage:**
```bash
# Normal run first (produces .versioner-result.json)
versioner -w . -s

# Later — verify the checked-in version still matches what git history implies
versioner -w . --verify
echo $?   # 0 = match, 8 = mismatch, 9 = no .versioner-result.json to compare against
```

**Notes:**
- Never writes, creates, or modifies any file in the real repository under any outcome.
- The versioning engine itself is not duplicated or reimplemented — the exact same
  `PrimalPerformer` execution path is used to recompute the version.

---

#### `--constellation-manifest`

**Opt-in (default empty) — does not affect default CLI behavior.**

**Description**: Reads a JSON manifest listing sibling repositories and their expected compatible
version ranges, resolves each sibling's current version (read-only), and prints a compatibility
report. Runs *in addition to* the current repository's own normal versioning — it never alters or
gates that flow.

**Purpose**: Give a monorepo-adjacent "constellation" of independently-versioned sibling repos a
lightweight way to see, at versioning time, whether they are still within each other's declared
compatible version ranges — without building a general dependency-resolution engine.

**Default value**: `""` (empty — disabled)

**Manifest schema** (minimal, by design):
```json
{
  "repos": [
    { "path": "../other-service", "minVersion": "28.2600.0.0" },
    { "path": "../shared-lib", "minVersion": "28.2500.0.0", "maxVersion": "28.2699.999.999" }
  ]
}
```
- `path` — required. Resolved **relative to the manifest file's own directory** (not the current
  repository root).
- `minVersion` / `maxVersion` — both optional. Segments are compared numerically
  (`Major.Minor.Patch.Hotfix` or `Major.Minor.Patch`, whichever the sibling uses); a missing bound
  means "no constraint on that side." Pre-release/build-metadata suffixes (`-rc1`, `+abc1234`) are
  stripped before comparison.

**Behavior:**
- **empty (default)**: No constellation check occurs.
- **set**: After the current repository's own versioning completes successfully, for each sibling
  entry:
  1. If the resolved path does not exist, or is not a git repository → status `NOT FOUND`.
  2. Else, reads the sibling's own `.versioner-result.json` if present (no recomputation needed).
  3. Else, computes the sibling's version read-only (same throwaway-temp-copy technique as
     `--verify`), in **Classic mode** by default — for a MonoRepo-mode sibling that has never been
     run with `-m`, run `versioner -m -s` in it once so `.versioner-result.json` exists;
     constellation mode will then read that directly instead of guessing its mode.
  4. Compares the resolved version against `minVersion`/`maxVersion` → `IN RANGE` / `OUT OF RANGE`.
  5. Prints one report line per sibling. Never mutates any sibling repository.
- Never fatal: any failure (bad manifest JSON, missing manifest file, etc.) logs a warning and is
  printed as a non-fatal `CONSTELLATION: WARNING — ...` line; the current repository's own
  versioning result and exit code are unaffected.

**Usage:**
```bash
versioner -w . -s --constellation-manifest=./constellation.json
```

**Example output:**
```
CONSTELLATION: 3 sibling repo(s) checked (manifest: /repo/constellation.json)
  [IN RANGE    ] ../other-service               version=28.2601.10.2 minVersion=28.2600.0.0 maxVersion=(none)
  [OUT OF RANGE] ../shared-lib                  version=27.9912.1.1 minVersion=28.2500.0.0 maxVersion=28.2699.999.999
  [NOT FOUND   ] ../deprecated-service          path does not exist: /deprecated-service
```

**Notes:**
- Genuinely minimal by design: a manifest reader + version comparator + report printer — not a
  general dependency-resolution engine.
- Pure additive read-and-report — never touches the current repository's own versioning flow.

---

#### `--embed-provenance`

**Opt-in (default OFF) — does not affect default CLI behavior.**

**Description**: After a successful versioning run, shells out to the existing
[`scripts/_generateProvenance.sh`](#supply-chain-security) (added in the supply-chain-security
phase — see [Supply Chain Security](#supply-chain-security)) to produce a SLSA/in-toto provenance
statement for the primary versioned project file, then embeds a reference to it into the version
metadata already being written.

**Purpose**: Let a version bump carry a durable, verifiable link to its own provenance statement,
using the exact same `ChangeHash:...,BuildLabel:...` metadata convention Versioner already writes
into the `Description` field of SDK-style `.csproj`/`.props` files.

**Default value**: `false` (disabled)

**Behavior:**
- **`false` (default)**: No provenance statement is generated; behavior is 100% identical to
  running Versioner without this flag.
- **`true`**: After the version calculation completes successfully:
  1. Reads `.versioner-result.json` to identify the primary versioned project file. Requires the
     result file — do not combine with `--no-result-file`.
  2. Shells out to `scripts/_generateProvenance.sh --artifact <project-file> --output
     DEPLOYMENT/provenance/versioning-<shorthash>.intoto.jsonl` (does not duplicate the script's
     logic in C#).
  3. Computes the sha256 of the resulting statement file and records it as a `provenance` block
     (`statementPath`, `sha256`) inside `.versioner-result.json` — this happens for every
     ecosystem, unconditionally.
  4. For `.csproj`/`.props` targets specifically, additionally appends
     `,ProvenanceHash:<sha256>` to the project's existing `<Description>` element — the same field
     that already carries `ChangeHash:<hash>,BuildLabel:<label>` when `HashAsDescription` is
     enabled (the default). Idempotent: skipped if a `ProvenanceHash:` segment is already present.
  5. Never fatal: if the script is missing, fails, or any step errors, a warning is printed and
     logged and the process exit code is unaffected — this step runs strictly after the main
     versioning work has already succeeded, exactly like `--generate-changelog`.

**Usage:**
```bash
versioner -w . -s --embed-provenance
```

**Example resulting `Description` value** (SDK-style `.csproj`, `HashAsDescription` default ON):
```
ChangeHash:a1b2c3d,BuildLabel:28.2601.10.2|ProvenanceHash:9f8e7d6c5b4a3928...
```

**Notes:**
- Never duplicates `_generateProvenance.sh`'s logic — shells out to the existing script, same
  pattern already used elsewhere in this repo for `git` and `gitleaks`.
- Combine with `--generate-changelog` and/or `--stage-for-review` to preview the full set of
  version-bump side effects together.

---

#### `--resilient`

**Opt-in (default OFF) — does not affect default CLI behavior.**

**Description**: If the GUIDs file (`-f`/`--projectsguidconfig`), the project settings file
(`-u`/`--customprojectconfig`), or a `ProjectOverride.json` configuration file is present but
damaged/unparseable (invalid JSON), print a console error identifying the file and the parse
failure, then skip only the functionality that depends on that specific file — instead of
aborting the entire run.

**Purpose**: Let a run complete on whatever legitimate work it can still do (version calculation,
file bumping, etc.) even when one auxiliary configuration file has been corrupted, truncated, or
hand-edited incorrectly, rather than failing the whole CI/CD step over a single bad file.

**Default value**: `false` (disabled — current fail-fast behavior is preserved)

**Behavior:**
- **`false` (default)**: A damaged GUIDs file, project settings file, or `ProjectOverride.json`
  causes the run to abort with `CRITICAL ERROR: <ExceptionType>` and exit code `1` — unchanged
  from current behavior.
- **`true`**: For each of the three files, if it exists but fails to parse:
  1. A red `ERROR (--resilient): ... is damaged and will be skipped: '<path>'` message (with
     reason and disabled effect) is printed to `Console.Error`.
  2. Only that file's functionality is disabled for this run:
     - GUIDs file damaged → GUID-based operations (`-g`/`--setprojectguid`) are turned off, no
       `.csproj`/`.sln` project GUIDs are read or written.
     - Project settings file damaged → the custom per-project directory settings from `-u` are
       ignored (falls back to default commit-counting behavior).
     - `ProjectOverride.json` damaged → that file's Major/Minor/Patch/Hotfix override is ignored
       (version is computed by the normal algorithm instead); a damaged **local**
       `ProjectOverride.json` (Classic mode, artifact directory) falls back to checking the
       **global** `ProjectOverride.json` (repository root) instead of skipping overrides
       entirely.
  3. The rest of the run proceeds normally.

**Usage:**
```bash
versioner -w . -s --resilient -f ./projectguids.json -g -u ./customprojectconfig.json
```

**Notes:**
- Different from `--errors-as-warnings`: that flag tolerates a **missing** `-u`/`-f` file (path
  does not exist at all — checked before `PrimalPerformer.Execute()` even starts). `--resilient`
  tolerates a file that **exists but fails to parse** (checked deeper in the pipeline, at the
  point each file is actually deserialized). The two flags are independent and can be combined.
- `ProjectOverride.json` has no CLI path flag — it is auto-discovered in the artifact directory
  (Classic mode, local override) and/or the repository root (global override); see
  [Version Override System](#version-override-system).

#### `--no-cinfo`

**Type**: Boolean flag
**Default**: `false` (build information is generated)
**Description**: Turns off both outputs described below.

**`CInfo.json`** is written next to each versioned project file and overwritten on every run:

```json
{
  "version": "28.2612.340.5-beta",
  "assemblyVersion": "28.2612.340.5",
  "gitCommit": "6d34b08c0f1a4e7b9d2c3a5f8e1b4d7a9c0e2f13",
  "gitBranch": "master",
  "buildTimeUtc": "2026-12-08T10:15:30.1234567Z"
}
```

- `version` carries the pre-release suffix when one is set; otherwise it equals `assemblyVersion`.
- `gitCommit` and `gitBranch` are empty when git cannot provide them. `gitBranch` is also empty with
  a detached HEAD, which is common on CI agents.
- No file is written for Dockerfiles, `.props` files or YAML files other than a Helm `Chart.yaml`.
  A directory with several project files gets one `CInfo.json`.
- The build time changes on every run, so add `CInfo.json` to `.gitignore` unless you want it
  committed.
- `--stage-for-review` stages the file like any other change; `--verify` writes nothing.

**Legacy AssemblyInfo**: a non-SDK-style `.csproj` without `AssemblyInfo.cs` or
`Properties/AssemblyInfo.cs` gets `Properties/AssemblyInfo.cs` and the matching `Compile` item.
A project that already compiles an `AssemblyInfo.cs` from another location is left alone.
SDK-style projects never get this file, because the SDK generates the attributes itself.

```bash
versioner -w . -s --no-cinfo
```

#### `--cinfo-ts-file`

**Type**: String (a plain file name, no path)
**Default**: `assemblyinfo.ts`
**Description**: Name of the TypeScript build information file that Versioner keeps up to date in
Angular projects. It is part of the build information of `--no-cinfo`, so `--no-cinfo` turns it off too.

A project counts as Angular when its folder, or a `ClientApp` folder next to the project file, has an
`angular.json` or a `package.json` that mentions `@angular/core`.

- **Existing file**: the file is searched under the Angular root (case-insensitive name;
  `node_modules`, `dist`, `.angular`, `bin`, `obj`, `.git` and nested projects with their own
  `package.json` are skipped). When it contains `class CIInfo`, only the values are replaced; the
  quote style and everything else in the file stay as they are. A file with that name but no
  `class CIInfo` is left alone.
- **No file**: `src/<name>` is created from the template below.
- The commit is the first six characters of `HEAD`, or `000000` when git cannot provide it.
  `Description` comes from `description` in the project's `package.json` (empty when absent).

```ts
export class CIInfo {
  Commit: string = '6d34b0';
  BuildLabel: string = 'REV_20261209_1055_6d34b0';
  Description: string = 'Web client';
  AssemblyVersion: string = '28.2612.340.5';
  FileVersion: string = '28.2612.340.5';
  InformationalVersion: string = '28.2612.340.5-beta';
}
```

The command line option wins over the built-in default (`VersioningBaseConfiguration.CInfoTsFile`).
Versioner no longer reads a general configuration file, so there is no file-based setting for it. A
name with a path separator, `.` or `..` is refused with a warning (`CInfo.json` is still written).
The older `CommitInformation` file written by the `ClientApp/src/assemblyinfo.ts` rule is not touched
once the file contains `class CIInfo`.

```bash
versioner -w . -s --cinfo-ts-file=buildinfo.ts
```

---

## Configuration Files

### CustomProjectSettings.json

**Purpose**: Define which directories contribute to commit count for each project.

**Location**: Repository root or path specified via `-u`

A damaged/unparseable copy of this file aborts the run unless `--resilient` is passed (see
[`--resilient`](#--resilient)).

**Format:**
```json
{
  "ProjectSettings": [
    {
      "ProjectName": "Versioner.Cli",
      "Directories": [
        "Cli",
        "Cli/Helper",
        "Shared/Common"
      ]
    },
    {
      "ProjectName": "Versioner.Core",
      "Directories": [
        "Core",
        "Core/Services",
        "Shared/Common"
      ]
    }
  ]
}
```

**Use case:**
- Share code between projects (e.g., "Shared/Common")
- Both projects count commits in shared directory
- Fine-tune commit counting for complex structures

---

### ProjectGuids.json

**Purpose**: Maintain stable project GUIDs (auto-managed by Versioner).

**Location**: Repository root or path specified via `-f`

A damaged/unparseable copy of this file aborts the run unless `--resilient` is passed (see
[`--resilient`](#--resilient)).

**Format (auto-generated):**
```json
{
  "Entities": [
    {
      "ProjectHash": "abc123def456...",
      "ProjectGuid": "{12345678-1234-1234-1234-123456789012}"
    }
  ],
  "StateChanged": false
}
```

**⚠️ Do not edit manually** - Versioner manages this file automatically when `-g` flag is used.

---

## CI/CD Integration Examples

Versioner integrates seamlessly with all major CI/CD platforms. Below are production-ready examples for TeamCity and Azure DevOps.

### TeamCity

**Build Configuration:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<build-type>
  <name>Versioner Build</name>
  <description>Build, version, test, and publish Versioner artifacts</description>
  
  <parameters>
    <param name="system.BuildCounter" value="%build.counter%" />
  </parameters>
  
  <build-runners>
    <!-- Step 1: Install Versioner CLI tool -->
    <runner id="install_versioner" name="Install Versioner" type="simpleRunner">
      <parameters>
        <param name="script.content"><![CDATA[
#!/bin/bash
set -e
dotnet tool install --global Versioner.Cli --version 28.2601.* || dotnet tool update --global Versioner.Cli
        ]]></param>
        <param name="teamcity.step.mode" value="default"/>
        <param name="use.custom.script" value="true"/>
      </parameters>
    </runner>
    
    <!-- Step 2: Version Artifacts (MonoRepo mode) -->
    <runner id="version_artifacts" name="Version Artifacts" type="simpleRunner">
      <parameters>
        <param name="script.content"><![CDATA[
#!/bin/bash
set -e

# MonoRepo mode with TeamCity build counter
versioner -w . -m -s -l I -z %system.BuildCounter%

# Verify version.txt was created
if [[ ! -f "version.txt" ]]; then
  echo "ERROR: version.txt not created!"
  exit 1
fi

# Read and publish version
VERSION=$(cat version.txt)
echo "##teamcity[setParameter name='env.VERSION' value='$VERSION']"
echo "##teamcity[buildNumber '$VERSION']"
echo "Version: $VERSION"
        ]]></param>
        <param name="teamcity.step.mode" value="default"/>
        <param name="use.custom.script" value="true"/>
      </parameters>
    </runner>
    
    <!-- Step 3: Restore Dependencies -->
    <runner id="restore" name="Restore Dependencies" type="dotnet">
      <parameters>
        <param name="dotnet-command" value="restore"/>
        <param name="dotnet-paths" value="**/*.csproj"/>
      </parameters>
    </runner>
    
    <!-- Step 4: Build Solution -->
    <runner id="build" name="Build Solution" type="dotnet">
      <parameters>
        <param name="dotnet-command" value="build"/>
        <param name="dotnet-args" value="--configuration Release --no-restore"/>
        <param name="dotnet-paths" value="*.sln"/>
      </parameters>
    </runner>
    
    <!-- Step 5: Run Tests -->
    <runner id="test" name="Run Tests" type="dotnet">
      <parameters>
        <param name="dotnet-command" value="test"/>
        <param name="dotnet-args" value="--configuration Release --no-build --logger:trx"/>
        <param name="dotnet-paths" value="**/*Tests.csproj"/>
      </parameters>
    </runner>
    
    <!-- Step 6: Pack NuGet Package -->
    <runner id="pack" name="Pack NuGet" type="dotnet">
      <parameters>
        <param name="dotnet-command" value="pack"/>
        <param name="dotnet-args" value="--configuration Release --no-build --output ./artifacts"/>
        <param name="dotnet-paths" value="Core/Versioner.csproj"/>
      </parameters>
    </runner>
    
    <!-- Step 7: Publish Artifacts -->
    <runner id="publish_artifacts" name="Publish Artifacts" type="simpleRunner">
      <parameters>
        <param name="script.content"><![CDATA[
#!/bin/bash
set -e

# Publish artifacts to TeamCity
echo "##teamcity[publishArtifacts 'version.txt']"
echo "##teamcity[publishArtifacts 'artifacts/*.nupkg']"
echo "##teamcity[publishArtifacts 'README.md']"
        ]]></param>
        <param name="teamcity.step.mode" value="default"/>
        <param name="use.custom.script" value="true"/>
      </parameters>
    </runner>
  </build-runners>
  
  <artifact-dependencies>
    <artifact-dependency id="version_file">
      <source-buildTypeId>Versioner_Build</source-buildTypeId>
      <revisionRule name="lastSuccessful" revision="latest.lastSuccessful"/>
      <artifact sourcePath="version.txt" targetPath="."/>
      <artifact sourcePath="artifacts/*.nupkg" targetPath="./artifacts"/>
      <artifact sourcePath="README.md" targetPath="."/>
    </artifact-dependency>
  </artifact-dependencies>
  
  <vcs-settings>
    <vcs-entry-ref root-id="Versioner_GitRoot"/>
  </vcs-settings>
  
  <triggers>
    <build-trigger id="vcsTrigger" type="vcsTrigger">
      <parameters>
        <param name="enableQueueOptimization" value="true"/>
        <param name="quietPeriodMode" value="DO_NOT_USE"/>
      </parameters>
    </build-trigger>
  </triggers>
</build-type>
```

**Classic Mode Example (Independent Artifact Versions):**

```bash
#!/bin/bash
set -e

# Classic mode - each artifact gets its own version
versioner -w . -s -l I

# Versioner creates multiple version.txt files:
# - /version.txt (solution level)
# - Cli/version.txt (CLI artifact)
# - Core/version.txt (Core library)

# Read versions
SOLUTION_VERSION=$(cat version.txt)
CLI_VERSION=$(cat Cli/version.txt)
CORE_VERSION=$(cat Core/version.txt)

# Publish as TeamCity parameters
echo "##teamcity[setParameter name='env.SOLUTION_VERSION' value='$SOLUTION_VERSION']"
echo "##teamcity[setParameter name='env.CLI_VERSION' value='$CLI_VERSION']"
echo "##teamcity[setParameter name='env.CORE_VERSION' value='$CORE_VERSION']"

# Use in build
echo "##teamcity[buildNumber '$SOLUTION_VERSION']"
```

---

### Azure DevOps

**azure-pipelines.yml:**

```yaml
trigger:
  branches:
    include:
      - main
      - develop
  paths:
    include:
      - src/**
      - Core/**
      - Cli/**

variables:
  buildConfiguration: 'Release'
  dotnetVersion: '8.0.x'
  # Azure DevOps provides $(Build.BuildNumber) automatically

pool:
  vmImage: 'ubuntu-latest'

stages:
  - stage: Version
    displayName: 'Version Artifacts'
    jobs:
      - job: VersionJob
        displayName: 'Calculate Version'
        steps:
          - checkout: self
            fetchDepth: 0  # Full Git history for commit counting
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '$(dotnetVersion)'
          
          - script: |
              dotnet tool install --global Versioner.Cli --version 28.2601.* || dotnet tool update --global Versioner.Cli
            displayName: 'Install Versioner CLI'
          
          - script: |
              # MonoRepo mode with Azure DevOps build number
              versioner -w $(Build.SourcesDirectory) -m -s -l I -z $(Build.BuildNumber)
              
              # Verify version.txt was created
              if [[ ! -f "version.txt" ]]; then
                echo "##vso[task.logissue type=error]version.txt not created!"
                exit 1
              fi
              
              # Read version
              VERSION=$(cat version.txt)
              echo "Calculated version: $VERSION"
              
              # Publish version as pipeline variable
              echo "##vso[task.setvariable variable=VERSION;isOutput=true]$VERSION"
              
              # Update build number
              echo "##vso[build.updatebuildnumber]$VERSION"
            displayName: 'Version Artifacts'
            name: versionStep
          
          - publish: $(Build.SourcesDirectory)/version.txt
            artifact: version
            displayName: 'Publish version.txt'

  - stage: Build
    displayName: 'Build All Platforms'
    dependsOn: Version
    variables:
      VERSION: $[ stageDependencies.Version.VersionJob.outputs['versionStep.VERSION'] ]
    jobs:
      - job: BuildLinux
        displayName: 'Build Linux x64'
        pool:
          vmImage: 'ubuntu-latest'
        steps:
          - checkout: self
            fetchDepth: 0
          
          - download: current
            artifact: version
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '$(dotnetVersion)'
          
          - script: |
              dotnet restore
            displayName: 'Restore Dependencies'
          
          - script: |
              dotnet build --configuration $(buildConfiguration) --no-restore
            displayName: 'Build Solution'
          
          - script: |
              dotnet test --configuration $(buildConfiguration) --no-build --logger trx --results-directory $(Build.ArtifactStagingDirectory)/TestResults
            displayName: 'Run Tests'
          
          - script: |
              dotnet publish Cli/Versioner.Cli.csproj \
                --configuration $(buildConfiguration) \
                --runtime linux-x64 \
                --self-contained true \
                --output $(Build.ArtifactStagingDirectory)/linux-x64 \
                -p:PublishSingleFile=true \
                -p:IncludeNativeLibrariesForSelfExtract=true
            displayName: 'Publish Linux x64'
          
          - publish: $(Build.ArtifactStagingDirectory)/linux-x64
            artifact: Versioner-linux-x64
            displayName: 'Publish Linux Artifacts'
          
          - task: PublishTestResults@2
            displayName: 'Publish Test Results'
            inputs:
              testResultsFormat: 'VSTest'
              testResultsFiles: '**/*.trx'
              searchFolder: '$(Build.ArtifactStagingDirectory)/TestResults'

      - job: BuildMacOS
        displayName: 'Build macOS x64'
        pool:
          vmImage: 'macos-latest'
        steps:
          - checkout: self
            fetchDepth: 0
          
          - download: current
            artifact: version
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '$(dotnetVersion)'
          
          - script: |
              dotnet restore
            displayName: 'Restore Dependencies'
          
          - script: |
              dotnet build --configuration $(buildConfiguration) --no-restore
            displayName: 'Build Solution'
          
          - script: |
              dotnet publish Cli/Versioner.Cli.csproj \
                --configuration $(buildConfiguration) \
                --runtime osx-x64 \
                --self-contained true \
                --output $(Build.ArtifactStagingDirectory)/osx-x64 \
                -p:PublishSingleFile=true \
                -p:IncludeNativeLibrariesForSelfExtract=true
            displayName: 'Publish macOS x64'
          
          - publish: $(Build.ArtifactStagingDirectory)/osx-x64
            artifact: Versioner-osx-x64
            displayName: 'Publish macOS Artifacts'

      - job: BuildWindows
        displayName: 'Build Windows x64'
        pool:
          vmImage: 'windows-latest'
        steps:
          - checkout: self
            fetchDepth: 0
          
          - download: current
            artifact: version
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '$(dotnetVersion)'
          
          - script: |
              dotnet restore
            displayName: 'Restore Dependencies'
          
          - script: |
              dotnet build --configuration Release --no-restore
            displayName: 'Build Solution'
          
          - script: |
              dotnet publish Cli/Versioner.Cli.csproj ^
                --configuration Release ^
                --runtime win-x64 ^
                --self-contained true ^
                --output $(Build.ArtifactStagingDirectory)/win-x64 ^
                -p:PublishSingleFile=true ^
                -p:IncludeNativeLibrariesForSelfExtract=true
            displayName: 'Publish Windows x64'
          
          - publish: $(Build.ArtifactStagingDirectory)/win-x64
            artifact: Versioner-win-x64
            displayName: 'Publish Windows Artifacts'

  - stage: Package
    displayName: 'Package NuGet'
    dependsOn: Build
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    variables:
      VERSION: $[ stageDependencies.Version.VersionJob.outputs['versionStep.VERSION'] ]
    jobs:
      - job: PackageJob
        displayName: 'Create NuGet Package'
        steps:
          - checkout: self
            fetchDepth: 0
          
          - download: current
            artifact: version
          
          - task: UseDotNet@2
            displayName: 'Install .NET SDK'
            inputs:
              packageType: 'sdk'
              version: '$(dotnetVersion)'
          
          - script: |
              dotnet pack Core/Versioner.csproj \
                --configuration $(buildConfiguration) \
                --output $(Build.ArtifactStagingDirectory) \
                -p:PackageVersion=$(VERSION)
            displayName: 'Pack NuGet Package'
          
          - publish: $(Build.ArtifactStagingDirectory)
            artifact: NuGetPackages
            displayName: 'Publish NuGet Packages'

  - stage: Release
    displayName: 'Create GitHub Release'
    dependsOn: 
      - Version
      - Build
      - Package
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    variables:
      VERSION: $[ stageDependencies.Version.VersionJob.outputs['versionStep.VERSION'] ]
    jobs:
      - job: GitHubRelease
        displayName: 'Publish to GitHub'
        steps:
          - checkout: self
            fetchDepth: 0
          
          - download: current
            artifact: Versioner-linux-x64
          - download: current
            artifact: Versioner-osx-x64
          - download: current
            artifact: Versioner-win-x64
          - download: current
            artifact: NuGetPackages
          - download: current
            artifact: version
          
          - script: |
              # Copy version.txt and README.md to artifacts
              cp $(Pipeline.Workspace)/version/version.txt $(Build.ArtifactStagingDirectory)/
              cp README.md $(Build.ArtifactStagingDirectory)/
              
              # Create platform archives
              cd $(Pipeline.Workspace)/Versioner-linux-x64
              tar -czf $(Build.ArtifactStagingDirectory)/Versioner-linux-x64.tar.gz *
              
              cd $(Pipeline.Workspace)/Versioner-osx-x64
              tar -czf $(Build.ArtifactStagingDirectory)/Versioner-osx-x64.tar.gz *
              
              cd $(Pipeline.Workspace)/Versioner-win-x64
              zip -r $(Build.ArtifactStagingDirectory)/Versioner-win-x64.zip *
            displayName: 'Prepare Release Artifacts'
          
          - task: GitHubRelease@1
            displayName: 'Create GitHub Release'
            inputs:
              gitHubConnection: 'GitHub-Connection'  # Configure in Azure DevOps
              repositoryName: '$(Build.Repository.Name)'
              action: 'create'
              target: '$(Build.SourceVersion)'
              tagSource: 'userSpecifiedTag'
              tag: 'R-$(VERSION)'
              title: 'Release $(VERSION)'
              releaseNotesSource: 'inline'
              releaseNotesInline: |
                ## Versioner Release $(VERSION)
                
                Automated release from Azure DevOps Pipeline.
                
                ### Artifacts:
                - Linux x64: `Versioner-linux-x64.tar.gz`
                - macOS x64: `Versioner-osx-x64.tar.gz`
                - Windows x64: `Versioner-win-x64.zip`
                - NuGet Package: `Versioner.$(VERSION).nupkg`
                
                ### Changes:
                See CHANGELOG.md for details.
              assets: |
                $(Build.ArtifactStagingDirectory)/*.tar.gz
                $(Build.ArtifactStagingDirectory)/*.zip
                $(Build.ArtifactStagingDirectory)/*.nupkg
                $(Build.ArtifactStagingDirectory)/version.txt
                $(Build.ArtifactStagingDirectory)/README.md
              isDraft: false
              isPreRelease: false
              addChangeLog: true
```

**Classic Mode for Azure DevOps:**

```yaml
# For Classic Mode (independent versions per artifact):
- script: |
    # Classic mode - no -m flag
    versioner -w $(Build.SourcesDirectory) -s -l I
    
    # Read individual versions
    SOLUTION_VERSION=$(cat version.txt)
    CLI_VERSION=$(cat Cli/version.txt)
    CORE_VERSION=$(cat Core/version.txt)
    
    # Publish as pipeline variables
    echo "##vso[task.setvariable variable=SOLUTION_VERSION;isOutput=true]$SOLUTION_VERSION"
    echo "##vso[task.setvariable variable=CLI_VERSION;isOutput=true]$CLI_VERSION"
    echo "##vso[task.setvariable variable=CORE_VERSION;isOutput=true]$CORE_VERSION"
    
    echo "Solution: $SOLUTION_VERSION"
    echo "CLI: $CLI_VERSION"
    echo "Core: $CORE_VERSION"
  displayName: 'Version Artifacts (Classic Mode)'
  name: versionStep
```

### Key Integration Points

**Both platforms support:**
- ✅ MonoRepo mode with unified versioning
- ✅ Classic mode with per-artifact versions
- ✅ Build counter integration (`-z` parameter)
- ✅ Multi-platform builds (Linux, macOS, Windows)
- ✅ Artifact publishing (version.txt, README.md, binaries)
- ✅ Test execution with results publishing
- ✅ GitHub release creation
- ✅ NuGet package publishing

**Best practices:**
1. Always use full Git history (`fetchDepth: 0` / deep clone)
2. Publish `version.txt` as artifact for downstream jobs
3. Include README.md in release artifacts
4. Verify version calculation before build
5. Use build counter for reproducible versions

---

## Troubleshooting

### Issue 1: "Working folder is not a git repository"

**Cause**: Specified path is not a Git repository root.

**Solution:**
```bash
# Initialize Git if new repository
git init

# Or provide correct repository path
versioner -w /correct/path/to/repo -s
```

---

### Issue 2: MonoRepo warning with -u parameter

**Symptom:**
```
WARNING: CustomConfigurationFile (-u/--customprojectconfig) is ignored in MonoRepo mode (--ismonorepo).
         MonoRepo mode uses per-project configuration discovery. The -u parameter has been cleared.
```

**Cause**: Parameter `-u` explicitly provided with MonoRepo mode.

**Info**: This is informational only - tool continues execution. MonoRepo mode automatically discovers per-project configuration files (ProjectCustomSettings.json) and ignores global `-u` configuration.

**Action**: No action needed - this is expected behavior. If you want to suppress the warning, simply don't provide `-u` in MonoRepo mode:
```bash
# Recommended: omit -u in MonoRepo mode
versioner -w . -m -s

# Will show warning but works fine:
versioner -w . -m -s -u config.json
```

---

### Issue 3: Build number too high

**Cause**: Counting all repository commits instead of directory commits.

**Solutions:**
- **Classic mode**: Check if working correctly (should count per-directory)
- **MonoRepo mode**: Expected behavior (counts all commits)
- **Override**: Use `-z` to set specific number:
  ```bash
  versioner -w . -s -z 100
  ```

---

### Issue 4: File does not exist error

**Symptom:**
```
ERROR: CustomConfigurationFile (-u) does not exist: /path/to/file
```

**Solutions:**
```bash
# Option 1: Use --errors-as-warnings
versioner -w . -s --errors-as-warnings

# Option 2: Provide correct path
versioner -w . -s -u /correct/path

# Option 3: Use defaults (don't specify -u)
versioner -w . -s
```

---

### Debug Mode

**Enable verbose logging:**
```bash
versioner -w . -s -l V
```

**Output includes:**
- File discovery details
- Git command execution
- Version calculation steps
- Override application
- File write operations

---

## Error Codes

| Code | Meaning | Action |
|------|---------|--------|
| 0 | Success | No action needed |
| 1 | General error | Check logs for details |
| 406 | Parameter validation failed | Check command-line parameters |
| 500 | Internal error | Report bug with verbose logs |
| 501 | Invalid VersionItems parameter | Check `--versionitems` value |
| 7 | `--consistency-check` found version mismatches across discovered projects | Investigate the reported violations |
| 8 | `--verify` found a mismatch between the recomputed version and `.versioner-result.json` | Investigate drift/tampering; re-run versioner to resynchronize |
| 9 | `--verify` found no `.versioner-result.json` to compare against | Run versioner at least once (without `--no-result-file`) first |

---

## Support & Contributing

### Getting Help

1. **Documentation**: This README and files in `/docs`
2. **Issues**: [GitHub Issues](https://github.com/anubisworks/Versioner/issues)
3. **Build guide**: See `docs/BUILD_GUIDE.md`

### Reporting Bugs

**Include:**
- Versioner version (`versioner --help`)
- Operating system
- .NET version
- Command used
- Full error output with `-l V`

### Security

- Never commit credentials, tokens, or API keys. Files matching `.nuget-api-key`
  and `.nuget-api-key.*` are gitignored — pass keys via CI secret variables
  (`NUGET_API_KEY`) or `--api-key` at publish time instead.
- Every CI pipeline (`azure-pipelines.yml`, `.gitlab-ci.yml`, `Jenkinsfile`,
  `teamcity/versioner-build.xml`) runs a mandatory secret-scanning gate
  (`scripts/_secretScan.sh`, powered by [gitleaks](https://github.com/gitleaks/gitleaks))
  as its first step, before any build/publish/docker step. Config: `.gitleaks.toml`.
- To scan locally: `./scripts/_secretScan.sh`.
- To report a security issue, open a [GitHub Issue](https://github.com/anubisworks/Versioner/issues)
  marked `security`.

#### Supply Chain Security

Three additional, additive/opt-in scripts generate supply-chain security artifacts for
tagged releases in all 4 CI pipelines (`azure-pipelines.yml`, `.gitlab-ci.yml`,
`Jenkinsfile`, `teamcity/versioner-build.xml`), run after the existing publish/docker
steps. None of them gate the build, and none run automatically on developer machines.

- **SBOM** — `scripts/_generateSbom.sh` produces a [CycloneDX](https://cyclonedx.org/)
  Software Bill of Materials (`bom.json`, CycloneDX JSON format) via the pinned
  `CycloneDX` dotnet tool (v6.2.0). Output lands in `DEPLOYMENT/sbom/`.
  Inspect it with any CycloneDX-compatible viewer, or `python3 -m json.tool bom.json` /
  `jq . bom.json` for a raw look.
- **Signing** — `scripts/_signArtifacts.sh` signs a `.nupkg` (as a blob) or a Docker
  image reference using [cosign](https://github.com/sigstore/cosign) (v3.1.3) in
  **keyless (Sigstore) mode only** — there is no private key material, keystore, or
  `--key` flag anywhere in this repo's signing path. Output (signature bundles) lands
  in `DEPLOYMENT/signatures/`. Keyless signing requires an OIDC identity (an ambient
  provider cosign auto-detects, or an explicit `--identity-token` / `$COSIGN_IDENTITY_TOKEN`).
  None of the 4 CI pipelines have ambient Sigstore OIDC wired yet, so without a supplied
  token the script reaches cosign's interactive device-flow prompt and — bounded by a
  configurable `--timeout` (default 20s) so it never hangs a pipeline — exits 2
  ("skipped", non-fatal). CI treats exit 2 as an acceptable outcome and does not fail
  the build; only a hard failure (exit 1) is a real error. A consumer verifies a
  produced signature bundle with:
  ```bash
  cosign verify-blob \
    --bundle Versioner.Cli.<version>.nupkg.bundle \
    --certificate-identity <signer-identity> \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com \
    Versioner.Cli.<version>.nupkg
  ```
  (the exact `--certificate-identity` / `--certificate-oidc-issuer` values depend on
  whichever OIDC provider eventually mints the signing identity in CI).
- **Provenance** — `scripts/_generateProvenance.sh` writes a single
  [in-toto Statement v1](https://in-toto.io/Statement/v1) / [SLSA Provenance v1](https://slsa.dev/provenance/v1)
  JSON line (`<artifact>.intoto.jsonl`) describing the artifact's sha256 digest, git
  commit/ref/repository, and CI builder id. Output lands in `DEPLOYMENT/provenance/`.
  This is intentionally a **basic/simplified** attestation — not a full SLSA Level 3
  builder integration. Inspect it with `python3 -m json.tool <file>.intoto.jsonl` or `jq .`.

All three artifact directories (`DEPLOYMENT/sbom/`, `DEPLOYMENT/signatures/`,
`DEPLOYMENT/provenance/`) are also uploaded as CI build artifacts for each pipeline.

- **Version-embedded provenance** — the CLI flag `--embed-provenance` calls this same
  `scripts/_generateProvenance.sh` directly (no duplicated logic) at versioning time and embeds a
  `ProvenanceHash:<sha256>` reference into the version metadata itself. See
  [`--embed-provenance`](#self-verification-constellation-mode--provenance-embedding) for details.

---

## License

MIT License - Copyright (c) 2026 AnubisWorks

See LICENSE file for details.

---

## Changelog

See `CHANGELOG.md` for version history and release notes.
