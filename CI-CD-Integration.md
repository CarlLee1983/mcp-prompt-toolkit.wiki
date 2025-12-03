# CI/CD Integration

Guide to integrating Prompt Tooling SDK into your CI/CD pipeline.

## Overview

Integrating validation into CI/CD ensures prompt repository quality and catches errors before they reach production.

## GitHub Actions

### Basic Workflow

```yaml
name: Validate Prompts

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - name: Install prompt-toolkit
        run: npm install -g @carllee1983/prompt-toolkit
      
      - name: Validate repository
        run: prompt-toolkit validate repo --exit-code
```

### With pnpm

```yaml
name: Validate Prompts

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Install pnpm
        uses: pnpm/action-setup@v3
        with:
          version: 9
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
          cache: 'pnpm'
      
      - name: Install prompt-toolkit
        run: pnpm add -g @carllee1983/prompt-toolkit
      
      - name: Validate repository
        run: prompt-toolkit validate repo --exit-code
```

### Using npx (No Installation)

```yaml
name: Validate Prompts

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - name: Validate repository
        run: npx @carllee1983/prompt-toolkit validate repo --exit-code
```

### Advanced Workflow with Multiple Steps

```yaml
name: Validate Prompts

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - name: Install prompt-toolkit
        run: npm install -g @carllee1983/prompt-toolkit
      
      - name: Validate registry
        run: prompt-toolkit validate registry --exit-code
      
      - name: Validate all prompt files
        run: prompt-toolkit validate repo --exit-code
      
      - name: Check partials
        run: prompt-toolkit check partials --exit-code
      
      - name: Save validation results
        if: always()
        run: |
          prompt-toolkit validate repo --format json --output validation-results.json
          prompt-toolkit stats --format json --output stats.json
      
      - name: Upload validation results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: validation-results
          path: |
            validation-results.json
            stats.json
```

## GitLab CI

### Basic Pipeline

```yaml
validate:
  image: node:18
  before_script:
    - npm install -g @carllee1983/prompt-toolkit
  script:
    - prompt-toolkit validate repo --exit-code
  only:
    - main
    - merge_requests
```

### With Cache

```yaml
validate:
  image: node:18
  cache:
    paths:
      - node_modules/
  before_script:
    - npm install -g @carllee1983/prompt-toolkit
  script:
    - prompt-toolkit validate repo --exit-code
  only:
    - main
    - merge_requests
```

## Jenkins

### Jenkinsfile

```groovy
pipeline {
    agent any
    
    stages {
        stage('Validate Prompts') {
            steps {
                sh 'npm install -g @carllee1983/prompt-toolkit'
                sh 'prompt-toolkit validate repo --exit-code'
            }
        }
    }
}
```

## CircleCI

### .circleci/config.yml

```yaml
version: 2.1

jobs:
  validate:
    docker:
      - image: cimg/node:18.0
    steps:
      - checkout
      - run:
          name: Install prompt-toolkit
          command: npm install -g @carllee1983/prompt-toolkit
      - run:
          name: Validate repository
          command: prompt-toolkit validate repo --exit-code

workflows:
  version: 2
  validate:
    jobs:
      - validate
```

## Azure DevOps

### azure-pipelines.yml

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: '18.x'
    displayName: 'Install Node.js'

  - script: |
      npm install -g @carllee1983/prompt-toolkit
    displayName: 'Install prompt-toolkit'

  - script: |
      prompt-toolkit validate repo --exit-code
    displayName: 'Validate repository'
```

## Best Practices

### 1. Use Exit Codes

Always use `--exit-code` to fail builds on validation errors:

```bash
prompt-toolkit validate repo --exit-code
```

### 2. Validate Early

Run validation as early as possible in the pipeline:

```yaml
jobs:
  validate:
    # Run before tests, builds, etc.
    steps:
      - validate-prompts
  test:
    needs: validate
    steps:
      - run-tests
```

### 3. Save Results

Save validation results for analysis:

```bash
prompt-toolkit validate repo --format json --output results.json
```

### 4. Separate Validation Steps

Break down validation into separate steps for better error reporting:

```yaml
steps:
  - name: Validate registry
    run: prompt-toolkit validate registry --exit-code
  
  - name: Validate prompts
    run: prompt-toolkit validate repo --exit-code
  
  - name: Check partials
    run: prompt-toolkit check partials --exit-code
```

### 5. Use Matrix Strategy

Validate against multiple Node.js versions:

```yaml
strategy:
  matrix:
    node-version: [18, 20]
steps:
  - uses: actions/setup-node@v3
    with:
      node-version: ${{ matrix.node-version }}
```

## Pre-commit Hooks

### Using husky

```bash
# Install husky
npm install --save-dev husky

# Create pre-commit hook
npx husky add .husky/pre-commit "prompt-toolkit validate repo --exit-code"
```

### Using pre-commit (Python)

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: validate-prompts
        name: Validate Prompt Repository
        entry: prompt-toolkit validate repo --exit-code
        language: node
        pass_filenames: false
```

## Notifications

### On Failure

```yaml
- name: Notify on failure
  if: failure()
  run: |
    echo "Validation failed!"
    # Send notification (Slack, email, etc.)
```

### With Results

```yaml
- name: Validate and report
  run: |
    prompt-toolkit validate repo --format json --output results.json
    if [ $? -ne 0 ]; then
      # Parse results.json and send detailed report
      cat results.json
    fi
```

## Performance Optimization

### Cache Installation

```yaml
- name: Cache npm packages
  uses: actions/cache@v3
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
```

### Parallel Validation

For large repositories, validate components in parallel:

```yaml
jobs:
  validate-registry:
    steps:
      - run: prompt-toolkit validate registry --exit-code
  
  validate-prompts:
    steps:
      - run: prompt-toolkit validate repo --exit-code
  
  check-partials:
    steps:
      - run: prompt-toolkit check partials --exit-code
```

## Related Documentation

- [CLI Commands](CLI-Commands) - Complete command reference
- [Validating a Repository](Validating-a-Repository) - Validation guide
- [Troubleshooting](Troubleshooting) - Common issues

