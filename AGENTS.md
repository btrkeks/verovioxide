# AGENTS.md

Guidance for the `btrkeks/verovioxide` fork.

## Canonical Branch & Checkout

- **Canonical checkout**: `/home/daniel/.local/share/src/verovioxide`
- **Canonical integration branch**: `clef` (pushed to `origin/clef` on `github.com/btrkeks/verovioxide`)
- **Upstream Verovio fork**: `/home/daniel/.local/share/src/verovio-clef` (`btrkeks/verovio`, branch `clef`).
- Do **not** invent new long-lived versioned branches (e.g., `clef-verovio-6.x.y-*`) or leave finished commits on ad-hoc branches. Base all fork work on `clef`.

## Landing Finished Work & Pin Integrity

- **"Done" means landed on `clef` and pushed to `origin/clef`**, not left on a feature branch. Keep work on a separate branch only when Daniel explicitly asks for a prototype or review-before-landing.
- **Verovio pin rule**: `PINNED_VEROVIO_REVISION` in `crates/verovioxide-sys/build.rs` must always be a commit reachable from `btrkeks/verovio` `origin/clef`. Verify with `agent-unlanded --check-pins`.
- When ready to land, commit cleanly, verify your build/tests, and run `agent-land`. It acquires a lock, rebases onto `clef` if needed, fast-forwards `clef`, pushes `origin/clef`, and cleans up any temporary worktree and branch.
- **Heavy builds/tests via Slurm**: Route `cargo build` / `cargo test` (which compile C++ Verovio via `verovioxide-sys`) through `agent-slurm -p verovio-build -- ...` (local Slurm `gates` partition, 4 CPUs / 10G, sets `CARGO_BUILD_JOBS=4`). Keep quick git/check commands direct.
- **Final reply receipt**: End every completed delivery reply with the exact receipt line printed by `agent-land`:
  - `Landed: clef <sha> (pushed to origin/clef)`
  - or, if intentionally unlanded: `UNLANDED: <branch> (<reason>)`
