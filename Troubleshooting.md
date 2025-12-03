# Troubleshooting

Common issues and solutions when using Prompt Tooling SDK.

## Quick Diagnosis

### Check Installation

```bash
prompt-toolkit --version
```

If this fails, the toolkit is not installed correctly. See [Installation](Installation).

### Check Repository Path

```bash
# Verify you're in the correct directory
pwd

# Verify registry.yaml exists
ls registry.yaml
```

### Run Basic Validation

```bash
# Start with basic validation
prompt-toolkit validate registry
```

## Common Issues

### Issue: "Registry file not found"

**Symptoms:**
```
✗ Registry file not found: /path/to/registry.yaml
```

**Causes:**
- Not in repository root directory
- Registry file doesn't exist
- Wrong file name (should be `registry.yaml`)

**Solutions:**
1. Navigate to repository root:
   ```bash
   cd /path/to/prompt-repository
   ```

2. Check if registry.yaml exists:
   ```bash
   ls registry.yaml
   ```

3. Specify correct path:
   ```bash
   prompt-toolkit validate registry /path/to/registry.yaml --repo-root /path/to/repo
   ```

### Issue: "Group folder does not exist"

**Symptoms:**
```
Error: Group folder does not exist: common
```

**Causes:**
- Group directory missing
- Wrong path in registry.yaml
- Typo in group name

**Solutions:**
1. Check registry.yaml:
   ```yaml
   groups:
     common:
       path: common  # Verify this directory exists
   ```

2. Create missing directory:
   ```bash
   mkdir common
   ```

3. Fix path in registry.yaml if incorrect

### Issue: "Prompt file not found"

**Symptoms:**
```
Error: Prompt file not found: api-design.yaml
```

**Causes:**
- File doesn't exist
- Wrong filename in registry
- File in wrong location

**Solutions:**
1. Check registry.yaml references:
   ```yaml
   groups:
     common:
       prompts:
         - api-design.yaml  # Verify this file exists
   ```

2. Verify file exists:
   ```bash
   ls common/api-design.yaml
   ```

3. Create missing file or fix registry reference

### Issue: "Missing required field"

**Symptoms:**
```
File: common/api-design.yaml
  - id: Required
```

**Causes:**
- Missing required field in prompt file
- Typo in field name
- Incorrect YAML structure

**Solutions:**
1. Check prompt file structure:
   ```yaml
   id: "api-design"  # Required
   title: "API Design"  # Required
   description: "..."  # Required
   args: {}  # Required
   template: "..."  # Required
   ```

2. Verify YAML syntax:
   ```bash
   # Test YAML syntax
   python -m yaml common/api-design.yaml
   ```

3. Fix missing or incorrect fields

### Issue: "Partials directory not found"

**Symptoms:**
```
Error: Partials folder does not exist: partials
```

**Causes:**
- Partials enabled but directory missing
- Wrong path in registry.yaml
- Partials not actually needed

**Solutions:**
1. Check registry.yaml:
   ```yaml
   partials:
     enabled: true
     path: partials  # Verify this directory exists
   ```

2. Create partials directory:
   ```bash
   mkdir partials
   ```

3. Or disable partials if not needed:
   ```yaml
   partials:
     enabled: false
   ```

### Issue: "Missing partial reference"

**Symptoms:**
```
File: common/api-design.yaml
  Type: Missing partial
  Partial: role-expert
```

**Causes:**
- Partial file doesn't exist
- Wrong partial name
- Partial in wrong location

**Solutions:**
1. Check partial reference in template:
   ```handlebars
   {{> role-expert}}  # Verify this file exists
   ```

2. Create missing partial:
   ```bash
   touch partials/role-expert.hbs
   ```

3. Verify partial path matches registry.yaml configuration

### Issue: "Circular dependency detected"

**Symptoms:**
```
File: common/api-design.yaml
  Type: Circular dependency
  Chain: role-expert → helper-format → role-expert
```

**Causes:**
- Partials reference each other in a loop
- Complex dependency chain

**Solutions:**
1. Review dependency chain:
   ```
   role-expert.hbs → helper-format.hbs → role-expert.hbs
   ```

2. Refactor to remove cycle:
   - Extract common functionality
   - Restructure partial hierarchy
   - Remove unnecessary dependencies

3. Example fix:
   ```handlebars
   <!-- Before: role-expert.hbs -->
   {{> helper-format}}
   You are an expert.
   
   <!-- After: role-expert.hbs -->
   You are an expert.
   ```

### Issue: "Invalid YAML syntax"

**Symptoms:**
```
Error: YAML parse error
```

**Causes:**
- Invalid YAML syntax
- Incorrect indentation
- Special characters not escaped

**Solutions:**
1. Validate YAML syntax:
   ```bash
   # Using Python
   python -c "import yaml; yaml.safe_load(open('file.yaml'))"
   ```

2. Check indentation (YAML is sensitive to indentation)

3. Escape special characters in strings:
   ```yaml
   description: "Use {{variable}} syntax"
   ```

### Issue: "Command not found"

**Symptoms:**
```
command not found: prompt-toolkit
```

**Causes:**
- Not installed globally
- Not in PATH
- Using wrong command name

**Solutions:**
1. Install globally:
   ```bash
   npm install -g @carllee1983/prompt-toolkit
   ```

2. Use npx:
   ```bash
   npx @carllee1983/prompt-toolkit --help
   ```

3. Check installation:
   ```bash
   npm list -g @carllee1983/prompt-toolkit
   ```

## Debugging Tips

### Enable Verbose Output

Use JSON format for detailed error information:

```bash
prompt-toolkit validate repo --format json
```

### Validate Individual Components

Isolate issues by validating components separately:

```bash
# 1. Validate registry first
prompt-toolkit validate registry

# 2. Then validate a specific file
prompt-toolkit validate file common/api-design.yaml

# 3. Then check partials
prompt-toolkit check partials
```

### Check File Permissions

Ensure you have read access to all files:

```bash
ls -la registry.yaml
ls -la common/
```

### Verify File Encoding

Ensure files are UTF-8 encoded:

```bash
file -i registry.yaml
```

## Getting Help

### Check Documentation

- [CLI Commands](CLI-Commands) - Command reference
- [Common Errors](Common-Errors) - Error messages explained
- [Validating a Repository](Validating-a-Repository) - Step-by-step guide

### Report Issues

If you encounter an issue not covered here:

1. Check existing issues: [GitHub Issues](https://github.com/CarlLee1983/prompts-tooling-sdk/issues)
2. Create a new issue with:
   - Error message
   - Steps to reproduce
   - Repository structure (if possible)
   - Expected vs actual behavior

## Related Documentation

- [Common Errors](Common-Errors) - Detailed error explanations
- [Validating a Repository](Validating-a-Repository) - Validation guide
- [CLI Commands](CLI-Commands) - Command reference

