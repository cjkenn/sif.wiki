The following steps are confirmed to work on Ubuntu 20.04. Rust works on windows/mac as well, so there's a good chance after rust is installed correctly that these steps will just work, but they have not been tested.

## Getting the code

1. rust and the rust toolchain must be installed. The official installation instructions are [here](https://www.rust-lang.org/tools/install), but on a Unix-like system the fastest way to install is to run the following:
```sh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

2. Clone the sif repo:
```sh
git clone https://github.com/cjkenn/sif.git
```
## Building and Running

From the `sif` root directory, build the project using cargo:
```sh
cargo build
```
This will also build any dependencies needed within each workspace in the project.

Cargo places the build artifacts in the `target/debug/` directory. To run sif from there, do:
```sh
./target/debug/sif <input-file>
```

You can also build and run sif in one step using cargo:
```sh
cargo run <input-file>
```

### Debug/Release Builds
Cargo provides the option to build with different profiles (see cargo docs [here](https://doc.rust-lang.org/cargo/commands/cargo-build.html#profiles)). For a release build, with optimizations on, simply run
```sh
cargo build --release
```
This will place the `sif` executable in `/target/release/` instead of `target/debug/`.

## Usage
Running sif with the `--help` flag will display the following:
```sh
sif 0.1
cjkenn
sif interpreter and vm

USAGE:
    sif [FLAGS] [OPTIONS] <filename>

ARGS:
    <filename>    sif file to parse and run

FLAGS:
    -a, --analysis      Performs analysis on the CFG and IR before starting the vm
        --bco           Runs the bytecode optimizer before executing in vm
        --emit-ast      Prints the syntax tree to stdout
        --emit-ir       Prints sif bytecode to stdout
    -h, --help          Prints help information
        --timings       Display basic durations for phases of sif
    -t, --trace-exec    Traces VM execution by printing running instructions to stdout
    -V, --version       Prints version information

OPTIONS:
    -H, --heap-size <heap-size>    Sets initial heap size [default: 100]
    -R, --reg-count <reg-count>    Sets the default virtual register count [default: 1024]
```
Additional explanation is provide on the flags wiki page.
