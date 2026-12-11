# Open Nexus OS

**An open source [RISC-V operating system](https://open-nexus-os.io/risc-v-operating-system) written in Rust: a capability-based microkernel, userspace drivers and services, and a graphical desktop.**

It boots to an interactive desktop on a real RISC-V single-board computer — from eMMC, on all eight cores, composited on the board's own GPU, driven by USB keyboard and mouse — and in `qemu-system-riscv64 virt`, where its proof lanes run: a compositor service, a GPU backend for the board and for virtio-gpu/virgl, and a declarative app platform. Early-stage: not yet a daily driver.

[Website](https://open-nexus-os.io/) · [Documentation](https://open-nexus-os.io/docs/category/the-story) · [Blog](https://open-nexus-os.io/blog) · [Discord](https://discord.gg/3sTZvH4PEq) · [Mastodon](https://mastodon.social/@open_nexus_os) · [X](https://x.com/opennexusOS) · [YouTube](https://www.youtube.com/@opennexusOS)

## The idea in one paragraph

The [NEURON microkernel](https://open-nexus-os.io/capability-microkernel) keeps only scheduling, virtual memory, IPC and capabilities. Everything else — drivers, filesystem, networking, the window system — runs as userspace services under deny-by-default capability policy, with `#![forbid(unsafe_code)]` in the userspace crates. Identity comes from a kernel-provided sender id, never from a payload string. The trusted computing base stays small enough to audit.

## Repositories

| Repository | What it is |
| --- | --- |
| [**open-nexus-OS**](https://github.com/open-nexus-OS/open-nexus-OS) | The operating system: NEURON kernel, userspace services, drivers, the `windowd` compositor and the `.nx` app platform |
| [**open-nexus**](https://github.com/open-nexus-OS/open-nexus) | Source of [open-nexus-os.io](https://open-nexus-os.io/) — website, documentation and blog |
| [**nx-dsl-vscode**](https://github.com/open-nexus-OS/nx-dsl-vscode) | VS Code language support for the `.nx` UI DSL |

## Where to read more

- [What runs today, and what doesn't](https://open-nexus-os.io/risc-v-operating-system) — the honest state of the system
- [The capability microkernel](https://open-nexus-os.io/capability-microkernel) — 14-syscall baseline ABI, deny-by-default capabilities, Sv39 with W^X
- [The RISC-V desktop](https://open-nexus-os.io/risc-v-desktop) — GPU-composited windows on the board's GPU and over virtio-gpu and virgl
- [Architecture documentation](https://open-nexus-os.io/docs/architecture/overview) — kernel, services, codebase map, validation
- [Papers and DOIs](https://open-nexus-os.io/docs/architecture/research-and-papers) — the architecture series, self-archived on Zenodo (preprints, not peer reviewed)
- [Roadmap](https://open-nexus-os.io/docs/intro/roadmap) — what lands next, and how real RISC-V hardware is sequenced

## Getting involved

The project is built in public by a single maintainer. What helps most right now is signal rather than volume: a sharp question, honest scrutiny, a small fix done well. Start with [Get Involved](https://open-nexus-os.io/docs/category/get-involved) or say hello on [Discord](https://discord.gg/3sTZvH4PEq).

Licensed under Apache-2.0.
