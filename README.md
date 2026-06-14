# Boppo Rust WASM Activity Template

A [cargo-generate](https://cargo-generate.github.io/cargo-generate/) template for building [Boppo](https://boppo.com) tablet activities in Rust, compiled to WebAssembly.

## Prerequisites

- [`boppo` CLI](https://github.com/boppofun/boppo_cli): `cargo install boppo_cli`
- [Rust](https://rustup.rs/)
- [`cargo-generate`](https://cargo-generate.github.io/cargo-generate/): `cargo install cargo-generate`
- [`wasm-opt`](https://github.com/WebAssembly/binaryen/releases) (optional, required if not using `--no-optimize`)

## Creating a new activity

```sh
cargo generate boppofun/rust_boppo_wasm_template
```

You will be prompted for a project name. This becomes both the Rust package name and the activity directory on the device (`/sd/activities/user/wasm/<project-name>/`).

## Project structure

```
src/main.rs       # Activity entry point — edit this
assets/           # Static files deployed alongside the wasm (e.g. audio files)
```

## Commands

```sh
boppo activity build     # Compile and optimize with wasm-opt (default)
boppo activity deploy    # Build, sync, and start on your Boppo over Wi-Fi
boppo activity start     # Start the already-deployed activity
```

Pair your device first with `boppo wifi discover` or `boppo wifi pair <serial>`.

## API reference

See the [`boppo_wasm` docs](https://docs.rs/boppo_wasm) for the full API.

See also the [Boppo developer docs](https://developer.boppo.com).
