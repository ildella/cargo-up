---
name: cargo-up
description: Use when checking whether a Rust project's dependencies have newer versions, or before bumping one with `cargo up`. Read-only reporter — what is behind, to which version, whether the bump actually resolves, and what requirement to write. Never edits files.
---

`cargo up` reports, it never edits. Run it in the directory holding `Cargo.toml`
(`cargo up <crate>` filters by name), read the table, then change `Cargo.toml` by
hand and run `cargo update` yourself.

Three words to recognise without guessing the rest: `scrivi` means a requirement
change is needed, `bloccato` means the graph refuses the bump, `pin` is an `=`
requirement you own.

Everything else lives in the tool, not here: `cargo up --help` for the flags,
`cargo up --docs` for the operators, the shadow verification, the cache and the
limits. Do not duplicate them, do not reconstruct them from memory.
