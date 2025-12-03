# Common Errors

Detailed explanations of common error messages and how to fix them.

## Registry Errors

### "Registry file not found"

**Error Message:**
```
✗ Registry file not found: /path/to/registry.yaml
```

**Explanation:**
The toolkit cannot find the `registry.yaml` file in the specified location.

**Common Causes:**
- Not in the repository root directory
- File doesn't exist
- Wrong file name (should be exactly `registry.yaml`)

**Solution:**
```bash
# Navigate to repository root
cd /path/to/prompt-repository

# Verify file exists
ls registry.yaml

# Or specify full path
prompt-toolkit validate registry /full/path/to/registry.yaml --repo-root /full/path/to/repo
```

### "Required" (in registry schema)

**Error Message:**
```
File: registry.yaml
  - groups.common.path: Required
```

**Explanation:**
A required field is missing in the registry structure.

**Common Causes:**
- Missing required field in YAML
- Typo in field name
- Incorrect YAML structure

**Solution:**
Ensure all required fields are present:

```yaml
version: 1  # Required
groups:     # Required
  common:   # Group name
    path: common      # Required
    enabled: true     # Required
    prompts: []       # Required
```

### "Group folder does not exist"

**Error Message:**
```
Error: Group folder does not exist: common
```

**Explanation:**
The registry references a group directory that doesn't exist.

**Common Causes:**
- Directory not created
- Wrong path in registry.yaml
- Typo in directory name

**Solution:**
```bash
# Create missing directory
mkdir common

# Or fix path in registry.yaml
# groups:
#   common:
#     path: common  # Ensure this matches actual directory name
```

### "Prompt file not found"

**Error Message:**
```
Error: Prompt file not found: api-design.yaml
```

**Explanation:**
A prompt file referenced in the registry doesn't exist.

**Common Causes:**
- File not created
- Wrong filename in registry
- File in wrong location

**Solution:**
```bash
# Check if file exists
ls common/api-design.yaml

# Create file or fix registry reference
# groups:
#   common:
#     prompts:
#       - api-design.yaml  # Ensure file exists
```

## Prompt File Errors

### "Required" (in prompt schema)

**Error Message:**
```
File: common/api-design.yaml
  - id: Required
```

**Explanation:**
A required field is missing in the prompt file.

**Required Fields:**
- `id` - Unique identifier
- `title` - Prompt title
- `description` - Prompt description
- `args` - Arguments definition
- `template` - Prompt template

**Solution:**
```yaml
id: "api-design"           # Required
title: "API Design"        # Required
description: "Design APIs" # Required
args: {}                   # Required (can be empty object)
template: "..."            # Required
```

### "Expected string, received undefined"

**Error Message:**
```
File: common/api-design.yaml
  - title: Expected string, received undefined
```

**Explanation:**
A field that should be a string is missing or has wrong type.

**Solution:**
```yaml
title: "API Design"  # Must be a string, not null or missing
```

### "String must contain at least 1 character(s)"

**Error Message:**
```
File: common/api-design.yaml
  - template: String must contain at least 1 character(s)
```

**Explanation:**
A string field is empty when it should have content.

**Solution:**
```yaml
template: |
  Your prompt template content here.
  # Cannot be empty
```

## Partials Errors

### "Partials folder does not exist"

**Error Message:**
```
Error: Partials folder does not exist: partials
```

**Explanation:**
Partials are enabled in registry but the directory doesn't exist.

**Common Causes:**
- Directory not created
- Wrong path in registry.yaml
- Partials enabled but not needed

**Solution:**
```bash
# Create partials directory
mkdir partials

# Or disable partials if not needed
# registry.yaml:
#   partials:
#     enabled: false
```

### "Missing partial"

**Error Message:**
```
File: common/api-design.yaml
  Type: Missing partial
  Partial: role-expert
```

**Explanation:**
A template references a partial that doesn't exist.

**Common Causes:**
- Partial file not created
- Wrong partial name
- Partial in wrong location

