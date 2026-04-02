## Why

The repository's spec corpus defines `/ultraplan` as a first-class remote planning workflow, but the current codebase does not implement that behavior and still appears to treat it as a gated or missing path. We need an OpenSpec change to align the core build with the documented product contract so ultraplan planning is designed into the main command/build flow rather than left behind a feature flag.

## What Changes

- Add a core `/ultraplan` planning workflow that launches a remote planning session, waits for approved plan-mode exit, and returns the approved plan to the local session.
- Remove the assumption that ultraplan is hidden behind a build-time feature gate; define the core-build behavior and any remaining access restrictions explicitly at the product/spec level.
- Define the remote polling, approval, rejection, teleport-back, and timeout semantics required for ultraplan sessions.
- Define keyword-trigger detection and pre-expansion input handling needed to preserve ultraplan intent before pasted-text expansion obscures the original user message.
- Define the constants and command/type surface required to tag ultraplan messages and preserve pre-expansion command input.
- Verify and document integration points with existing teleport and plan-mode infrastructure rather than re-specifying separate remote-control machinery.

## Capabilities

### New Capabilities
- `ultraplan-core-planning`: Core `/ultraplan` command behavior, remote-session approval polling, teleport-back handling, keyword detection, and plan-mode handoff semantics.

### Modified Capabilities
- None.

## Impact

- Affected specs: `spec/02_commands.md`, `spec/10_utils.md`, and `spec/12_constants_types.md`
- Affected implementation areas likely include slash command registration, remote session/teleport integration, plan-mode tool handling, prompt input preprocessing, and shared constants/types
- Affected systems: core build/command surface, remote planning flow, and OpenSpec coverage for ultraplan behavior
- No dependency or API surface changes are proposed at this stage; this proposal establishes the contract that later design and tasks will refine
