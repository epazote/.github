# Epazote 🌿

Epazote is an open-source HTTP supervisor written in Rust. It checks your services on a schedule, validates their responses, and can run a recovery command when a check fails.

## Get started

Install with Cargo:

```sh
cargo install epazote
```

Use the [configuration examples](https://github.com/epazote/epazote#basic-example) to set up your first check, or download a prebuilt binary from [GitHub Releases](https://github.com/epazote/epazote/releases).

## Projects

- [Epazote](https://github.com/epazote/epazote) monitors HTTP services, runs recovery actions, and exports Prometheus metrics.
- [Homebrew tap](https://github.com/epazote/homebrew-tap) provides a Homebrew formula for Epazote.
- [Scheduler](https://github.com/epazote/scheduler) is a small Go package for running functions at regular intervals.

Visit [epazote.io](https://epazote.io) for project information. Report bugs or suggest improvements in the [Epazote issue tracker](https://github.com/epazote/epazote/issues).
