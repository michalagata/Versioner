# Versioner - Complete Versioning Logic Report

**Generated**: January 18, 2026  
**Version**: 2.3 (version preservation logic + read-only Directory.Build.props base)

---

## Executive Summary

Versioner is a Git-history-based versioning tool that supports two primary modes:
1. **Standard Mode** (default): Each artifact gets its own version based on its directory's Git history
2. **Monorepo Mode** (`-m`): One global version for all artifacts calculated from repository root

**Key Features**:
- **Version preservation**: Versioner respects existing `<Version>` values in project files. Major and Minor are preserved from existing tags; Patch and Hotfix are recalculated from git history. Wildcard segments (`*`) mean "calculate this segment".
- **`Directory.Build.props` as read-only base**: In both modes, if `Directory.Build.props` has a `<Version>` tag, it is used as a read-only base for all `.csproj` files. The file itself is never modified by Versioner.
- **Monotonic year-offset Major**: When no version is set (no override, no existing tag), Major is calculated as `year - 1998` (e.g., 2026 → 28). This provides monotonically increasing, never-repeating Major versioning.

This document details the exact versioning logic for each mode, version format specifications, and how different artifact types are handled.

---

## Version Format Specification

### .NET Format (CSPROJ, NuSpec): `Major.YYMM.DDD.CommitCount`

**Components:**
- **Major (X)**: 
  - Source priority (highest to lowest):
    1. `ProjectOverride.json` → `Major` field
    2. `Directory.Build.props` `<Version>` tag → first component (read-only base)
    3. Existing `.csproj` `<Version>` tag → first component (if numeric, not `*`)
    4. **Calculated from year using monotonic year-offset** (default when no version set)
       - 2024 → 2024 - 1998 = 26
       - 2025 → 2025 - 1998 = 27
       - 2026 → 2026 - 1998 = 28
       - 2027 → 2027 - 1998 = 29
       - 2030 → 2030 - 1998 = 32
  - Enforcement: `if (Major == "0") Major = "1"` (Major >= 1 always)
  - **Purpose**: Provides automatic, predictable Major version that changes with calendar year

- **Minor (Y)** preservation:
  - If existing version has a numeric Minor (not `*`) and Major is also numeric → Minor is preserved
  - If existing version has `*` for Minor → Minor is calculated as `YYMM`
  - `ProjectOverride.json` always overrides preserved Minor
  
- **Minor (Y)**: `YYMM` format (4 digits as SINGLE NUMBER)
  - Last 2 digits of year + month
  - Example: 2026-01 → `2601`, 2025-12 → `2512`
  - Calculation: `YYMM = (year % 100) * 100 + month`
  
- **Patch (Z)**: `DDD` format (3 digits - day of year)
  - Day of year from last commit with zero-padding
  - Example: January 1 → `001`, January 21 → `021`, December 31 → `365`
  
- **Build/Hotfix (W)**: Commit count
  - Number of commits in the directory (standard mode) or repository (monorepo mode)
  - Can be overridden with `--definedpatch` CLI parameter (takes precedence over all other settings)

### Versioning Order (CRITICAL LOGIC)

**When both CSPROJ and NuSpec files exist:**

