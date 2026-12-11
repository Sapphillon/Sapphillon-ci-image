FROM rust:1.100.1-bookworm

ARG CARGO_BINSTALL_VERSION=1.29.0

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        build-essential \
        ca-certificates \
        curl \
        git \
        musl-tools \
        pkg-config \
    && rm -rf /var/lib/apt/lists/*

# upstream のインストールスクリプトを実行せず、バージョンと SHA-256 を固定したバイナリを使う。
RUN set -eu; \
    case "$(uname -m)" in \
        x86_64) binstall_arch=x86_64; binstall_sha256=c8e8f2b51819b8b58603d38419898a610b9e571182a3344afe5e728004c62609 ;; \
        aarch64|arm64) binstall_arch=aarch64; binstall_sha256=0c68315ba8b896fdcade22d1b570466a5c0f042bf16f7ca7f45a1cec6b47157f ;; \
        *) echo "unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac; \
    curl -L --proto '=https' --tlsv1.2 -sSf \
        "https://github.com/cargo-bins/cargo-binstall/releases/download/v${CARGO_BINSTALL_VERSION}/cargo-binstall-${binstall_arch}-unknown-linux-musl.tgz" \
        -o /tmp/cargo-binstall.tgz; \
    echo "${binstall_sha256}  /tmp/cargo-binstall.tgz" | sha256sum -c -; \
    tar -xzf /tmp/cargo-binstall.tgz -C /usr/local/bin cargo-binstall; \
    rm /tmp/cargo-binstall.tgz; \
    rustup component add rustfmt clippy llvm-tools-preview; \
    rustup target add x86_64-unknown-linux-musl; \
    cargo binstall --no-confirm cargo-make cargo-llvm-cov cargo-deny@0.21.0; \
    rm -rf "${CARGO_HOME}/registry"; \
    cargo make --version; \
    cargo deny --version; \
    cargo llvm-cov --version
