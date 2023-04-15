* https://github.com/flamegraph-rs/flamegraph
  * `cargo install flamegraph`
  * Add to `Cargo.toml`:
  ```
  [profile.release]
  debug = true
  ```
  * `sudo flamegraph -o graph.svg -- ./target/release/rust-parallel -i ~/test md5 -s`