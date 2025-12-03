# Validating a Repository

Step-by-step guide to validating a prompt repository.

## Overview

This guide walks you through the complete process of validating a prompt repository, from basic validation to fixing common issues.

## Prerequisites

- Prompt Tooling SDK installed
- A prompt repository to validate
- Basic understanding of YAML files

## Step 1: Navigate to Repository

```bash
cd /path/to/your/prompt-repository
```

## Step 2: Run Basic Validation

Start with a full repository validation:

```bash
prompt-toolkit validate repo
```

This will validate:
- Registry file (`registry.yaml`)
- All prompt files
- Partials directory (if enabled)
- Partials usage

## Step 3: Understand the Results

### Success

If validation passes, you'll see:

```
✓ Repository validation passed!
```

### Errors

If there are errors, the output will show:

```
✗ Repository validation failed!

File: registry.yaml
  - groups.common.path: Required
  - groups.laravel.prompts[0]: File not found

File: common/api-design.yaml
  - id: Required
  - template: String must contain at least 1 character(s)
```

## Step 4: Fix Errors

### Fix Registry Errors

If the registry has errors:

1. **Check registry.yaml structure:**
   ```yaml
   version: 1
   groups:
     common:
       path: common
       enabled: true
       prompts:
         - api-design.yaml
   ```

2. **Validate registry separately:**
   ```bash
   prompt-toolkit validate registry
   ```

3. **Check for missing files:**
   - Ensure all referenced prompt files exist
   - Ensure all group directories exist

### Fix Prompt File Errors

If a prompt file has errors:

1. **Validate the specific file:**
   ```bash
   prompt-toolkit validate file common/api-design.yaml
   ```

2. **Check required fields:**
   - `id` - Unique identifier
   - `title` - Prompt title
   - `description` - Prompt description
   - `args` - Arguments definition
   - `template` - Prompt template

3. **Example valid prompt file:**
   ```yaml
   id: "api-design"
   title: "RESTful API Design"
   description: "Design RESTful APIs"
   args:
     resource:
       type: "string"
       description: "Resource name"
       required: true
   template: |
     Design a RESTful API for {{resource}}
   ```

### Fix Partials Errors

If partials have issues:

1. **Check partials directory:**
   ```bash
   prompt-toolkit validate partials
   ```

2. **Check for missing partials:**
   ```bash
   prompt-toolkit check partials
   ```

3. **Common issues:**
   - Missing partial files
   - Circular dependencies
   - Incorrect partial paths

## Step 5: Validate Individual Components

### Validate Registry Only

```bash
prompt-toolkit validate registry
```

Useful when:
- You've updated the registry structure
- You want to check registry before validating everything

### Validate a Single File

```bash
prompt-toolkit validate file common/api-design.yaml
```

Useful when:
- You've created or modified a prompt file
- You want to validate before committing

### Validate Partials Only

```bash
prompt-toolkit validate partials
```

Useful when:
- You've added or modified partials
- You want to check partials structure

## Step 6: Check Partials Usage

After fixing basic errors, check for partials issues:

```bash
prompt-toolkit check partials
```

This will detect:
- Missing partial references
- Circular dependencies

### Fix Missing Partials

If a partial is missing:

1. **Create the partial file:**
   ```bash
   touch partials/role-expert.hbs
   ```

2. **Add content to the partial**

3. **Re-run validation:**
   ```bash
   prompt-toolkit check partials
   ```

### Fix Circular Dependencies

If circular dependencies are detected:

1. **Review the dependency chain:**
   ```
   File: common/api-design.yaml
     Type: Circular dependency
     Chain: role-expert → helper-format → role-expert
   ```

2. **Refactor partials to remove the cycle:**
   - Extract common functionality
   - Restructure partial hierarchy
   - Remove unnecessary dependencies

## Step 7: Final Validation

Once all errors are fixed, run full validation again:

```bash
prompt-toolkit validate repo
```

## Using JSON Output

For automation or detailed analysis, use JSON output:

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

Or with errors:
```json
{
  "passed": false,
  "errors": [
    {
      "file": "registry.yaml",
      "errors": {
        "errors": [
          {
            "path": ["groups", "common", "path"],
            "message": "Required"
          }
        ]
      }
    }
  ]
}
```

## Save Results to File

```bash
prompt-toolkit validate repo --format json --output validation-results.json
```

## Exit Codes for CI/CD

Use `--exit-code` to fail builds on validation errors:

```bash
prompt-toolkit validate repo --exit-code
```

This will:
- Exit with code 0 on success
- Exit with code 1 on failure

## Common Validation Scenarios

### Scenario 1: New Repository

```bash
# 1. Create repository structure
mkdir my-prompt-repo
cd my-prompt-repo

# 2. Create registry.yaml
# ... create registry file ...

# 3. Validate
prompt-toolkit validate repo
```

### Scenario 2: Adding New Prompt

```bash
# 1. Create prompt file
# ... create prompt.yaml ...

# 2. Validate the file
prompt-toolkit validate file new-prompt.yaml

# 3. Update registry.yaml
# ... add to registry ...

# 4. Validate registry
prompt-toolkit validate registry

# 5. Full validation
prompt-toolkit validate repo
```

### Scenario 3: Before Commit

```bash
# Run validation before committing
prompt-toolkit validate repo --exit-code

# If successful, proceed with commit
git add .
git commit -m "Add new prompt"
```

## Best Practices

1. **Validate early and often:**
   - Validate individual files as you create them
   - Validate before committing changes
   - Validate in CI/CD pipeline

2. **Use appropriate validation level:**
   - Use `validate file` for single files
   - Use `validate registry` for registry changes
   - Use `validate repo` for complete validation

3. **Fix errors systematically:**
   - Start with registry errors
   - Then fix prompt file errors
   - Finally check partials

4. **Use JSON output for automation:**
   - Parse results programmatically
   - Generate reports
   - Integrate with other tools

## Related Documentation

- [CLI Commands](CLI-Commands) - Complete command reference
- [Working with Partials](Working-with-Partials) - Partials guide
- [Troubleshooting](Troubleshooting) - Common issues and solutions

