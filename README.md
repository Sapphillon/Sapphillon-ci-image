# Sapphillon CI Images

Docker images for CI/CD, built automatically and published to GitHub Container Registry (ghcr.io).

## Repository layout

Each image lives in its own directory under `images/`. The directory name becomes the image name.

```text
images/
├── arcana-ci/
│   └── Dockerfile
├── rust-protobuf/
│   └── Dockerfile
└── sapphillon-next-ci/
    └── Dockerfile
```

For example, `images/rust-protobuf/Dockerfile` is published as:

```text
ghcr.io/sapphillon/rust-protobuf
```

## Available images

### arcana-ci

x86_64-only Rust 1.100.1 image for Arcana CI with `rustfmt`, `clippy`, `llvm-tools-preview`, the `x86_64-unknown-linux-musl` target, `cargo-make`, `cargo-llvm-cov`, `cargo-deny` 0.21.0, and the system build tools used by the Arcana workflows pre-installed.

```bash
docker pull ghcr.io/sapphillon/arcana-ci:latest
```

### sapphillon-next-ci

x86_64-only Rust 1.100.1 image for Sapphillon-Next CI with `rustfmt`, `clippy`, `llvm-tools-preview`, the `x86_64-unknown-linux-musl` target, `cargo-make`, `cargo-llvm-cov`, `cargo-deny` 0.21.0, and the system build tools used by the Sapphillon-Next workflows pre-installed.

```bash
docker pull ghcr.io/sapphillon/sapphillon-next-ci:latest
```

### rust-protobuf

Rust image with `clippy`, `rustfmt`, and `protobuf-compiler` pre-installed.

```bash
docker pull ghcr.io/sapphillon/rust-protobuf:latest
```

Use in GitHub Actions:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: read
    container:
      image: ghcr.io/sapphillon/rust-protobuf:latest
      credentials:
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
    steps:
      - uses: actions/checkout@v4
      - name: Build your Rust project
        run: cargo build --release
```

For a private package, `GITHUB_TOKEN` can pull the image from another repository only after that repository is granted read access in the package settings; otherwise use a PAT with `read:packages` or make the package public.

## Adding an image

1. Create a directory under `images/`:

   ```bash
   mkdir images/my-image
   ```

2. Add a `Dockerfile` in that directory:

   ```text
   images/my-image/Dockerfile
   ```

3. Open a pull request. The workflow builds the image for validation. After merging into `main`, it is pushed to:

   ```text
   ghcr.io/sapphillon/my-image
   ```

Image directory names must use lowercase letters, numbers, dots, underscores, and hyphens. Each image build uses its own directory as the Docker build context.

## Tags

Images pushed from `main` are tagged with:

- `latest`
- `main`
- `sha-<commit>`

Pull requests build images without pushing them to ghcr.io.

## Building locally

Build an image by passing its directory as the Docker build context:

```bash
docker build -t rust-protobuf images/rust-protobuf
```

Verify the `rust-protobuf` image:

```bash
docker run --rm rust-protobuf protoc --version
```
