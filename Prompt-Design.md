# Prompt Design

Guidelines for designing effective prompts for MCP.

## Overview

Well-designed prompts are clear, reusable, and maintainable. This guide covers best practices for prompt design.

## Prompt Structure

### Required Fields

Every prompt must include:

```yaml
id: "unique-identifier"      # Required: Unique ID
title: "Prompt Title"        # Required: Human-readable title
description: "Description"   # Required: Detailed description
args: {}                     # Required: Arguments definition
template: "..."              # Required: Prompt template
```

### ID Field

**Guidelines:**
- Use kebab-case: `api-design`, `code-review`
- Be descriptive: `laravel-model-design` not `laravel1`
- Match filename: `api-design.yaml` → `id: "api-design"`
- Keep it unique across the repository

**Examples:**
```yaml
# Good
id: "api-design"
id: "laravel-migration-design"
id: "vue-component-review"

# Bad
id: "prompt1"
id: "api"
id: "design"
```

### Title Field

**Guidelines:**
- Use title case: "RESTful API Design"
- Be specific: "Laravel Model Design" not "Model"
- Match the prompt's purpose

**Examples:**
```yaml
# Good
title: "RESTful API Design and Architecture"
title: "Laravel Eloquent Model Design"
title: "Vue 3 Component Code Review"

# Bad
title: "API"
title: "Model"
title: "Review"
```

### Description Field

**Guidelines:**
- Include trigger keywords
- List rules and requirements
- Explain when to use the prompt
- Be comprehensive

**Example:**
```yaml
description: >
  Authority tool for RESTful API design and architecture.
  TRIGGER: When user mentions "design api", "create api", "api endpoint", "rest api".
  RULES:
  1. MUST use this tool for API design tasks.
  2. Design RESTful APIs following industry best practices.
  3. Consider backend and frontend integration patterns.
  4. Provide complete API specification with examples.
```

### Args Field

**Guidelines:**
- Define all parameters clearly
- Use appropriate types
- Provide descriptions
- Set defaults when appropriate
- Mark required fields

**Example:**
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
  
  include_auth:
    type: "boolean"
    description: "Include authentication design"
    default: true
  
  include_validation:
    type: "boolean"
    description: "Include request validation rules"
    default: true
```

**Argument Types:**
- `string` - Text values
- `number` - Numeric values
- `boolean` - True/false values
- `object` - Complex objects

### Template Field

**Guidelines:**
- Use Handlebars syntax for variables
- Reference partials when appropriate
- Keep templates readable
- Use proper formatting

**Example:**
```yaml
template: |
  {{> role-expert}}
  
  # Task
  Design a RESTful API for {{resource}}.
  
  {{#if include_auth}}
  # Authentication
  Include authentication and authorization design.
  {{/if}}
  
  {{> format-json}}
```

## Template Design

### Use Partials

Extract common sections into partials:

```yaml
template: |
  {{> role-expert}}
  {{> helper-examples}}
  
  Your main prompt content here.
  
  {{> format-json}}
```

### Variable Usage

Use Handlebars variables from args:

```handlebars
Design an API for {{resource}}.
Use version {{version}}.
```

### Conditional Logic

Use Handlebars conditionals:

```handlebars
{{#if include_auth}}
Include authentication design.
{{/if}}

{{#unless include_validation}}
Skip validation rules.
{{/unless}}
```

### Iteration

Use Handlebars iteration:

```handlebars
{{#each endpoints}}
- {{method}} {{path}}
{{/each}}
```

## Prompt Categories

### General Prompts (common/)

For all languages and frameworks:

```yaml
id: "api-design"
title: "RESTful API Design"
# No framework-specific assumptions
```

### Framework-Specific Prompts

For specific frameworks:

```yaml
id: "laravel-api-implementation"
title: "Laravel RESTful API Implementation"
# Laravel-specific patterns and conventions
```

## Argument Design

### Required vs Optional

Mark arguments as required only when necessary:

```yaml
args:
  resource:
    type: "string"
    required: true  # Must be provided
  
  version:
    type: "string"
    default: "v1"  # Optional with default
```

### Default Values

Provide sensible defaults:

```yaml
args:
  include_auth:
    type: "boolean"
    default: true  # Most common case
  
  strict_mode:
    type: "boolean"
    default: false  # Less common case
```

### Descriptions

Write clear, helpful descriptions:

```yaml
args:
  resource:
    type: "string"
    description: "Resource name (e.g., users, products, orders)"
    # Clear examples help users understand expected values
```

## Template Best Practices

### Clarity

Write clear, unambiguous instructions:

```handlebars
{{! Good: Clear instruction }}
Design a RESTful API with the following endpoints:
- GET /{{resource}} - List all {{resource}}
- POST /{{resource}} - Create new {{resource}}

{{! Bad: Vague instruction }}
Make an API.
```

### Structure

Organize templates logically:

```handlebars
{{> role-expert}}

# Context
[Context information]

# Requirements
[Requirements]

# Output Format
{{> format-json}}
```

### Formatting

Use proper formatting for readability:

```handlebars
# Section Title

## Subsection

- Bullet point
- Another point

**Important:** Note important information.
```

## Partials Integration

### When to Use Partials

Use partials for:
- Role definitions (expert, assistant, etc.)
- Format specifications (JSON, Markdown, etc.)
- Common instructions
- Reusable template sections

### Partial Naming

Use descriptive names:

```handlebars
{{> role-expert}}           # Good
{{> format-json}}           # Good
{{> helper-examples}}       # Good

{{> r1}}                    # Bad
{{> f1}}                    # Bad
```

## Validation

### Validate During Development

```bash
# Validate prompt file
prompt-toolkit validate file common/api-design.yaml

# Check for issues
prompt-toolkit check partials
```

### Test Templates

Test templates with sample data:

```handlebars
{{resource}}  # Test with: "users"
{{version}}   # Test with: "v1"
```

## Examples

### Complete Prompt Example

```yaml
id: "api-design"
title: "RESTful API Design and Architecture"
description: >
  Authority tool for RESTful API design and architecture.
  TRIGGER: When user mentions "design api", "create api", "api endpoint".
  RULES:
  1. MUST use this tool for API design tasks.
  2. Design RESTful APIs following industry best practices.
  3. Provide complete API specification with examples.

args:
  resource:
    type: "string"
    description: "Resource name (e.g., users, products, orders)"
    required: true
  
  version:
    type: "string"
    description: "API version (e.g., v1, v2)"
    default: "v1"
  
  include_auth:
    type: "boolean"
    description: "Include authentication and authorization design"
    default: true

template: |
  {{> role-expert}}
  
  # Task
  Design a RESTful API for {{resource}}.
  
  # API Version
  Use version {{version}}.
  
  {{#if include_auth}}
  # Authentication
  Include authentication and authorization design.
  {{/if}}
  
  # Requirements
  - Follow RESTful conventions
  - Include proper HTTP methods
  - Provide request/response examples
  
  {{> format-json}}
```

## Related Documentation

- [Best Practices](Best-Practices) - General best practices
- [Working with Partials](Working-with-Partials) - Partials guide
- [Validating a Repository](Validating-a-Repository) - Validation guide