**Solution:**
```bash
# Create missing partial
touch partials/role-expert.hbs

# Add content
echo "You are an expert." > partials/role-expert.hbs

# Verify reference in template
# template: |
#   {{> role-expert}}
```

### "Circular dependency"

**Error Message:**
```
File: common/api-design.yaml
  Type: Circular dependency
  Chain: role-expert → helper-format → role-expert
```

**Explanation:**
Partials reference each other in a circular loop.

**Common Causes:**
- Partials depend on each other
- Complex dependency chain
- Unnecessary dependencies

**Solution:**
1. Review the dependency chain
2. Refactor to remove the cycle:
   ```handlebars
   <!-- Before: role-expert.hbs -->
   {{> helper-format}}
   You are an expert.
   
   <!-- Before: helper-format.hbs -->
   {{> role-expert}}
   Use JSON format.
   
   <!-- After: role-expert.hbs -->
   You are an expert.
   
   <!-- After: helper-format.hbs -->
   Use JSON format.
   ```

## YAML Errors

### "YAML parse error"

**Error Message:**
```
Error: YAML parse error: unexpected character
```

**Explanation:**
The YAML file has syntax errors.

**Common Causes:**
- Invalid YAML syntax
- Incorrect indentation
- Special characters not escaped
- Tabs instead of spaces

**Solution:**
1. Validate YAML syntax:
   ```bash
   python -c "import yaml; yaml.safe_load(open('file.yaml'))"
   ```

2. Check indentation (use spaces, not tabs)

3. Escape special characters:
   ```yaml
   description: "Use {{variable}} syntax"
   # or
   description: 'Use {{variable}} syntax'
   ```

### "Unexpected end of file"

**Error Message:**
```
Error: YAML parse error: unexpected end of file
```

**Explanation:**
YAML file is incomplete or truncated.

**Solution:**
- Check file is complete
- Verify no truncation during save
- Check file encoding

## File System Errors

### "Permission denied"

**Error Message:**
```
Error: EACCES: permission denied, open 'registry.yaml'
```

**Explanation:**
No read permission for the file.

**Solution:**
```bash
# Check permissions
ls -la registry.yaml

# Fix permissions if needed
chmod 644 registry.yaml
```

### "No such file or directory"

**Error Message:**
```
Error: ENOENT: no such file or directory
```

**Explanation:**
File or directory doesn't exist.

**Solution:**
- Verify path is correct
- Check file exists
- Ensure directory structure is correct

## CLI Errors

### "command not found"

**Error Message:**
```
command not found: prompt-toolkit
```

**Explanation:**
The CLI tool is not installed or not in PATH.

**Solution:**
```bash
# Install globally
npm install -g @carllee1983/prompt-toolkit

# Or use npx
npx @carllee1983/prompt-toolkit --help

# Verify installation
which prompt-toolkit
```

### "Invalid option"

**Error Message:**
```
error: unknown option '--invalid-option'
```

**Explanation:**
Invalid command-line option used.

**Solution:**
```bash
# Check available options
prompt-toolkit validate repo --help

# Use correct option name
prompt-toolkit validate repo --format json
```

## Validation Result Interpretation

### Understanding Error Output

**Format:**
```
File: <file-path>
  - <field-path>: <error-message>
```

**Example:**
```
File: registry.yaml
  - groups.common.path: Required
  - groups.laravel.prompts[0]: File not found
```

**Reading:**
- `File:` - File with the error
- `groups.common.path` - Field path in the data structure
- `Required` - Error message

### Field Paths

Field paths show the location of the error:

- `groups.common.path` - In groups → common → path
- `groups.laravel.prompts[0]` - In groups → laravel → prompts → first item
- `args.resource.type` - In args → resource → type

## Related Documentation

- [Troubleshooting](Troubleshooting) - General troubleshooting guide
- [Validating a Repository](Validating-a-Repository) - Validation guide
- [CLI Commands](CLI-Commands) - Command reference

