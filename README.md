# Nexus Programming Language

![Version](https://shields.io)
![License](https://shields.io)

**Nexus** is an imperative, low-level programming language supporting procedural, ***resource-oriented***, and **data-oriented** paradigms. Designed for raw speed and developer freedom, it offers a clean C-like syntax without historical baggage, manual memory control, compile-time execution (`comptime`), and native code generation via LLVM.

## Key Features

* **Single Native Backend:** Compiles directly to fast native machine code powered by LLVM.
* **Integrated Toolchain:**
  * `nxc` — The Nexus compiler.
  * `anvil` — Project build system.
  * `forge` — Package manager.
* **Explicit Memory Control:** Manage allocations directly using `new`, `delete`, `defer`, and custom memory arenas.
* **Modern C-Style Syntax:** Familiar structure enhanced with `defer`, `slice`, and `records`.
* **Built-in Safety:** Strict static typing and design-by-contract checks.

## Quick Start

### 1. Build from Source
Compile the toolchain using Cargo (recommended):

```bash
cargo build --release
```

Compiled executables (`nxc`, `nxvm`, `nxp`) will appear inside `target/release/`. *(Note: `anvil` and `forge` are replacing legacy tools as development progresses—see the [Roadmap](markdowns/roadmap.md)).*

### 2. Write a Hello World Program
Create a file named `main.nx`:

```c
package main;

using <sdk::system>;

public int main() {
    system.println("Hello, Nexus!");
    return 0;
}
```

### 3. Compile and Run

```bash
nxc main.nx -o main
./main
```

## Documentation

* [Language Syntax](markdowns/syntax.md) *(Coming soon)*
* [SDK Reference](markdowns/sdk.md) *(Planned)*
* [Toolchain Guide](markdowns/toolchain.md) *(Planned)*
* [Project Roadmap](markdowns/roadmap.md)

## License

Licensed under the **MIT License** — created by **VoidOP_**.
