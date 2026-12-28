<!--
SPDX-FileCopyrightText: 2026 Peter Lemenkov <lemenkov@gmail.com>
SPDX-License-Identifier: Apache-2.0
-->

# mcp-sandbox

MCP server for isolated scientific script execution. Run R, Python, GMT,
GRASS GIS, LaTeX, Octave, Julia, gnuplot, and shell in disposable containers —
fully stateless, no host filesystem access, outputs returned by reference.

> Deploying this with an AI agent? Read [`AGENTS.md`](AGENTS.md) first — it is
> the short operational cheat-sheet (the traps that bite, in order).

## Tools

| Tool            | Description                                       |
| --------------- | ------------------------------------------------- |
| `run_script`    | Execute a script in an isolated sandbox container |
| `list_runtimes` | List available scientific runtimes                |

## Supported runtimes

| Runtime   | What it runs                                                            |
| --------- | ---------------------------------------------------------------------- |
| `r`       | R + dplyr, ggplot2, jsonlite, tidyr                                     |
| `python`  | Python 3 + a broad scientific stack (see below)                        |
| `gmt`     | Generic Mapping Tools (via bash)                                        |
| `grass`   | GRASS GIS — headless; each run gets a throwaway location                |
| `latex`   | pdflatex (texlive), writing the PDF to the output dir                   |
| `octave`  | GNU Octave (`--no-gui`)                                                 |
| `julia`   | Julia                                                                   |
| `gnuplot` | gnuplot                                                                 |
| `bash`    | Bash scripts                                                            |

The `python` runtime bundles: numeric/stats (numpy, scipy, pandas,
scikit-learn, statsmodels, sympy), plotting (matplotlib, seaborn),
geoscience/GIS (cartopy, geopandas, pyproj, rasterio, netcdf4, h5py, obspy),
astronomy/physics (astropy, pint, uncertainties), chemistry (ase, openbabel),
bioinformatics (biopython, pysam), imaging & medical imaging (scikit-image,
pillow, vtk, gdcm, pydicom, nibabel), and graphs (networkx). The `bash`
runtime additionally sees the CLI tools baked into the image: EMBOSS, HMMER,
samtools, `obabel`, maxima, jq, git, ShellCheck, shfmt.

The authoritative list is always `list_runtimes` and the `Containerfile`.

## How a run works

Each `run_script` call launches one fresh container and throws it away:

```
podman run --rm --timeout 300 --network=host \
  --security-opt no-new-privileges --security-opt label=disable \
  --memory 2g --cpus 2 --tmpfs /tmp:rw,size=512m \
  -v <per-run-outdir>:/sandbox/output:rw \
  [ -v <per-run-indir>:/sandbox/input:ro ] \
  -i <image> <runtime-command>
```

- **Stateless.** `--rm` — nothing persists between runs; the image is the only
  state. The script is fed on **stdin**.
