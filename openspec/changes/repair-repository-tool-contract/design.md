## Context

See `proposal.md` for the failure evidence. Native launch planning currently takes host capability evidence only from configured tool definitions. If that call throws or reports no recognized builtin, discovery returns an unknown value and the planner skips host intersection. Preserved failures show the opposite bad state: repository tools were pruned even though the parent could use them.

Pi 0.85.1 exposes two public views. Configured-tool definitions describe registered slots, including inactive core tools. Active-tool names describe tools available to the current parent. The planner already accepts a resolved host capability list and already produces the required reviewer/scout failure when that list lacks a still-permitted repository tool.

## Goals / Non-Goals

**Goals:**

- Build one trustworthy host capability list from the two public Pi views.
- Keep the existing shared tool-plan intersection and review/scout failure path as the authority for every native launch path.
- Prove configured, active-only, unavailable, restricted, and mutation-isolation cases.

**Non-Goals:**

- Load tools directly from Pi core or duplicate Pi's tool factories.
- Change agent definitions, reviewer prompts, capability ceilings, exclusions, permission policy, or extension loading.
- Change the private read-only retry/continuation certificate. That certificate validates a narrower `read`/`ls` replay path and does not build child launch allowlists.
- Modify Herdr, Pi core, project repositories, or unrelated services.

## Decisions

### Union configured and active host evidence

Host discovery will union recognized builtin definitions from `getAllTools()` with recognized Pi core names from `getActiveTools()`. Configured definitions remain the primary source because they include inactive core slots. Active names recover supported core tools when a host wrapper provides an incomplete configured snapshot. Only known Pi core names can be inferred from name-only active evidence; custom builtins still need definition metadata.

Alternative: trust active names alone. Rejected because inactive but configured tools such as `grep`, `find`, and `ls` must remain selectable for a child.

Alternative: instantiate repository tools inside pi-subagents. Rejected because Pi already owns those definitions and duplicating them would cross the Pi core boundary.

### Treat absent capability evidence as an empty capability set

If both public discovery paths fail or confirm no recognized builtin, discovery returns an empty list rather than an unknown value. The existing shared planner then rejects reviewer/scout contracts with its detailed lane-infrastructure error. Non-review lanes retain the planner's existing warning behavior.

Alternative: keep allowing every declared tool when discovery fails. Rejected because it postpones a known contract failure until child startup and can report a misleading launch plan.

### Keep restriction order and non-core handling unchanged

The planner continues to apply capability ceilings and explicit exclusions before classifying a host omission as a missing permitted repository tool. It continues to preserve declared non-core names for child runtime validation. Host evidence cannot add any undeclared tool.

### Test the public seams

Unit tests will cover host discovery and launch-plan behavior. A native integration test will create a fresh child with an exact repository packet and verify `read`, `grep`, `find`, and `ls` through their real tool interfaces. The proof will also assert that mutation tools are absent and that unsupported host evidence fails before child execution.

## Risks / Trade-offs

- [Older or incomplete hosts that expose neither public capability view will now fail reviewer/scout launches earlier] → The error names the missing tools and classifies the condition as lane infrastructure; supported Pi hosts expose both APIs.
- [An active custom tool could share a Pi core name] → Existing behavior already treats wrapped core slots as support regardless of source, and explicit child allowlists still control exposure.
- [Configured and active snapshots can differ during extension refresh] → Unioning them prevents false removal without granting an undeclared tool; child runtime validation remains the final registry check.

## Migration Plan

No stored data or public configuration changes. Release the planner and tests together. Rollback is a source revert of this change; no migration state remains.
