# CLI Reference

## Installation

```bash
curl -fsSL https://cli.maku.ai | sh
```

## Global Commands

| Command | Description |
|---------|-------------|
| `maku help` | Show help |
| `maku version` | Show CLI version |
| `maku update` | Update CLI to latest |
| `maku login` | Authenticate |
| `maku me` | Show current user |

## App Commands

### Your Apps

| Command | Description |
|---------|-------------|
| `maku app list` | List your deployed apps |
| `maku app list --search <query>` | Search your apps |
| `maku app search <query>` | Search your apps (shortcut) |
| `maku app list -l` | Detailed table view |

### Store (Public Apps)

| Command | Description |
|---------|-------------|
| `maku app list` | Browse the public app store |
| `maku app list --category <cat>` | Filter by category (image, video, audio, text, other) |
| `maku app search <query>` | Search the store |
| `maku app list --featured` | Show featured apps |
| `maku app list --new` | Sort by newest |
| `maku app list --page <n>` | Pagination |
| `maku app list -l` | Detailed table view |
| `maku app list --save <file>` | Save to JSON file |
| `maku app get <app>` | Get app details |
| `maku app get <app> --json` | Get app details as JSON |

### Execution

| Command | Description |
|---------|-------------|
| `maku app run <app> --input <file>` | Run app with input file |
| `maku app run <app> --input '<json>'` | Run with inline JSON |
| `maku app run <app> --input <file> --no-wait` | Run without waiting for completion |
| `maku app sample <app>` | Show sample input |
| `maku app sample <app> --save <file>` | Save sample to file |

## Task Commands

| Command | Description |
|---------|-------------|
| `maku task get <task-id>` | Get task status and result |
| `maku task get <task-id> --json` | Get task as JSON |
| `maku task get <task-id> --save <file>` | Save task result to file |

### Development

| Command | Description |
|---------|-------------|
| `maku app init` | Create new app (interactive) |
| `maku app init <name>` | Create new app with name |
| `maku app test --input <file>` | Test app locally |
| `maku app deploy` | Deploy app |
| `maku app deploy --dry-run` | Validate without deploying |
| `maku app pull <id>` | Pull app source |
| `maku app pull --all` | Pull all your apps |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `INFERENCE_API_KEY` | API key (overrides config); same variable the SDKs read |
| `INFSH_API_KEY` | Deprecated fallback for `INFERENCE_API_KEY` (older CLI versions read only this) |

## Shell Completions

```bash
# Bash
maku completion bash > /etc/bash_completion.d/infsh

# Zsh
maku completion zsh > "${fpath[1]}/_infsh"

# Fish
maku completion fish > ~/.config/fish/completions/infsh.fish
```

## App Name Format

Apps use the format `namespace/app-name`:

- `falai/flux-dev-lora` - fal.ai's FLUX 2 Dev
- `google/veo-3-1` - Google's Veo 3
- `infsh/sdxl` - inference.sh's SDXL
- `bytedance/seedance-2-0` - ByteDance's Seedance 2.0
- `bytedance/seedance-2-0-fast` - ByteDance's Seedance 2.0 Fast
- `xai/grok-imagine-image` - xAI's Grok

Version pinning: `namespace/app-name@version`

## Documentation

- [CLI Setup](https://inference.sh/docs/extend/cli-setup) - Complete CLI installation guide
- [Running Apps](https://inference.sh/docs/apps/running) - How to run apps via CLI
- [Creating an App](https://inference.sh/docs/extend/creating-app) - Build your own apps
- [Deploying](https://inference.sh/docs/extend/deploying) - Deploy apps to the cloud
