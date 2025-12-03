# Working with Partials

Guide to using and managing partials in prompt repositories.

## What are Partials?

Partials are reusable template fragments in Handlebars format. They allow you to:
- Reuse common template sections
- Maintain consistency across prompts
- Organize complex templates

## Enabling Partials

Partials must be enabled in `registry.yaml`:

```yaml
version: 1
partials:
  enabled: true
  path: partials
groups:
  # ... groups ...
```

## Partial File Structure

Partials are typically stored in a `partials` directory:

```
prompt-repo/
├── registry.yaml
├── partials/
│   ├── role-expert.hbs
│   ├── role-assistant.hbs
│   └── format-json.hbs
└── common/
    └── api-design.yaml
```

## Using Partials in Templates

Reference partials in prompt templates using Handlebars syntax:

```yaml
template: |
  {{> role-expert}}
  
  Design a RESTful API for {{resource}}.
  
  {{> format-json}}
```

## Validating Partials

### Check Partials Directory

```bash
prompt-toolkit validate partials
```

This validates:
- Partials directory exists
- All partial files are accessible
- Returns list of all partial files

### Check Partials Usage

```bash
prompt-toolkit check partials
```

This checks for:
- Missing partial references
- Circular dependencies

## Common Issues

### Missing Partials

**Error:**
```
File: common/api-design.yaml
  Type: Missing partial
  Partial: role-expert
```

**Solution:**
1. Create the missing partial file:
   ```bash
   touch partials/role-expert.hbs
   ```

2. Add content to the partial:
   ```handlebars
   You are an expert software architect.
   ```

3. Re-run validation:
   ```bash
   prompt-toolkit check partials
   ```

### Circular Dependencies

**Error:**
```
File: common/api-design.yaml
  Type: Circular dependency
  Chain: role-expert → helper-format → role-expert
```

**Solution:**
1. Review the dependency chain
2. Refactor to remove the cycle:
   - Extract common functionality
   - Restructure partial hierarchy
   - Remove unnecessary dependencies

**Example fix:**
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

## Best Practices

### 1. Organize Partials by Purpose

```
partials/
├── roles/
│   ├── expert.hbs
│   ├── assistant.hbs
│   └── reviewer.hbs
├── formats/
│   ├── json.hbs
│   ├── markdown.hbs
│   └── yaml.hbs
└── helpers/
    ├── examples.hbs
    └── constraints.hbs
```

### 2. Use Descriptive Names

- Good: `role-expert.hbs`, `format-json.hbs`
- Bad: `r1.hbs`, `f1.hbs`

### 3. Keep Partials Focused

Each partial should have a single, clear purpose:
- Role definitions
- Format specifications
- Common instructions
- Examples

### 4. Document Partials

Add comments in partial files:

```handlebars
{{! Role: Expert Software Architect
     Used for: Technical design prompts
     Dependencies: None
}}
You are an expert software architect with 20+ years of experience.
```

### 5. Validate Regularly

```bash
# After adding/modifying partials
prompt-toolkit validate partials

# Check for usage issues
prompt-toolkit check partials
```

## Partial Examples

### Role Partial

```handlebars
{{! partials/role-expert.hbs }}
You are an expert {{domain}} developer with extensive experience in {{technologies}}.
```

### Format Partial

```handlebars
{{! partials/format-json.hbs }}
Please provide your response in valid JSON format with the following structure:
{
  "result": "...",
  "details": "..."
}
```

### Helper Partial

```handlebars
{{! partials/helper-examples.hbs }}
Include at least 3 examples demonstrating the concept.
```

## Using Partials in Prompts

### Basic Usage

```yaml
id: "api-design"
title: "API Design"
template: |
  {{> role-expert domain="API" technologies="REST, GraphQL"}}
  
  Design a RESTful API for {{resource}}.
  
  {{> format-json}}
```

### Multiple Partials

```yaml
template: |
  {{> role-expert}}
  {{> helper-examples}}
  
  Design a system architecture for {{requirements}}.
  
  {{> format-markdown}}
```

### Nested Partials

Partials can reference other partials:

```handlebars
{{! partials/complex-template.hbs }}
{{> role-expert}}
{{> helper-examples}}
{{> format-json}}
```

## Validation Workflow

### When Adding Partials

1. Create partial file
2. Validate partials directory:
   ```bash
   prompt-toolkit validate partials
   ```
3. Use in prompt templates
4. Check for issues:
   ```bash
   prompt-toolkit check partials
   ```

### When Modifying Partials

1. Update partial file
2. Check for breaking changes:
   ```bash
   prompt-toolkit check partials
   ```
3. Validate all prompts using the partial:
   ```bash
   prompt-toolkit validate repo
   ```

## Troubleshooting

### Partial Not Found

**Issue:** Template references a partial that doesn't exist.

**Solution:**
- Check partial file exists in `partials/` directory
- Verify partial name matches exactly (case-sensitive)
- Check registry.yaml has partials enabled

### Circular Dependency

**Issue:** Partials reference each other in a loop.

**Solution:**
- Review dependency chain
- Refactor to remove cycle
- Consider extracting common functionality

### Partial Path Issues

**Issue:** Partials directory not found.

**Solution:**
- Verify `partials.path` in registry.yaml
- Check directory exists
- Ensure path is relative to repo root

## Related Documentation

- [Validating a Repository](Validating-a-Repository) - Complete validation guide
- [CLI Commands](CLI-Commands) - Command reference
- [Troubleshooting](Troubleshooting) - Common issues

