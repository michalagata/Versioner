# Build and Publish Process - Versioner

Complete guide for building, testing, and releasing Versioner to GitHub with multi-platform support.

## Overview

The automated release process executes the following phases:
1. **Versioning** - Calculate and update version numbers from Git history
2. **Multi-Platform Builds** - Build for Linux, macOS, and Windows  
3. **Testing** - Run full test suite (unit + integration tests)
4. **Local Publish** - Prepare artifacts for distribution
5. **GitHub Release** - Create release and upload artifacts

## Prerequisites

### Required Tools
- **.NET 10.0 SDK** - `dotnet --version` should show 10.0.x
- **Git** - Version control system
- **GitHub CLI** (`gh`) - For creating releases: `gh --version`
- **zsh** or **bash** - Shell environment (macOS/Linux)

### Authentication
```bash
# Login to GitHub CLI
gh auth login

# Verify authentication
gh auth status
```

## Quick Start - Complete Release

Execute the entire release process with one command:

```bash
cd /path/to/Versioner
./scripts/_buildAndPublishAndReleaseAll.sh
```

This single script orchestrates all phases automatically.

## Detailed Process

### Script: `_buildAndPublishAndReleaseAll.sh`

**Location:** `scripts/_buildAndPublishAndReleaseAll.sh`  
**Purpose:** Main orchestration script for complete release cycle

#### Workflow

```
┌─────────────────────────────────────────┐
│ 1. Environment Validation               │
│    - Check .NET SDK, Git, GitHub CLI    │
│    - Verify required scripts exist      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 2. Versioning (_versionArtifacts.sh)   │
│    - Analyze Git history per directory  │
│    - Calculate versions (YY.MM.commits) │
│    - Update all .csproj files           │
│    - Create version.txt                 │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 3. Build Linux (_performBuildLinux.sh) │
│    - dotnet publish -r linux-x64        │
│    - Self-contained deployment          │
│    - Output: Versioner.Linux.zip        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 4. Build macOS (_performBuildMacOS.sh) │
│    - dotnet publish -r osx-x64          │
│    - Self-contained deployment          │
│    - Output: Versioner.macOS.zip        │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 5. Build Windows (_performBuildWindows.sh)│
│    - dotnet publish -r win-x64          │
│    - Self-contained deployment          │
│    - Output: Versioner.Windows.zip      │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 6. Test Execution                       │
│    - Build test projects                │
│    - Run dotnet test (all platforms)    │
│    - Verify 100% pass rate              │
│    - FAIL if any test fails             │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 7. Local Publish (publish-local.sh)    │
│    - Organize artifacts in DEPLOYMENT/  │
│    - Rename to standard format          │
│    - Prepare for GitHub upload          │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│ 8. GitHub Release (_GithubPublish.sh)  │
│    - Create tag: R-{version}            │
│    - Upload all ZIP artifacts           │
│    - Generate release notes             │
│    - Publish to michalagata/Versioner   │
└─────────────────────────────────────────┘
```

#### Usage

```bash
# Standard release (with tests)
./scripts/_buildAndPublishAndReleaseAll.sh

# Skip tests (emergency release)
SKIP_TESTS=true ./scripts/_buildAndPublishAndReleaseAll.sh

# Test mode (creates and deletes release)
./scripts/_buildAndPublishAndReleaseAll.sh --test
```

#### Environment Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `SKIP_TESTS` | Skip test execution | `false` |
| `BUILD_CONFIG` | Build configuration | `Release` |
| `OUTPUT_DIR` | Artifact output directory | `DEPLOYMENT` |

### Phase 1: Versioning

**Script:** `_versionArtifacts.sh`

Calculates version numbers based on Git commit history for each project directory.

```bash
./scripts/_versionArtifacts.sh -w "$PWD"
```

**Version Format:** `Major.Minor.Patch.Build` (X.Y.Z.W)
- **Major (X)**: Default `1`, or from `ProjectOverride.json`, or from existing `.csproj` `<Version>` tag
- **Minor (Y)**: Year+Month from last commit date (YYMM format, e.g., `2601` for January 2026)
- **Patch (Z)**: Day of year from last commit (001-366)
- **Build (W)**: Number of commits in directory

