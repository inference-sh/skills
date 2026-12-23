# Authentication & Setup

## Install the CLI

```bash
curl -fsSL https://cli.maku.ai | sh
```

## Login

```bash
maku login
```

This opens a browser for authentication. After login, credentials are stored locally.

## Check Authentication

```bash
maku me
```

Shows your user info if authenticated.

## Environment Variable

For CI/CD or scripts, set your API key:

```bash
export INFERENCE_API_KEY=your-api-key
```

This is the same variable the SDKs and curl examples read. `INFSH_API_KEY` still works but is deprecated; older CLI versions read only `INFSH_API_KEY`.

The environment variable overrides the config file.

## Update CLI

```bash
maku update
```

Or reinstall:

```bash
curl -fsSL https://cli.maku.ai | sh
```

## Troubleshooting

| Error | Solution |
|-------|----------|
| "not authenticated" | Run `maku login` |
| "command not found" | Reinstall CLI or add to PATH |
| "API key invalid" | Check `INFERENCE_API_KEY` or re-login |

## Documentation

- [CLI Setup](https://inference.sh/docs/extend/cli-setup) - Complete CLI installation guide
- [API Authentication](https://inference.sh/docs/api/authentication) - API key management
- [Secrets](https://inference.sh/docs/secrets/overview) - Managing credentials
