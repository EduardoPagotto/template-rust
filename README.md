# Rust workspace setup
Just a generic template for new projects:

- Workspace setup
- VScode setup (some extentions)
- Update last version of rust (1.89)

## Workspace basic setup

1. Create a workspace name as hands-on (for example)
```bash
mkdir hands-on
cd hands-on
```

2. About the target <b>host<b>
```bash
# updade last version rust and toolchains
rustup update
# ..

rustc -vV
    rustc 1.100.1 (20ddd0171 2026-11-25)
    binary: rustc
    commit-hash: 20ddd01716a87c0fcf06ae4752d85a4abc15bcdf
    commit-date: 2026-11-25
    host: x86_64-unknown-linux-gnu
    release: 1.100.1
    LLVM version: 23.1.5



rustup show
    Default host: x86_64-unknown-linux-gnu
    rustup home:  /home/pagotto/.rustup

    installed toolchains
    --------------------
    stable-x86_64-unknown-linux-gnu (active, default)

    active toolchain
    ----------------
    name: stable-x86_64-unknown-linux-gnu
    active because: it's the default toolchain
    installed targets:
    x86_64-unknown-linux-gnu



rustup toolchain list
    stable-x86_64-unknown-linux-gnu (active, default)

rustup component list
    ...
```

3. Add file with build parameters:[.cargo/config.toml](.cargo/config.toml)
```toml
[build]
#target = "x86_64-unknown-linux-gnu"
rustflags = ["-C", "link-dead-code"]

# ref: https://github.com/johnthagen/min-sized-rust
[profile.release]
opt-level = "z"   # Optimize for size.
strip = true      # Automatically strip symbols from the binary.
lto = true        # Link Time Optimization
codegen-units = 1
panic = "abort"
```

4. Add workspace setup file:[./Cargo.toml](./Cargo.toml)
```toml
[workspace]
members = []
resolver = "3" # 2024

[workspace.package]
version = "0.1.1"
authors = ["Eduardo Pagotto"]
description = "Just a template to understand workspaces in rust"
documentation = "https://github.com/EduardoPagotto/template-rust"

#[workspace.dependencies]
```

5. Add file gitignore:[.gitignore](.gitignore)
```
debug/
target/
release/
.vscode/
*.o
Cargo.lock
**/*.rs.bk
*.pdb
```

6. Structure of workspace empty:
```bash
user@thinkp:hands-on$ tree -a
.
├── .cargo
│   └── config.toml            Target, parameters of compiling and linker
├── Cargo.toml                 Workspace cargo setup
├── .gitignore
├── README.md
└── workspace.code-workspace   Just vscode setup
```

## Create Packages in Workspace
1. Create package exec01 and package library lib01
```bash
# create package executable exec01 in workspace
cargo new --bin exec01

# create package library lib01 in workspace
create new --lib lib01
```

2. Add ref of package lib01 in package exec01:[./exec01/Cargo.toml](./exec01/Cargo.toml)
```toml
[dependencies]
# add line bellow
lib01 = { path = "../lib01" }
```

3. Add ref of lib01 in  main.rs of  exec01: [./exec01/src/main.rs](./exec01/src/main.rs)
```rs
// Add other Package in same worksapce
use lib01::add;

// reference to lib inside same crate of main but other directory
// need 'mod' and 'use' to get module, no matter the order
use opp::zero::{testa_nao_zero, testa_zero};
mod opp;

// Reference module in same directori of main.rs
mod aux;
```

## Organization files
```bash
├── Cargo.toml                   Cargo of workspace
├── exec01                       Package exec01
│   ├── Cargo.toml               Cargo of Package exec01
│   └── src
│       ├── main.rs              Crate exec01, entry point
│       ├── aux.rs               Module aux belongs crate main
│       └── opp                  Crate opp
│           ├── mod.rs           Root module opp expose components
│           └── zero.rs          module opp::zero whit methods
│  
├── lib01                        Package exec01
│   ├── Cargo.toml               Package lib01
│   └── src
│       └── lib.rs               crate lib01
├── LICENSE
├── README.md
└── workspace.code-workspace
```

### to test
```bash
cargo check --workspace
cargo build
```

## VSCode
Extentions used in vscode with rust (rustc 1.88.0 (6b00bc388 2025-06-23))
```bash
# List
#code --list-extensions --profile Rust2026

# Install
#code --profile "Your Profile Name" --install-extension "extension.id"

code --profile "Rust2026" --install-extension "aaron-bond.better-comments"
code --profile "Rust2026" --install-extension "barbosshack.crates-io"
code --profile "Rust2026" --install-extension "dracula-theme.theme-dracula"
code --profile "Rust2026" --install-extension "gruntfuggly.todo-tree"
code --profile "Rust2026" --install-extension "janisdd.vscode-edit-csv"
code --profile "Rust2026" --install-extension "pkief.material-icon-theme"
code --profile "Rust2026" --install-extension "rust-lang.rust-analyzer"
code --profile "Rust2026" --install-extension "tamasfe.even-better-toml"
code --profile "Rust2026" --install-extension "usernamehw.errorlens"
code --profile "Rust2026" --install-extension "vadimcn.vscode-lldb"
code --profile "Rust2026" --install-extension "yzhang.markdown-all-in-one"
```
