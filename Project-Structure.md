# Project Structure

Understanding the codebase organization of Prompt Tooling SDK.

## Directory Structure

```
prompts-tooling-sdk/
├── src/
│   ├── index.ts              # Main entry point, exports all public APIs
│   ├── cli/                  # CLI implementation
│   │   ├── index.ts          # CLI entry point
│   │   ├── commands/         # Command implementations
│   │   │   ├── validate.ts  # Validate commands
│   │   │   ├── check.ts     # Check commands
│   │   │   ├── list.ts      # List commands
│   │   │   └── stats.ts     # Stats command
│   │   └── utils/           # CLI utilities
│   │       ├── formatters.ts # Output formatting
│   │       ├── logger.ts     # Logging utilities
│   │       └── output.ts     # Output handling
│   ├── validators/           # Validation functions
│   │   ├── validateRepo.ts  # Complete repository validation
│   │   ├── validateRegistry.ts # Registry validation
│   │   ├── validatePromptFile.ts # Prompt file validation
│   │   ├── validatePartials.ts # Partials validation
│   │   └── validatePartialsUsage.ts # Partials usage checking
│   ├── partials/             # Partials utilities
│   │   ├── extractPartials.ts # Extract partial references
│   │   ├── resolvePartialPath.ts # Resolve partial paths
│   │   ├── buildPartialGraph.ts # Build dependency graph
│   │   └── detectCircular.ts # Detect circular dependencies
│   ├── schema/               # Zod schemas
│   │   ├── registry.schema.ts # Registry schema definition
│   │   └── prompt.schema.ts  # Prompt schema definition
│   ├── types/                # TypeScript type definitions
│   │   ├── registry.ts       # Registry types
│   │   └── prompt.ts         # Prompt types
│   └── utils/                # Utility functions
│       ├── loadYaml.ts       # YAML loading
│       └── walkDir.ts        # Directory walking
├── test/                     # Test files
│   ├── validators/           # Validator tests
│   ├── partials/             # Partials tests
│   └── utils/                # Utility tests
├── dist/                     # Build output (TypeScript compilation)
├── .husky/                   # Git hooks
│   └── pre-commit           # Pre-commit hook
├── .github/                  # GitHub configuration
│   └── workflows/           # GitHub Actions workflows
├── eslint.config.mjs        # ESLint configuration
├── tsconfig.json            # TypeScript configuration
├── vitest.config.ts         # Vitest configuration
└── package.json             # Package configuration
```

## Key Modules

### src/index.ts

Main entry point that exports all public APIs:

```typescript
export * from './validators/validatePromptFile'
export * from './validators/validateRegistry'
export * from './validators/validatePartials'
export * from './validators/validateRepo'
```

### src/validators/

Core validation logic:

- **validateRepo.ts**: Orchestrates complete repository validation
- **validateRegistry.ts**: Validates registry.yaml structure and references
- **validatePromptFile.ts**: Validates individual prompt files against schema
- **validatePartials.ts**: Validates partials directory structure
- **validatePartialsUsage.ts**: Checks for missing partials and circular dependencies

### src/schema/

Zod schema definitions for type-safe validation:

- **registry.schema.ts**: Registry YAML structure schema
- **prompt.schema.ts**: Prompt YAML structure schema

### src/partials/

Partials-related utilities:

- **extractPartials.ts**: Extract partial references from templates
- **resolvePartialPath.ts**: Resolve partial file paths
- **buildPartialGraph.ts**: Build dependency graph for partials
- **detectCircular.ts**: Detect circular dependencies in partial graph

### src/cli/

Command-line interface implementation:

- **commands/validate.ts**: Validate command implementations
- **commands/check.ts**: Check command implementations
- **commands/list.ts**: List command implementations
- **commands/stats.ts**: Stats command implementation
- **utils/**: CLI-specific utilities for formatting and output

## Build Output

The `dist/` directory contains compiled JavaScript and TypeScript definition files:

```
dist/
├── index.js              # Main entry point
├── index.d.ts            # TypeScript definitions
└── cli/
    ├── index.js          # CLI entry point
    └── index.d.ts        # CLI TypeScript definitions
```

## Test Structure

Tests mirror the source structure:

```
test/
├── validators/           # Tests for validators
├── partials/            # Tests for partials utilities
└── utils/               # Tests for utilities
```

## Configuration Files

- **eslint.config.mjs**: ESLint configuration (flat config format)
- **tsconfig.json**: TypeScript compiler configuration
- **vitest.config.ts**: Vitest test runner configuration
- **package.json**: Package metadata and scripts

## Entry Points

### CLI Entry Point

```bash
prompt-toolkit
```

Points to: `dist/cli/index.js`

### Programmatic Entry Point

```typescript
import { validatePromptRepo } from '@carllee1983/prompt-toolkit'
```

Points to: `dist/index.js`

## Module Dependencies

### Core Dependencies

- **zod**: Schema validation
- **js-yaml**: YAML parsing
- **glob**: File pattern matching

### CLI Dependencies

- **commander**: CLI framework
- **ora**: Loading spinners
- **chalk**: Terminal colors

### Dev Dependencies

- **typescript**: TypeScript compiler
- **vitest**: Test framework
- **eslint**: Linting
- **husky**: Git hooks

## Related Documentation

- [Architecture](Architecture) - System architecture overview
- [Validation Flow](Validation-Flow) - How validation works
- [Programmatic API](Programmatic-API) - API usage

