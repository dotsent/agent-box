# agent-box

Run Codex, Pi, Claude Code, or a Bash shell with Docker Compose. Compose builds the image on first use and reuses it on later runs. Each agent runs in its own service container.

## Requirements

Use Bash, the `docker compose` CLI, and a Docker-compatible engine that runs Linux containers and supports BuildKit. The active Docker context must have access to the paths you configure as bind mounts. [BuildKit](https://docs.docker.com/build/buildkit/) · [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)

## Install

Install directly from GitHub using [mise bootstrap](https://mise.jdx.dev/bootstrap/from-repository.html).

```bash
mise bootstrap --from https://github.com/dotsent/agent-box.git \
  --from-dir "${XDG_DATA_HOME:-$HOME/.local/share}/mise/agent-box" \
  --only task
```

From an existing clone, run `./install` in the repository root. After either installation, add the executable directory to your path and copy the example settings.

```bash
export PATH="$HOME/.local/bin:$PATH"

config_dir="${XDG_CONFIG_HOME:-$HOME/.config}/agent-box"
cp -n "$config_dir/.env.example" "$config_dir/.env"
```

In `.env`, set a version for each agent you want to install. Use `latest` or an exact npm version.

```dotenv
CODEX_VERSION=latest
# PI_VERSION=latest
# CLAUDE_VERSION=latest
```

A missing or empty version skips the corresponding agent. Exported shell variables take precedence over `.env`. The launcher uses your current host username and UID. Set `AGENT_BOX_USER` in `.env` to choose a different username inside the container.

## Run

```bash
agent-box codex
codex exec "Run the tests and summarize the results"
agent-box pi  # Requires PI_VERSION in .env.
agent-box claude  # Requires CLAUDE_VERSION in .env.
agent-box
```

The installed `codex` symlink points to `agent-box`, which uses the symlink's name as the command. The Codex alias disables TTY allocation for `exec` and `app-server` and forwards `OPENAI_API_KEY` when exported. To pass an environment variable explicitly, use `agent-box -e NAME codex`. With no command, `agent-box` opens Bash. Build and startup messages go to stderr.

To add the same shortcuts for Pi or Claude Code, create symlinks next to the installed launcher.

```bash
ln -s agent-box "$HOME/.local/bin/pi"
ln -s agent-box "$HOME/.local/bin/claude"
```

Codex mounts your existing `~/.codex` directory, or the host path set by `CODEX_HOME`, into the container user's home. This shares the config and file-based session state with your host Codex. The source directory must already exist.

Codex uses its own sandbox and approval settings, including settings from the mounted configuration. Its Linux sandbox requires container support for bubblewrap and seccomp. An explicit `danger-full-access` setting gives Codex commands the container user's access to mounted files. [Codex sandbox and approvals](https://learn.chatgpt.com/docs/agent-approvals-security)

To pass an exported Anthropic API key, run `agent-box -e ANTHROPIC_API_KEY claude`. Claude Code uses the version selected at build time. [Claude Code setup](https://code.claude.com/docs/en/setup)

## Open a shell in the Codex container

From your project directory, open Bash in the `codex` service.

```bash
agent-box --shell codex
```

The command uses the same working directory, mounts, and launch mode as a regular Codex invocation. In `once` mode it creates a temporary container. In `project` and `shared` modes it opens Bash in the reusable Codex container.

If an MCP server fails to start with `No such file or directory`, inspect its `command` and optional `cwd` using `codex mcp get your-server` from the project directory. To check a command such as `uvx` on the container's `PATH`, pass `-c` and the check to Bash.

```bash
agent-box --shell codex -c 'command -v uvx'
```

If the MCP configuration uses an absolute command path, check it with `test -x` inside the shell. If it sets a working directory, check that directory with `test -d`.

## Choose a launch mode with mise

Put this in the project's `mise.toml` and activate mise in your shell.

```toml
[env]
AGENT_BOX_MODE = "project"
AGENT_BOX_PROJECT_DIR = "{{config_root}}"
```

In `project` mode, each project gets its own Compose project and reusable service containers. In `once` mode, each command gets a container that is removed when the command exits. Both modes bind-mount the project directory at the same path for the built-in services and preserve the working directory inside it. If you omit `AGENT_BOX_PROJECT_DIR`, the launcher uses the root of your current Git worktree or looks up the current directory in `workspaces.txt`. Choose a directory other than your home or one of its parents.

With `AGENT_BOX_MODE` unset, Codex uses `once` when the launcher finds a project directory. Other launches use the shared service containers and the mounts from the Compose configuration. Set `AGENT_BOX_MODE=shared` to select shared mode explicitly. The same shim commands work in each mode, including `codex resume --last`. Local Compose overrides take precedence over the project mount settings.

## Allow automatic mounts for folders without Git

Create `workspaces.txt` next to the installed `compose.yaml` and add one absolute path or `~/` path per line. Blank lines and lines beginning with `#` are ignored.

```text
~/Temp/orca-floating-ws
~/scratch/notes
```

When you start Codex in a listed folder or one of its subdirectories, the launcher mounts the most specific matching folder for that launch. For an Orca Floating Workspace, select the same folder under **Settings → Floating Workspace → Terminal Directory**. Keep context-specific mounts in this list and remove any corresponding permanent bind mounts from `compose.local.yaml`.

## Override Compose locally

Create `compose.local.yaml` next to the installed `compose.yaml`. The launcher loads the local file second, so it can add or override settings under the same service name. For volumes, a new container target adds a mount and a matching target updates the existing mount.

For example, give Codex access to a project by using the same path on both sides of the mount.

```yaml
services:
  codex:
    volumes:
      - type: bind
        source: ${HOME}/projects/myapp
        target: ${HOME}/projects/myapp
        bind:
          create_host_path: false
```

Run `agent-box codex` from `~/projects/myapp`. In shared mode, built-in services fall back to `/workspace` when the current host path is unavailable inside the container. In `once` and `project` mode, an unavailable working directory is reported before starting the agent. Use the same mount under `pi` or `claude` to give that agent access to the project.

## Layout and updates

| Default location | Contents |
| --- | --- |
| `~/.local/bin/` | `agent-box` and the `codex` shim |
| `~/.config/agent-box/` | Base `compose.yaml`, optional `.env`, `compose.local.yaml`, and `workspaces.txt` |
| `~/.local/share/agent-box/image/` | Dockerfile and image build context |

The installer honors `XDG_CONFIG_HOME` and `XDG_DATA_HOME`. Set `AGENT_BOX_BIN_DIR` to choose another executable directory.

Add `--update` to the mise bootstrap command to fetch the latest repository changes and run the installer again. From a local clone, pull the changes and rerun `./install`. Your `.env` and `compose.local.yaml` carry forward. Change a version in `.env` and run the agent again to select the corresponding image.

## Force a rebuild

```bash
agent-box --build codex
```

Compose can reuse cached build layers, including the npm installation. To rebuild from scratch and resolve `latest` again, add `build.no_cache` to the Codex service in `compose.local.yaml` and run the same command.

```yaml
services:
  codex:
    build:
      no_cache: true
```

If the file already has a `codex` section with volumes, add `build` alongside `volumes` in that section. Remove `no_cache` to restore normal cache reuse.

## Development

See the [development guide](docs/development.md) for the launcher and Compose layout, launch decisions, and smoke checks.

## License

`agent-box` is available under the [MIT License](LICENSE). The agents and the base image retain their respective licenses and terms.
