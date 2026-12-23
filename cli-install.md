# Install CLI

```sh
curl -fsSL https://cli.maku.ai | sh
```

Windows:

```powershell
irm https://cli.maku.ai/install.ps1 | iex
```

In Git Bash, the `curl -fsSL https://cli.maku.ai | sh` command above works as is.

Or via package managers:

```sh
brew install maku-ai/tap/maku            # macOS / Linux
npm install -g @maku-ai/cli              # Node.js
scoop bucket add maku-ai https://github.com/maku-ai/scoop-bucket && scoop install maku  # Windows
```

Then authenticate:

```sh
maku login
```

## What does the installer do?

The install script detects your OS and architecture, downloads the correct binary from dist.maku.ai, verifies its SHA-256 checksum, and places it in your PATH. That's it — no elevated permissions, no background processes, no telemetry. If you have cosign installed, the installer also verifies the Sigstore signature automatically.
