# Build GPU-enabled Codex on Linux without sudo

This guide builds the `linux-sandbox-gpu` branch on an x86-64 Linux GPU host with glibc. It uses a user-local OpenSSL installation, the host's Bubblewrap, and the repository's package builder. The resulting package includes the Codex CLI, the code-mode host, and the executor.

Run the build from your regular GPU host shell with network access for dependency downloads. You will need Git, Rustup, Python 3.11 or newer, a C compiler, Make, Perl, and an existing `bwrap` on your `PATH`. If Rustup is missing, install it under your account using [the Rust installation instructions](https://rustup.rs/). Use tmux for the long Cargo build.

## 1. Check the host and clone the fork

On an NVIDIA host, confirm that you can see the GPU and that Bubblewrap can create the namespaces used by Codex. Bubblewrap 0.11.1 worked on the cluster.

```bash
nvidia-smi
bwrap --version
bwrap --unshare-user --unshare-pid --unshare-ipc --unshare-net \
  --ro-bind / / --dev /dev --proc /proc -- /usr/bin/true
```

The last command should exit successfully. If the shell cannot see the GPU or Bubblewrap reports a namespace permission error, run the checks from your regular login shell on the GPU node. If the same checks fail there, ask the cluster administrator to check GPU device access or unprivileged user namespaces.

```bash
git clone --branch linux-sandbox-gpu \
  https://github.com/JanIsHacking/codex.git codex-gpu
cd codex-gpu

cd codex-rs
cargo --version
cd ..
```

Rustup picks up the toolchain pinned in [codex-rs/rust-toolchain.toml](../codex-rs/rust-toolchain.toml) when Cargo runs from that directory.

## 2. Build OpenSSL in the checkout

The original build stopped at `openssl-sys` because the cluster had the OpenSSL runtime but lacked its development headers. These commands build OpenSSL 3.6.3, the version used for the successful cluster build. Run them from the repository root.

```bash
mkdir -p codex-rs/target
openssl_work="$PWD/codex-rs/target/codex-gpu-openssl"
export OPENSSL_DIR="$openssl_work/install"

git clone --depth 1 --branch openssl-3.6.3 \
  https://github.com/openssl/openssl.git "$openssl_work/source"
mkdir -p "$openssl_work/build"

(
  set -e
  cd "$openssl_work/build"
  perl "$openssl_work/source/Configure" linux-x86_64 \
    --prefix="$OPENSSL_DIR" --openssldir=/etc/ssl --libdir=lib \
    no-shared no-module no-legacy no-tests no-apps
  make -j4 build_libs
  make install_dev
)

test -f "$OPENSSL_DIR/include/openssl/ssl.h" &&
  test -f "$OPENSSL_DIR/lib/libssl.a" &&
  test -f "$OPENSSL_DIR/lib/libcrypto.a"
```

If you already have the OpenSSL installation from the original build, set `OPENSSL_DIR` to its absolute path and skip the clone and build. The original installation was under `codex-rs/target/gpu-poc-openssl/install`. The headers and libraries under `target/` are local build outputs, so a fresh clone needs its own installation.

## 3. Build the Codex package

The package builder downloads the pinned V8 archive and bindings from Codex's GitHub releases and verifies their checksums before invoking Cargo. This avoids compiling V8 from source, which failed in the managed shell when it tried to reach Chromium's Git host. Cargo still needs network access to fetch its locked Rust dependencies.

Use the same shell in which you set `OPENSSL_DIR`. The explicit Bubblewrap path and build flag let the package use the host executable without the `libcap-dev` headers. The build log and package stay under the ignored `codex-rs/target/` directory.

```bash
tmux new-session -d -s codex_gpu_linux_release -c "$PWD" \
  -e "PATH=$PATH" -e "OPENSSL_DIR=$OPENSSL_DIR" \
  -e OPENSSL_STATIC=1 -e CODEX_SKIP_BWRAP_BUILD=1 \
  -e CARGO_NET_GIT_FETCH_WITH_CLI=true \
  'CODEX_REPO_ROOT="$PWD" python3 scripts/build_codex_package.py \
    --target x86_64-unknown-linux-gnu \
    --cargo-profile release \
    --bwrap-bin "$(command -v bwrap)" \
    --package-dir "$PWD/codex-rs/target/codex-gpu-linux-package" \
    > codex-rs/target/codex-gpu-linux-release.log 2>&1'
```

Check the log and confirm that both executables exist once the build finishes. Keep the whole package directory together. Building or copying only the CLI caused shell commands to fail when the code-mode host was missing.

```bash
tmux has-session -t codex_gpu_linux_release
tail -n 40 codex-rs/target/codex-gpu-linux-release.log

codex_package="$PWD/codex-rs/target/codex-gpu-linux-package"
test -x "$codex_package/bin/codex"
test -x "$codex_package/bin/codex-code-mode-host"
"$codex_package/bin/codex" --version
```

This branch should report `codex-cli 0.173.0`. Use the absolute package path when launching so the shell cannot pick up a separate stock installation.

## 4. Verify CUDA and launch Codex

Use the absolute path to a Python interpreter that already has CUDA-enabled PyTorch. The tensor operation should print `10`. A successful `nvidia-smi` confirms device visibility, while the tensor operation also confirms CUDA initialization.

```bash
codex_gpu="$codex_package/bin/codex"
torch_python=/absolute/path/to/venv/bin/python

"$torch_python" -c 'import torch; print(torch.arange(5, device="cuda").sum().item())'
"$codex_gpu" sandbox -P :workspace -- "$torch_python" -c \
  'import torch; print(torch.arange(5, device="cuda").sum().item())'
```

If the host calculation works and the sandboxed one returns CUDA error 304, check that you built this branch and are launching its binary. The original device-mount-only build could list the GPU but blocked a Unix socket CUDA needs during initialization. The fix relies on Bubblewrap's private network namespace and kernel Landlock support for blocking pathname socket creation.

If you need to sign in on the cluster, use the device login flow.

```bash
"$codex_gpu" login --device-auth
```

Start Codex from the project you want to make writable. The launch uses the patched build's own server and disables networking for workspace commands.

```bash
cd /path/to/project
"$codex_gpu" --no-daemon --sandbox workspace-write \
  -c 'sandbox_workspace_write.network_access=false'
```
