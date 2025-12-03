# Programmatic API

Complete reference for using Prompt Tooling SDK programmatically in your TypeScript/JavaScript code.

## Installation

```bash
npm install @carllee1983/prompt-toolkit
```

## Import

```typescript
import {
  validatePromptRepo,
  validateRegistry,
  validatePromptFile,
  validatePartials
} from '@carllee1983/prompt-toolkit'
```

## API Functions

### validatePromptRepo

Validates the entire prompt repository, including registry, all prompt files, and partials.

**Signature:**
```typescript
function validatePromptRepo(repoRoot: string): {
  passed: boolean
  errors: Array<{ file: string; errors: ZodError }>
}
```

**Parameters:**
- `repoRoot` (string) - Path to the repository root directory

**Returns:**
- `passed` (boolean) - Whether validation passed
- `errors` (Array) - Array of validation errors, each containing:
  - `file` (string) - Path to the file with errors
  - `errors` (ZodError) - Zod validation errors

**Example:**
```typescript
import { validatePromptRepo } from '@carllee1983/prompt-toolkit'

const result = validatePromptRepo('/path/to/prompt-repo')

if (result.passed) {
  console.log('Repository validation passed!')
} else {
  console.error('Validation errors:')
  result.errors.forEach(({ file, errors }) => {
    console.error(`File: ${file}`)
    errors.errors.forEach(err => {
      console.error(`  - ${err.path.join('.')}: ${err.message}`)
    })
  })
}
```

**What it validates:**
- Registry file structure
- All referenced prompt files
- All prompt file schemas
- Partials directory (if enabled)
- Partials usage (missing partials, circular dependencies)

### validateRegistry

Validates the `registry.yaml` file structure and ensures all referenced groups and prompts exist.

**Signature:**
```typescript
function validateRegistry(
  registryPath: string,
  repoRoot: string
): ZodSafeParseReturnType<RegistryDefinition>
```

**Parameters:**
- `registryPath` (string) - Path to the registry.yaml file
- `repoRoot` (string) - Path to the repository root directory

**Returns:**
- `success` (boolean) - Whether validation passed
- `data` (RegistryDefinition) - Parsed registry data (if successful)
- `error` (ZodError) - Validation errors (if failed)

**Throws:**
- `Error` if group folders or prompt files are missing

**Example:**
```typescript
import { validateRegistry } from '@carllee1983/prompt-toolkit'

const result = validateRegistry(
  '/path/to/registry.yaml',
  '/path/to/repo-root'
)

if (result.success) {
  console.log('Registry is valid!')
  console.log('Groups:', Object.keys(result.data.groups))
  console.log('Version:', result.data.version)
} else {
  console.error('Registry validation failed:')
  result.error.errors.forEach(err => {
    console.error(`  - ${err.path.join('.')}: ${err.message}`)
  })
}
```

**Registry Structure:**
```typescript
interface RegistryDefinition {
  version: number
  globals?: Record<string, string>
  partials?: {
    enabled: boolean
    path: string
  }
  groups: Record<string, RegistryGroup>
}

interface RegistryGroup {
  path: string
  enabled: boolean
  prompts: string[]
}
```

### validatePromptFile

Validates a single prompt YAML file against the prompt schema.

**Signature:**
```typescript
function validatePromptFile(
  filePath: string
): ZodSafeParseReturnType<PromptDefinition>
```

**Parameters:**
- `filePath` (string) - Path to the prompt YAML file

**Returns:**
- `success` (boolean) - Whether validation passed
- `data` (PromptDefinition) - Parsed prompt data (if successful)
- `error` (ZodError) - Validation errors (if failed)

**Example:**
```typescript
import { validatePromptFile } from '@carllee1983/prompt-toolkit'

const result = validatePromptFile('/path/to/prompt.yaml')

if (result.success) {
  console.log('Prompt is valid!')
  console.log('ID:', result.data.id)
  console.log('Title:', result.data.title)
  console.log('Args:', Object.keys(result.data.args))
} else {
  console.error('Prompt validation failed:')
  result.error.errors.forEach(err => {
    console.error(`  - ${err.path.join('.')}: ${err.message}`)
  })
}
```

