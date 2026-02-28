1. Update `Cargo.toml` version
1. `cargo build` to update `Cargo.lock` version
1. Commit changes to `Cargo.toml` and `Cargo.lock`
1. Create release in github - this triggers github action and attach build files to release
1. Regenerate manual wiki page
1. Regenerate benchmarks wiki page.
1. `cargo publish` to update [crates.io](https://crates.io/crates/rust-parallel)