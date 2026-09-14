## Why

Native reviewer launches can lose their declared repository-inspection tools before the child starts. Preserved workflow evidence from `dad09ac8-152e-4ef4-89aa-743d5edb8241` and `c888680a-d227-44fa-96ec-ae99a987506c` shows five review lanes whose effective allowlist contained only `contact_supervisor`, although the parent hosts could use repository tools.

## What Changes

- Preserve the declared read-only repository tool contract for native review children when the host provides `read`, `grep`, `find`, and `ls`.
- Combine the host's configured-tool definitions and active-tool names so wrapped or host-exposed Pi core repository tools are not falsely removed.
- Fail before child execution with a clear lane-infrastructure error when a host cannot provide a still-permitted required repository tool.
- Add focused positive and negative regression tests for host capability discovery, review launch planning, and native child execution.
- Keep capability ceilings, explicit exclusions, ambient-extension isolation, and mutation-tool restrictions unchanged.

## Capabilities

### New Capabilities

- `native-child-repository-tools`: Defines how native read-only children receive declared repository-inspection tools and how unsupported contracts fail.

### Modified Capabilities

None. This repository did not contain an OpenSpec capability baseline before this change.

## Impact

Affected code is limited to native child tool planning under `src/runs/shared/`, plus focused tests and active documentation. There is no new dependency, public API, Herdr change, Pi core change, project-repository change, reviewer-prompt change, compatibility shim, or broader tool grant.
