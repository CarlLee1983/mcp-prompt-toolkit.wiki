# CLI Commands

Complete reference for all CLI commands available in Prompt Tooling SDK.

## Overview

The CLI tool provides commands for validating, checking, listing, and analyzing prompt repositories. All commands support both text and JSON output formats.

## Command Structure

```bash
prompt-toolkit <command> <subcommand> [options] [arguments]
```

## Global Options

All commands support these global options:

- `--help` - Show help information
- `--version` - Show version number

## Validate Commands

### validate repo

Validates the entire prompt repository, including registry, all prompt files, and partials.

**Syntax:**
```bash
prompt-toolkit validate repo [path]
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)
- `-o, --output <file>` - Write output to file
- `--exit-code` - Exit with non-zero code on validation failure

**Examples:**
```bash
# Validate current directory
prompt-toolkit validate repo

# Validate specific path
prompt-toolkit validate repo /path/to/repo

# JSON output
prompt-toolkit validate repo --format json

# Save to file
prompt-toolkit validate repo --format json --output results.json

# Exit with error code on failure (useful for CI/CD)
prompt-toolkit validate repo --exit-code
```

**What it validates:**
- Registry file structure (`registry.yaml`)
- All referenced prompt files exist
- All prompt files are valid
- Partials directory (if enabled)
- Partials usage (missing partials, circular dependencies)

### validate registry

Validates the `registry.yaml` file structure and ensures all referenced groups and prompts exist.

**Syntax:**
```bash
prompt-toolkit validate registry [path] --repo-root <path>
```

**Arguments:**
- `path` (optional) - Registry file path (default: `registry.yaml`)

**Options:**
- `-r, --repo-root <path>` - Repository root path (default: current directory)
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)

**Examples:**
```bash
# Validate registry.yaml in current directory
prompt-toolkit validate registry

# Validate specific registry file
prompt-toolkit validate registry custom-registry.yaml --repo-root /path/to/repo

# JSON output
prompt-toolkit validate registry --format json
```

**What it validates:**
- Registry YAML structure
- All referenced group directories exist
- All referenced prompt files exist
- Registry schema compliance

### validate file

Validates a single prompt YAML file against the prompt schema.

**Syntax:**
```bash
prompt-toolkit validate file <file-path>
```

**Arguments:**
- `file-path` (required) - Path to prompt YAML file

**Options:**
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)

**Examples:**
```bash
# Validate a prompt file
prompt-toolkit validate file common/api-design.yaml

# Validate with absolute path
prompt-toolkit validate file /path/to/prompt.yaml

# JSON output
prompt-toolkit validate file prompt.yaml --format json
```

**What it validates:**
- Prompt file YAML structure
- Required fields (id, title, description, args, template)
- Field types and formats
- Prompt schema compliance

### validate partials

Validates the partials directory structure and returns all partial files.

**Syntax:**
```bash
prompt-toolkit validate partials [path] --partials-path <path>
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-p, --partials-path <path>` - Partials directory path relative to repo root (default: `partials`)
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)

**Examples:**
```bash
# Validate default partials directory
prompt-toolkit validate partials

# Validate custom partials path
prompt-toolkit validate partials --partials-path templates/partials

# JSON output
prompt-toolkit validate partials --format json
```

**What it validates:**
- Partials directory exists
- All partial files are accessible
- Returns list of all partial files

## Check Commands

### check partials

Checks for missing partial references and circular dependencies in prompt templates.

**Syntax:**
```bash
prompt-toolkit check partials [path]
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)
- `-o, --output <file>` - Write output to file

**Examples:**
```bash
# Check partials usage
prompt-toolkit check partials

# Check specific repository
prompt-toolkit check partials /path/to/repo

# JSON output
prompt-toolkit check partials --format json

# Save to file
prompt-toolkit check partials --format json --output issues.json
```

**What it checks:**
- Missing partial references (partials referenced but not found)
- Circular dependencies (partials that reference each other in a loop)

**Output:**
- Lists all files with partial issues
- Shows missing partial names
- Shows circular dependency chains

## List Commands

### list prompts

Lists all prompts in the repository.

**Syntax:**
```bash
prompt-toolkit list prompts [path] [options]
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-g, --group <group-name>` - Filter by group name
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)
- `--enabled-only` - Show only enabled prompts

**Examples:**
```bash
# List all prompts
prompt-toolkit list prompts

# List prompts in specific group
prompt-toolkit list prompts --group common

# List only enabled prompts
prompt-toolkit list prompts --enabled-only

# JSON output
prompt-toolkit list prompts --format json

# Combined filters
prompt-toolkit list prompts --group laravel --enabled-only
```

**Output format:**
- Text: Shows prompts with group, file, and enabled status
- JSON: Returns array of prompt objects with metadata

### list groups

Lists all groups in the repository.

**Syntax:**
```bash
prompt-toolkit list groups [path] [options]
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)
- `--enabled-only` - Show only enabled groups

**Examples:**
```bash
# List all groups
prompt-toolkit list groups

# List only enabled groups
prompt-toolkit list groups --enabled-only

# JSON output
prompt-toolkit list groups --format json
```

**Output format:**
- Text: Shows groups with name, path, prompt count, and enabled status
- JSON: Returns array of group objects with metadata

## Statistics Command

### stats

Shows comprehensive repository statistics.

**Syntax:**
```bash
prompt-toolkit stats [path]
```

**Arguments:**
- `path` (optional) - Repository root path (default: current directory)

**Options:**
- `-f, --format <format>` - Output format: `text` or `json` (default: `text`)

**Examples:**
```bash
# Show statistics
prompt-toolkit stats

# JSON output
prompt-toolkit stats --format json
```

**Statistics included:**
- Repository path and version
- Groups: total, enabled, disabled, details
- Prompts: total, enabled, disabled
- Partials: enabled status, path, count

**Output example (text):**
```
Repository Statistics:
  Path: /path/to/repo
  Version: 1

Groups:
  Total: 3
  Enabled: 2
  Disabled: 1

Prompts:
  Total: 25
  Enabled: 20
  Disabled: 5

Partials:
  Enabled: Yes
  Path: partials
  Count: 8
```

## Output Formats

### Text Format (Default)

Human-readable output with colors and formatting. Best for interactive use.

### JSON Format

Structured JSON output. Best for:
- CI/CD integration
- Scripting and automation
- Data processing

**Example:**
```bash
prompt-toolkit validate repo --format json
```

**Output:**
```json
{
  "passed": true,
  "errors": []
}
```

## Exit Codes

- `0` - Success
- `1` - Error or validation failure

Use `--exit-code` with validate commands to ensure non-zero exit on failure:

```bash
prompt-toolkit validate repo --exit-code
```

This is useful in CI/CD pipelines to fail builds on validation errors.

## Getting Help

```bash
# General help
prompt-toolkit --help

# Command help
prompt-toolkit validate --help
prompt-toolkit check --help
prompt-toolkit list --help
prompt-toolkit stats --help

# Subcommand help
prompt-toolkit validate repo --help
prompt-toolkit list prompts --help
```

## Related Documentation

- [Quick Start](Quick-Start) - Get started quickly
- [Validating a Repository](Validating-a-Repository) - Detailed validation guide
- [Programmatic API](Programmatic-API) - Use in your code
- [CI/CD Integration](CI-CD-Integration) - Integrate with CI/CD

