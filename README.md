# cargo up

Read-only report for a Rust project: which direct dependencies are behind, to which stable
version, and the exact requirement to write. It never edits anything.

```
$ cargo up
crate         req     lock     latest   tipo    azione
tauri         ~2.12   2.12.7   2.13.0   minor   bloccato ↓
tauri-build   ~2.7    2.7.6    2.8.0    minor   bloccato ↓
base64        ^0.22   0.22.1   0.23.1   0.x!    scrivi "0.23"
serde         =1.0.100 1.0.100 1.0.229  patch   pin

⛔ 2 crate fermi sullo stesso conflitto tauri-utils: tauri, tauri-build
   è un ciclo: vanno alzati insieme, uno alla volta cargo non lo risolve.

  da scrivere a mano
  base64  0.22.1 → 0.23.1  0.x!   scrivi "0.23" in  Cargo.toml:87
```

`cargo update` answers "did anything move" and, when it answers `Locking 0 packages`,
nothing else. `cargo up` says what can move, to what, and what to write by hand.

## Install

```
install -m 755 cargo-up ~/.local/bin/cargo-up
```

Needs `python3` (3.11+) and a Rust toolchain. Single file, standard library only, no
dependencies. Works from any directory inside a Cargo project.

## Usage

```
cargo up                  everything behind, with the file:line to edit
cargo up tauri            filter by crate name
cargo up --docs           how it decides, the limits, the operators, the cache
cargo up --help           flags
```

Flags: `--all` (also up-to-date crates), `--no-probe` (fast, verifies nothing),
`--caret` / `--exact` (suggested operator), `--refresh` / `--offline` (index cache),
`--debug` (every cargo command with its exit code).

## How it decides

- One `cargo metadata` call gives the declared requirements and the resolved versions.
- Latest stable comes from the crates.io sparse index; prereleases and yanked are excluded.
- For each crate that is behind, cargo itself is the oracle:

  ```
  cargo update -p <crate>@<lock> --precise <latest> --dry-run
  ```

  - it passes → only the lock changes: `cargo update -p <crate>`
  - the requirement excludes it → `scrivi "x.y"`, with every `file:line`
  - another package blocks it → `bloccato`, with cargo's chain and the siblings to raise

`--dry-run` never writes the lock. Nothing in the project is modified: the only write is the
index cache in `~/.cache/cargo-up/`.

## Requirements it suggests

| current | suggested | allows |
| --- | --- | --- |
| `1.x`/`2.x` | `~2.12` | `>=2.12.0, <2.13.0` — the minor is frozen |
| `0.x` | `0.12` | `>=0.12.0, <0.13.0` — the caret already freezes it |
| any, with `--caret` | `2.12` | `>=2.12.0, <3.0.0` — the minor can move |
| any, with `--exact` | `=2.12.7` | that version only |

A `=` pin already in the manifest is reported as `pin` and never proposed. Without the tilde,
`2.12` is not a pin: a later `cargo update` can take it to 2.13, 2.14, up to 3.0.

## Not

- not a writer: it does not touch `Cargo.toml`, `Cargo.lock`, or anything else;
- not npm-aware: it only talks about crates;
- not `cargo update`: it does not move the lock for you.
