<!--
SPDX-FileCopyrightText: 2026 Peter Lemenkov <lemenkov@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# AGENTS.md — operating mcp-sandbox

Short, ordered-by-how-much-it-bites notes for an AI agent deploying or
operating this server. Full prose is in [`README.md`](README.md); this is the
part you must not get wrong.

## What it is

An MCP server that runs untrusted scientific scripts in **disposable, rootless
podman containers**. One container per `run_script` call, `--rm`, fed on stdin,
2 GB / 2 CPU / 512 MB `/tmp`, `--network=host`. Outputs are returned **by
reference** as short-lived capability URLs, not inlined.

## The one trap that wastes the most time

The image and the service both live in the **`sandbox` user's rootless podman
store**, nowhere else. An image you build as your login user or as root lands
in a different store the server never reads — the build "succeeds" and changes
nothing.

```sh
# Always build/inspect AS the sandbox user:
sudo -u sandbox -H podman images mcp-sandbox
sudo -u sandbox -H podman build -t mcp-sandbox:latest -f Containerfile .
# built elsewhere? transfer, don't rebuild:
podman save mcp-sandbox:latest | sudo -u sandbox -H podman load
```

Rebuilding the image needs **no** service restart (each run re-resolves the tag
at launch). Restart only when you change the server **code** or the `RUNTIMES`
map.

## Config: names must be exact

The server reads these env vars (see `mcp_sandbox/server.py`); a **misspelled
name is silently ignored**, not an error. Two historically wrong ones to watch:
it is `SANDBOX_PUBLIC_BASE_URL` (not `SANDBOX_PUBLIC_URL`) and
`SANDBOX_PUBLIC_DIR`/`SANDBOX_PUBLIC_TTL` (not `OUTPUT_DIR`/`OUTPUT_TTL`), and
the port is **8815** (not 8080).

| Variable | Default | Note |
| --- | --- | --- |
| `HOST` / `PORT` | `127.0.0.1` / `8815` | listen addr/port |
| `MCP_TRANSPORT` | `streamable-http` | or `stdio` |
| `SANDBOX_IMAGE` | `mcp-sandbox:latest` | tag in the sandbox store |
| `DEFAULT_TIMEOUT` / `MAX_TIMEOUT` | `60` / `300` | seconds |
| `SANDBOX_PUBLIC_DIR` | `/var/cache/mcp-sandbox/outputs` | staging dir |
| `SANDBOX_PUBLIC_BASE_URL` | *(empty)* | **required for fetchable outputs**; empty ⇒ `url: null` |
| `SANDBOX_PUBLIC_TTL` | `3600` | keep in sync with the GC `find -mmin` |
| `SANDBOX_INLINE_MAX_BYTES` | `4096` | tiny text also inlined |

If outputs come back with `"url": null`, `SANDBOX_PUBLIC_BASE_URL` is unset or
misspelled.

## The outputs filesystem

`SANDBOX_PUBLIC_DIR` is a **separate, size-capped, RAM-backed tmpfs**
(`/etc/fstab`; see [`deploy/outputs.fstab.example`](deploy/outputs.fstab.example)),
served read-only over HTTP (nginx; see
[`deploy/nginx-sandbox-out.conf`](deploy/nginx-sandbox-out.conf)) and reaped by
[`deploy/mcp-sandbox-gc.timer`](deploy/mcp-sandbox-gc.timer) (deletes entries
older than the TTL).

- **ENOSPC with a near-empty disk** is the classic misdirect: `df /` is
  irrelevant — the tmpfs is a small separate fs that a burst of large outputs
  can fill within the TTL window. Diagnose with
  `findmnt /var/cache/mcp-sandbox/outputs`.
- **Grow it live**, no data loss, no restart:
  `mount -o remount,size=8G /var/cache/mcp-sandbox/outputs` (and persist the new
  `size=` in `/etc/fstab`).
- **Never** `systemctl restart` the generated `.mount` unit — it clears the
  tmpfs while the service holds files open. Remount in place instead.
- On SELinux the dir needs `httpd_sys_content_t` (via the mount `context=`
  option, or `semanage fcontext` + `restorecon`) or nginx gets 403s.

## Memory & size limits (the knobs, and where each lives)

Two independent size constraints have bitten us; they are tuned in different
places and fail in different ways. Don't confuse them.

**Per-run container caps** — hardcoded in the `podman_args` in
`mcp_sandbox/server.py`, *not* env-configurable (unlike the timeouts):
`--memory 2g`, `--cpus 2`, and `--tmpfs /tmp:rw,size=512m`. A run needing more
than 2 GB RAM is OOM-killed; one writing more than 512 MB of scratch to `/tmp`
fails with **ENOSPC inside the container**. To change a cap, edit those
literals and **restart the service** (a code change — unlike an image rebuild,
which needs no restart).

**Host output staging tmpfs** — a *separate* filesystem with its own cap in
`/etc/fstab` (see [The outputs filesystem](#the-outputs-filesystem) above). We
raised it from **2 GB to 4 GB on 2026-12-27** after a burst of large figures
hit ENOSPC within the TTL window. Grow it **live**, no restart:

```sh
mount -o remount,size=8G /var/cache/mcp-sandbox/outputs   # apply now
# then persist the new size= in /etc/fstab
```

So a full 512 MB `/tmp` (one job's scratch) and a full 4 GB outputs tmpfs (many
jobs' results piling up under the TTL) are different failures in different
places — check `findmnt` to tell which.

## Dependencies

Never `pip install` at runtime inside a sandbox — it does not persist across
`--rm` and hits PEP 668. Add the distro RPM (preferred) or a build-time
`RUN pip install` layer to the `Containerfile`, then rebuild in the sandbox
store. The image is **CPU-only by design** (no GPU pass-through).

## Repo hygiene

- Apache-2.0, **REUSE-compliant**: every file carries an SPDX header or a
  `.license` sidecar. Run `reuse lint` before committing; CI enforces it.
- Don't commit secrets or a live `/etc/sysconfig/mcp-sandbox` (the in-repo
  `mcp-sandbox.sysconfig` is a template with a placeholder base URL).
- Keep `README.md`, `mcp-sandbox.sysconfig`, and `mcp_sandbox/server.py`'s env
  defaults telling the same story — they drifted once; don't let them again.
