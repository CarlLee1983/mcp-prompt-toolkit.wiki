# Validation Flow

Understanding how validation works in Prompt Tooling SDK.

## Overview

The validation process ensures prompt repositories are correctly structured and all components are valid. This document explains the validation flow step by step.

## Complete Repository Validation

When you run `prompt-toolkit validate repo`, the following flow is executed:

```
1. Load registry.yaml
   ↓
2. Validate registry structure
   ↓
3. Validate all prompt files
   ↓
4. Validate partials directory (if enabled)
   ↓
5. Check partials usage
   ↓
6. Return results
```

## Step-by-Step Flow

### Step 1: Load Registry

```typescript
// Load and parse registry.yaml
const registry = loadYaml(registryPath)
```

**What happens:**
- Reads `registry.yaml` from repository root
- Parses YAML content
- Validates basic structure

**Errors at this stage:**
- File not found
- Invalid YAML syntax
- Missing required fields

### Step 2: Validate Registry Structure

```typescript
// Validate registry schema
const result = validateRegistry(registryPath, repoRoot)
```

**What happens:**
- Validates against Zod schema
- Checks all referenced groups exist
- Checks all referenced prompt files exist
- Validates group structure

**Errors at this stage:**
- Schema validation errors
- Missing group directories
- Missing prompt files
- Invalid group configuration

### Step 3: Validate Prompt Files

```typescript
// For each prompt file
for (const group of registry.groups) {
  for (const file of group.prompts) {
    const result = validatePromptFile(filePath)
    // Collect errors
  }
}
```

**What happens:**
- Loads each prompt YAML file
- Validates against prompt schema
- Checks required fields
- Validates field types

**Errors at this stage:**
- Missing required fields (id, title, description, args, template)
- Invalid field types
- Schema validation errors

### Step 4: Validate Partials Directory

```typescript
// If partials enabled
if (registry.partials?.enabled) {
  const partials = validatePartials(repoRoot, registry.partials.path)
}
```

**What happens:**
- Checks partials directory exists
- Lists all partial files
- Validates file accessibility

**Errors at this stage:**
- Partials directory not found
- File access errors

### Step 5: Check Partials Usage

```typescript
// Check for missing partials and circular dependencies
const errors = validatePartialsUsage(template, partialRoot)
```

**What happens:**
- Extracts partial references from templates
- Checks if referenced partials exist
- Builds dependency graph
- Detects circular dependencies

**Errors at this stage:**
- Missing partial references
- Circular dependencies

## Individual Validation Flows

### Registry Validation Flow

```
Load registry.yaml
  ↓
Parse YAML
  ↓
Validate schema (Zod)
  ↓
Check group directories exist
  ↓
Check prompt files exist
  ↓
Return result
```

### Prompt File Validation Flow

```
Load prompt YAML file
  ↓
Parse YAML
  ↓
Validate schema (Zod)
  ↓
Check required fields
  ↓
Validate field types
  ↓
Return result
```

### Partials Validation Flow

```
Check partials enabled in registry
  ↓
Resolve partials directory path
  ↓
Check directory exists
  ↓
Walk directory for .hbs files
  ↓
Return list of partial files
```

### Partials Usage Check Flow

```
For each prompt file:
  ↓
Extract partial references from template
  ↓
For each partial reference:
  ↓
  Resolve partial path
  ↓
  Check if file exists
  ↓
  If missing → add to errors
  ↓
Build dependency graph
  ↓
Detect cycles in graph
  ↓
Return errors
```

## Error Collection

Errors are collected throughout the validation process:

```typescript
const errors: Array<{ file: string; errors: ZodError }> = []

// During validation
if (!result.success) {
  errors.push({
    file: filePath,
    errors: result.error
  })
}
```

## Result Format

### Success Result

```typescript
{
  passed: true,
  errors: []
}
```

### Failure Result

```typescript
{
  passed: false,
  errors: [
    {
      file: "registry.yaml",
      errors: ZodError
    },
    {
      file: "common/api-design.yaml",
      errors: ZodError
    }
  ]
}
```

## Performance Considerations

### Early Exit

Validation can exit early if critical errors are found:

- Registry validation failure stops further validation
- Missing group directories prevent prompt file validation

### Parallel Processing

For large repositories, consider:
- Validating prompt files in parallel
- Caching parsed YAML files
- Incremental validation

## Validation Levels

### Level 1: Structure

Basic file and directory structure:
- Files exist
- Directories exist
- Basic YAML parsing

### Level 2: Schema

Schema compliance:
- Required fields present
- Field types correct
- Schema validation

### Level 3: References

Reference integrity:
- Referenced files exist
- Partials exist
- No broken links

### Level 4: Semantics

Semantic validation:
- No circular dependencies
- Valid partial usage
- Complete dependency chains

## Related Documentation

- [Project Structure](Project-Structure) - Codebase organization
- [Architecture](Architecture) - System architecture
- [Validating a Repository](Validating-a-Repository) - Usage guide

