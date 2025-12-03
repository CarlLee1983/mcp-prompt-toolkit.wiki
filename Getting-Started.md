# Getting Started

Complete guide to getting started with Prompt Tooling SDK.

## Overview

Prompt Tooling SDK helps you validate and manage prompt repositories for Model Context Protocol (MCP). It ensures your prompt repository structure is correct and all files are properly configured.

## What You'll Learn

- How to install the toolkit
- Basic validation commands
- Understanding validation results
- Next steps for advanced usage

## Installation

See the [Installation Guide](Installation) for detailed installation instructions.

Quick install:

```bash
npm install @carllee1983/prompt-toolkit
```

## Your First Validation

### 1. Navigate to Your Repository

```bash
cd /path/to/your/prompt-repository
```

### 2. Run Validation

```bash
prompt-toolkit validate repo
```

### 3. Understand the Results

**Success:**
```
✓ Repository validation passed!
```

**Errors:**
The toolkit will show you:
- Which files have errors
- What the errors are
- How to fix them

## Understanding Your Repository

A valid prompt repository should have:

1. **registry.yaml** - Main registry file listing all prompts
2. **Group directories** - Organized prompt files
3. **Partials directory** (optional) - Reusable template fragments

## Basic Commands

### Validate Commands

```bash
# Validate entire repository
prompt-toolkit validate repo

# Validate just the registry
prompt-toolkit validate registry

# Validate a single file
prompt-toolkit validate file path/to/prompt.yaml

# Validate partials
prompt-toolkit validate partials
```

### List Commands

```bash
# List all prompts
prompt-toolkit list prompts

# List prompts in a specific group
prompt-toolkit list prompts --group common

# List only enabled prompts
prompt-toolkit list prompts --enabled-only

# List all groups
prompt-toolkit list groups
```

### Check Commands

```bash
# Check partials usage
prompt-toolkit check partials
```

### Statistics

```bash
# Show repository statistics
prompt-toolkit stats
```

## Output Formats

### Text Output (Default)

```bash
prompt-toolkit validate repo
```

### JSON Output

```bash
prompt-toolkit validate repo --format json
```

### Save to File

```bash
prompt-toolkit validate repo --format json --output results.json
```

## Exit Codes

Use `--exit-code` to exit with non-zero code on validation failure (useful for CI/CD):

```bash
prompt-toolkit validate repo --exit-code
```

## Next Steps

- [CLI Commands](CLI-Commands) - Complete command reference
- [Validating a Repository](Validating-a-Repository) - Detailed validation guide
- [Programmatic API](Programmatic-API) - Use in your code
- [CI/CD Integration](CI-CD-Integration) - Integrate with CI/CD

## Getting Help

```bash
# General help
prompt-toolkit --help

# Command help
prompt-toolkit validate --help
prompt-toolkit list --help
prompt-toolkit check --help
prompt-toolkit stats --help
```

## Common Issues

If you encounter issues, check:

1. **Repository path**: Make sure you're in the correct directory
2. **registry.yaml**: Ensure it exists and is valid
3. **File permissions**: Ensure you have read access to all files

See [Troubleshooting](Troubleshooting) for more help.

