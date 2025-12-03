# Prompt Tooling SDK Wiki

Welcome to the Prompt Tooling SDK documentation wiki!

## What is Prompt Tooling SDK?

`@carllee1983/prompt-toolkit` is a TypeScript toolkit designed for validating and managing prompt repositories used with Model Context Protocol (MCP). It provides comprehensive validation for registry files, prompt definitions, and partials directories, ensuring the integrity and correctness of prompt repositories.

## Quick Links

### Getting Started
- [Installation](Installation) - How to install the toolkit
- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Getting Started Guide](Getting-Started) - Complete getting started guide

### User Guide
- [CLI Commands](CLI-Commands) - Complete CLI command reference
- [Programmatic API](Programmatic-API) - Use the toolkit programmatically

### Tutorials
- [Validating a Repository](Validating-a-Repository) - Step-by-step validation guide
- [Working with Partials](Working-with-Partials) - Partials usage guide
- [CI/CD Integration](CI-CD-Integration) - Integrate with CI/CD pipelines

### Architecture
- [Project Structure](Project-Structure) - Understanding the codebase
- [Validation Flow](Validation-Flow) - How validation works
- [Architecture Overview](Architecture) - System architecture

### Troubleshooting
- [Troubleshooting Guide](Troubleshooting) - Common issues and solutions
- [Common Errors](Common-Errors) - Error messages explained

### Best Practices
- [Best Practices](Best-Practices) - Recommended usage patterns
- [Prompt Design](Prompt-Design) - Prompt design guidelines

## Features

- **Registry Validation**: Validate `registry.yaml` structure and ensure all referenced files exist
- **Prompt File Validation**: Validate individual prompt YAML files against schema definitions
- **Partials Validation**: Validate partials directory structure and file existence
- **Partials Usage Validation**: Detect missing partials and circular dependencies in templates
- **Repository Validation**: Complete repository validation workflow that validates all components
- **Type Safety**: Full TypeScript support with type definitions
- **Schema Validation**: Zod-based schema validation for robust type checking

## Installation

```bash
npm install @carllee1983/prompt-toolkit
# or
pnpm add @carllee1983/prompt-toolkit
# or
yarn add @carllee1983/prompt-toolkit
```

## Quick Example

```bash
# Validate entire repository
prompt-toolkit validate repo

# List all prompts
prompt-toolkit list prompts

# Show statistics
prompt-toolkit stats
```

## Resources

- [GitHub Repository](https://github.com/CarlLee1983/prompts-tooling-sdk)
- [npm Package](https://www.npmjs.com/package/@carllee1983/prompt-toolkit)
- [Issues](https://github.com/CarlLee1983/prompts-tooling-sdk/issues)

## Contributing

Contributions are welcome! Please see the [Contributing Guide](https://github.com/CarlLee1983/prompts-tooling-sdk/blob/main/CONTRIBUTING.md) for details.
