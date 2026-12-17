# Developing agent-box

## What goes where

| File | Responsibility |
| --- | --- |
| [`install`](../install) | Installs the launcher, relative Codex symlink, Compose files, and image build context into the paths described in the README. Mise bootstrap runs this same script. |
| [`bin/agent-box`](../bin/agent-box) | Resolves the shim or command, launch mode, working directory, and Compose service. It passes agent arguments through to the container. |
| [`compose.yaml`](../compose.yaml) | Defines the image, runtime user and limits, and built-in services. The Codex service binds the original Codex home. |
| [`compose.project.yaml`](../compose.project.yaml) | Binds the selected workspace at the same absolute path inside the container. |
| [`image/Dockerfile`](../image/Dockerfile) and [`image/codex`](../image/codex) | Install agents selected by version and launch local Codex in embedded mode when the installed version supports it. |

The installed launcher uses an explicit config directory and build context so it can run from any project after installation. Compose reads `.env` next to the selected config file. The launcher loads the base Compose file, the project overlay in `once` or `project` mode, and then `compose.local.yaml` if present. `workspaces.txt` is read by the launcher.

## Launch and isolation decisions

- Preserve the host working directory when it is available in the container. Matching absolute paths let editors and native chat clients use file references from the agent. A missing working directory is an error in `once` and `project` mode. In `shared` mode, the built-in services can fall back to `/workspace`.
- Resolve the workspace from `AGENT_BOX_PROJECT_DIR`, then the current Git worktree root, then the most specific matching entry in `workspaces.txt`. Resolve physical paths before checking containment and rejecting the home directory or its ancestors. This keeps automatic mounts scoped to the launch.
- Use `once` by default for Codex when a workspace resolves. `project` uses a Compose project name derived from the canonical workspace path. `shared` uses the configured service with no automatic workspace overlay. `--shell` uses the same service and mode selection as the corresponding agent launch.
- Keep host-specific mounts in local configuration. The base Compose file grants the Codex service access to the configured Codex home for login, config, and file-based session state. The container launcher preserves Codex sandbox and approval settings.
- The Codex shim keeps stdout available for agent output and disables TTY allocation for `exec` and `app-server`. The image wrapper selects embedded mode to avoid conflicts with Codex daemon state when the Codex home is shared. Explicit remote invocations pass through.

## Verify launcher changes

Check Bash syntax and whitespace from the repository root.

```bash
for script in bin/agent-box install image/codex; do
  bash -n "$script" || exit
done
git diff --check
```

For changes that affect startup or mounts, use an installed launcher and a working Docker engine. Enable Codex in `.env` and run the following from a Git project subdirectory.

```bash
codex --version
AGENT_BOX_MODE=once agent-box --shell codex -c 'printf "%s %s\n" "$PWD" "$HOSTNAME"'
AGENT_BOX_MODE=project agent-box --shell codex -c 'printf "%s %s\n" "$PWD" "$HOSTNAME"'
```

Run each shell command twice. Both modes should preserve the subdirectory. `once` should return a new container hostname each time, and `project` should reuse it. For mount-selection changes, also try a non-Git folder in `workspaces.txt` and a sibling outside the list. Only the listed folder should get a contextual mount.

For a native chat integration, check `pwd` in the actual chat as well as in `--shell`. An App Server client can supply a session working directory that differs from the process working directory. Codex loads MCP and hook definitions from its mounted configuration, so any local commands, interpreters, and working directories those definitions reference must exist in the container.
