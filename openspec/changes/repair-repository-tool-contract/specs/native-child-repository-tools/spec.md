## Purpose

Defines the native child launch contract for safe repository inspection and deterministic failure when a host cannot satisfy that contract.

## ADDED Requirements

### Requirement: Discover host-supported repository tools
The system SHALL treat a native Pi core repository-inspection tool as host-supported when the host reports that tool through either its configured-tool definitions or its active-tool names.

#### Scenario: Configured definitions report the tools
- **WHEN** the host's configured-tool definitions include `read`, `grep`, `find`, and `ls`
- **THEN** the launch planner treats all four tools as host-supported

#### Scenario: Active names recover an incomplete configured snapshot
- **WHEN** the configured-tool definitions omit `read`, `grep`, `find`, and `ls` but the host's active-tool names include them
- **THEN** the launch planner treats all four tools as host-supported

### Requirement: Preserve a satisfiable read-only repository contract
The system SHALL retain each declared, host-supported repository-inspection tool in a native child's explicit allowlist unless an applicable capability ceiling or explicit exclusion removes it.

#### Scenario: Fresh reviewer receives its declared tools
- **WHEN** a fresh native reviewer declares `read`, `grep`, `find`, and `ls`, the host supports all four, and no restriction removes them
- **THEN** the child starts with all four tools available and no mutation tool is added

#### Scenario: Explicit restrictions still narrow the contract
- **WHEN** a capability ceiling or explicit exclusion removes a declared repository-inspection tool
- **THEN** the launch remains narrowed by that restriction and does not restore the removed tool

### Requirement: Fail an unsupported review contract clearly
The system SHALL reject a reviewer or scout launch before child execution when a still-permitted declared repository-inspection tool cannot be confirmed as host-supported. The error SHALL identify the missing tools, requested tools, effective allowlist, and the lane-infrastructure classification.

#### Scenario: Host lacks a required repository tool
- **WHEN** a reviewer declares `read`, `grep`, `find`, and `ls` and the host confirms only `read` and `ls`
- **THEN** the launch fails before child execution and names `grep` and `find` as missing

#### Scenario: Host capability discovery is unavailable
- **WHEN** neither configured-tool discovery nor active-tool discovery confirms any declared native repository-inspection tool
- **THEN** the reviewer launch fails before child execution with the same missing-tool contract error

### Requirement: Preserve tool isolation
The system SHALL use host capability discovery only to confirm declared native tool names. It MUST NOT grant undeclared tools, infer extension providers, bypass capability ceilings or exclusions, or add mutation-capable tools.

#### Scenario: Active mutation tools are not inferred
- **WHEN** a read-only reviewer declares `read`, `grep`, `find`, and `ls` and the host also reports `bash`, `edit`, and `write`
- **THEN** the reviewer receives only its declared read-only repository tools and any separately declared coordination tool

#### Scenario: Non-core tool names retain runtime validation
- **WHEN** a child declares a non-core tool name
- **THEN** host core-tool discovery does not remove or provide that name, and child runtime registration remains responsible for validating it
