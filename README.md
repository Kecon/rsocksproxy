# rsocksproxy

rsocksproxy is a SOCKS proxy server written in Rust, supporting SOCKS 4, 4a and 5. It is also the first reference project built and maintained with [Kendanware Anvil](https://github.com/Kendanware/anvil).

## Status

Early development. The protocol support listed below is the goal, not yet the current state.

## Protocol support

| Protocol | Status |
|----------|--------|
| SOCKS 4  | Planned |
| SOCKS 4a | Planned |
| SOCKS 5  | Planned |

## Building

Requires a recent stable Rust toolchain.

```sh
cargo build --release
```

The binary ends up in `target/release/rsocksproxy`.

## Testing

```sh
cargo fmt --check
cargo clippy -- -D warnings
cargo test
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
