# r-git

**Git, but in Rust.**

`r-git` is an attempt to build a version-control system inspired by Git, using Rust. The project is starting from the fundamentals: understanding how version control works and implementing its core ideas step by step.

> **Work in progress:** This project is in its early setup stage. It is not yet a usable replacement for Git, and commands and features may change as development progresses.

## Goals

- Learn how Git represents and manages versioned data.
- Explore implementing version-control concepts in Rust.
- Build the project incrementally, with tests and comparisons against Git where useful.

## Project status

The repository is being set up for development. Implementation and usage instructions will be added as the Rust project and its features take shape.

## Development

A Rust toolchain is required. Once the Cargo project has been initialized, the standard checks will be:

```bash
cargo fmt --all -- --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-targets --all-features
```

## License

This project is licensed under the [MIT License](LICENSE).
````
