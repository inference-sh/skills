# CLI Command Reference

## Prerequisites

### Python Apps — uv (Required)

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Node.js Apps — Node.js v20+ (Required)

```bash
# macOS / Linux (via fnm)
curl -fsSL https://fnm.vercel.app/install | bash
fnm install 22

# Or via nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.0/install.sh | bash
nvm install 22
```

### Hardware

| App Type | Development |
|----------|-------------|
| CPU apps | Any machine |
| GPU apps | NVIDIA CUDA GPU required |

## Installation

```bash
curl -fsSL https://cli.maku.ai | sh
maku login
maku me  # Check current user
```

## App Commands

### Development

```bash
# Create
maku app init my-app              # Non-interactive (Python default)
maku app init my-app --lang node  # Non-interactive (Node.js)
maku app init                     # Interactive

# Test locally
maku app test                     # Test with input.json
maku app test --input '{"k":"v"}' # Test with inline JSON
maku app test --input in.json     # Test with input file
maku app test --save-example      # Generate sample input.json

# Deploy
maku app deploy                   # Deploy from current directory
maku app deploy --dry-run         # Validate without deploying
```

### Running Apps (Cloud)

```bash
maku app run user/app --input input.json
maku app run user/app@version --input '{"prompt": "hello"}'

# Generate sample input for an app
maku app sample user/app
maku app sample user/app --save input.json
```

### Managing Apps

```bash
# Your apps
maku app list                     # List your deployed apps
maku app list -l                  # Detailed list

# Browse store
maku app list                    # Browse available apps
maku app list --featured         # Featured apps
maku app list --category image   # Filter by category

# Get app details
maku app get user/app             # View app info and schemas
maku app get user/app --json      # Output as JSON

# Pull apps
maku app pull [id]                # Pull an app
maku app pull --all               # Pull all apps
maku app pull --all --force       # Overwrite existing
```

## Credential Commands

```bash
maku app credentials list         # List credential keys valid in inf.yml
```

## General Commands

```bash
maku help                         # Get help
maku [command] --help             # Command help
maku version                      # View version
maku update                       # Update CLI
maku completion bash              # Shell completions (bash/zsh/fish)
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `INFERENCE_API_KEY` | API key (overrides config file); same variable the SDKs read |
| `INFSH_API_KEY` | Deprecated fallback for `INFERENCE_API_KEY` (older CLI versions read only this) |
