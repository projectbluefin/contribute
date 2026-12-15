---
name: launcher
version: "5.7"
last_updated: "2026-09-25"
id: launcher
one_line_purpose: Change the hive-contribute launcher without breaking its runtime contracts.
entry_point: docs/skills/launcher.md
category: ci-ops
mcp_compliance_level: partial
optimization_status: draft
status: active
dependencies: []
tags: [just, launcher, podman, omp, hive]
description: "Maintains the hive-contribute appliance and launcher recipes without crossing credential or authority boundaries."
metadata:
  type: runbook
  context7-sources: [/websites/podman_io_en]
---

# Launcher

## Public commands

The primary launcher executable is `bin/hive-contribute`:

| Command | Purpose |
| --- | --- |
| `hive-contribute` / `hive-contribute run` | Runs the Hive-authorized OMP worker in the foreground. |
| `hive-contribute hives [args]` | Interactive hive picker in front of upstream `hivectl hives` (add, drop, order, routing strategy); with arguments it passes straight through to `hivectl hives`. Applies to running workers. |
| `hive-contribute switch [name]` | Makes a followed hive the one the worker asks first, through `hivectl hives use`. Applies to running workers. |
| `hive-contribute setup` | Performs attended Hive registration through upstream Hive's setup, handing it the existing registration so it appends. Once `profiles.yml` exists it runs `hives` instead. |
| `hive-contribute doctor` | Read-only preflight diagnostics; starts no agent and exports no credential. |
| `hive-contribute config` | Prints the resolved appliance configuration from the single config file. |

The `just contribute`, `just hives`, `just switch`, `just doctor`, `just setup`, `just config`,
and `just contribute-build` recipes are thin wrappers around `bin/hive-contribute`.

`hives` and `switch` never edit Hive's positional lists themselves: every change is an
upstream `hivectl hives` call, bootstrapped from a checkout of Hive's newest v5 release tag
by upstream's own `bin/hivectl-bootstrap.sh` (at a release tag its skew guard can prove the
binary matches the source; at the branch tip the `stable` image lags). `hivectl` keeps hives in
`$HOME/.config/hive`, so these commands refuse a config whose `registration` points elsewhere.
The `hub` key stays as written: it names the worker's state volume, not the active hive.

## Configuration: One File

All configuration lives in `${XDG_CONFIG_HOME:-~/.config}/hive-contribute.yml`.
The file has nine flat keys: `hub`, `registration`, `image`, `backend`, `memory`, `cpus`, `llmman`, `llmman_token`, and `llmman_model`.
`memory` and `cpus` carry upstream's contributor workload envelope (4 GiB, 2 CPUs), with
swap pinned to the memory ceiling; `none` or `0` removes a ceiling. Every worker invocation
passes `--cpu-shares 512` (when CPU ceiling is active) so background agent execution yields CPU priority to desktop applications.
The three `llmman` keys default to empty, which is what keeps local inference off.
The launcher creates the file on first run, seeding `hub` from an existing
`~/.config/hive/contributor.env` if present, falling back to `HIVE_CONTRIBUTE_DEFAULT_HUB`
if set. Setting `HIVE_CONTRIBUTE_CONFIG` points to an alternate configuration file.

Under WSL2, keep `registration:` on the Linux filesystem (such as `~/.config/hive/contributor.env`), never on a Windows drive mount (`/mnt/c/...`). Windows DrvFs mounts do not preserve Linux file modes (`0600`) without explicit metadata configuration, silently exposing the contributor registration credential.

## Supported platforms

`hive-contribute` requires a Linux host environment. Both isolation tiers (KVM microVMs via `krun` and standard Podman rootless containers) depend on Linux kernel facilities (`/dev/kvm` and unprivileged user namespaces).

- **Linux**: Supported natively (Podman with `/dev/kvm` and `krun` for hardware isolation, or standard rootless Podman containers).
- **macOS**: Requires a Linux VM. Provision with Lima (`limactl start`). Run the launcher inside the guest VM.
- **Windows**: Requires a Linux VM via WSL2. Provision with `wsl --install`. Run the launcher inside the WSL2 Linux distribution.

When launched on a non-Linux host, `hive-contribute doctor` and `run` fail with a diagnostic naming the platform requirement ("this appliance requires a Linux host; on macOS use Lima, on Windows use WSL2") instead of container errors.

## Authority boundary

The contributor image contains Hive's worker runtime and OMP. Hive chooses the
task, injects the prompt, owns the `contributor` tmux session, and captures the
result. The entrypoint may validate credentials and attach the terminal; it
must not filter, reorder, retry, or interpret assignments.

OMP owns agent execution, model choice, thinking effort, and tool boundaries.

## Isolation and lifecycle

