# Best Practices

Recommended practices for using Prompt Tooling SDK effectively.

## Repository Organization

### Directory Structure

Organize prompts by purpose or framework:

```
prompt-repo/
├── registry.yaml
├── common/          # General prompts
├── laravel/         # Laravel-specific
├── vue/             # Vue-specific
├── react/           # React-specific
└── partials/        # Reusable partials
```

### Naming Conventions

**Group Names:**
- Use lowercase with hyphens: `common`, `laravel-api`
- Be descriptive: `vue-components` not `vue1`

**Prompt Files:**
- Use kebab-case: `api-design.yaml`, `code-review.yaml`
- Match prompt ID: file name should match `id` field

**Partials:**
- Use descriptive names: `role-expert.hbs`, `format-json.hbs`
- Group by purpose: `roles/`, `formats/`, `helpers/`

## Registry Management

### Version Control

Keep registry.yaml in version control:

```yaml
version: 1  # Increment when making breaking changes
```

### Group Organization

Organize groups logically:

```yaml
groups:
  common:        # General purpose
    path: common
    enabled: true
    prompts: [...]
  
  laravel:       # Framework-specific
    path: laravel
    enabled: true
    prompts: [...]
```

### Enable/Disable Groups

Use `enabled` flag to control group availability:

```yaml
groups:
  experimental:
    path: experimental
    enabled: false  # Disable experimental prompts
    prompts: [...]
```

## Prompt Design

### Clear IDs

Use descriptive, unique IDs:

```yaml
# Good
id: "api-design"
id: "laravel-model-design"

# Bad
id: "prompt1"
id: "api"
```

### Descriptive Titles

Titles should clearly describe the prompt:

```yaml
# Good
title: "RESTful API Design and Architecture"

# Bad
title: "API"
```

### Comprehensive Descriptions

Include detailed descriptions:

```yaml
description: >
  Authority tool for RESTful API design and architecture.
  TRIGGER: When user mentions "design api", "create api", etc.
  RULES:
  1. MUST use this tool for API design tasks.
  2. Design RESTful APIs following industry best practices.
```

### Well-Defined Arguments

Define arguments clearly:

```yaml
args:
  resource:
    type: "string"
    description: "Resource name (e.g., users, products, orders)"
    required: true
  
  version:
    type: "string"
    description: "API version (e.g., v1, v2)"
    default: "v1"
```

## Partials Usage

### Organize by Purpose

Group partials by their purpose:

```
partials/
├── roles/
│   ├── expert.hbs
│   └── assistant.hbs
├── formats/
│   ├── json.hbs
│   └── markdown.hbs
└── helpers/
    ├── examples.hbs
    └── constraints.hbs
```

### Keep Partials Focused

Each partial should have a single purpose:

```handlebars
{{! Good: Single purpose }}
You are an expert software architect.

{{! Bad: Multiple purposes }}
You are an expert. Use JSON format. Include examples.
```

### Document Partials

Add comments to partials:

```handlebars
{{! Role: Expert Software Architect
     Used for: Technical design prompts
     Dependencies: None
}}
You are an expert software architect.
```

### Avoid Circular Dependencies

Design partials to avoid circular references:

```handlebars
{{! Good: No cycles }}
{{! role-expert.hbs }}
You are an expert.

{{! format-json.hbs }}
Use JSON format.

{{! Bad: Creates cycle }}
{{! role-expert.hbs }}
{{> format-json}}
You are an expert.

{{! format-json.hbs }}
{{> role-expert}}
Use JSON format.
```

## Validation Workflow

### Validate Early

Validate as you work:

```bash
# After creating a prompt file
prompt-toolkit validate file new-prompt.yaml

# After updating registry
prompt-toolkit validate registry

# Before committing
prompt-toolkit validate repo
```

### Use Appropriate Validation Level

```bash
# Single file changes
prompt-toolkit validate file path/to/prompt.yaml

# Registry changes
prompt-toolkit validate registry

# Complete validation
prompt-toolkit validate repo
```

### Integrate with Git

Add pre-commit hook:

```bash
# .husky/pre-commit
prompt-toolkit validate repo --exit-code
```

## CI/CD Integration

### Validate in Pipeline

Always validate in CI/CD:

```yaml
- name: Validate prompts
  run: prompt-toolkit validate repo --exit-code
```

### Use Exit Codes

Use `--exit-code` to fail builds on errors:

```bash
prompt-toolkit validate repo --exit-code
```

### Save Results

Save validation results for analysis:

```bash
prompt-toolkit validate repo --format json --output results.json
```

## Error Handling

### Fix Errors Systematically

1. Fix registry errors first
2. Then fix prompt file errors
3. Finally check partials

### Use JSON Output for Automation

```bash
prompt-toolkit validate repo --format json | jq '.errors'
```

## Performance

### Validate Incrementally

For large repositories:
- Validate individual files during development
- Run full validation before commits
- Use CI/CD for comprehensive validation

### Cache Results

In CI/CD, cache validation results:

```yaml
- name: Cache validation results
  uses: actions/cache@v3
  with:
    path: validation-cache
    key: ${{ runner.os }}-validation-${{ hashFiles('**/*.yaml') }}
```

## Documentation

### Keep Documentation Updated

- Update README when adding features
- Document new prompts
- Keep examples current

### Use Clear Examples

Provide clear, working examples:

```yaml
# Example prompt file
id: "example-prompt"
title: "Example Prompt"
description: "This is an example prompt"
args:
  input:
    type: "string"
    description: "Input parameter"
    required: true
template: |
  Process the following: {{input}}
```

## Version Control

### Commit Strategy

- Commit working prompts
- Validate before committing
- Use meaningful commit messages

### Branch Strategy

- Use feature branches for new prompts
- Validate before merging
- Keep main branch validated

## Related Documentation

- [Prompt Design](Prompt-Design) - Prompt design guidelines
- [Validating a Repository](Validating-a-Repository) - Validation guide
- [CI/CD Integration](CI-CD-Integration) - CI/CD best practices

