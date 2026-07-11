# Three-Segment Version Support

## Overview

Versioner now fully supports **3-segment versions** (X.Y.W) found in existing `.csproj`, `.props`, and `.nuspec` files. These versions are automatically normalized to the standard 4-segment format (X.Y.Z.W) before any calculations.

## Version Interpretation

When a 3-segment version is detected (e.g., `1.2.3`), it is interpreted as:

- **X** = Major
- **Y** = Minor  
- **W** = Hotfix

The missing **Z** component (Patch/Day-of-Year) is calculated automatically based on the current date.

## Normalization Process

### Input: `X.Y.W` (3 segments)
### Output: `X.Y.Z.W` (4 segments)

Where:
- **X**, **Y**, **W** are preserved from the original version
- **Z** is calculated as the **day of year** from the current date (1-366)

### Examples

| Input Version | Date | Normalized Output | Explanation |
|--------------|------|-------------------|-------------|
| `1.2.3` | 2026-01-17 | `1.2.17.3` | Day 17 of year 2026 |
| `5.10.42` | 2026-01-17 | `5.10.17.42` | Day 17 of year 2026 |
| `10.20.30` | 2026-12-31 | `10.20.365.30` | Day 365 (last day of non-leap year) |
| `1.2.3` | 2024-12-31 | `1.2.366.3` | Day 366 (leap year) |

## Implementation Details

### Core Function

The normalization is implemented in `Core/Helper/SemVerHelper.cs`:

```csharp
public static string NormalizeToFourSegment(string version, DateTime commitDate)
{
    if (string.IsNullOrWhiteSpace(version))
        return "1.0.0.0";
        
    var parts = version.Split('.');
    
    // Already 4 segments - return as-is
    if (parts.Length == 4)
        return version;
    
    // 3 segments - insert day-of-year as Z component
    if (parts.Length == 3)
    {
        string major = parts[0];
        string minor = parts[1]; 
        string dayOfYear = commitDate.DayOfYear.ToString();
        string hotfix = parts[2];
        
        return $"{major}.{minor}.{dayOfYear}.{hotfix}";
    }
    
    // Invalid format - return default
    return "1.0.0.0";
}
```

### Integration Points

The normalization is applied automatically in:

1. **`VersionExtractor.ExtractCurrentVersionsFromSdk()`** - for `.csproj` files
2. **`VersionExtractor.ExtractCurrentVersionsFromProps()`** - for `.props` files  
3. **`VersionExtractor.ExtractCurrentVersionsFromNuSpec()`** - for `.nuspec` files

### File Types Affected

| File Type | Extension | Normalization Applied |
|-----------|-----------|----------------------|
| C# Project | `.csproj` | ✅ Yes |
| MSBuild Props | `.props` | ✅ Yes |
| NuGet Spec | `.nuspec` | ✅ Yes |
| Package JSON | `package.json` | ❌ No (uses semantic versioning) |

## Output Format

**All versions are written back to files in 4-segment format (X.Y.Z.W).**

This ensures:
- ✅ Consistency across all project files
- ✅ Compatibility with .NET versioning standards
- ✅ Proper semantic versioning for NuGet packages
- ✅ Backward compatibility with existing 3-segment versions

## Validation

The helper also provides validation:

```csharp
public static bool IsValidVersionFormat(string version)
{
    if (string.IsNullOrWhiteSpace(version))
        return false;
        
    var parts = version.Split('.');
    return parts.Length == 3 || parts.Length == 4;
}
```

## Edge Cases

### 2-Segment Versions (Invalid)

Versions with only 2 segments (e.g., `1.2`) are considered **invalid** and will return the default version `1.0.0.0`.

**Example:**
- Input: `1.2` (VersionPrefix without VersionSuffix)
- Output: `1.0.0.0` (default)

### Pre-release Suffixes

Pre-release suffixes are preserved during normalization:

**Example:**
- Input: `1.2.3-alpha`
- Normalized: `1.2.{DayOfYear}.3-alpha`
- Output: `1.2.17.3-alpha` (on day 17)

### Invalid Formats

Versions with < 3 or > 4 segments return the default `1.0.0.0`:

- `1` → `1.0.0.0`
- `1.2` → `1.0.0.0`
- `1.2.3.4.5` → `1.0.0.0`

## Testing

Comprehensive test coverage is provided in:

- `Tests/UnitTests/ThreeSegmentVersionTests.cs` - Core normalization logic
- `Tests/UnitTests/VersionExtractorTests.cs` - Integration with file extraction
- `Tests/UnitTests/SemVerHelperTests.cs` - Helper function validation

### Test Examples

```csharp
[Theory]
[InlineData("1.2.3", 2026, 1, 17, "1.2.17.3")]
[InlineData("5.10.42", 2026, 1, 17, "5.10.17.42")]
[InlineData("10.20.30", 2026, 12, 31, "10.20.365.30")]
public void NormalizeToFourSegment_ThreeSegmentInput_AddsCalculatedDayOfYear(
    string input, int year, int month, int day, string expected)
{
    var commitDate = new DateTime(year, month, day);
    var result = SemVerHelper.NormalizeToFourSegment(input, commitDate);
    result.Should().Be(expected);
}
```

## Migration Guide

### For Existing Projects

If your project currently uses 3-segment versions:

1. **No action required** - Versioner will automatically detect and normalize
2. **First run** - Versions will be converted to 4-segment format
3. **Subsequent runs** - 4-segment versions will be maintained

### Example Migration

**Before (`.csproj`):**
```xml
<PropertyGroup>
  <Version>1.2.3</Version>
</PropertyGroup>
```

**After first Versioner run:**
```xml
<PropertyGroup>
  <Version>1.2.17.3</Version>  <!-- Day 17 of year -->
</PropertyGroup>
```

## Backward Compatibility

✅ **Fully backward compatible** - existing 3-segment versions are supported  
✅ **Non-breaking** - no changes required to existing workflows  
✅ **Automatic** - normalization happens transparently  

## See Also

- [VERSIONING_LOGIC.md](../VERSIONING_LOGIC.md) - Complete versioning logic
- [README.md](../README.md) - Main documentation
- `Core/Helper/SemVerHelper.cs` - Implementation
- `Tests/UnitTests/ThreeSegmentVersionTests.cs` - Test suite
