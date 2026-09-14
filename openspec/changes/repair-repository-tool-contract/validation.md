# Validation Evidence

Updated: 2026-09-14T21:34:01+10:00

## Deterministic checks

- `openspec validate repair-repository-tool-contract --strict` passed.
- `npm run typecheck` passed.
- `node --experimental-strip-types --import ./test/support/isolated-temp-root.mjs --test test/unit/child-tool-plan.test.ts` passed all 18 tests.
- `PI_SUBAGENTS_NATIVE_SDK=/home/justin/.nvm/versions/node/v24.15.0/lib/node_modules node --experimental-strip-types --import ./test/support/isolated-temp-root.mjs --test --test-name-pattern='launches a fresh reviewer with active-only repository tool evidence' test/unit/readonly-session-evidence.test.ts` passed. One fresh native Pi 0.85.1 child session exposed and executed `read`, `grep`, `find`, and `ls` against `packet.md`.
- `npm run test:unit` completed 3,376 tests: 3,355 passed, 7 failed, and 14 skipped. The seven failures are the pre-existing package-agent discovery, Orca tab, and supervisor scheduling failures listed below. The focused repair tests passed in this run.
- `npm run test:integration` completed 1,074 tests: 1,065 passed, 3 failed, and 6 skipped. The three failures are the pre-existing Intercom argument-order and Orca tab-sequence failures listed below. No repository-tool-contract test failed.
- `git diff --check` passed.
- `npm run lint` was unavailable because `package.json` has no `lint` script. No substitute was added.

### Existing unit-suite failures

- `agent-eject-disable.test.ts`: two package-agent precedence assertions.
- `agent-frontmatter.test.ts`: one broad package-discovery assertion.
- `orca-progress-tabs.test.ts`: three observer tab and manifest assertions.
- `supervisor-ask-registration.test.ts`: one scheduling-state assertion.

### Existing integration-suite failures

- `intercom-result-delivery.test.ts`: two argument-order assertions expected `read` but received `--mode`.
- `orca-progress-tabs.test.ts`: one observer tab sequence assertion expected suffix `1` but received `2`.

These files are outside this change. The same failures reproduced independently before or during the repair, while the task-owned repository-tool failures were removed by making test hosts report the public capability views that real Pi hosts provide.

## Code simplifier

- **Scope:** `src/runs/shared/child-tool-plan.ts` and the task-owned integration-fixture support.
- **Baseline:** the focused 18-test tool-plan suite, the one-test native Pi 0.85.1 proof, TypeScript type checking, and all task-related integration cases passed.
- **Simplifications:** no changes needed. The two public discovery loops and authoritative empty-set return are the smallest clear implementation. The shared `makeTestHostToolApi` helper removes repeated fixture setup.
- **Deferred suggestions:** none.
- **Validation:** the same focused tests and type checking passed after the no-op pass; the complete unit and integration suites completed with only the existing failures above.
- **Residual risk:** the live bridge process used by this already-running Pi session still contains the pre-fix extension module.

## Reviewer-path evidence and bounded offline replacement

Live workflow `36a88263-4b97-4f0f-bf04-da0aa26a37cb` attempted a fresh Fable reviewer using packet SHA-256 `02e981de2f61a2f1a72a3dd9d77679a86dddc6faad8e09d043efdeff41b4f58d`. It failed before child execution with:

> Agent 'reviewer': tool contract could not be satisfied; host runtime does not provide permitted required repository tools [read, grep, find, ls]. Requested tool names: [read, grep, find, ls, contact_supervisor]; effective tool allowlist: [contact_supervisor]. This is a lane infrastructure failure, not a completed review/scout result.

The terminal workflow receipt is at `/tmp/pi-subagents-uid-1000/async-subagent-runs/36a88263-4b97-4f0f-bf04-da0aa26a37cb/workflow-receipt.json`. It records `state: failed`, fresh context, no child run ID, and no resumable session.

Firstmate instruction `001.msg`, dated 2026-09-14T11:27:39Z, reported that the bridge call was looping while its event buffer overflowed. It required preserving this evidence, stopping that diagnostic path, continuing with bounded offline inspection and tests, and not restarting or mutating shared services. The message was moved to the inbox `handled/` directory after processing.

The bounded offline replacement is the passing native Pi 0.85.1 test above. It creates a fresh reviewer child through the production launch builder, confirms the exact active menu, resolves each real Pi tool definition, and executes all four read-only repository tools. No shared service was restarted or changed.

## Local delivery

- Reviewed the complete staged diff for scope, documentation sync, and whitespace errors.
- Committed the implementation and all OpenSpec, test, and documentation files as `60a7b37887cc779564feeb0008ca6b000eca3e2c`.
- Integrated local `main` in merge commit `85b7d51b64ccd63137b3eff54aac3c00f749277a`. Its older child-process path patch was already superseded by the current in-process child-session architecture, so conflict resolution retained the current runtime hooks and tested session-name behavior.
- Re-ran type checking, the 52-test prompt-runtime suite, the 18-test tool-plan suite, the fresh native reviewer proof, and strict OpenSpec validation after the merge; all passed.
- Verified both local `main` (`ff0ee07700e4c71da220f917dcb0d5216d6c3eff`) and fetched `origin/main` (`47bae7f78d4a6993fd620963a9ecc1aceff4802f`) are ancestors of the delivery branch. Local `main` can therefore fast-forward to the branch.
- Did not push, open a pull request, restart shared services, or operate Herdr.
