# AGENTS.md

This repository provides a small Bash CLI (`bin/sandbox`) plus Debian-based Dockerfile templates in `dockerfiles/` for short-lived Codex sandbox containers.

## Project layout
- `bin/sandbox` is the primary CLI entry point.
- `dockerfiles/Dockerfile.*` are the template images (named by suffix).
- `README.md` documents usage and flags; keep it in sync with CLI changes.

## Behavioral expectations
- Templates default to running as the non-root `codex` user.
- If a template needs runtime package installs, keep them minimal and prefer adding build-time deps instead.
- `sudo apt-get` is allowed for the `codex` user (via `/etc/sudoers.d/apt-get`) to unblock short sessions without making the container run as root by default.
- Keep templates slim (Debian bookworm-slim) unless a change requires a different base.

## How to validate changes
There are no automated tests. For manual checks (requires Docker):
- Build a template: `./bin/sandbox build --template <name>`
- Start a container: `./bin/sandbox create dev --template <name>`
- Shell in: `./bin/sandbox shell dev`

## Shell script conventions
- Keep Bash with `set -euo pipefail`.
- Quote variables, avoid subshells unless needed, and keep help text aligned with behavior.