**Example:**
- Last commit: 2026-01-17 (day 17 of year)
- Commits in directory: 14
- No existing Major: `1.2601.17.14`
- With Major=2 in .csproj: `2.2601.17.14`

**Files Updated:**
- `Core/Versioner.csproj` - `<Version>`, `<AssemblyVersion>`, `<FileVersion>`
- `Cli/Versioner.Cli.csproj` - Same properties
- `Tests/Versioner.Tests.csproj` - Same properties
- `version.txt` - Root file with release version

### Phase 2: Multi-Platform Builds

Each platform build creates a self-contained executable with all dependencies.

#### Linux Build

**Script:** `_performBuildLinux.sh`

```bash
./scripts/_performBuildLinux.sh
```

**Configuration:**
- Runtime: `linux-x64`
- Self-contained: `true`
- Configuration: `Release`
- Framework: `net10.0`
- Output: `DEPLOYMENT/Versioner.Linux.zip` (~36 MB)

#### macOS Build

**Script:** `_performBuildMacOS.sh`

```bash
./scripts/_performBuildMacOS.sh
```

**Configuration:**
- Runtime: `osx-x64`
- Self-contained: `true`
- Configuration: `Release`
- Framework: `net10.0`
- Output: `DEPLOYMENT/Versioner.macOS.zip` (~35 MB)

#### Windows Build

**Script:** `_performBuildWindows.sh`

```bash
./scripts/_performBuildWindows.sh
```

**Configuration:**
- Runtime: `win-x64`
- Self-contained: `true`
- Configuration: `Release`
- Framework: `net10.0`
- Output: `DEPLOYMENT/Versioner.Windows.zip` (~36 MB)

### Phase 3: Testing

**Automatic during main script** - Cannot be skipped unless `SKIP_TESTS=true`

```bash
# Tests run automatically in _buildAndPublishAndReleaseAll.sh
# To run manually:
dotnet test Tests/Versioner.Tests.csproj --configuration Release
```

**Test Suite:**
- **Unit Tests:** ~570 tests (fast, isolated)
- **Integration Tests:** ~9 tests (slow, Git operations)
- **Total:** ~579 tests
- **Duration:** ~10 minutes

**Failure Handling:**
- Any test failure → Build FAILS
- No artifacts published to GitHub
- Fix tests before retry

### Phase 4: Local Publish

**Script:** `publish-local.sh`

Organizes build artifacts into standard structure.

```bash
./scripts/publish-local.sh
```

**Output Structure:**
```
DEPLOYMENT/
├── Versioner.Linux.zip
├── Versioner.macOS.zip
├── Versioner.Windows.zip
└── version.txt
```

### Phase 5: GitHub Release

**Script:** `_GithubPublish.sh`

Creates GitHub release with all artifacts.

```bash
# Automatic in main script, or manual:
./scripts/_GithubPublish.sh \
  --version "$(cat version.txt)" \
  --github-repo "michalagata/Versioner" \
  --artifacts "DEPLOYMENT/Versioner.Linux.zip,DEPLOYMENT/Versioner.macOS.zip,DEPLOYMENT/Versioner.Windows.zip"
```

**Release Details:**
- **Tag Format:** `R-{version}` (e.g., `R-26.01.16.25`)
- **Title:** `Release {version}`
- **Artifacts:** All 3 platform ZIPs
- **Notes:** Auto-generated with build info

**GitHub Repository:** https://github.com/michalagata/Versioner

## Individual Script Usage

### Version Only

```bash
./scripts/_versionArtifacts.sh -w "$PWD"
cat version.txt
```

### Build Single Platform

```bash
# Linux only
./scripts/_performBuildLinux.sh

# macOS only  
./scripts/_performBuildMacOS.sh

# Windows only
./scripts/_performBuildWindows.sh
```

### Test Only

```bash
dotnet test Tests/Versioner.Tests.csproj --configuration Release --verbosity normal
```

### Publish to GitHub Only

```bash
VERSION=$(cat version.txt)
./scripts/_GithubPublish.sh \
  --version "$VERSION" \
  --github-repo "michalagata/Versioner" \
  --artifacts "DEPLOYMENT/Versioner.Linux.zip,DEPLOYMENT/Versioner.macOS.zip,DEPLOYMENT/Versioner.Windows.zip"
```

## Troubleshooting

### Tests Fail

