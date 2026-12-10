# STEPS

[![Rust tests badge](https://github.com/zachmatson/STEPS/actions/workflows/rust-tests.yml/badge.svg)](https://github.com/zachmatson/STEPS/actions/workflows/rust-tests.yml?query=branch%3Amain "Rust build and test status")
[![Portal build badge](https://github.com/zachmatson/STEPS/actions/workflows/portal-build.yml/badge.svg)](https://github.com/zachmatson/STEPS/actions/workflows/portal-build.yml?query=branch%3Amain "Portal build status")
[![JOSS status badge](https://joss.theoj.org/papers/b251b9106318eecd12b185b3e0971a6f/status.svg)](https://joss.theoj.org/papers/b251b9106318eecd12b185b3e0971a6f "Journal of Open Source Software review status")
[![User Manual DOI badge](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.16690373-blue.svg)](https://doi.org/10.5281/zenodo.16690373 "STEPS User Manual on Zenodo")
[![License badge](https://img.shields.io/badge/License-GPL%20v3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0 "GNU General Public License v3.0")

[![steps_core crates.io badge](https://img.shields.io/crates/v/steps_core?label=crates.io%3A%20steps_core)](https://crates.io/crates/steps_core "steps_core on crates.io")
[![steps_cli crates.io badge](https://img.shields.io/crates/v/steps_cli?label=crates.io%3A%20steps_cli)](https://crates.io/crates/steps_cli "steps_cli on crates.io")
[![steps_core docs.rs badge](https://img.shields.io/badge/docs.rs-steps__core-brightgreen)](https://docs.rs/steps_core "steps_core API documentation on docs.rs")
[![steps_cli docs.rs badge](https://img.shields.io/badge/docs.rs-steps__cli-brightgreen)](https://docs.rs/steps_cli "steps_cli API documentation on docs.rs")

Inspired by [The Long-Term Evolution Experiment](https://the-ltee.org), Serially Transferred Evolving Population Simulator (aka STEPS) models the dynamics of asexual populations as they grow and evolve throughout a serial transfer experiment. Information regarding how to install, compile, and run STEPS can all be found in the [User Manual](https://github.com/zachmatson/STEPS/blob/main/STEPS_User_Manual.pdf) file along with other helpful information such as: example runs and how to interpret them, core assumptions made by model, and a walk through of [web-based version](https://steps.the-ltee.org). Basic installation, run, and compilation instructions can also be found below.

STEPS simulations can be run and visualized in-browser, without installation, from the [STEPS Portal](https://steps.the-ltee.org). Data from the portal can also be downloaded for further analysis. Some advanced features, such as sequencing data, are not available from the portal.

<p align="center">
  <img src="https://raw.githubusercontent.com/zachmatson/STEPS/main/assets/logo.png" alt="STEPS logo: a step-like fitness trajectory spelling out S T E P S" width="420">
</p>

## Instructions to build and run:

### Install from crates.io

1. Install Rust and Cargo using [rustup](https://www.rust-lang.org/tools/install)
2. Run `cargo install steps_cli`. This compiles in release mode and installs the `steps` executable to Cargo's bin directory (`~/.cargo/bin` by default)
3. Run `steps help` for usage instructions

To target the specific CPU of your machine, run `RUSTFLAGS="-C target-cpu=native" cargo install steps_cli` instead (see [Compilation Options](#compilation-options) for other options).

### Build locally from source

1. Install Rust and Cargo using [rustup](https://www.rust-lang.org/tools/install)
2. Navigate to the root directory of the project
3. Compile as described below
4. Test your local build with `cargo test`
5. Run `./target/release/steps help` or `./target/debug/steps help` for usage instructions

## Compilation Options

Basic compilation (release mode is recommended for performance):
```sh
cargo build --release
```

To target the specific CPU of your machine and allow for better optimization, use:
```sh
RUSTFLAGS="-C target-cpu=native" cargo build --release
```

A binary compiled with `target-cpu=native` may not run on different machines with different CPUs. If you are running STEPS across various CPU types, such as in a heterogenous compute cluster, you should compile it separately on each machine where you plan to run it.

## Examples

The `core/examples` directory contains self-contained programs that use STEPS as a library, each writing CSV to standard output:

| Example | What it does |
| --- | --- |
| `fitness_trajectory` | Average fitness of each replicate after every transfer |

Run one with `cargo run --release --example fitness_trajectory`, and redirect to a file to analyse the output:

```sh
cargo run --release --example fitness_trajectory > trajectory.csv
```

## Building/running the Portal

To test changes to the Portal while developing:
```sh
# in portal subdirectory
$ npm install && npm run start
```

To test the production Portal build before pushing Portal changes:
```sh
# in portal subdirectory
$ npm install && npm run start:prod
```

## Building JOSS Paper

To build the [paper submitted to JOSS regarding this project](https://github.com/openjournals/joss-reviews/issues/10300), run `./JOSS/generate_paper.sh` from the project root. This file is generated locally and not tracked. The latest generated version of this paper can be accessed as an artifact from the "Draft PDF" GitHub workflow in this repository.

## Contributing to STEPS

We welcome contributions from the community! Please see [CONTRIBUTING.md](CONTRIBUTING.md) before contributing.

You may also report issues with STEPS by filing an issue in this GitHub repository.

