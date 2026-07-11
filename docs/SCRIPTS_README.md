# Versioner Scripts for macOS/Linux

This directory contains shell scripts for macOS/Linux that provide equivalent functionality to the Windows batch files.

## Available Scripts

### Build Scripts
- **`_performBuildMacOS.sh`** - Builds Versioner for macOS platform (Intel x64 or ARM64)
- **`_performBuildLinux.sh`** - Builds Versioner for Linux platform
- **`_performBuildWindows.sh`** - Builds Versioner for Windows platform (cross-platform build)
- **`_buildAndPublishAndReleaseAll.sh`** - Complete build pipeline (all platforms + tests + GitHub release)

### Publish Scripts
- **`_publishLocal.sh`** - Publishes NuGet packages and installs Versioner locally (auto-detects platform)
- **`_GithubPublish.sh`** - Creates GitHub release with all platform artifacts

### Utility Scripts
- **`__push.sh`** - Git push with timestamped commit message
- **`_delBAK.sh`** - Deletes all .bak files recursively
- **`_versionArtifacts.sh`** - Versions project files using Versioner
- **`_installVersioner.sh`** - Installs Versioner to `$HOME/Apps/Versioner/`

## Installation

1. **Build for your platform:**
   ```bash
   # macOS (auto-detects Intel x64 or ARM64)
   ./scripts/_performBuildMacOS.sh
   
   # Linux
   ./scripts/_performBuildLinux.sh
   
   # Windows (cross-platform)
   ./scripts/_performBuildWindows.sh
   ```

2. **Install locally:**
   ```bash
   # Auto-detects your platform (macOS, Linux, or Windows) and installs appropriate version
   ./scripts/_publishLocal.sh
   ```

3. **Verify installation:**
   ```bash
   $HOME/Apps/Versioner/Versioner.Cli --version
   ```

## Usage

### Building Versioner
```bash
# Build for macOS (auto-detects Intel x64 or ARM64)
./scripts/_performBuildMacOS.sh

# Build for Linux
./scripts/_performBuildLinux.sh

# Build for Windows (cross-platform)
./scripts/_performBuildWindows.sh

# Build all platforms + run tests + create GitHub release
./scripts/_buildAndPublishAndReleaseAll.sh
```

### Publishing and Installation
```bash
# Publish NuGet packages and install locally (auto-detects platform)
./scripts/_publishLocal.sh

# Skip cleanup (preserve artifacts for GitHub release)
./scripts/_publishLocal.sh --no-cleanup

# Create GitHub release with all artifacts
./scripts/_GithubPublish.sh
```

### Versioning Projects
```bash
# Navigate to your project directory
cd /path/to/your/project

# Run versioning
/path/to/Versioner/_versionArtifacts.sh
```

### Git Operations
```bash
# Push with timestamp
./__push.sh

# Clean up backup files
./_delBAK.sh
```

## Configuration

### Platform Detection
The `_publishLocal.sh` script automatically detects your platform:
- **macOS**: Installs from `DEPLOYMENT/Versioner.macOS.zip` (supports both Intel x64 and ARM64)
- **Linux**: Installs from `DEPLOYMENT/Versioner.Linux.zip`
- **Windows**: Installs from `DEPLOYMENT/Versioner.Windows.zip` (via Git Bash/WSL)

Installation directory: `$HOME/Apps/Versioner/`

To use Versioner after installation:
```bash
$HOME/Apps/Versioner/Versioner.Cli -w /path/to/project
```

## Windows Equivalents

| Windows Script | macOS/Linux Script | Description |
|----------------|-------------------|-------------|
| `__push.bat` | `__push.sh` | Git push with timestamp |
| `_delBAK.bat` | `_delBAK.sh` | Delete .bak files |
| `_versionArtifacts.bat` | `_versionArtifacts.sh` | Version project files |
| `_performBuildWindows.bat` | `_performBuildWindows.sh` | Build Windows version |
| N/A | `_performBuildLinux.sh` | Build Linux version |
| N/A | `_installVersioner.sh` | Install Versioner |

## Requirements

- .NET 8.0 SDK
- Git
- zip utility (usually pre-installed on macOS/Linux)
- 7z (for Windows builds, if available)