**Standard Mode:**
1. **CSPROJ files** are versioned FIRST (based on their directory's Git history)
2. **NuSpec files** in the SAME directory receive the EXACT SAME version as the CSPROJ
3. **NuSpec files** without a CSPROJ in the same directory are versioned independently (based on their own Git history)

**MonoRepo Mode:**
1. **CSPROJ files** (or `Directory.Build.props`) are versioned FIRST with the global version
2. **NuSpec files** receive the EXACT SAME global version
3. All artifacts share the same version (adapted to their format)

This ensures NuGet packages always match their corresponding .NET project versions.

**Example:**
- Date: January 21, 2026 (day 21 of year)
- Commits: 104
- No ProjectOverride, no existing version
- Major: 28 (year offset: 2026 - 1998 = 28)
- Result: `28.2601.021.104`

### NPM/JavaScript Format: `Major.YYMM.CommitCount`

Combines YY and MM into single component, omits day-of-year:
- Conversion: `.NET version 28.2601.021.104` → `28.2601.104`
- Format: `Major.YYMM.CommitCount`

### Docker Format: `Major.YYMM.CommitCount`

Same as NPM format:
- Example: `10.2601.19`

---

## Standard Mode (Default)

### Behavior
- Each `.csproj` file gets **independent version** based on its directory's Git history
- Files in different directories with similar history may get similar/identical versions (**expected behavior**)
- `Directory.Build.props` is a **read-only version base** — if it has a `<Version>` tag, Major/Minor are preserved for all `.csproj` files; the file itself is never modified
- If no `.props` version exists, each `.csproj` uses its own `<Version>` for preservation
- Wildcard segments (`*`) in existing versions are calculated from the algorithm

### Version Calculation per Artifact

1. **Locate artifact directory** (containing the `.csproj` file)
2. **Get Git history for that directory**:
   - Commit count in directory → W (Hotfix) component
   - Last commit date in directory → Y (YYMM) and Z (DayOfYear) components
   - Last commit hash → informational version suffix
3. **Determine base version** (priority order):
   - Check for `ProjectOverride.json` in artifact directory → use if present (highest priority)
   - Check `Directory.Build.props` for `<Version>` tag → extract Major/Minor if present
   - Otherwise, parse existing `<Version>` tag in `.csproj` → extract Major/Minor
   - If no version found → calculate all segments from algorithm
4. **Apply preservation rules** (X.Y.Z.W = Major.Minor.Patch.Hotfix):
   - `1.0.0.0` (all segments numeric) → preserve Major=1, Minor=0; calculate Z and W
   - `1.*.*.*` (Major numeric, rest `*`) → preserve Major=1; calculate Y, Z, W
   - `*.*.*.*` or no version → calculate all 4 segments
5. **Apply format**: `Major.YYMM.DayOfYear.CommitCount`

### Example Scenario

```
Repository structure:
/ProjectA/ProjectA.csproj  (10 commits, last: 2026-01-18)
/ProjectB/ProjectB.csproj  (5 commits, last: 2026-01-15)
/ProjectC/ProjectC.csproj  (10 commits, last: 2026-01-18)
```

**Results:**
- ProjectA: `28.2601.018.10` (Major=28 from year offset 2026-1998, YYMM=2601, DDD=018, Count=10)
- ProjectB: `28.2601.015.5` (Major=28 from year offset 2026-1998, YYMM=2601, DDD=015, Count=5)
- ProjectC: `28.2601.018.10` (same as ProjectA - **expected**, same history)

### ProjectOverride.json in Standard Mode

Place in artifact directory to override that specific artifact:

```json
{
  "Major": 2,
  "Minor": 0,
  "Patch": 5,
  "Hotfix": 0
}
```

- **Major**: Overrides Major component
- **Minor**: Overrides Minor component (replaces YYMM)
- **Patch**: Overrides Patch component (replaces DayOfYear)
- **Hotfix**: Overrides Build component (replaces CommitCount)
- Omitted fields use calculated values

---

## Version Preservation Logic

Versioner respects existing version values in project files. This applies to **both Standard and MonoRepo modes**.

### Preservation Rules (X.Y.Z.W = Major.Minor.Patch.Hotfix)

| Existing version in file | Behavior |
|---|---|
| `1.0.0.0` (all segments numeric) | Preserve Major=1, Minor=0; calculate Patch+Hotfix |
| `1.2.0.0` (Major+Minor numeric) | Preserve Major=1, Minor=2; calculate Patch+Hotfix |
| `1.*.*.*` (Major numeric, rest `*`) | Preserve Major=1; calculate Minor+Patch+Hotfix |
| `*.*.*.*` or no version | Calculate all 4 segments from algorithm |

### Priority Chain

```
ProjectOverride.json > Directory.Build.props <Version> > .csproj own <Version> > full algorithm
```

### Standard Mode Base Version Resolution

1. `ProjectOverride.json` in artifact directory → highest priority, overrides everything
2. `Directory.Build.props` `<Version>` → read-only base; Major/Minor preserved for ALL `.csproj`
3. Each `.csproj` own `<Version>` → Major/Minor preserved for that file only
4. No version found → all 4 segments calculated from algorithm

`Directory.Build.props` is **never modified** by Versioner.

### MonoRepo Mode Base Version Resolution

1. `ProjectOverride.json` at repository root → highest priority
2. `Directory.Build.props` `<Version>` → read-only base; Major/Minor used for all artifacts
3. Highest `<Version>` across all `.csproj` files in repository → used as base
4. No base found → calculate everything from repository root git history

One version is calculated and written to **all** versioned files.
`Directory.Build.props` is **never modified** by Versioner.

---

## Monorepo Mode (`-m, --ismonorepo`)

### Behavior
- **ONE global version** for ALL artifacts in repository
- Version determined through **priority-based selection** mechanism
- Adapted to each artifact type's format (4-part for .NET, 3-part for NPM/Docker)
- `Directory.Build.props` is a **read-only version base** — if it has a `<Version>` tag, it is used as the base for all artifacts; the file itself is never modified
- If no `.props` version, the **highest** `<Version>` across all `.csproj` files is used as base
- Preservation rules apply: Major/Minor from base are preserved; Patch/Hotfix are calculated

### Version Calculation (Monorepo) - Priority Order

**STEP 1: Determine Base Version (Priority Order)**

1. **PRIORITY 1: `--projectfile` parameter**
   ```bash
   versioner -w . -m --projectfile Core/MyProject.csproj
   ```
   - Read `<Version>` tag from specified `.csproj` file
   - This version becomes the base version for all artifacts
   - If file doesn't exist or has no `<Version>` tag → proceed to Priority 2 or 4
   - **Use case**: When you have a "main" project that drives the version

2. **PRIORITY 2: `--allslnlocations` parameter**
   ```bash
   versioner -w . -m --allslnlocations
   ```
   - Find all `*.sln` files in working directory (recursive search)
   - Extract all `.csproj` references from found solution files
   - Read `<Version>` tag from each `.csproj`
   - Select **HIGHEST version** (SemVer comparison) as base version
   - If no projects have `<Version>` tags → proceed to Priority 4
   - **Use case**: When you have multiple solutions and want to use the highest existing version
   - **Note**: Cannot be used together with `--projectfile`

3. **PRIORITY 3: `ProjectOverride.json` (Applied AFTER base version is determined)**
   ```bash
   # Located in working directory (repository root)
   ```
   - Applied as an **override layer** on top of base version from Priority 1, 2, or 4
   - Overrides specific components of SemVer according to file content:
     ```json
     {
       "Major": 3,
       "Minor": 0,
       "Patch": 5,
       "Hotfix": 0,
       "UseAllFields": true
     }
     ```
   - If `UseAllFields: true` → all specified fields override base version
   - If `UseAllFields: false` → only non-zero fields override base version
   - **Use case**: Manual control over version components

4. **PRIORITY 4: Standard Algorithm (Fallback)**
   ```bash
   versioner -w . -m
   ```
   - Used when:
     - No `--projectfile` specified
     - No `--allslnlocations` specified
     - OR specified files don't contain version information
   - Calculate from repository-root Git history:
     - **Get Git data**:
       - Commit count in entire repository → Build (W) component
       - Last commit date → Minor (YY) and Patch (MM) components
       - Current year → Major (X) component
     - **Calculate Major** using monotonic year-offset:
       - 2024 → 2024 - 1998 = 26
       - 2025 → 2025 - 1998 = 27
       - 2026 → 2026 - 1998 = 28
       - 2027 → 2027 - 1998 = 29
       - 2030 → 2030 - 1998 = 32
     - **Calculate Minor (YYMM)**: Last 2 digits of year + month as SINGLE NUMBER (2026-01 → 2601)
     - **Calculate Patch (DDD)**: Day of year with zero-padding (January 21 → 021)
     - **Calculate Build (W)**: Number of commits in repository
   - Result: `Major.YYMM.DDD.CommitCount` (e.g., `28.2601.021.104`)

**STEP 2: Apply Final Version to All Artifacts**

- After base version is determined and overrides applied, adapt to each artifact type:
  - **.NET (CSPROJ, NuSpec)**: Full 4-part version `28.2601.021.104`
  - **NPM (package.json)**: 3-part version `28.2601.104` (omit DDD)
  - **Docker**: 3-part version `28.2601.104` (omit DDD)
  - **Other types**: Follow respective conventions

### Example Scenarios

**Scenario 1: Using `--projectfile` (PRIORITY 1)**

```
Repository structure:
/Core/MainProject.csproj    <-- Contains <Version>2.5.0.10</Version>
/Services/ServiceA.csproj
/ClientApp/package.json
/Dockerfile

Command: versioner -w . -m --projectfile Core/MainProject.csproj
Repository: 19 commits, last commit 2026-01-18
```

**Process:**
1. Read version from `Core/MainProject.csproj` → `2.5.0.10`
2. Base version established: `2.5.0.10`
3. Check for `ProjectOverride.json` → not found
4. Apply base version to all artifacts

**Results:**
- Core/MainProject.csproj: `2.5.0.10`
- Services/ServiceA.csproj: `2.5.0.10`
- package.json: `2.5.10` (3-part format)
- Dockerfile: `2.5.10` (3-part format)

**Scenario 2: Using `--allslnlocations` (PRIORITY 2)**

```
Repository structure:
/Backend.sln               <-- References ProjectA, ProjectB
/Frontend.sln              <-- References ClientApp
/Core/ProjectA.csproj      <-- Contains <Version>3.1.0.5</Version>
/Services/ProjectB.csproj  <-- Contains <Version>2.8.0.12</Version>
/ClientApp/package.json
/Dockerfile

Command: versioner -w . -m --allslnlocations
Repository: 19 commits, last commit 2026-01-18
```

**Process:**
1. Find all `.sln` files → `Backend.sln`, `Frontend.sln`
2. Extract `.csproj` from solutions → `ProjectA.csproj`, `ProjectB.csproj`
3. Read versions: ProjectA=`3.1.0.5`, ProjectB=`2.8.0.12`
4. Select HIGHEST version → `3.1.0.5`
5. Base version established: `3.1.0.5`
6. Check for `ProjectOverride.json` → not found
7. Apply base version to all artifacts

**Results:**
- Core/ProjectA.csproj: `3.1.0.5`
- Services/ProjectB.csproj: `3.1.0.5`
- package.json: `3.1.5` (3-part format)
- Dockerfile: `3.1.5` (3-part format)

**Scenario 3: With `ProjectOverride.json` (PRIORITY 3)**

```
Repository structure:
/ProjectOverride.json      <-- Contains override
/Core/MainProject.csproj   <-- Contains <Version>2.5.0.10</Version>
/Services/ServiceA.csproj
/Dockerfile

ProjectOverride.json content:
{
  "Major": 3,
  "Minor": 0,
  "Patch": 0,
  "Hotfix": 0,
  "UseAllFields": false
}

Command: versioner -w . -m --projectfile Core/MainProject.csproj
Repository: 19 commits, last commit 2026-01-18
```

**Process:**
1. Read version from `Core/MainProject.csproj` → `2.5.0.10`
2. Base version established: `2.5.0.10`
3. Load `ProjectOverride.json` → found
4. Apply override (UseAllFields=false, only Major overridden):
   - Major: 3 (from override)
   - Minor: 5 (from base)
   - Patch: 0 (from base)
   - Hotfix: 10 (from base)
5. Final version: `3.5.0.10`

**Results:**
- Core/MainProject.csproj: `3.5.0.10`
- Services/ServiceA.csproj: `3.5.0.10`
- Dockerfile: `3.5.10` (3-part format)

**Scenario 4: Standard Algorithm - No parameters (PRIORITY 4)**

```
Repository structure:
/Core/ProjectA.csproj      <-- No <Version> tag
/Services/ProjectB.csproj  <-- No <Version> tag
/ClientApp/package.json
/Dockerfile

Command: versioner -w . -m
Repository: 19 commits, last commit 2026-01-18
Current date: 2026-01-18
```

**Process:**
1. No `--projectfile` specified
2. No `--allslnlocations` specified
3. Calculate version using standard algorithm:
   - Year: 2026 → Major = 2026 - 1998 = 28
   - Last commit date: 2026-01-18 → YYMM = 2601, DayOfYear = 018
   - Commit count: 19 → Build = 19
4. Base version: `28.2601.018.19`
5. Check for `ProjectOverride.json` → not found
6. Apply base version to all artifacts

**Results:**
- Core/ProjectA.csproj: `28.2601.018.19`
- Services/ProjectB.csproj: `28.2601.018.19`
- package.json: `28.2601.19` (3-part format)
- Dockerfile: `28.2601.19` (3-part format)

### ProjectOverride.json in Monorepo Mode

Place in **repository root** to affect ALL artifacts:

```json
{
  "Major": 3,
  "Minor": 0,
  "Patch": 0,
  "Hotfix": 0
}
```

Result: All artifacts get Major=3 (overrides year offset) → `3.26.01.19` (.NET) / `3.2601.19` (NPM/Docker)

**Without ProjectOverride.json:**
- Major = year offset (2026 → 2026 - 1998 = 28)
- Result: `28.26.01.19` (.NET) / `28.2601.19` (NPM/Docker)

---

## Directory.Build.props Handling (Monorepo Only)

### Logic Flow

1. **Check existence**: Does `Directory.Build.props` exist in repository root?
   
2. **Check content** (if exists): Does it contain version properties?
   - Searches for: `<Version>`, `<AssemblyVersion>`, `<FileVersion>`, `<AssemblyInformationalVersion>`
   
3. **Decision**:
   - **Exists AND has version properties**: 
     - ✅ Modify **ONLY** `Directory.Build.props`
     - ❌ Skip ALL `.csproj` files (they inherit from Directory.Build.props per .NET conventions)
     
   - **Exists BUT has NO version properties**:
     - ❌ Skip `Directory.Build.props`
     - ✅ Modify ALL `.csproj` files directly
     
   - **Does NOT exist**:
     - ✅ Modify ALL `.csproj` files directly

### Why This Logic?

.NET SDK behavior:
- If `Directory.Build.props` contains version properties, all projects inherit them automatically
- Modifying both would create conflicts and override issues
- This approach respects .NET's MSBuild import hierarchy

### Example

**Scenario 1: Directory.Build.props WITH version**
```xml
<Project>
  <PropertyGroup>
    <Version>0.0.0</Version>
  </PropertyGroup>
</Project>
```
→ Versioner modifies ONLY Directory.Build.props to `1.2601.18.19`
→ All `.csproj` files inherit this version automatically

**Scenario 2: Directory.Build.props WITHOUT version**
```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
  </PropertyGroup>
</Project>
```
→ Versioner skips Directory.Build.props
→ Versioner modifies each `.csproj` file directly with `1.2601.18.19`

---

## CLI Parameter: `--definedpatch` (-z)

### Purpose
Override the **last version component** (W in X.Y.Z.W):
- .NET: Build/Hotfix component
- NPM/Docker: Build component

### Behavior
- Takes **precedence over everything**:
  - Overrides calculated commit count
  - Overrides `ProjectOverride.json` Hotfix field
  - Applied in BOTH standard and monorepo modes

### Example
```bash
versioner -w="/repo" -m -d -z=666
```
Result: `10.26.01.666` (instead of `10.26.01.19`)

---

## Legacy Parameters (Auto-Enable Monorepo)

### `-a, --allslnlocations`
- Original purpose: Search for SLN files recursively
- **Current behavior**: Auto-enables monorepo mode
- **Recommendation**: Use `-m` instead for new projects

### `-p, --projectfile`
- Original purpose: Specify exact `.csproj` for base version
- **Current behavior**: Auto-enables monorepo mode
- **Recommendation**: Use `-m` instead for new projects

---

## TeamCity Integration

Versioner outputs TeamCity service messages for ALL versioned files:

```
##teamcity[setParameter name='env.ArtifactVersion' value='26.01.19']
##teamcity[setParameter name='env.Version.Core' value='10.26.01.19']
##teamcity[setParameter name='env.VersionInfo.Core' value='10.26.01.19+abc123']
##teamcity[setParameter name='env.VersionFile.Core' value='10.26.01.19']
##teamcity[setParameter name='env.Version.Core_npm' value='10.2601.19']
```

Parameters are generated for:
- **ArtifactVersion**: Base version (YY.MM.Count) - used internally
- **Version.{ArtifactName}**: Full version for each artifact
- **VersionInfo.{ArtifactName}**: Version + Git hash
- **VersionFile.{ArtifactName}**: File version
- **Version.{ArtifactName}_npm**: NPM format (3-part)

---

## Version Source Priority (Summary)

### Major Component Priority (Highest to Lowest)

1. `ProjectOverride.json` → `Major` field
2. Existing `.csproj` `<Version>` tag → first component
3. **Calculated from year using monotonic year-offset** (default when no version set)
   - Formula: `major = year - 1998` (monotonically increasing, never repeats)
   - Examples:
     - 2024 → 2024 - 1998 = 26
     - 2025 → 2025 - 1998 = 27
     - 2026 → 2026 - 1998 = 28
     - 2027 → 2027 - 1998 = 29
     - 2030 → 2030 - 1998 = 32

**IMPORTANT**: Major is **automatically calculated from year offset (year - 1998)** when no explicit version is set. This provides monotonically increasing, never-repeating Major versioning.

### Minor Component (YY)

- **Standard mode**: From artifact directory's last commit date (YY only)
- **Monorepo mode**: From repository root's last commit date (YY only)
- Can be overridden by `ProjectOverride.json` → `Minor` field
- Format: 2 digits (26 for 2026, 25 for 2025)

### Patch Component (MM)

- **Standard mode**: From artifact directory's last commit date (MM only)
- **Monorepo mode**: From repository root's last commit date (MM only)
- Can be overridden by `ProjectOverride.json` → `Patch` field
- Format: 2 digits with zero-padding (01 for January, 12 for December)

### Build Component (CommitCount)

- **Standard mode**: Number of commits in artifact directory
- **Monorepo mode**: Number of commits in entire repository
- Can be overridden by:
  1. CLI `--definedpatch` (highest priority)
  2. `ProjectOverride.json` → `Hotfix` field

---

## Common Misconceptions (Clarified)

### ✅ "Major comes from year offset (year - 1998) when no version is set"
**CORRECT**: When ProjectOverride.json doesn't exist and no existing version in files, Major = year - 1998 (e.g., 2026 → 28)

### ❌ "Major should always be 1 by default"
**INCORRECT**: Major is calculated from year offset (year - 1998) by default, providing monotonically increasing, never-repeating versioning

### ✅ "Files with same commit count in standard mode get similar versions"
**CORRECT**: In standard mode, files in different directories with same commit count and same last commit date will naturally get similar versions - this is expected Git-history-based behavior

### ✅ "Monorepo mode uses ONE version for ALL files"
**CORRECT**: Monorepo mode means ONE global version for ALL artifacts (that's the definition of monorepo versioning)

### ✅ "Directory.Build.props is only versioned if it has version properties"
**CORRECT**: Only version Directory.Build.props if it ALREADY contains version properties; otherwise version .csproj files directly

### ✅ "Year 2026 gives Major=28, year 2025 gives Major=27"
**CORRECT**: Year-offset calculation: 2026 → 2026-1998=28, 2025 → 2025-1998=27

---

## Implementation Notes (Internal Architecture)

### Version Calculation Flow

```
PrimalPerformer (main orchestrator)
  ↓
  ├─ Standard Mode
  │   └─→ SemanticVersioningStrategy
  │       └─→ VersionPatternService
  │           └─→ Calculates per-directory versions (each with year-offset Major)
  │
  └─ Monorepo Mode
      ├─→ VersioningRequestHandler
      │   ├─→ VersioningOperations.CalculateArtifactVersion()
      │   │   └─→ SemVerHelper.ReturnArtifactVersionBase()
      │   │       └─→ Returns "YY.MM.CommitCount" (e.g., "26.01.19")
      │   │
      │   └─→ VersioningOperations.CalculateMonoRepoVersion()
      │       └─→ SemVerHelper.ReturnMonoRepoArtifactVersion()
      │           └─→ Calculates year offset: 2026 - 1998 = 28
      │           └─→ Returns "28.26.01.19"
      │
      └─→ GlobalRepoVersioningService applies MonoRepoUpperVersion to all artifacts
```

### Key Classes

- **PrimalPerformer**: Main entry point, orchestrates versioning
- **SemanticVersioningStrategy**: Implements standard mode version calculation
- **GlobalRepoVersioningService**: Handles monorepo version application
- **VersioningRequestHandler**: Calculates base artifact version and year-offset Major
- **SemVerHelper**: Helper methods including `ReturnMonoRepoArtifactVersion()` for year-offset Major calculation
- **VersionPatternService**: Applies format patterns to version components

---

## Troubleshooting Scenarios

### Scenario 1: "Major is 10, but I want 1"
**Solution**: Create `ProjectOverride.json` with `"Major": 1`
```json
{
  "Major": 1
}
```

### Scenario 2: "I want year-based Major (year offset)"
**Solution**: Default behavior - just don't set ProjectOverride.json or existing .csproj <Version>. For 2026, Major will be 28 automatically (2026 - 1998 = 28).

### Scenario 3: "MonoRepo gives 28.26.01.19, but NPM expects 28.26.19"
**Solution**: This is expected. NPM version automatically strips build metadata → `ToNpmSemver()` converts `28.26.01.19` to `28.26.19`

### Scenario 4: "Directory.Build.props not being versioned"
**Check**:
1. Are you in MonoRepo mode? (`--calculate-mono-mode`)
2. Does Directory.Build.props EXIST?
3. Does it contain `<Version>` or `<VersionPrefix>` properties?
4. All three conditions must be true

### Scenario 5: "Standard mode versioning Directory.Build.props unexpectedly"
**Check**: Standard mode should NEVER touch Directory.Build.props. This suggests MonoRepo mode is active. Verify `--calculate-mono-mode` flag.

### Scenario 6: "Tests failing with wrong Major (expecting 1, getting 28)"
**Solution**: Tests written before year-offset algorithm need updating. For year 2026, correct expectation is Major=28 (2026-1998=28), not Major=1.

---

## Version History of This Document

- **v2.2** (2026-04-09): Replaced hybrid digit-sum with monotonic year-offset algorithm
  - **CHANGED**: Major formula is now `year - 1998` (e.g., 2026 → 28, 2030 → 32)
  - Fixes regression: old algorithm gave 2030 → 23 (drop), new gives 2030 → 32 (increase)
  - Fixes collision: old algorithm gave 2026 = 2035 = 28; new algorithm is unique
  - API renamed: `CalculateDigitSum(int)` → `CalculateMajorFromYear(int year)`
  - Backward compatible: 2026 → 28 (unchanged for current releases)

- **v2.0** (2026-01-18): Restored hybrid digit-sum logic after clarification
  - **CORRECTED**: Hybrid digit-sum logic was the then-intended design
  - Major calculation: ProjectOverride → existing .csproj → digit-sum (2026 → 28)
  - Updated all examples to reflect correct behavior (28.2601.021.104 for 2026)
  - Added comprehensive troubleshooting scenarios
  - Documented `ReturnMonoRepoArtifactVersion()` and `CalculateMonoRepoVersion()`
  - Clarified MonoRepoUpperVersion property usage

- **v1.0** (2026-01-18): Initial comprehensive documentation (contained errors)
  - ~~Removed incorrect "digit-sum" logic from documentation~~ ← THIS WAS A MISTAKE
  - ~~Clarified that Major NEVER comes from date calculation~~ ← THIS WAS WRONG
  - Documented correct version format: `Major.YYMM.DayOfYear.CommitCount`
  - Added Directory.Build.props handling logic
  - Added TeamCity integration details
  - Added common misconceptions section

---

## Quick Reference

### Standard Mode One-Liner
"Each .csproj gets `Major.YYMM.DayOfYear.CommitCount` where Major=1 or from ProjectOverride, YYMM and DayOfYear from last commit date in artifact's directory, CommitCount from commits in artifact's directory"

### Monorepo Mode One-Liner
"All artifacts get same base version `Major.YYMM.DayOfYear.CommitCount` calculated from repository root, where Major=1 or from ProjectOverride, adapted to each artifact type's format (4-part for .NET, 3-part for NPM/Docker)"

### CLI Quick Start
```bash
# Standard: each artifact independent
versioner -w="/repo" -d -s

# Monorepo: one version for all
versioner -w="/repo" -m -d -s

# Monorepo with override
echo '{"Major":2}' > /repo/ProjectOverride.json
versioner -w="/repo" -m -d -s
# Result: All artifacts get Major=2
```

---

**End of Report**
