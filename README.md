# Codex Docker Sandboxes

Minimal Debian + Flutter + Codex CLI image, plus a small CLI to create and manage sandbox containers.

## Requirements

- Docker (Docker Desktop on macOS/Windows)

## Quick start

```bash
./bin/sandbox build
./bin/sandbox create dev --workdir ~/projects/myapp --ssh-agent
./bin/sandbox shell dev
```

Run Codex inside a sandbox (unsafe mode):

```bash
./bin/sandbox codex dev
```

Create a sandbox, run Codex in bypass mode, then clean up:

```bash
./bin/sandbox session dev --template flutter
```

`session` runs `codex --dangerously-bypass-approvals-and-sandbox` and stops/removes the container when you exit.

## Login/auth notes

Run `codex auth login` inside the container. If a browser link is shown, copy it to your host browser. If your Codex CLI supports a device code or no-browser option, prefer that flow.

Auth state is stored in `/home/codex` which is persisted by a named Docker volume per sandbox.
When a sandbox is created, if `~/.codex/auth.json` exists on the host it is copied into `/home/codex/.codex/auth.json` inside the container.

## SSH forwarding

By default, the CLI tries to forward your SSH agent if `SSH_AUTH_SOCK` is set. If not, it mounts `~/.ssh` read-only.

Override behavior:

```bash
./bin/sandbox create dev --ssh
./bin/sandbox create dev --ssh-agent
./bin/sandbox create dev --no-ssh
```

If the agent socket cannot be mounted (common on some Docker Desktop setups), use the key mount (`--ssh`) or add keys inside the sandbox volume.

## CLI usage

```bash
./bin/sandbox list
./bin/sandbox exec dev -- git status
./bin/sandbox session dev --template flutter
./bin/sandbox stop dev
./bin/sandbox start dev
./bin/sandbox rm dev
```

Pass extra `docker run` flags after `--`:

```bash
./bin/sandbox create dev -- --publish 8080:8080
```

## Templates

Templates live in `dockerfiles/` and are named `Dockerfile.<template>`.
You must pass `--template` to `build` and `create`.

List available templates:

```bash
./bin/sandbox templates
```

Build and create with a template:

```bash
./bin/sandbox build --template flutter
./bin/sandbox create dev --template flutter
```

## Image customization

Environment variables read by `./bin/sandbox build`:

- `FLUTTER_CHANNEL` (default: `stable`)
- `FLUTTER_GIT_URL` (default: Flutter GitHub repo)
- `CODEX_CLI_PACKAGE` (default: `@openai/codex`)
- `SANDBOX_UID` / `SANDBOX_GID` (default: `1000`)
- `SANDBOX_IMAGE` (default: `codex-sandbox:latest`)
- `SANDBOX_PREFIX` (default: `codex-sbox`)
When using templates, images are tagged as `<SANDBOX_IMAGE repo>:<template>` (for example: `codex-sandbox:flutter`).

Example:

```bash
FLUTTER_CHANNEL=stable CODEX_CLI_PACKAGE=@openai/codex ./bin/sandbox build --template flutter
```

## Notes

- Flutter artifacts are not pre-cached; run `flutter doctor` inside the sandbox on first use.
- If you need extra Linux build deps, extend a template in `dockerfiles/` or install inside the sandbox as root.
- If your Codex CLI package or unsafe flag differs, adjust `CODEX_CLI_PACKAGE` or edit `bin/sandbox`.
