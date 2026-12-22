# outl-desktop

Tauri 2 desktop client for `outl` (macOS, Linux, Windows), built with a Solid + Tailwind CSS frontend (`src/`), `@outl/shared` (`../outl-frontend-shared`), and a thin Rust backend (`src-tauri/`) that delegates workspace logic to `outl-actions` and `outl-tauri-shared`.

See [`CLAUDE.md`](./CLAUDE.md) for crate invariants and [`docs/development.md`](../../docs/development.md) for the repository-wide workflow.

---

## 1. Prerequisites

### Shared toolchains

- **Rust `1.99+`** — [`rust-toolchain.toml`](../../rust-toolchain.toml) pins the exact toolchain (`1.99.1`) along with `rustfmt` and `clippy`, so `rustup` installs it automatically on first `cargo` invocation.
- **Bun** — workspace package manager and test/build runner (`bun.sh`).
- **Tauri CLI** — either use the workspace-pinned `@tauri-apps/cli` via `bun run tauri ...` (installed by `bun install`) or install `cargo-tauri` globally to use `cargo tauri ...`.

### OS-specific dependencies

- **Linux (Debian / Ubuntu)**:

  ```bash
  sudo apt-get update
  sudo apt-get install -y \
    libwebkit2gtk-4.1-dev \
    libgtk-3-dev \
    libayatana-appindicator3-dev \
    librsvg2-dev \
    libsoup-3.0-dev \
    patchelf
  ```

- **Linux (Nix)**: [`flake.nix`](../../flake.nix) provides `devShells.default` with the pinned Rust toolchain, `cargo-tauri`, `bun`, `nodejs`, `just`, and all required GTK/WebKit system libraries. Run from the repository root:

  ```bash
  nix develop
  ```

- **macOS**: Xcode Command Line Tools (`xcode-select --install`).
- **Windows**: Visual Studio Build Tools (`x86_64-pc-windows-msvc`) and the Microsoft Edge WebView2 Evergreen runtime.

---

## 2. Initial Setup

1. **Install frontend dependencies** from the **repository root** (so Bun workspaces resolve `@outl/shared` and the dependency catalog in the root [`package.json`](../../package.json)):

   ```bash
   bun install
   ```

2. **(Optional) Create a disposable test workspace** at `./playground` (gitignored) for manual smoke testing:

   ```bash
   cargo run -p outl-cli -- init ./playground
   ```

---

## 3. Running Locally

Start the Tauri dev window with frontend hot reload:

```bash
cd crates/outl-desktop
bun run desktop          # runs `tauri dev` (equivalent to `bun run tauri dev` or `cargo tauri dev`)
```

- **Dev server port:** Vite runs on `http://localhost:1421` (`strictPort: true` in [`vite.config.ts`](./vite.config.ts)) so it can run alongside `outl-mobile` (port `1420`).
- **Frontend-only preview:** `bun run dev` (or `bun --filter outl-desktop dev` from the repo root) starts Vite without the Tauri shell.
- **Terminal logs:** Running from a terminal prints backend logs to `stderr`. The log filter defaults to `info,outl_sync_iroh=debug,iroh=info` and honors `RUST_LOG`:

  ```bash
  RUST_LOG=debug bun run desktop
  ```

- **Sentry off by default:** The `sentry` Cargo feature in [`src-tauri/Cargo.toml`](./src-tauri/Cargo.toml) is disabled by default, so local builds do not link or initialize the crash reporter.

---

## 4. Testing & Verification

Note that CI excludes `outl-desktop` from `--workspace` runs without GTK, so run desktop checks with `-p outl-desktop` / `--filter outl-desktop`.

### Rust backend (lints & unit/integration tests)

From the repository root (or inside `crates/outl-desktop`):

```bash
cargo fmt --all -- --check
cargo clippy -p outl-desktop --all-targets -- -D warnings
cargo test -p outl-desktop
```

> **Tip (Linux):** Prefixing `RUSTFLAGS="-C debuginfo=0"` speeds up linking and reduces `target/` size when compiling `cargo test -p outl-desktop` (matching [`.github/workflows/desktop.yml`](../../.github/workflows/desktop.yml)).

### Frontend tests & type-checking

```bash
# From the repository root:
bun --filter outl-desktop test        # Vitest + happy-dom
bun --filter outl-desktop typecheck   # tsc --noEmit

# Or inside crates/outl-desktop:
bun run test
bun run test:watch
bun run typecheck
```

If you modify shared TypeScript code in `@outl/shared` (`crates/outl-frontend-shared`), also verify its suite and the mobile client:

```bash
bun --filter @outl/shared test
bun --filter outl-mobile test
```

### Local build verification

```bash
cd crates/outl-desktop

# Fast dev-profile binary compile check without packaging (matches CI):
bun run tauri build --debug --no-bundle

# Full release bundle for your host OS (.dmg / .AppImage + .deb + .rpm / .exe):
bun run tauri build
```

---

## 5. Local P2P Sync & Device Identity

- [`.cargo/config.toml`](../../.cargo/config.toml) sets `OUTL_DEVICE_DIR = ".dev-device-store"` (gitignored, at the repository root) for every process launched by Cargo. This keeps tests and dev runs isolated from your real `~/.config/outl` and `~/.outl`, and keeps your dev iroh node ID stable across `cargo clean`.
- Because test runs open temporary workspaces that leave actor bindings behind in `.dev-device-store/actors/`, prune orphaned records periodically without touching `iroh/identity.key`:

  ```bash
  ./scripts/gc-dev-device-store.sh --dry-run
  ./scripts/gc-dev-device-store.sh
  ```

- To test sync against real paired peers using your machine's real device store (note: this contends for the endpoint lease with any already-running installed `outl` app):

  ```bash
  OUTL_DEVICE_DIR= cargo run --release -p outl-desktop
  ```

---

## 6. Platform Testing Notes

- **macOS deep links (`outl://`) and "Open With → outl":** LaunchServices only registers custom URL schemes and `CFBundleDocumentTypes` from a built `.app` bundle. `bun run desktop` / `cargo tauri dev` will not receive `outl://` links or Finder file-open events on macOS; run `bun run tauri build`, copy the `.app` into `/Applications`, and launch it once before testing. On Linux and Windows, deep links register at runtime in dev mode as well.
- **More references:**
  - Desktop UX & behavior: [`docs/desktop-ux.md`](../../docs/desktop-ux.md)
  - Deep links contract & wiring: [`docs/deep-links.md`](../../docs/deep-links.md)
  - Nix packages & Home Manager module: [`docs/nix.md`](../../docs/nix.md)
