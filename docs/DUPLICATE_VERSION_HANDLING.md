# Duplicate Version Property Handling

## Overview

Versioner automatically **detects and removes duplicate version properties** from project files before applying new versions. This ensures clean, maintainable project files and prevents conflicts in version resolution.

## Supported File Types

| File Type | Extension | Duplicate Detection | Duplicate Removal |
|-----------|-----------|---------------------|-------------------|
| C# SDK Project | `.csproj` | ✅ Yes | ✅ Yes |
| MSBuild Props | `.props` | ✅ Yes | ✅ Yes |
| NuGet Spec | `.nuspec` | ✅ Yes | ✅ Yes |
| Dockerfile | `Dockerfile` | ✅ Yes | ✅ Yes |
| Package JSON | `package.json` | ℹ️ N/A | ℹ️ N/A (JSON prevents duplicates) |

## Version Properties Monitored

The following properties are checked for duplicates:

### XML-based files (.csproj, .props)
- `<Version>`
- `<AssemblyVersion>`
- `<FileVersion>`
- `<AssemblyInformationalVersion>`
- `<VersionPrefix>`
- `<VersionSuffix>`
- `<PackageVersion>`

### NuSpec files (.nuspec)
- `<version>`

### Dockerfiles
- `LABEL version=`

## Detection and Removal Logic

### Strategy: Keep Last Occurrence

When duplicates are found, Versioner:
1. **Detects** all occurrences of version properties across all `<PropertyGroup>` elements
2. **Keeps** only the **LAST occurrence** of each property
3. **Removes** all previous occurrences
4. **Logs** a warning with details about what was removed

### Example: .csproj with Duplicates

**Before (with duplicates):**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <Version>1.0.0</Version>
    <AssemblyVersion>1.0.0.0</AssemblyVersion>
  </PropertyGroup>
  
  <PropertyGroup>
    <Version>2.0.0</Version>
    <AssemblyVersion>2.0.0.0</AssemblyVersion>
  </PropertyGroup>
  
  <PropertyGroup>
    <Version>3.0.0</Version>
  </PropertyGroup>
</Project>
```

**After (duplicates removed):**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
  </PropertyGroup>
  
  <PropertyGroup>
    <AssemblyVersion>2.0.0.0</AssemblyVersion>
  </PropertyGroup>
  
  <PropertyGroup>
    <Version>3.0.0</Version>
  </PropertyGroup>
</Project>
```

**Log Output:**
```
[WARN] Removed 4 duplicate version properties from ProjectName.csproj: Version=2, AssemblyVersion=1
```

## Execution Flow

### 1. Detection Phase (Before Extraction)

Versioner checks for duplicates **before** reading the current version:

```
File Read → Duplicate Detection → Duplicate Removal → Version Extraction → Version Calculation → Version Application
```

### 2. Automatic Cleanup

No user action required - duplicates are removed automatically:

```csharp
// Internally called by VersionExtractor
int duplicatesRemoved = DuplicateVersionCleaner.RemoveDuplicatesFromXmlDocument(
    document, filePath);
```

### 3. Logging

All duplicate removals are logged as **warnings** with:
- **File path**
- **Total count** of duplicates removed
- **Breakdown** by property name

Example log:
```
[WARN] Removed 3 duplicate version properties from Core/MyProject.csproj: Version=2, VersionPrefix=1
```

## Why This Matters

### Problem: Duplicate Properties

Duplicate version properties can occur when:
- Manual edits create multiple PropertyGroups
- Merge conflicts introduce duplicates
- Project file generation tools add duplicate entries
- Migration from older project formats

### Issues Caused by Duplicates

1. **Ambiguity:** Which version should MSBuild use?
2. **Build warnings:** Some tooling warns about duplicates
3. **Maintenance:** Hard to track which property is "active"
4. **Versioning errors:** Versioner might read the wrong value

### Solution: Automatic Cleanup

Versioner ensures:
- ✅ **One source of truth** for each version property
- ✅ **Clean project files** after versioning
- ✅ **Predictable behavior** (last occurrence wins)
- ✅ **Audit trail** via warning logs

## File-Specific Behavior

### .csproj and .props Files

- **Scope:** All `<PropertyGroup>` elements in the file
- **Strategy:** Keep last occurrence of each property
- **Empty PropertyGroups:** Preserved (not removed)
- **Other properties:** Unaffected (only version properties are deduplicated)

### .nuspec Files

- **Scope:** `<metadata>` element only
- **Strategy:** Keep last `<version>` element
- **Case-insensitive:** Handles both `<version>` and `<Version>`

### Dockerfiles

