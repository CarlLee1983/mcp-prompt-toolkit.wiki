# Architecture

System architecture and design decisions for Prompt Tooling SDK.

## Overview

Prompt Tooling SDK is built with TypeScript and follows a modular architecture with clear separation of concerns.

## Architecture Layers

```
┌─────────────────────────────────────┐
│         CLI Interface               │
│  (Commands, Output, Formatting)     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Validation Layer                │
│  (Repo, Registry, File, Partials)  │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Schema Layer                   │
│  (Zod Schemas, Type Definitions)    │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│      Utility Layer                  │
│  (YAML, File System, Partials)     │
└─────────────────────────────────────┘
```

## Core Components

### 1. CLI Layer

**Purpose:** Command-line interface and user interaction

**Components:**
- Command definitions (validate, check, list, stats)
- Output formatting (text, JSON)
- User feedback (spinners, colors, messages)

**Key Files:**
- `src/cli/index.ts` - CLI entry point
- `src/cli/commands/*.ts` - Command implementations
- `src/cli/utils/*.ts` - CLI utilities

### 2. Validation Layer

**Purpose:** Core validation logic

**Components:**
- Repository validation
- Registry validation
- Prompt file validation
- Partials validation
- Partials usage checking

**Key Files:**
- `src/validators/validateRepo.ts`
- `src/validators/validateRegistry.ts`
- `src/validators/validatePromptFile.ts`
- `src/validators/validatePartials.ts`
- `src/validators/validatePartialsUsage.ts`

### 3. Schema Layer

**Purpose:** Type-safe schema definitions

**Components:**
- Zod schemas for validation
- TypeScript type definitions
- Type inference

**Key Files:**
- `src/schema/registry.schema.ts`
- `src/schema/prompt.schema.ts`
- `src/types/registry.ts`
- `src/types/prompt.ts`

### 4. Utility Layer

**Purpose:** Reusable utility functions

**Components:**
- YAML loading and parsing
- File system operations
- Partials processing
- Directory walking

**Key Files:**
- `src/utils/loadYaml.ts`
- `src/utils/walkDir.ts`
- `src/partials/*.ts`

## Design Patterns

### 1. Schema-First Validation

All validation uses Zod schemas for type-safe validation:

```typescript
const schema = z.object({
  id: z.string(),
  title: z.string(),
  // ...
})

const result = schema.safeParse(data)
```

**Benefits:**
- Type safety
- Runtime validation
- Clear error messages
- Type inference

### 2. Functional Composition

Validation functions are composed from smaller functions:

```typescript
function validateRepo(repoRoot: string) {
  const registry = validateRegistry(...)
  const prompts = validatePrompts(...)
  const partials = validatePartials(...)
  return combineResults(...)
}
```

**Benefits:**
- Modularity
- Testability
- Reusability

### 3. Error Collection

Errors are collected and returned together:

```typescript
const errors: ValidationError[] = []

// Collect errors from multiple sources
errors.push(...registryErrors)
errors.push(...promptErrors)
errors.push(...partialErrors)

return { passed: errors.length === 0, errors }
```

**Benefits:**
- Complete error reporting
- Better user experience
- Easier debugging

## Data Flow

### Validation Request Flow

```
User/CLI
  ↓
validatePromptRepo(repoRoot)
  ↓
validateRegistry(registryPath, repoRoot)
  ↓
validatePromptFile(filePath) [for each file]
  ↓
validatePartials(repoRoot, partialPath)
  ↓
validatePartialsUsage(template, partialRoot)
  ↓
Combine Results
  ↓
Return to User/CLI
```

### CLI Command Flow

```
CLI Input
  ↓
Parse Arguments
  ↓
Execute Command
  ↓
Call Validation Functions
  ↓
Format Output
  ↓
Display Results
```

## Type System

### Type Definitions

All types are defined in `src/types/`:

- **Registry Types**: Registry structure and groups
- **Prompt Types**: Prompt structure and arguments

### Schema Validation

Zod schemas provide:
- Runtime validation
- Type inference
- Error messages

### Type Safety

TypeScript ensures:
- Compile-time type checking
- IntelliSense support
- Refactoring safety

## Error Handling

### Error Types

1. **Validation Errors**: Schema validation failures
2. **File Errors**: Missing files, access errors
3. **Reference Errors**: Missing references, broken links
4. **Circular Dependency Errors**: Circular partial references

### Error Reporting

Errors are reported with:
- File path
- Error location (field path)
- Error message
- Context information

## Extensibility

### Adding New Validators

1. Create validator function in `src/validators/`
2. Add to `validateRepo` if needed
3. Export from `src/index.ts`
4. Add CLI command if needed

### Adding New Commands

1. Create command in `src/cli/commands/`
2. Register in `src/cli/index.ts`
3. Add help documentation

### Custom Schemas

1. Define Zod schema in `src/schema/`
2. Create TypeScript types in `src/types/`
3. Use in validators

## Testing Strategy

### Unit Tests

- Test individual validators
- Test utility functions
- Test schema validation

### Integration Tests

- Test complete validation flows
- Test CLI commands
- Test error scenarios

## Performance Considerations

### Optimization Strategies

1. **Lazy Loading**: Load files only when needed
2. **Caching**: Cache parsed YAML files
3. **Early Exit**: Stop on critical errors
4. **Parallel Processing**: Validate files in parallel (future)

### Current Limitations

- Sequential file validation
- No incremental validation
- Full repository scan required

## Related Documentation

- [Project Structure](Project-Structure) - Codebase organization
- [Validation Flow](Validation-Flow) - Validation process
- [Programmatic API](Programmatic-API) - API usage

