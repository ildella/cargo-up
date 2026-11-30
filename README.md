# cargo up

Read-only report for a Rust project: which direct dependencies are behind, to which stable
version, whether the bump actually resolves, and the exact requirement to write. It never
edits anything.

```
$ cargo up
crate         req     lock     latest   tipo    azione
tauri         ~2.12   2.12.7   2.13.0   minor   bloccato ↓
tauri-build   ~2.7    2.7.6    2.8.0    minor   bloccato ↓
base64        ^0.22   0.22.1   0.23.1   0.x!    scrivi "0.23" ✓
serde         =1.0.100 1.0.100 1.0.229  patch   pin

verifica  (workspace ombra: scrivo il requisito suggerito e chiedo a cargo)
  tauri          ⛔ non risolve
                 error: failed to select a version for `tauri-build`.
                   versions that meet the requirements `~2.7` are: 2.7.6, 2.7.5, ...
  base64         ✓ risolve

  tutto insieme (3)  ⛔ non risolve
                 error: failed to select a version for `gtk-sys`.
                     ... required by `rfd v0.15.0` of `tauri-plugin-dialog v2.0.0`
                     package `gtk-sys` links to `gtk-3`, but it conflicts with
                     `gtk-sys v0.19.0` of `tauri v2.13.0`
```

`cargo update` answers "did anything move" and, when it answers `Locking 0 packages`,
nothing else. `cargo up` says what can move, to what, whether it resolves, and what to write
by hand.

## Install

```
install -m 755 cargo-up ~/.local/bin/cargo-up
```

Needs `python3` (3.11+) and a Rust toolchain. Single file, standard library only, no
dependencies. Works from any directory inside a Cargo project.

## Agent skill

```
npx skills add https://github.com/ildella/cargo-up/tree/master/skills -g -y
```

A short skill in `skills/cargo-up/` tells an agent what the tool is for and to read
`--help` and `--docs` instead of guessing.

## Usage

```
cargo up                  everything behind, with the file:line to edit
cargo up tauri            filter by crate name
cargo up --docs           how it decides, the limits, the operators, the verification
cargo up --help           flags
```

Flags: `--all` (also up-to-date crates), `--no-verify` (skip the shadow pass),
`--no-probe` (skip everything, table only), `--caret` / `--exact` (suggested operator),
`--refresh` / `--offline` (index cache), `--debug` (every cargo command with its exit code).

## How it decides

- One `cargo metadata` call gives the declared requirements and the resolved versions.
- Latest stable comes from the crates.io sparse index; prereleases and yanked are excluded.
- On the real project, read-only:

  ```
  cargo update -p <crate>@<lock> --precise <latest> --dry-run
  ```

  - it passes → only the lock changes: `cargo update -p <crate>`
  - the requirement excludes it → the manifest must change: `scrivi "x.y"`
  - another package blocks it → `bloccato`, with cargo's chain and the siblings to raise

## The trap this tool is built around

That probe stops at the requirement ceiling. If the manifest says `~2.12` and the latest is
`2.13.0`, cargo answers `candidate versions found which didn't match` and **never reaches the
graph**. So `scrivi` does not mean "it works": it only means "the requirement is old". A
blocked crate can look unblocked just because the block stopped being measured.

That is why every `scrivi` row is verified for real:

## Verification (on by default)

For each row that needs a requirement change, `cargo up` builds a minimal copy of the project
in `~/.cache/cargo-up/shadow-*/` — the `Cargo.toml`s, `Cargo.lock`, target sources and build
scripts, no `target/`, no binaries — rewrites the suggested requirement there, and runs
`cargo update --dry-run`. The copy is deleted immediately; the real project is never touched.

Outcomes: `✓ risolve`, `non risolve` with cargo's chain, `timeout`, or "could not rewrite"
when the manifest uses a form it does not recognise.

It then tries **all** the changes together. Coupled crates (`tauri` + `tauri-build` +
`tauri-plugin`) can pass one by one and break together — and together is what you will
actually do. When the two verdicts diverge, the combined one is the truth.

Cost: about 1s per crate. `--no-verify` skips it, `--no-probe` skips everything.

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

- not a writer: it does not touch `Cargo.toml`, `Cargo.lock`, or anything else in the project;
- not npm-aware: it only talks about crates;
- not `cargo update`: it does not move the lock for you.
