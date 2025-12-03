# Installation

This guide covers different ways to install the Prompt Tooling SDK.

## Prerequisites

- **Node.js**: Version 18 or higher
- **Package Manager**: npm, pnpm, or yarn

## Install as Dependency

### Using npm

```bash
npm install @carllee1983/prompt-toolkit
```

### Using pnpm

```bash
pnpm add @carllee1983/prompt-toolkit
```

### Using yarn

```bash
yarn add @carllee1983/prompt-toolkit
```

## Install Globally

To use the CLI tool globally:

### Using npm

```bash
npm install -g @carllee1983/prompt-toolkit
```

### Using pnpm

```bash
pnpm add -g @carllee1983/prompt-toolkit
```

### Using yarn

```bash
yarn global add @carllee1983/prompt-toolkit
```

## Verify Installation

After installation, verify that the CLI is available:

```bash
prompt-toolkit --version
```

You should see the version number (e.g., `0.3.2`).

## Using npx (No Installation Required)

You can also use the CLI without installing it globally by using `npx`:

```bash
npx @carllee1983/prompt-toolkit --help
```

This is useful for one-time usage or in CI/CD pipelines.

## TypeScript Support

The package includes TypeScript type definitions. If you're using TypeScript, you'll get full type support out of the box:

```typescript
import { validatePromptRepo } from '@carllee1983/prompt-toolkit'
// Full TypeScript type support
```

## Next Steps

- [Quick Start Guide](Quick-Start) - Get started in 5 minutes
- [CLI Commands](CLI-Commands) - Learn about available commands
- [Programmatic API](Programmatic-API) - Use the toolkit in your code

