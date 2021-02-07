# Workspace
sif is divided into multiple crates within a [cargo workspace](https://doc.rust-lang.org/book/ch14-03-cargo-workspaces.html).

* `sifc_analysis`: source code transformation, optimization and analysis passes.
* `sifc_bytecode`: contains a bytecode compiler, which translates the AST into a vector of instructions. Contains the type definitions of instructions and `SifValue`.
    * `optimize` is a small bytecode optimizer, generally focused on removing redundant or extraneous instructions.
* `sifc_driver`: the entry point of sif. Holds methods for running each pass of the compiler, as well as configuring and starting the vm.
* `sifc_err`: definitions and methods for error handling.
* `sifc_parse`: contains the lexer and parser for sif source code, as well as type definitions for the AST and tokens.
* `sifc_std`: functions for loading the std lib and source code for those functions.
* `sifc_tests`: integration tests. Tests that use multiple passes and crates should go here.
* `sifc_vm`: vm for executing sif bytecode.


