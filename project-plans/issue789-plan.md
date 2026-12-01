# Issue #789: Clear the Rust 1.100 workspace Clippy blockers

## Accepted behavior

- `close_layout_editor` returns `false` when no layout editor is open; otherwise it closes the editor and returns `true`. Cancel discards only the editor's transient tree and leaves the settings draft unchanged.
- JSP/1 accepts each payload-free event (`wait.resolved`, `turn.started`, and `session.ended`) with only its `type` member.
- Each payload-free event rejects every extra payload member as `JspCode::EClosedShape`.
- Populated event variants remain closed under `deny_unknown_fields`. Unknown event types, duplicate `type` keys, and malformed required fields remain rejected as closed-shape errors.
- No lint suppressions, policy/workflow/dependency changes, or edits to existing #786 work.

## Bounded implementation and regression tests

1. With production sources unchanged, run the focused JSP compliance and settings cancel baselines; use the existing strict-Clippy failure log under `tmp/issue786/final-gate/` as the diagnostic baseline.
2. Add behavior tests before implementation: parse each zero-field event with and without an extra member; require `EClosedShape` for extra members; assert unknown and duplicate `type` rejection and populated-event closure; characterize editor cancel when open and absent, including draft-token preservation.
3. Run the new tests against unchanged implementation. JSP closure and settings cancel characterization pass before the fix, establishing existing behavior; strict workspace Clippy is the demonstrated RED on both diagnostics.
4. Replace the needless boolean branch with `Option::take().is_some()`, preserving close/cancel behavior.
5. Add a variant-level empty-map deserializer for only the three zero-field variants. Retain enum-level `deny_unknown_fields` for populated variants and use the strict empty-map visitor for zero-field variants.
6. Run focused regression tests, formatting, and strict workspace Clippy with Rust 1.100.1 and `.github/clippy` configuration. Keep all logs and status evidence under `tmp/issue789/`.

## Verification evidence

- Baseline: `tmp/issue789/baseline-jsp.log` (22 pass), `baseline-settings.log` (1 pass). The first draft of the settings test did not compile because it passed a `ScreenIdentity` where `Id` was expected and compared `SettingsDraft` for equality; the corrected characterization test passed before production changes. The known strict-Clippy RED is recorded in `tmp/issue786/final-gate/pinned-1.100.0-workspace-lint.log`.
- After fix: `focused-settings.log` (1 pass), `focused-jsp.log` (25 pass), `fmt.log` (pass), and `strict-workspace-clippy.log` (pass), using rustc 1.100.1 (`rust-version.log`).

## Non-goals

No unrelated cleanup, changes to #786 files, production API changes, broad JSP schema redesign, lint-policy changes, workflow edits, dependency changes, commit, or push.
