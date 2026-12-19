# Build for Anthropic's OSS Scanner (https://github.com/anthropics/oss-scanner, projects/zksync-os-server), which
# builds main with this file and then scans the image with no network. Mirrors CI (.github/workflows/ci.yml): the Rust
# toolchain from rust-toolchain.toml and Foundry at the default version of .github/actions/runner-setup, both read at
# build time, so a CI bump needs no edit here.
FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git jq build-essential clang libclang-dev cmake pkg-config libssl-dev \
    && rm -rf /var/lib/apt/lists/*

ENV RUSTUP_HOME=/usr/local/rustup \
    CARGO_HOME=/usr/local/cargo \
    PATH=/usr/local/cargo/bin:$PATH
COPY rust-toolchain.toml .github/actions/runner-setup/action.yaml /pins/
RUN toolchain="$(sed -n 's/^channel *= *"\(.*\)"/\1/p' /pins/rust-toolchain.toml)" \
    && curl -fsSL https://sh.rustup.rs | sh -s -- -y --no-modify-path --profile minimal --default-toolchain "$toolchain" \
         --component rustfmt,clippy \
    && case "$(uname -m)" in aarch64) nextest=linux-arm ;; *) nextest=linux ;; esac \
    && curl -fsSL "https://get.nexte.st/latest/${nextest}" | tar -xz -C "$CARGO_HOME/bin" \
    && cargo nextest --version

# The integration tests spawn anvil as their L1 and build integration-tests/test-contracts with forge.
RUN v="$(sed -n "/^  foundry_version:/,/default:/s/.*default: '\(.*\)'/\1/p" /pins/action.yaml)" \
    && curl -fsSL "https://github.com/foundry-rs/foundry/releases/download/${v}/foundry_${v}_linux_$(dpkg --print-architecture).tar.gz" \
       | tar -xz -C /usr/local/bin forge cast anvil \
    && anvil --version

COPY . /src
WORKDIR /src

# Every package in Cargo.lock, git dependencies (zksync-os, zksync-airbender, reth) and the crates behind optional
# features such as `gcp` included, so the scan can build any of them offline.
RUN cargo fetch --locked

# Line tables keep file:line in backtraces at a fraction of the size and link time of full debug info. Set for the
# whole image, so builds in the scan reuse these artifacts.
ENV CARGO_PROFILE_DEV_DEBUG=line-tables-only

# Every test binary in the debug profile, as CLAUDE.md runs the tests. While the network is up, lib/multivm's build
# script downloads the ZKsync OS app binaries of the older proving versions into lib/multivm/apps/, and
# integration-tests' build script decompresses local-chains/*/l1-state.json.gz and runs `forge build`, which
# downloads solc.
RUN cargo nextest run --workspace --locked --no-run

# Nothing below this line, or in the scan, may download a crate, an app binary or a compiler.
ENV CARGO_NET_OFFLINE=true \
    FOUNDRY_OFFLINE=true

# Offline from here, and this must succeed. The first build changed local-chains/, which integration-tests' build
# script watches, so this pass reruns that script once; later builds start from a settled state.
RUN cargo nextest run --workspace --no-run

# Smoke-test as CLAUDE.md runs the tests: the unit tests, and a few integration tests that each start anvil and a
# node. Test failures do not fail the build.
RUN timeout 900 cargo nextest run --workspace --exclude zksync_os_integration_tests \
      || echo "WARNING: unit tests reported failures or timed out"
RUN timeout 900 cargo nextest run -p zksync_os_integration_tests --profile no-pig \
      -E 'test(~basic_transfers) | test(~l1_deposit) | test(~erc20_deposit)' \
      || echo "WARNING: integration tests reported failures or timed out"

# Start the scan from a tree identical to HEAD, so a patch carries only its own changes.
RUN git checkout -- . && git status --short
