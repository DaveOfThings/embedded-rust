# Blink program for ESP32-C3-Devkit-RUST-1

Based on [Embedded Rust (no_std) on Espressif](https://docs.espressif.com/projects/rust/no_std-training/03_2_blinky.html)

See also the [esp-rs.no_std-training](https://github.com/esp-rs/no_std-training) repository.

# Tool Setup

Installing toolchains, target, esp-generate, espflash
```bash
rustup update # because why be behind?
rustup toolchain install nightly --component rust-src
rustup target add riscv32imc-unknown-none-elf # For ESP32-C2 and ESP32-C3
cargo install esp-generate --locked
cargo install espflash --locked
cargo install esp-config --features=tui --locked

```

To build the code, program the board and run the code:
```bash
cargo run --release
```