**Problem:** Test failures block release

**Solution:**
```bash
# Option 1: Fix tests (recommended)
# Investigate failures, fix code, rerun

# Option 2: Emergency release (not recommended)
SKIP_TESTS=true ./scripts/_buildAndPublishAndReleaseAll.sh
```

### GitHub CLI Not Authenticated

**Problem:** `gh: not logged in`

**Solution:**
```bash
gh auth login
# Follow prompts to authenticate
gh auth status
```

### Release Already Exists

**Problem:** Tag `R-{version}` already exists

**Solution:**
```bash
# Delete existing release
gh release delete R-26.01.16.25 --repo michalagata/Versioner --yes

# Delete tag
git push origin :refs/tags/R-26.01.16.25

# Retry release
./scripts/_buildAndPublishAndReleaseAll.sh
```

### Build Artifacts Missing

**Problem:** DEPLOYMENT/ directory empty

**Solution:**
```bash
# Rebuild all platforms
./scripts/_performBuildLinux.sh
./scripts/_performBuildMacOS.sh
./scripts/_performBuildWindows.sh

# Verify
ls -lh DEPLOYMENT/*.zip
```

### Script Permission Denied

**Problem:** `Permission denied` when running scripts

**Solution:**
```bash
chmod +x scripts/*.sh
```

## Complete Example

Full release from scratch:

```bash
#!/bin/bash
set -e

# Navigate to project
cd /Users/anubis/REPOSITORY/net/Versioner

# Execute complete release
./scripts/_buildAndPublishAndReleaseAll.sh

# Output will show:
# ✅ Versioning complete
# ✅ Linux build complete
# ✅ macOS build complete  
# ✅ Windows build complete
# ✅ Tests passed (579/579)
# ✅ Local publish complete
# ✅ GitHub release created

# Verify release
VERSION=$(cat version.txt)
gh release view "R-$VERSION" --repo michalagata/Versioner

echo "Release URL: https://github.com/michalagata/Versioner/releases/tag/R-$VERSION"
```

## Build Artifact Contents

Each ZIP contains:
- `Versioner` or `Versioner.exe` - Main executable
- .NET runtime libraries (self-contained)
- All dependencies
- No .NET SDK required on target machine

**Artifact Sizes:**
- Linux: ~36 MB
- macOS: ~35 MB
- Windows: ~36 MB

## Version Consistency

Different projects may have different versions based on Git history:
- `Core/` - Core library version
- `Cli/` - CLI application version (used for release tag)
- `Tests/` - Test project version

The **release version** uses the CLI project version from `version.txt`.

## CI/CD Integration

Example GitHub Actions workflow:

```yaml
name: Release

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  release:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # Full history for versioning
      
      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'
      
      - name: Setup GitHub CLI
        run: |
          gh auth login --with-token <<< "${{ secrets.GITHUB_TOKEN }}"
      
      - name: Execute Release
        run: ./scripts/_buildAndPublishAndReleaseAll.sh
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Additional Resources

- [README.md](../README.md) - Project overview and usage
- [scripts/README.md](../scripts/README.md) - Detailed script documentation
- [GitHub Releases](https://github.com/michalagata/Versioner/releases) - Published releases
- [Walkthrough](../.gemini/antigravity/brain/*/walkthrough.md) - Recent changes and improvements

## Script Reference

| Script | Purpose | Required |
|--------|---------|----------|
| `_buildAndPublishAndReleaseAll.sh` | Main orchestration | ✅ |
| `_versionArtifacts.sh` | Calculate versions | ✅ |
| `_performBuildLinux.sh` | Build Linux | ✅ |
| `_performBuildMacOS.sh` | Build macOS | ✅ |
| `_performBuildWindows.sh` | Build Windows | ✅ |
| `publish-local.sh` | Organize artifacts | ✅ |
| `_GithubPublish.sh` | Create GitHub release | ✅ |
| `_common.sh` | Shared utilities | ✅ |
| `_testCompleteBuildAndRelease.sh` | Test mode wrapper | Optional |

## Support

For issues or questions:
- Check [GitHub Issues](https://github.com/michalagata/Versioner/issues)
- Review [Recent Releases](https://github.com/michalagata/Versioner/releases)
- Consult script documentation in `scripts/README.md`