**Prompt Structure:**
```typescript
interface PromptDefinition {
  id: string
  title: string
  description: string
  args: Record<string, PromptArg>
  template: string
}

interface PromptArg {
  type: 'string' | 'number' | 'boolean' | 'object'
  description?: string
  required?: boolean
  default?: unknown
}
```

### validatePartials

Validates and returns all partial files in the specified directory.

**Signature:**
```typescript
function validatePartials(
  repoRoot: string,
  partialPath?: string
): string[]
```

**Parameters:**
- `repoRoot` (string) - Path to the repository root directory
- `partialPath` (string, optional) - Path to the partials directory (relative to repoRoot)

**Returns:**
- `string[]` - Array of partial file paths, or empty array if `partialPath` is undefined

**Throws:**
- `Error` if partials folder does not exist (when `partialPath` is provided)

**Example:**
```typescript
import { validatePartials } from '@carllee1983/prompt-toolkit'

// Validate default partials directory
const partials = validatePartials('/path/to/repo-root', 'partials')

console.log(`Found ${partials.length} partial files:`)
partials.forEach(partial => {
  console.log(`  - ${partial}`)
})

// If partialPath is undefined, returns empty array
const noPartials = validatePartials('/path/to/repo-root')
console.log(noPartials) // []
```

## Type Definitions

### RegistryDefinition

```typescript
interface RegistryDefinition {
  version: number
  globals?: Record<string, string>
  partials?: {
    enabled: boolean
    path: string
  }
  groups: Record<string, RegistryGroup>
}

interface RegistryGroup {
  path: string
  enabled: boolean
  prompts: string[]
}
```

### PromptDefinition

```typescript
interface PromptDefinition {
  id: string
  title: string
  description: string
  args: Record<string, PromptArg>
  template: string
}

interface PromptArg {
  type: 'string' | 'number' | 'boolean' | 'object'
  description?: string
  required?: boolean
  default?: unknown
}
```

## Complete Example

```typescript
import {
  validatePromptRepo,
  validateRegistry,
  validatePromptFile,
  validatePartials
} from '@carllee1983/prompt-toolkit'

const repoRoot = '/path/to/prompt-repo'

// 1. Validate entire repository
const repoResult = validatePromptRepo(repoRoot)
if (!repoResult.passed) {
  console.error('Repository validation failed')
  process.exit(1)
}

// 2. Validate registry
const registryResult = validateRegistry(
  `${repoRoot}/registry.yaml`,
  repoRoot
)
if (!registryResult.success) {
  console.error('Registry validation failed')
  process.exit(1)
}

// 3. Validate a specific prompt file
const promptResult = validatePromptFile(
  `${repoRoot}/common/api-design.yaml`
)
if (!promptResult.success) {
  console.error('Prompt validation failed')
  process.exit(1)
}

// 4. Validate partials
const partials = validatePartials(repoRoot, 'partials')
console.log(`Found ${partials.length} partial files`)

console.log('All validations passed!')
```

## Error Handling

All validation functions return results that you should check:

```typescript
// Good: Check result
const result = validatePromptFile('/path/to/prompt.yaml')
if (!result.success) {
  // Handle error
  console.error(result.error)
}

// Bad: Don't assume success
const result = validatePromptFile('/path/to/prompt.yaml')
console.log(result.data.id) // May throw if validation failed
```

## TypeScript Support

The package includes full TypeScript type definitions. You'll get:
- Type checking for all function parameters
- Autocomplete for return types
- Type inference for parsed data

```typescript
import { validateRegistry } from '@carllee1983/prompt-toolkit'

const result = validateRegistry('/path/to/registry.yaml', '/path/to/repo')

if (result.success) {
  // TypeScript knows result.data is RegistryDefinition
  const groups = result.data.groups // Type: Record<string, RegistryGroup>
  const version = result.data.version // Type: number
}
```

## Related Documentation

- [CLI Commands](CLI-Commands) - Command-line usage
- [Validating a Repository](Validating-a-Repository) - Step-by-step guide
- [Schema Definitions](Schema-Definitions) - Detailed schema documentation

