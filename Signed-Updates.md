Agents only install updates signed with their server's ed25519 update key. Each server has its own key pair in `update-keys/`; the private half never leaves the host.

## Which key an agent trusts

- **Released builds** are the same for every server, so they carry no key. `scripts/install.sh` signs the release's agent with your key and publishes it together with `update-keys/update.pub`. The first time an agent checks for updates it fetches the public key from `GET /api/updates/pubkey`, over HTTPS verified against the CA it enrolled with, and pins it in its credential. A pinned key is never replaced: if the server later serves a different one, the agent keeps the first and rejects updates signed with the other.
- **Source builds** made with `RMM_UPDATE_PUBKEY` set (which `scripts/build-windows-agent.sh` does) have the key baked in. A baked-in key takes precedence over a pinned one.

Either way, replacing the key pair (`gen-update-key --force`) cuts existing agents off from updates: they must be reinstalled.

## Windows builds without Windows

`scripts/build-windows-agent.sh` cross-compiles the Windows agent on Linux, signs it, and publishes it:

```bash
scripts/build-windows-agent.sh            # version from crates/agent/Cargo.toml
scripts/build-windows-agent.sh 0.2.0      # or give one
scripts/build-windows-agent.sh --no-publish   # build and sign only
scripts/build-windows-agent.sh --unsigned     # no baked-in key, no signature: what releases ship
```

The first run builds `rmm-agent-windows-builder` from `docker/agent-windows.Dockerfile`: Rust's `x86_64-pc-windows-msvc` target with clang/lld via `cargo-xwin`, plus Microsoft's CRT and Windows SDK. Those are downloaded into the image, and building it accepts Microsoft's license for them. The image is about 3.6 GB. Each build mounts the source read-only, bakes in `update-keys/update.pub`, and keeps its cache in the `rmm-xwin-target` and `rmm-xwin-cargo` Docker volumes (a full release build takes about a minute). The signed exe lands in `target/windows-x86_64/rmm-agent.exe`. The signing key never enters the container; signing and publishing run on the host. A cross-compiled agent installs and runs like one built on Windows, as tested on Windows 11 via the MSI.

## By hand

```bash
# Once: create the signing key. Keep update-keys/update.key secret.
cargo run -p server -- gen-update-key            # prints RMM_UPDATE_PUBKEY=<hex>

# Build agents with the public key baked in (build fails if it is malformed).
RMM_UPDATE_PUBKEY=$(cat update-keys/update.pub) cargo build --release -p agent

# For each release: bump the agent's version in crates/agent/Cargo.toml, build, then
cargo run -p server -- sign-update target/release/agent \
  --platform linux-x86_64 --version 0.2.0        # writes target/release/agent.sig
cargo run -p server -- publish-update target/release/agent \
  --platform linux-x86_64 --version 0.2.0        # copies into ./updates/linux-x86_64/
```

`publish-update` also copies the public key (`--pubkey`, default `update-keys/update.pub`) to `./updates/update.pub`, which is what `/api/updates/pubkey` serves.

Platforms are named `<os>-<arch>` as Rust reports them: `windows-x86_64`, `linux-x86_64`, `macos-aarch64`.

The signature covers the platform, the version and the binary's SHA-256 together. A genuinely signed old build therefore can't be passed off as a newer version, and a build for one platform can't be served to another.

## How agents update

The running agent checks `GET /api/updates/<platform>/manifest` on start and then every `--update-interval-secs` (default 3600; 0 disables). When the manifest shows a newer version it downloads the binary and signature and verifies them in memory. Only after verification passes does it write anything. It then:

1. writes the new binary next to itself as `agent.new`,
2. renames itself to `agent.old` (Windows allows renaming a running exe, though not overwriting it),
3. renames `agent.new` into place,
4. relaunches.

The new process deletes `agent.old` when it starts. A failed signature check is logged and nothing changes. An agent with neither a baked-in nor a pinned key retries fetching the server's key at each check, and does not update until it has one.

In service mode, the service exits with service-specific code 1 after the swap and the SCM restarts it: see [Windows Agent Service](Windows-Agent-Service#updates-in-service-mode).

Viewer and TUI builds are published separately: see [Setting staff up](Support-TUI#setting-staff-up).