- **Mounts.** Two per-run host temp directories are bind-mounted in: input at
  `/sandbox/input/` (read-only; populated from the call's base64 `input_files`
  / UTF-8 `text_files`) and output at `/sandbox/output/` (read-write). After
  the run, the server *moves* everything from the output dir into the staging
  area (see [Output handling](#output-handling)) and deletes the temp dirs.
- **Limits.** 2 GB memory, 2 CPUs, a 512 MB `/tmp` tmpfs, and a wall-clock
  timeout (default 60 s, max 300 s).
- **Network.** `--network=host` — the container shares the host network
  namespace. Scripts can reach the network (and whatever the host can reach);
  factor that into where you run this.
- **SELinux labelling is disabled on the container** (`label=disable`) so the
  bind mounts work without relabelling throwaway dirs; `no-new-privileges` is
  set.

## Deployment

The sandbox runs containers **rootless, as a dedicated `sandbox` user**. The
image *and* the running service must live in that user's podman store — this is
the single most important thing to get right (see [Troubleshooting](#troubleshooting)).
The server code itself can be installed however your platform prefers.

### 1. Create the service user

```sh
useradd -r -m -d /var/lib/mcp-sandbox -s /bin/bash sandbox
echo "sandbox:100000:65536" >> /etc/subuid
echo "sandbox:100000:65536" >> /etc/subgid
# rootless podman needs a runtime dir (/run/user/<uid>) present at boot:
loginctl enable-linger sandbox
```

### 2. Build the image — *as the `sandbox` user*

Build into the `sandbox` user's rootless store. **Not** your login user's,
**not** root's — the server only ever reads `sandbox`'s store:

```sh
sudo -u sandbox -H podman build -t mcp-sandbox:latest -f Containerfile .
```

Already built the image elsewhere? Don't rebuild — transfer it across the
store boundary:

```sh
podman save mcp-sandbox:latest | sudo -u sandbox -H podman load
```

### 3. Install the server

The server is a small FastMCP app; install it whichever way suits your
platform. Point the service's `ExecStart` at whatever you pick.

- **virtualenv** (portable, any distro):

  ```sh
  python3 -m venv /opt/mcp-sandbox/venv
  /opt/mcp-sandbox/venv/bin/pip install .
  # ExecStart=/opt/mcp-sandbox/venv/bin/mcp-sandbox
  ```

- **pipx** (isolated, user- or system-wide):

  ```sh
  pipx install .
  # ExecStart=<pipx venv>/bin/mcp-sandbox
  ```

- **system Python** (what the maintainer's Fedora host uses — the deps are
  all distro RPMs, so no venv is needed):

  ```sh
  pip install --prefix=/usr .     # or a distro RPM once packaged
  # ExecStart=/usr/bin/python3 -m mcp_sandbox.server
  ```

Either entry point works: the console script `mcp-sandbox`, or
`python3 -m mcp_sandbox.server`.

### 4. systemd service

A ready unit ships as [`mcp-sandbox.service`](mcp-sandbox.service) (runs as
`User=sandbox`, reads `/etc/sysconfig/mcp-sandbox`, `python3 -m
mcp_sandbox.server`). Install it and its environment file, adjusting
`ExecStart` to your install choice from step 3:

```sh
install -m0644 mcp-sandbox.service   /etc/systemd/system/
install -m0644 mcp-sandbox.sysconfig /etc/sysconfig/mcp-sandbox   # then edit it
systemctl daemon-reload
systemctl enable --now mcp-sandbox.service
```

Restart the service only when you change the **server code** or the `RUNTIMES`
map — not when you rebuild the image (each run re-resolves the image at launch).

### 5. Output staging: mount, HTTP serving, GC

Outputs are served **by reference** (capability URLs), which needs three pieces
of host setup. Example files live in [`deploy/`](deploy/).

**a. The staging filesystem (a size-capped tmpfs).** Keep
`SANDBOX_PUBLIC_DIR` on its own RAM-backed, size-capped tmpfs so a runaway job
cannot fill the root filesystem. See
[`deploy/outputs.fstab.example`](deploy/outputs.fstab.example):

```
tmpfs /var/cache/mcp-sandbox/outputs tmpfs rw,nosuid,nodev,size=4G,mode=0755,uid=sandbox,gid=sandbox,context="system_u:object_r:httpd_sys_content_t:s0" 0 0
```

```sh
mkdir -p /var/cache/mcp-sandbox/outputs
mount /var/cache/mcp-sandbox/outputs
```

On SELinux, the `context=` mount option (above) labels it for nginx. Without
that option, apply the label explicitly:

```sh
semanage fcontext -a -t httpd_sys_content_t "/var/cache/mcp-sandbox/outputs(/.*)?"
restorecon -RFv /var/cache/mcp-sandbox/outputs
```

**b. The HTTP server.** nginx serves the staging dir read-only — no listing,
no auth, no access log (the token *is* the authorization). See
[`deploy/nginx-sandbox-out.conf`](deploy/nginx-sandbox-out.conf):

```nginx
location /sandbox-out/ {
    alias /var/cache/mcp-sandbox/outputs/;
    auth_basic off;      # the capability token is the authorization
    autoindex off;       # non-enumerable: no directory listing
    access_log off;      # keep tokens out of the logs
    add_header X-Robots-Tag "noindex" always;
}
```

The location prefix must match `SANDBOX_PUBLIC_BASE_URL` — here, that URL ends
in `/sandbox-out`, and the server appends `/<token>/<name>`.

**c. The garbage collector.** A systemd timer deletes token directories past
their TTL. See [`deploy/mcp-sandbox-gc.service`](deploy/mcp-sandbox-gc.service)
and [`deploy/mcp-sandbox-gc.timer`](deploy/mcp-sandbox-gc.timer):

```sh
install -m0644 deploy/mcp-sandbox-gc.{service,timer} /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now mcp-sandbox-gc.timer
```

Keep the GC's `find -mmin +60` in sync with `SANDBOX_PUBLIC_TTL=3600`.

## Configuration

Set these in `/etc/sysconfig/mcp-sandbox` (see
[`mcp-sandbox.sysconfig`](mcp-sandbox.sysconfig)). All are optional; defaults
are the server's own. **Names must match exactly — a misspelled variable is
silently ignored.**

| Variable                   | Default                          | Meaning                                                      |
| -------------------------- | -------------------------------- | ----------------------------------------------------------- |
| `HOST`                     | `127.0.0.1`                      | Listen address                                              |
| `PORT`                     | `8815`                          | Listen port                                                 |
| `MCP_TRANSPORT`            | `streamable-http`               | `streamable-http` or `stdio`                                |
| `SANDBOX_IMAGE`            | `mcp-sandbox:latest`            | Image tag in the `sandbox` user's store                     |
| `DEFAULT_TIMEOUT`          | `60`                            | Per-run timeout (s) when the caller omits one               |
| `MAX_TIMEOUT`              | `300`                           | Hard ceiling (s); caller requests are clamped to it         |
| `SANDBOX_PUBLIC_DIR`       | `/var/cache/mcp-sandbox/outputs`| Staging dir the HTTP server exposes                         |
| `SANDBOX_PUBLIC_BASE_URL`  | *(empty)*                       | Public base URL for capability links — **required** for by-reference output; empty ⇒ `url` is `null` |
| `SANDBOX_PUBLIC_TTL`       | `3600`                          | Advertised capability-URL lifetime (s); sync with the GC    |
| `SANDBOX_INLINE_MAX_BYTES` | `4096`                          | Text outputs ≤ this many bytes are also inlined             |

## Output handling

Files written to `/sandbox/output/` are returned **by reference**, not inlined
as base64. Inlining a figure or PDF costs an agent roughly 920 tokens per KB of
output; returning a short-lived capability URL plus metadata instead costs a
near-constant ~90–100 tokens regardless of file size (≈301× less for a typical
figure). The rationale, measurements, and security analysis are written up in
the paper this repository supplements — see [Citation](#citation).

After a run, the server moves each output under a fresh unguessable token and
returns a compact metadata record in place of the bytes:

```json
{
  "name": "figure.png",
  "bytes": 29901,
  "sha256": "…",
  "mime": "image/png",
  "url": "https://host.example/sandbox-out/<token>/figure.png",
  "expires_in": 3600
}
```

- **Capability URL.** Each file is staged at `<base>/<token>/<name>`, where
  `<token>` is ~256 bits from a CSPRNG (`secrets.token_urlsafe(32)`).
  Possessing the URL is the authorization to fetch it — there is no separate
  credential. If `SANDBOX_PUBLIC_BASE_URL` is unset, `url` comes back `null`.
- **Small text is still inlined.** Text outputs at or below
  `SANDBOX_INLINE_MAX_BYTES` also carry their content in a `text` field; a
  round-trip to read three lines isn't worth it.
- **Bounded lifetime.** Staged files live for the TTL, after which the GC timer
  deletes them and the URL 404s — this bounds the exposure window of a leaked
  URL.
- **Integrity.** The `sha256` lets a consumer verify the bytes, or confirm a
  file's identity without fetching it.

## Adding dependencies

The image is the single source of truth for what a runtime can do. Because
every run is a fresh `--rm` container, a runtime `pip install` inside a sandbox
does **not** persist — it re-downloads and rebuilds on every invocation, and on
current Fedora it hits PEP 668 (`externally-managed-environment`) anyway. So:

- **Missing package?** Add the `python3-*` (or `R-*`, etc.) RPM to the
  `Containerfile` and rebuild the image — don't pip-install at runtime. Prefer
  distro RPMs; they keep the image reproducible and versioned in git.
- **No RPM for it?** Add a build-time `RUN pip install …` layer to the
  `Containerfile`, baked into the image — never a runtime install in the sandbox.

Rebuild after any change (**as the `sandbox` user**):

```sh
sudo -u sandbox -H podman build -t mcp-sandbox:latest -f Containerfile .
```

### A sensible default, not everything

The base image aims to be a broadly useful default, not an attempt to bundle
every scientific tool ever written. Rather than grow it without bound, extend
it where the need actually is:

- **Broadly useful and packaged in Fedora?** Add the RPM to the `Containerfile`
  (above) and send a PR — everyone benefits and it stays reproducible in git.
- **Niche, heavy, site-specific, or not in Fedora** (e.g. Lean 4, cvc5,
  SageMath, Qiskit, a proprietary tool)? Don't fork the base — layer a
  **derived image** on top of it and point `SANDBOX_IMAGE` at yours:

  ```dockerfile
  # Containerfile.site
  FROM mcp-sandbox:latest
  RUN dnf install -y cvc5 && dnf clean all
  # toolchains without an RPM are fine too, as long as they are baked in at
  # build time (never installed at runtime inside a sandbox):
  # RUN curl -fsSL https://example.org/installer.sh | bash
  ```

  ```sh
  sudo -u sandbox -H podman build -t mcp-sandbox-site:latest -f Containerfile.site .
  # then set SANDBOX_IMAGE=mcp-sandbox-site:latest in /etc/sysconfig/mcp-sandbox
  ```

  A derived image keeps the shared base lean and your additions yours, and it
  survives a base rebuild.

GPU offload (OpenCL/Vulkan/CUDA) is deliberately **not** enabled: it would mean
exposing host devices into a sandbox whose whole purpose is isolation. The
image is CPU-only (VTK renders offscreen via software `mesa-libEGL`/llvmpipe).
A gated, opt-in GPU pass-through profile may come later.

## Troubleshooting

**Rebuilt the image but the server still runs the old one?**
You almost certainly built into the wrong podman store. Containers run rootless
as `sandbox`, which reads *its own* store under
`/var/lib/mcp-sandbox/.local/share/containers`. An image built as your login
user or as root lands in a different store the server never reads — so the build
"succeeds" and changes nothing. Confirm what the service sees, then build/load
into that store:

```sh
sudo -u sandbox -H podman images mcp-sandbox
sudo -u sandbox -H podman build -t mcp-sandbox:latest -f Containerfile .
# or: podman save mcp-sandbox:latest | sudo -u sandbox -H podman load
```

No MCP restart is needed afterwards — each run resolves `mcp-sandbox:latest`
from the `sandbox` store at launch.

**Outputs come back with `"url": null`?**
`SANDBOX_PUBLIC_BASE_URL` is unset (or misspelled in the sysconfig). The server
only emits a fetch URL when that base is set; fix it and restart the service.

**`run_script` fails with `ENOSPC` though the disk is nearly empty?**
`df /` is a red herring. The staging dir is a *separate, small tmpfs*; a burst
of large outputs can fill its cap within the TTL window faster than the GC may
reap (sub-TTL entries are protected because their URLs may still be in use).
Check and grow it **live**, with no data loss and no service restart:

```sh
findmnt -o SIZE,USED,AVAIL,TARGET /var/cache/mcp-sandbox/outputs
# raise size= in /etc/fstab, then:
mount -o remount,size=8G /var/cache/mcp-sandbox/outputs
```

Never `systemctl restart` the generated `.mount` unit — that unmounts and
clears the tmpfs while the service holds files open. Live `remount,size=` grows
it in place.

## Citation

This repository is the reference implementation accompanying:

> Peter Lemenkov. *Return by Reference: Bounding Tool-Output Context Cost in
> LLM Agents with Capability URLs* (v1.0.0). Zenodo, November 2026.
> DOI: [10.5281/zenodo.24477585](https://doi.org/10.5281/zenodo.24477585)

```bibtex
@misc{lemenkov_2026_24477585,
  author       = {Lemenkov, Peter},
  title        = {Return by Reference: Bounding Tool-Output Context
                   Cost in LLM Agents with Capability URLs
                  },
  month        = nov,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.24477585},
  url          = {https://doi.org/10.5281/zenodo.24477585},
}
```

## License

Apache-2.0. REUSE-compliant — see [`LICENSES/`](LICENSES/).
