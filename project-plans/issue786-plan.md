# Issue #786: Restore CI on Rust 1.100

Base: `origin/main` at `f476ad7531b656a58e888863647b247227dab209`. Work branch: `issue786`.

## Goal

Restore the existing lint, coverage, and Windows identity-test jobs on Rust 1.100 by correcting three identified compatibility seams. Keep all checks, assertions, and thresholds intact.

## Acceptance matrix

| ID | Launch path / boundary | Target and input | Observable success | Failure evidence | Behavioral proof |
|---|---|---|---|---|---|
| A1 | Clippy compiles `xtask` on both Rust 1.99.1 and 1.100.0 | `xtask/src/cli.rs` around the reported `#[must_use]` | Clippy completes on both versions without `double_must_use` or `must_use_candidate`, retaining an explanatory must-use message and no lint suppression | Version-specific Clippy diagnostic at the annotation | Run focused xtask Clippy explicitly with both toolchains and the prescribed full pinned-toolchain gates |
| A2 | Cargo compiles/runs both integration targets `harness_v1` and `harness_v1_fixtures`; fixtures are invoked by test code | `jefe`, `jefe-harness-probe`, and `jefe-capture-shim`; ordinary Cargo and `cargo llvm-cov` with an isolated noncanonical target directory | Both targets resolve all three executable paths from Cargo-provided paths; both targets pass in both modes | Existing issue evidence: probe lookup beneath `debug/build/.../out`, capture shim not materialized; preserve test output on failure | Re-run locked `cargo test --test harness_v1 --test harness_v1_fixtures` and `cargo llvm-cov test --test harness_v1 --test harness_v1_fixtures --summary-only` under the isolated target directory, with existing harness assertions unchanged |
| A3 | Windows identity test runs nested Cargo builds against a temporary fixture repository | Rust 1.99.1 and 1.100 nested Cargo builds of a temporary fixture repository | `fast_forward_rebakes_jefe_git_commit` observes current-invocation build-script directives on Cargo stdout, proves no-op absence and ref-change emission, then proves the binary reports commit A and commit B and watches HEAD plus the loose branch ref | Prior path-based output lookup fails under Rust 1.100's nested target layout; cached JSON build-script metadata can appear on no-op and is not proof of execution | Run nested Cargo with `-vv`; extract only fixture-prefixed directive lines, assert the exact commit directive for initial and ref-change builds, absence on no-op, baked commits, and watch paths |

## Bounded slices

1. **A1, Clippy compatibility.** Allowed path: `xtask/src/cli.rs`. Keep the must-use contract with an explanatory message that satisfies both Clippy versions; no allow/suppression.
2. **A2, Cargo fixture paths.** Allowed paths: `tests/harness_v1.rs` and `tests/harness_v1_fixtures.rs`. Replace `current_exe()` sibling heuristics with Cargo-supplied executable paths for `jefe`, `jefe-harness-probe`, and `jefe-capture-shim` across both existing integration targets. Do not change harness behavior, host-tool lookup, or assertions. Prove locked standard and llvm-cov execution for both targets under a new isolated target directory.
3. **A3, Cargo build-script evidence.** Allowed path: `tests/identity/build_script_fast_forward.rs`. Use nested Cargo `build -vv` stdout and extract only lines with the fixture's package/version prefix. Prove initial and ref-change exact commit directives, absence of fixture directives on a no-op, and preserve the baked commit and watch-path assertions; do not use cached JSON event data or private Cargo target layout as execution evidence.

## Delivery scope

- Publish the repair on the `issue786` branch and verify the required checks on the pull request head. Do not push directly to `main` or merge.
- Resolve the additional workspace Clippy diagnostics in #789 before full verification. Track that slice and its behavior checks in the #789 plan.
- No changes to `.llxprt/`, workflows, dependencies, quality configuration, or lint and coverage thresholds.
- Preserve existing tests and assertions and keep issue #784's feature behavior unchanged. The #786 repair does not change the build script or production application behavior.

## Expected paths and ownership

- `xtask/src/cli.rs`: A1, task-runner lint compatibility.
- `tests/harness_v1.rs` and `tests/harness_v1_fixtures.rs`: A2, integration-test fixture executable resolution.
- `tests/identity/build_script_fast_forward.rs`: A3, nested Cargo test artifact/evidence discovery.
- `project-plans/issue786-plan.md`: required scope and evidence ledger.
- A private focused test helper is permitted only if required to keep the touched source within established size limits and must remain within the acceptance rows.

## Scope ledger

