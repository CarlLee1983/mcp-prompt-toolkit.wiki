# Quick Start

Get up and running with Prompt Tooling SDK in 5 minutes.

## Step 1: Install

```bash
npm install @carllee1983/prompt-toolkit
```

Or use npx without installation:

```bash
npx @carllee1983/prompt-toolkit --help
```

## Step 2: Navigate to Your Repository

```bash
cd /path/to/your/prompt-repository
```

## Step 3: Validate Your Repository

```bash
prompt-toolkit validate repo
```

This will validate:
- Registry file (`registry.yaml`)
- All prompt files
- Partials directory (if enabled)

## Step 4: Check Results

If validation passes, you'll see:

```
✓ Repository validation passed!
```

If there are errors, they will be displayed with details about what needs to be fixed.

## Common Commands

### List All Prompts

```bash
prompt-toolkit list prompts
```

### Show Statistics

```bash
prompt-toolkit stats
```

### Check Partials Usage

```bash
prompt-toolkit check partials
```

## Next Steps

- [CLI Commands](CLI-Commands) - Learn all available commands
- [Validating a Repository](Validating-a-Repository) - Detailed validation guide
- [Programmatic API](Programmatic-API) - Use in your code

## Example: Complete Workflow

```bash
# 1. Install
npm install @carllee1983/prompt-toolkit

# 2. Navigate to repository
cd my-prompt-repo

# 3. Validate everything
prompt-toolkit validate repo

# 4. List prompts
prompt-toolkit list prompts

# 5. Check for issues
prompt-toolkit check partials

# 6. View statistics
prompt-toolkit stats
```

## Getting Help

```bash
# Show help
prompt-toolkit --help

# Show command-specific help
prompt-toolkit validate --help
prompt-toolkit list --help
```