Every worker invocation prefers `podman run --runtime=krun` when
Podman, `krun`, and `/dev/kvm` are available. When KVM is unavailable, it
warns that KVM/krun isolation is not active, links the issues tracking native
sandboxing, and runs standard Podman containers.
Container names include an instance slug derived from the hub URL and a per-process suffix.
Persistent OMP homes are target-specific based on the hub hash.

Every interactive container stays attached to its launching terminal in the foreground.
Detached containers are not supported. Stop with `Ctrl-b C-c` while attached (`Ctrl-C` once detached); that ends only that invocation.
Before launch, mutable image tags are refreshed. A local cached copy is used with a warning
if registry connectivity fails.

## Credentials

- Pass secrets only through inherited environment names or documented private
  mounts. Never put values in arguments, logs, image layers, socket paths, SSH
  targets, or committed files.
- `hive-contribute hives` (and `switch`, for hive labels) authenticates one
  request to the Hive Commons directory (`https://hive.hivecommons.dev/api/saas/my-hives`)
  with the operator's github.com token, to list the hives that know the
  account — upstream `contribute-setup`'s own lookup. The token crosses on
  stdin (`curl --config -`), never argv, and the flow announces the lookup
  before performing it.
- Preserve `--userns keep-id:uid=65532,gid=65532` for the `0600` contributor registration. Under WSL2, keep this file on the Linux filesystem to ensure the `0600` mode is preserved.
- The forwarded provider-credential allowlist names GitHub, Copilot, Anthropic,
  OpenAI, OpenRouter, Gemini, Google, and terminal variables, plus the Amazon Bedrock
  credentials `AWS_BEARER_TOKEN_BEDROCK`, `AWS_REGION`, and `AWS_DEFAULT_REGION`.
  Only those reach the contained process; host `~/.config/gh` is never mounted.
  Inside the container that GitHub token is held by Hive's own `gh` wrapper, which
  refuses `gh auth`, every mutating `gh api`, and every subcommand outside its
  allowlist — so forwarding a token is not the same as handing an assigned task
  free rein over the account it belongs to.
- `HIVE_SESSION` is forwarded whenever it is SET, including when it is empty:
  an explicit empty value is the relay's documented opt-out of session labeling,
  while leaving it unset lets the relay default the label to the backend name.
- The contributor worker receives exactly one selected Hive registration: a private copy in
  `$XDG_RUNTIME_DIR/hive-contribute/<container>/config/`, mounted read-only at
  `/home/hive/.config/hive`. The sibling `meta/` directory records which registration the copy
  came from and is never mounted, so nothing the worker writes is read back as a path or name.
  The relay's pid and hubs-seen files go to the state volume (`HIVE_RELAY_PID_FILE`,
  `HIVE_HUBS_SEEN_FILE`). `hives`/`switch` replace the copy for every running worker of the
  same registration and send it `USR1`, which the image's PID 1 forwards to Hive's relay (its
  live profile reload). The copy is removed when the worker exits.
- `podman run --pull=never`: the image that runs is the one `ensure_image` pulled and whose
  digest passed provenance verification, even under a host `pull_policy = "always"`.
- A registration token is rotated by the hub, and only the hub can say whether a
  stored one is still accepted. This launcher does not ask: it mounts the
  credential and lets Hive's relay authenticate. A rejected token surfaces as
  the relay's own failure, and the repair is upstream's `contribute-move`, not
  anything here. Do not add a downstream validator, reissue call, or relaunch
  loop — that is Hive's protocol, and a second implementation of it drifts the
  moment upstream changes a message.

## Local inference (llmman)

Selecting a local endpoint is the operator's act, never a default and never
inferred: with `llmman` empty the launch argv is what it has always been.
When it is set:

- A loopback endpoint gets `--network slirp4netns:allow_host_loopback=true`
  and is rewritten to `10.0.2.2` for the container; a routable one is passed
  through unchanged and gets no network mode of its own. Note that
  `allow_host_loopback=true` exposes the host's entire loopback interface
  (`127.0.0.1`) to the worker at `10.0.2.2`, not only the llmman port. Do not
  publish a port, share the host network namespace, or start a listener.
  Peer aggregation is llmman's own feature, configured in llmman.
- `OPENAI_BASE_URL` crosses by value (an address, and an auditable one);
  `OPENAI_API_KEY` crosses by name, holding the contents of `llmman_token`.
  With no `llmman_token` the appliance sends its own placeholder rather than
  the operator's cloud OpenAI key. The cloud OpenAI slot is repurposed for the
  local endpoint while other configured cloud providers remain available.
- `doctor` owns verification — endpoint, transport, key, one read-only `GET`
  of the OpenAI-compatible model list, and whether `llmman_model` is loaded.
  `run` never probes the hub or the endpoint.
- When `llmman_model` is configured, it is passed into the appliance and
  configured as OMP's default model selection.

## Verification

```bash
hive-contribute doctor
just --list
bash tests/launcher-contract.sh
bash tests/contribute-contract.sh
git diff --check
```