| Change | Acceptance row | Status |
|---|---|---|
| Retain the must-use contract with an explanatory message accepted by both Clippy versions | A1 | Implemented in `xtask/src/cli.rs` |
| Resolve `jefe`, `jefe-harness-probe`, and `jefe-capture-shim` using Cargo-provided paths in both existing harness integration targets | A2 | Focused verification passed before final formatting; `tests/harness_v1_fixtures.rs` then received only the prepared rustfmt wrapping/trailing-comma changes |
| Refresh only owner-evidence SHA-256 pins invalidated by the A2 source edits, then propagate dependent evidence digests and aggregate | A2 companion | Mechanical evidence refresh; source and aggregate reproduction plus all four recorded evidence binaries passed |
| Observe current Cargo build-script directives from fixture-prefixed `-vv` stdout | A3 | Implemented in `tests/identity/build_script_fast_forward.rs` |
| This plan | Issue workflow requirement | Written before implementation |
| Any other file or behavior | None | None added |

## RED/GREEN and verification evidence

- CI failure source: issue #786 identifies run `46278986384`. Preserved issue #784 evidence in `tmp/issue784/ci-46342277985-evidence/` shows the `double_must_use` diagnostic, coverage invoking `harness_v1` from `target/llvm-cov-target/debug/build/jefe/<hash>/out` and failing to spawn the probe at that path, and the native Windows test failure under the isolated `debug/build` root.
- Local toolchains: macOS with Rust/Cargo 1.99.1, plus isolated Rust/Cargo 1.100.0 in `tmp/issue786/rust-1.100.0/rustup`; the global default was not changed. Native Windows is not available here.
- A3 cross-version evidence: `tmp/issue786/diagnostics-stream-20261130/analysis.log` and its raw captures show that both Cargo 1.99.1 and 1.100.0 print the current build script's prefixed directives to stdout with `-vv`; a no-op prints no fixture-prefixed directives, while advancing the loose branch ref emits them again. Cached `build-script-executed` JSON events can appear on no-op and are intentionally not used as execution evidence. The two versions use different private `OUT_DIR` parent layouts, so the test no longer inspects those paths.
- RED: prior Rust 1.99.1 Clippy evidence in `tmp/issue786/agent-20261130/focused/xtask-clippy.log` reports `must_use_candidate` after removing the attribute; Rust 1.100.0 rejects a bare attribute as `double_must_use`. Prior Rust 1.100 path failure is captured in `tmp/issue786/independent-cargo100-20261130/analysis.log`. An initial focused test run exposed that watch assertions needed the fixture prefix stripped; the test was corrected to inspect only extracted directives and then passed.
- GREEN, focused A2 candidate before formatting: `tmp/issue786/a2-cutover-verify-02/verification.log` ended with `A2_CUTOVER_VERIFY_02_COMPLETE`; before/after candidate hashes matched. Locked ordinary tests passed for both targets: `harness_v1` 19/19 and `harness_v1_fixtures` 36/36, exit 0. Locked focused coverage-mode runs passed the same targets: 19/19 and 36/36, exit 0. This is focused test execution under coverage instrumentation, not evidence that the workspace coverage threshold passed.
- Formatting after the focused run: the prepared patch changed only rustfmt wrapping and trailing commas in two tuples in `tests/harness_v1_fixtures.rs`. The pinned Rust 1.100.0 `cargo fmt --all --check` and `git diff --check` both passed (exit 0); records are in `tmp/issue786/a2-format-verify-02/`. Final fixture SHA-256: `8fe18656b168f026ca7e4fbc2ea4bfdb8328b077421e4890de45e5467461b347`.
- RED, pre-cutover A2: locked Rust/Cargo 1.100.1 runs of `harness_v1_fixtures` from `target/debug/build/jefe/<hash>/out` had 2 passed and 34 failed with E005 (missing probe) in ordinary test mode and the same 34 failures under coverage mode. The target used the same `current_exe()`/`deps` sibling heuristic, so A2 covers the second existing harness integration target.
- A2 owner-evidence digest companion: `tmp/issue786/a2-owner-repin-02/pre-change-proof.txt` reproduces both original source pins from `HEAD` (`4fbed76a…cbe6d3`, `dfda357a…aeba97`) and the original issue705 aggregate (`e258669b…423e110`) before edits. `digest-refresh.txt` records updated source pins, propagated evidence-file hashes, and the recomputed issue705 aggregate (`60aeb194…b5dd66`). The only changed JSON values are the two A2 file pins in `scenario-owner-evidence.json`, its dependent file hashes in issue704/issue705, the issue704 file pin in issue705, and the issue705 aggregate. No additional hash-bearing dependent requires an update; `scenario-execution-manifest.json` and issue706 remain unchanged. Four pre-recorded binaries were run from the repository root without rebuilding: issue704 owner evidence 6/6, exit 0; issue705 owner evidence 17/17, exit 0; issue706 contracts 1/1, exit 0; scenario manifest 11/11, exit 0. Logs and independent exit files are under `tmp/issue786/a2-owner-repin-02/`. `git diff --check` passed (exit 0).
- GREEN, post-refresh workspace on macOS with Rust 1.100.1: `tmp/issue786/final-repinned-workspace-01/` records exit 0 for `cargo fmt --all --check`, `cargo build --workspace --all-features --locked`, and `cargo test --workspace --all-features --locked`. The test log reports 7,793 passed and none failed or ignored. Both harness targets (19/19 and 36/36) used the hashed Cargo layout, and `fast_forward_rebakes_jefe_git_commit` and `owner_evidence_matches_the_active_manifest` both passed. Complexity and the four repository policy checks passed before the digest refresh on identical Rust and Cargo input bytes; see `tmp/issue786/final-formatted-workspace-02/`, `tmp/issue786/immutable-policy-02/`, and `tmp/issue786/post-repin-source-inventory-01/`.
- The [scheduled CI run on unchanged main](https://github.com/vybestack/llxprt-jefe/actions/runs/46492477659) at `f476ad75` reproduced the three original failures. The native Windows job used Rust 1.100.1 and ran the outer identity test binary from Cargo's hashed layout. That log does not show the nested build's stdout; native Windows CI on the fix remains required.
- RED, post-refresh coverage report: `cargo xtask coverage` ran on Rust 1.100.1 with cargo-llvm-cov 0.8.5 and all 7,786 instrumented tests passed, including both harnesses and the scenario evidence check. The report measured 28.53% line coverage against the unchanged 30% floor and exited 1. `diff_check` and `hash_compare` exited 0; all 11 inputs matched before and after the run. See `tmp/issue786/final-repinned-workspace-01/coverage.log` and `status.txt`.
- Coverage diagnosis: cargo-llvm-cov 0.8.5 prunes `build` directories, omitting the executables Cargo 1.100 logs there. In read-only LLVM reports with the same profile data and ignore filter, adding the 80 logged integration-test executables changed line coverage from 28.53% to 28.73%; adding the 13 logged unit-test executables as well raised it to 70.67%. The omitted unit-test executables account for most of the observed gap. These explicit-object reports do not replace the gate. All 93 test executable paths satisfy the 0.9.1 build-directory filter. See `tmp/issue786/coverage-measurement-01/`, `tmp/issue786/coverage-unit-image-control-01/`, and `tmp/issue786/coverage-upstream-context-01.txt`.
- GREEN, unchanged local coverage gate: `cargo xtask coverage` exited 0 on macOS with Rust/Cargo 1.100.1 and a private, locked install of cargo-llvm-cov 0.9.1, the version used by scheduled Linux CI. In a fresh target, 7,786 tests passed across 93 runners with zero failed or ignored. Both harnesses passed (19/19 and 36/36), as did the fast-forward identity and scenario evidence checks. The gate reported 74.47% line coverage against the unchanged 30% floor. All 11 pre/post input hashes matched. See `tmp/issue786/coverage-ci-version-02/gate.log`, `gate.exit`, `steps.status`, and `COVERAGE_CI_VERSION_02_COMPLETE`. Exact-head Linux and native Windows CI remain pending.

## Review, findings, and deferred work

- Open Code Review: skipped per Andrew's instruction dated 2026-10-09; review counters: 0 local, 0 PR.
- Findings: the local 0.8.5 gate omitted instrumented test executables from Cargo 1.100's build layout. The unchanged gate passed with the scheduled Linux CI tool version. No tooling, policy, or threshold change was needed for the local validation.
- The #789 prerequisite is included in the CI repair branch. Its settings regression changes a source file recorded by the #705 owner-evidence ledger. Only that source pin and the ledger aggregate were refreshed for #789; the scenario manifest was not changed.
- Deferred finding: #788 tracks the separate border test race. No retry or bypass is authorized for that report.
- Keep fixes within the acceptance rows and the #789 prerequisite. No workflow/config/dependency edits are authorized.

## PR #790 Linux coverage follow-up

- RED: the old fixture exited with code 17 before the stdout wait observed `WROTE`. The controlled local PTY run reproduced Linux CI's HAR-E005 (harness exit 4) at `wait`, where the existing assertion requires `finish`. See `tmp/ci790-linux-followup/red-controlled.log`.
- The two exit fixtures now block on PTY input. The runner sends `exit\n` after observing `WROTE` and, in the undeclared case, confirming the exact `ready.txt` bytes. The child exits 17 only after that release. The undeclared, declared, and mismatched exit assertions, the 10000 ms wait bound, and the early-exit and teardown probes are unchanged.
- The tracked changes are limited to this note, `tests/harness_v1.rs`, and five dependent owner-evidence digests. Local coverage is separate from exact-head Linux CI. OCR skipped per Andrew (2026-10-09).