- **Scope:** All `LABEL` instructions containing `version=`
- **Strategy:** Keep last version label
- **Line order:** Preserved for non-duplicate lines
- **Comments:** Preserved

## Testing Duplicate Detection

Versioner includes comprehensive tests for duplicate handling:

```bash
# Run duplicate cleaner tests
dotnet test --filter "FullyQualifiedName~DuplicateVersionCleanerTests"

# Expected output:
# Passed! - Failed: 0, Passed: 17, Skipped: 0, Total: 17
```

### Test Coverage

✅ No duplicates (baseline)  
✅ Duplicate `<Version>` properties  
✅ Multiple duplicate properties simultaneously  
✅ `<VersionPrefix>` and `<VersionSuffix>` duplicates  
✅ Null/empty documents  
✅ Missing Project element  
✅ NuSpec duplicate handling  
✅ Dockerfile duplicate handling  
✅ Preservation of non-version properties  

## API Reference

### Core Class: `DuplicateVersionCleaner`

Located in: `Core/Helper/DuplicateVersionCleaner.cs`

#### Primary Methods

```csharp
// Remove duplicates from .csproj or .props
public static int RemoveDuplicatesFromXmlDocument(
    XDocument document, 
    string filePath)

// Remove duplicates from .nuspec
public static int RemoveDuplicatesFromNuspec(
    XDocument document, 
    string filePath)

// Remove duplicates from Dockerfile
public static (string cleanedContent, int duplicatesRemoved) 
    RemoveDuplicatesFromDockerfile(
        string dockerfileContent, 
        string dockerfilePath)
```

#### Utility Methods

```csharp
// Check if duplicates exist
public static bool HasDuplicateVersionProperties(XDocument document)

// Get detailed duplicate counts
public static Dictionary<string, int> GetDuplicateVersionProperties(
    XDocument document)
```

## Integration Points

Duplicate removal is integrated at key extraction points:

| Component | Method | Integration Point |
|-----------|--------|-------------------|
| `VersionExtractor` | `ExtractCurrentVersionsFromSdk()` | Before reading .csproj |
| `VersionExtractor` | `ExtractCurrentVersionsFromProps()` | Before reading .props |
| `VersionExtractor` | `ExtractCurrentVersionsFromNuSpec()` | Before reading .nuspec |

## Performance Considerations

- **Minimal overhead:** Detection uses LINQ queries on in-memory XML
- **Single pass:** Duplicates removed in one iteration
- **No file I/O:** Works on XDocument objects already loaded
- **Lazy execution:** Only executes if version properties exist

## Troubleshooting

### Q: Why was my version property removed?

**A:** If you had multiple version properties, Versioner kept the **last one** and removed earlier occurrences. Check the warning log for details.

### Q: Can I disable duplicate removal?

**A:** No, duplicate removal is automatic and cannot be disabled. It's a safety feature to ensure clean project files.

### Q: What if I intentionally have multiple PropertyGroups?

**A:** Multiple `<PropertyGroup>` elements are fine, but each **version property** should appear only once across all groups.

**Good:**
```xml
<PropertyGroup>
  <Version>1.0.0</Version>
</PropertyGroup>
<PropertyGroup Condition="'$(Configuration)' == 'Debug'">
  <DebugSymbols>true</DebugSymbols>
</PropertyGroup>
```

**Bad (will be cleaned):**
```xml
<PropertyGroup>
  <Version>1.0.0</Version>
</PropertyGroup>
<PropertyGroup>
  <Version>2.0.0</Version>  <!-- Duplicate, will be kept -->
</PropertyGroup>
```

### Q: Does duplicate removal modify my file on disk?

**A:** Yes, if duplicates are found:
1. They are removed from the in-memory XML document
2. The cleaned document is saved back to disk
3. A warning is logged

## Best Practices

1. **Review warnings:** Check logs after versioning to see if duplicates were found
2. **Prevent duplicates:** Use version inheritance (e.g., `Directory.Build.props`) instead of repeating properties
3. **Single source:** Consolidate version properties into one `<PropertyGroup>`
4. **Conditional groups:** Use conditions on PropertyGroups, not duplicate properties

## See Also

- [VERSION_PROPERTY_INJECTION.md](VERSION_PROPERTY_INJECTION.md) - How Versioner adds missing version properties
- [VERSIONING_LOGIC.md](../VERSIONING_LOGIC.md) - Overall versioning logic
- [README.md](../README.md) - Main documentation
- `Tests/UnitTests/VersionDuplicateHandlingTests.cs` - Integration tests for duplicate handling during versioning
- `Tests/UnitTests/DuplicateVersionCleanerTests.cs` - Unit tests for duplicate cleaner
