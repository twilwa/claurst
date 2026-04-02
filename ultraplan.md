Agent Prompt: Implement /ultraplan Command
Implement the /ultraplan command and all of its supporting utilities for the Claude Code TypeScript codebase. Base all decisions on the spec files in spec/. Do not invent behaviour that is not described there.

1. Command file — src/commands/ultraplan.tsx
   Create a local-jsx slash command with the following characteristics:

Name: ultraplan
Syntax: /ultraplan [seed plan]
Description: Run an extended multi-agent planning session on Claude Code on the web (CCR). Explores the codebase, creates a comprehensive implementation plan, and enters plan-approval mode.
Feature gate: Guard the entire command registration behind the ULTRAPLAN bundle flag using feature('ULTRAPLAN') (build-time dead-code elimination). The command must also appear in INTERNAL_ONLY_COMMANDS so it only runs when USER_TYPE === 'ant'. 02_commands.md:1821-1848 02_commands.md:192-199 02_commands.md:215-230
Constants to define inside the file:

ULTRAPLAN_TIMEOUT_MS = 30 _ 60 _ 1000 (30 minutes)
CCR_TERMS_URL = 'https://code.claude.com/docs/en/claude-code-on-the-web' 02_commands.md:1831-1835
Model selection: Read the model from the GrowthBook config key tengu_ultraplan_model; fall back to ALL_MODEL_CONFIGS.opus46.firstParty. 02_commands.md:1837-1838

Execution flow (implement in order):

Call checkRemoteAgentEligibility(). If not eligible, return an error to the UI immediately.
Open a remote CCR session via teleportToRemote().
Send the ultraplan prompt. Source the prompt from ultraplan/prompt.txt (inlined at bundle time). For ANT builds, allow the ULTRAPLAN_PROMPT_FILE env var to override the file path.
Call pollForApprovedExitPlanMode(sessionId, ULTRAPLAN_TIMEOUT_MS, onPhaseChange, shouldStop) — see §2 below for its contract.
On approval: archive the remote session, update local app state, and transition the session to plan mode.
On receiving REMOTE_CONTROL_DISCONNECTED_MSG: fall back gracefully without throwing.
Include CCR_TERMS_URL in the rendered description for legal visibility. 02_commands.md:1839-1848 2. Polling utilities — src/utils/ultraplan/ccrSession.ts
Implement the following types and classes exactly as specified:

Types:

PollFailReason — union: 'terminated' | 'timeout_pending' | 'timeout_no_plan' | 'extract_marker_missing' | 'network_or_unknown' | 'stopped'
UltraplanPollError extends Error — carries reason: PollFailReason and rejectCount: number
ULTRAPLAN_TELEPORT_SENTINEL = '**ULTRAPLAN_TELEPORT_LOCAL**' — exported constant; the browser UI embeds this in the rejection feedback when the user clicks "teleport back to terminal"
ScanResult — discriminated union with kinds: 'approved' (carries plan: string), 'teleport' (carries plan: string), 'rejected' (carries id: string), 'pending', 'terminated' (carries subtype: string), 'unchanged'
UltraplanPhase — 'running' | 'needs_input' | 'plan_ready'
PollResult — { plan: string; rejectCount: number; executionTarget: 'local' | 'remote' } 10_utils.md:2113-2135
ExitPlanModeScanner class — pure stateful classifier over the CCR event stream:

get rejectCount(): number
get hasPendingPlan(): boolean — true when ExitPlanMode tool use has been emitted but no tool_result received yet
everSeenPending: boolean
ingest(newEvents: SDKMessage[]): ScanResult — tracks ExitPlanMode tool-use IDs and their corresponding tool_results; precedence order: approved > terminated > rejected > pending > unchanged 10_utils.md:2137-2147
pollForApprovedExitPlanMode function:

Signature: pollForApprovedExitPlanMode(sessionId: string, timeoutMs: number, onPhaseChange?: (phase: UltraplanPhase) => void, shouldStop?: () => boolean): Promise<PollResult>
Polls pollRemoteSessionEvents() every 3 seconds
Tolerates up to MAX_CONSECUTIVE_FAILURES = 5 consecutive transient network errors before throwing
Extracts plan text from tool_result.content using two markers:
"## Approved Plan:\n" or "## Approved Plan (edited by user):\n" → sets executionTarget: 'remote'
ULTRAPLAN_TELEPORT_SENTINEL + "\n" → sets executionTarget: 'local' 10_utils.md:2149-2167 3. Keyword detection — src/utils/ultraplan/keyword.ts
Implement keyword trigger detection for ultraplan / ultrareview in user input:

findUltraplanTriggerPositions(text: string): TriggerPosition[]
findUltrareviewTriggerPositions(text: string): TriggerPosition[]
hasUltraplanKeyword(text: string): boolean
hasUltrareviewKeyword(text: string): boolean
replaceUltraplanKeyword(text: string): string — replaces the first triggerable "ultraplan" with "plan" for the forwarded CCR prompt
Smart exclusion rules — do NOT trigger when the keyword is:

Inside paired delimiters: backticks, quotes, brackets, or braces
In a path or identifier context
Followed by ?
Inside a slash command
Apostrophe-aware: "let's ultraplan" must still trigger. 10_utils.md:2169-2182

4. XML tag constant — src/constants/xml.ts (or equivalent constants file)
   Add the exported constant:

ULTRAPLAN_TAG = 'ultraplan' — used to tag ultraplan mode messages 12_constants_types.md:924-927 5. QueuedCommand type update — src/types/command.ts
Ensure QueuedCommand includes the field:

preExpansionValue?: string — the value before [Pasted text #N] expansion; used for ultraplan keyword detection before paste expansion obscures the original text 12_constants_types.md:1838-1840 6. Teleport infrastructure (dependency check)
The command depends on teleportToRemote(options: TeleportOptions, root: Root): Promise<TeleportResult> from src/utils/teleport.tsx. Verify it exists and is importable; do not reimplement it. 10_utils.md:1620-1629

Key architectural constraints
ExitPlanModeV2Tool (ExitPlanMode) is disallowed for all subagents — it is main-thread-only. Do not register it in any subagent tool list.
The /ultraplan command's shouldDefer: true characteristic on ExitPlanModeV2Tool means the tool call blocks until the user approves in the TUI — do not skip this.
The polling system (ccrSession.ts) is entirely separate from the Bridge protocol polling — do not conflate the two. 02_commands.md:1821-1848 10_utils.md:2106-2110
Notes
The ULTRAPLAN bundle flag is a build-time feature() flag (Bun bundler), not a runtime GrowthBook or Statsig flag. The runtime model-selection (tengu_ultraplan_model) is a separate GrowthBook concern.
The entire utils/ultraplan/ directory is TypeScript-only — there is no Rust counterpart needed for this feature.
The **ULTRAPLAN_TELEPORT_LOCAL** sentinel is injected by the browser UI, not by the terminal; ccrSession.ts only reads it.
The README confirms the terminal polls every 3 seconds and the timeout is 30 minutes, matching the spec constants exactly
