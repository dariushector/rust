# rust

A learning log and workspace for my Rust exercises, Cargo experiments, and small systems programming projects.

## Projects

| Directory | Description | Run |
| --- | --- | --- |
| [`hello_world/`](./hello_world) | First standalone Rust program compiled directly with `rustc`. | `rustc hello_world/main.rs -o /tmp/hello_world && /tmp/hello_world` |
| [`hello_cargo/`](./hello_cargo) | First package initialized and built with Cargo. | `cargo run --manifest-path hello_cargo/Cargo.toml` |

## Prerequisites

Install the Rust toolchain (`rustc` + `cargo`) via [rustup](https://rustup.rs/):

```bash
rustc --version
cargo --version
```
