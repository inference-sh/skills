---
name: cloud-sandbox
description: "Spin up isolated cloud Linux sandboxes (Ubuntu 24.04 VMs) for AI agents via inference.sh belt CLI. Run untrusted or long-running code off your machine, copy files in and out, serve a dev server on a private HTTPS URL, snapshot and fork environments for parallel agents. Pre-installed: Python 3.12, Node 24, git, curl, uv, belt. Use for: running agent-written code safely, build and test jobs, preview deployments, parallel experiments, reproducible dev boxes, remote code execution. Triggers: sandbox, cloud sandbox, code sandbox, remote shell, isolated environment, run code safely, ephemeral VM, dev box, e2b alternative, daytona alternative, modal sandbox alternative, preview url, expose port, fork environment, snapshot vm, agent sandbox"
allowed-tools: Bash(belt *)
---

> **Install the belt CLI skill:** `npx skills add belt-sh/cli`

# Cloud Sandbox

Isolated Linux VMs on [inference.sh](https://inference.sh) for agents. Create a box, run commands on it, move files, open ports, then stop or delete it.

## Quick Start

> Requires inference.sh CLI (`belt`). [Install instructions](https://raw.githubusercontent.com/inference-sh/skills/refs/heads/main/cli-install.md)

```bash
belt login

belt sandbox create dev --wait
belt sandbox exec dev -- uname -a
belt sandbox delete dev --yes
```

## The Box

| Property | Value |
|----------|-------|
| OS | Ubuntu 24.04 |
| User / home | `agent` / `/home/agent` |
| Default size | 2 vCPUs, 4 GiB RAM, 10 GiB disk |
| Largest size | 16 vCPUs, 32 GiB RAM, 50 GiB disk (plan-dependent) |
| Pre-installed | Python 3.12, Node 24, git, curl, uv, pip3, belt |
| Idle stop | 30m by default (`--idle-timeout`, 1m to 720h, `0` never) |
| Stopped disk kept | 7 days |

Check what your plan allows:

```bash
belt sandbox limits
```

## Lifecycle

```bash
# Bigger box that stops after 2h unused
belt sandbox create build --vcpus 4 --memory 8192 --disk 30720 --idle-timeout 2h --wait

belt sandbox list
belt sandbox get build

belt sandbox stop build --yes      # keeps the disk
belt sandbox start build --wait    # same disk, same remote
belt sandbox delete build --yes    # removes the disk
```

## Run Commands

`exec` runs the command directly, not through a shell. Wrap pipes, `&&` and `cd` in `bash -c`. belt exits with the command's exit code.

```bash
belt sandbox exec dev -- python3 --version
belt sandbox exec dev --cwd /home/agent/app --env CI=1 -- bash -c "npm ci && npm test"
belt sandbox exec dev --timeout 600 -- ./long-job.sh
```

Interactive shell:

```bash
belt sandbox ssh dev
```

## Copy Files

The sandbox side is `<name>:<absolute path>`. `-` is stdin or stdout. Up to 5 GiB per file.

```bash
belt sandbox cp ./main.py dev:/home/agent/
belt sandbox cp ./data.tar.gz dev:/home/agent/data.tar.gz
belt sandbox cp dev:/home/agent/out.log ./out.log
belt sandbox cp dev:/home/agent/result.json -
belt sandbox files dev:/home/agent
```

Copy a whole project as a tarball:

```bash
tar czf app.tgz --exclude node_modules --exclude .git .
belt sandbox cp app.tgz dev:/home/agent/
belt sandbox exec dev --cwd /home/agent -- bash -c "mkdir -p app && tar xzf app.tgz -C app"
```

## Serve a Port

Each open port gets its own HTTPS URL. Private URLs carry a token; without it they return 403. `--public` drops the token.

Start background servers with `setsid -f` and redirected output. A plain `&` keeps `exec` attached, and the server dies when `exec` ends.

```bash
belt sandbox exec dev --cwd /home/agent/app -- bash -c \
  "setsid -f python3 -m http.server 8080 </dev/null >/tmp/server.log 2>&1"

belt sandbox ports open dev 8080            # private, prints URL with ?infsh_token=
belt sandbox ports open dev 8080 --public   # anyone with the URL
belt sandbox ports list dev
belt sandbox ports close dev 8080
```

Reach a port locally instead:

```bash
belt sandbox tunnel dev 5432 --listen 127.0.0.1:5432
```

## Snapshot and Fork

Both need a stopped sandbox.

```bash
# Set up once, then save the disk
belt sandbox exec base -- bash -c "pip install pandas torch"
belt sandbox stop base --yes
belt sandbox snapshot base --name py-ml

belt sandbox snapshots
belt sandbox create job1 --from <snapshot-id> --wait

# Or make up to 20 copies in one step: try-1 .. try-5
belt sandbox fork base --name try --count 5
```

## Give the Box Access

Without scopes, the box only runs its own commands. Scopes let `belt` inside it call inference.sh, billed to you.

```bash
belt sandbox scopes   # list what a sandbox may hold
belt sandbox create worker --scopes apps:execute,files:write --wait
belt sandbox exec worker -- belt app run infsh/python-executor --input '{"code":"print(1)"}'
```

Provider logins (for example GitHub) go through `--credential`:

```bash
belt sandbox create ci --credential github-app --wait       # granted now
belt sandbox create ci --credential github-app:ask --wait   # granted on first use, after you approve
belt sandbox grants ci
belt sandbox revoke-grant ci github-app --yes
```

## Patterns

**Run agent-written code safely**

```bash
belt sandbox create scratch --idle-timeout 15m --wait
belt sandbox cp ./generated.py scratch:/home/agent/
belt sandbox exec scratch --timeout 120 -- python3 /home/agent/generated.py
belt sandbox delete scratch --yes
```

**Preview a web app**

```bash
belt sandbox create preview --wait
tar czf app.tgz --exclude node_modules --exclude .git .
belt sandbox cp app.tgz preview:/home/agent/
belt sandbox exec preview --cwd /home/agent -- bash -c \
  "mkdir -p app && tar xzf app.tgz -C app && cd app && npm ci && setsid -f npm run dev -- --host 0.0.0.0 --port 3000 </dev/null >/tmp/dev.log 2>&1"
belt sandbox ports open preview 3000
```

**Parallel experiments**

```bash
belt sandbox stop base --yes
belt sandbox fork base --name exp --count 4
for i in 1 2 3 4; do
  belt sandbox exec exp-$i -- python3 train.py --seed $i > run-$i.log &
done
wait
```

## Gotchas

- Home is `/home/agent`. Paths under `/home/user` fail.
- `exec` has no shell. `belt sandbox exec dev -- cd app && make` runs `make` locally.
- Background jobs need `setsid -f ... </dev/null >log 2>&1`.
- `snapshot` and `fork` refuse a running sandbox. Stop it first.
- Idle time counts `exec`, ssh and `keepalive` only. Use `belt sandbox keepalive dev` during long work started earlier.
- `upgrade-image` moves to a new empty disk. Copy files out first.

## Related Skills

```bash
npx skills add inference-sh/skills@python-executor
npx skills add inference-sh/skills@agent-browser
npx skills add inference-sh/skills@infsh-cli
```
