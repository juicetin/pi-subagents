## 1. Test-first contract coverage

- [x] 1.1 Add a failing unit test for active-tool recovery when configured-tool discovery omits `read`, `grep`, `find`, and `ls`; verify the focused test fails for the expected missing tools
- [x] 1.2 Add failing negative unit cases for unavailable discovery, restriction preservation, and mutation-tool isolation; verify failures identify only the intended contract gaps
- [x] 1.3 Add a failing native integration test that launches a fresh read-only child against an exact repository packet and exercises `read`, `grep`, `find`, and `ls`; verify the pre-fix launch does not satisfy the contract

## 2. Minimal implementation

- [x] 2.1 Update shared host capability discovery to combine configured definitions with active Pi core names and return an empty capability set when neither public view confirms support; verify the focused unit tests pass
- [x] 2.2 Keep the existing launch planner, capability ceilings, exclusions, non-core validation, and read-only continuation certificate unchanged; verify restriction and isolation tests pass

## 3. Documentation

- [x] 3.1 Update active tool-selection documentation and the changelog with the configured-plus-active discovery rule and fail-closed reviewer behavior; verify terminology matches the capability spec

## 4. Validation and evidence

- [x] 4.1 Run OpenSpec strict validation, TypeScript type checking, and all unit and integration tests; record every command and result in `validation.md`
- [x] 4.2 Run the packaged `code-simplifier` skill on task-owned code after passing focused validation, keep the no-op result because the implementation is already minimal, and rerun the affected and complete validation
- [x] 4.3 Preserve the failed live reviewer receipt, stop the overflowing bridge diagnostic as directed by Firstmate instruction `001.msg`, and use the bounded offline native Pi 0.85.1 reviewer test to prove a fresh child receives and executes `read`, `grep`, `find`, and `ls` without restarting or mutating shared services

## 5. Local delivery

- [ ] 5.1 Review the task-owned diff for scope and documentation sync, commit all OpenSpec, code, tests, and documentation on `fm/pi-subagents-repository-tools-contract`, and verify the branch is clean and fast-forwardable onto local `main` without pushing or opening a pull request
