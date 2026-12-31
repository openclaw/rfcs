---
title: Host-Owned Process Execution Policy and External Authorization
authors:
  - Ben
  - Vincent
created: 2026-09-15
last_updated: 2026-12-31
status: accepted
issue: https://github.com/openclaw/openclaw/issues/236694
rfc_pr: https://github.com/openclaw/rfcs/pull/73
---

# Proposal: Host-Owned Process Execution Policy and External Authorization

## Summary

Let operators plug software, agent, or hardware checks into OpenClaw's existing
command approval system (`process.exec`) using three simple roles — `observe`,
`restrict`, and `authorize` — all handled inside `ExecApprovalManager` under
one clear rule: **the strictest answer wins**. OpenClaw locks the exact command
details, manages prompts and timers, runs a final check right before launch,
returns a standard UUID tracking ID (`decisionRef`) in responses and
`exec_audit` logs for end-to-end auditing, and starts the process. The rollout
is staggered from lowest risk to highest risk: **Phase A** reaches a working
external verifier demo (such as an external approval app or hardware verifier)
with its own policy status card in Control UI on Gateway
local with **zero database schema changes and zero changes to Codex**, while
**Phase B** adds reusable approval storage, `sandbox`/`node` rewiring, and
Codex rewiring only after the baseline is proven.

## Motivation

RFC 0011 covers approvals created by a plugin inside `before_tool_call` and
rightly stops plugins from approving core shell commands. That keeps core
execution safe, but leaves two real gaps:

1. **Adding stricter rules to default modes.** Operators want software rules,
   production freezes, compliance checks, or risk reviewers that still run in
   default `auto` (`workspace`), allowlisted, saved-approval, `elevated`, or
   `full` modes without inventing new permission modes. Today, `before_tool_call`
   runs on raw text *before* OpenClaw parses the command, checks files on disk,
   or runs `exec-auto-reviewer`. That causes double prompts, silently drops a
   second plugin's approval request in `src/plugins/trusted-tool-policy.ts`,
   and skips checks on allowlisted, auto-approved, `elevated`, or Codex
   read-only paths.
2. **Handing off sign-off to an external system, hardware device, or agent.**
   Software, agent, or hardware verifiers (such as a hardware key/device,
   wallet, passkey, enterprise policy service, or separate reviewing agent)
   need their own external sign-off before a command runs — outside OpenClaw's
   normal "Allow" button — with optional reusable approvals later so users are
   not prompted repeatedly. Showing an ordinary prompt does not work: someone
   could click "Allow" first, and the verifier could not tie its sign-off to
   the exact command that actually ran.

Earlier exploration in `openclaw/openclaw#97152` showed how to keep this narrow,
auditable, and safe:

- build directly inside OpenClaw's existing `ExecApprovalManager`,
  `registerTrustedToolPolicy`, `planShellAuthorization`, `tree-sitter-bash`
  runtime, and Codex `nativeHookRelay` instead of inventing parallel systems;
- cover one action only: running a process (`process.exec`);
- stagger delivery so low-risk Gateway local + a working external verifier demo
  land first, and higher-risk pieces (new DB table, `sandbox`/`node`, Codex) land
  afterward;
- never weaken or alter Codex's existing security boundaries;
- keep proofs, signatures, and secrets outside OpenClaw core;
- split content-hashed scheduled script publishing into its own follow-up RFC
  open for discussion.

## Already Shipped and Complementary

Most of the foundation is already live on OpenClaw `main` (verified at
`77ffc8f4bdd2`). This proposal reuses it directly instead of rebuilding:

| What exists | Already on `main` | How RFC 0038 reuses it |
| --- | --- | --- |
| One approval manager | `ExecApprovalManager` already runs `exec`, `plugin`, and `system-agent` approvals (`src/gateway/exec-approval-manager.ts`, `src/gateway/server-aux-handlers.ts`) | Add RFC 0011 external sign-off enforcement directly inside `ExecApprovalManager` — no second approval system. |
| Shell & AST parsers | `planShellAuthorization`, `prepareSystemRunMutableFileBinding`, and the `tree-sitter-bash` runtime (`src/infra/command-explainer/tree-sitter-runtime.ts`, already used by `exec-control-command-guard.ts`) | Reuse existing shell and `tree-sitter-bash` parsing for the 3-level command lock (`exact`, `command-only`, `dynamic`) and structured risk flags — no brittle regex parser. |
| Reusable approval hooks | `ExecApprovalManager` supports `resolveStandingGrantMint` for cron (`operator_approval_standing_grants`) and placement grants | Keep existing cron and placement tables **100% untouched**; plug one small additive table (`operator_approval_verifier_grants`) in Phase B (Step 3) so Phase A has zero DB changes. |
| Trusted policy opt-in | `registerTrustedToolPolicy` + `contracts.trustedToolPolicies` (currently zero production callers) | Fix the verified silent-drop bug and extend this registration instead of creating a fifth policy API. |
| External handoff display fields | `externalResolution` parsing already exists in `plugin-approvals.ts` and `approval-presentation.ts` (`ui/` does not render it yet) | Reuse `externalResolution` on Control UI's existing approval card to show policy name + external status + Cancel/Deny only (never a second approval UI). |
| Turn-timer pause & activity log | `observeAgentRunApprovalWait` (`src/agents/agent-run-approval-wait.ts`) and `exec_audit` events | Add a dedicated `"waiting-policy"` pause phase (without flashing fake approval UI) and log standard UUID `decisionRef` entries to `exec_audit`. |
| Codex `PreToolUse` hook relay | `extensions/codex/src/app-server/native-hook-relay.ts` + `approval-bridge.ts` (`toolUseId` dedupe) | Rewire Codex in Phase B (Step 5) without changing Codex's existing security boundaries, raising `hookTimeoutSec` above its 10-second default. |

## Goals

- Keep one approval manager (`ExecApprovalManager`) for status, timers,
  cancellations, and final decisions.
- Reach a **low-risk external verifier demo baseline (Phase A)** on Gateway
  local with its own policy visible in Control UI and **zero DB migrations**.
- Give operators three clear roles for `process.exec` plugins: `observe`,
  `restrict`, and `authorize`.
- Combine multiple policies under one rule — **strictest answer wins** — so
  stacked plugins never drop each other and never show two prompts for one
  command.
- Use a standard **UUID (RFC 9562 — UUIDv7 recommended, UUIDv4 accepted)** for
  `decisionRef`, returned in the approval/execution response and written to
  `exec_audit` for true end-to-end auditing.
- Classify every command cleanly (`exact`, `command-only`, `dynamic`) using
  existing shell + `tree-sitter-bash` parsing so everyday pipes work while
  scripts on disk are hashed and risky chains are flagged.
- Keep sign-off on the external system/device/agent: OpenClaw's UI shows only a
  status and Cancel/Deny card while waiting (and shows nothing when an external
  agent/verifier approves immediately).
- Keep built-in OpenClaw safety denials final and preserve Codex's existing
  security boundaries untouched.
- Support both blocking in-turn waits and async `/approve` background followups
  cleanly, and pause turn timers on slow checks via a dedicated
  `"waiting-policy"` phase.
- Leave existing cron and placement workloads unharmed, and change nothing when
  no policies are configured.
- Never save raw proofs, signatures, wallet IDs, secret env values, or raw
  stdin inside OpenClaw.

## Non-Goals

- A catch-all API that lets one plugin approve another plugin's prompt or any
  arbitrary OpenClaw prompt.
- A universal list of actions claiming coverage across every tool and harness.
- Letting any plugin loosen sandbox, exec, or built-in safety denials, or
  altering Codex's existing `homeScope` security boundary.
- Building a second sign-off UI inside OpenClaw (external sign-off happens on
  the external device, app, or agent).
- Verifying or storing cryptographic proofs inside OpenClaw core.
- Modifying existing `operator_approval_standing_grants` (cron) or placement
  grant tables.
- Adding new OpenClaw permission modes (keep `guarded`, `auto` / `workspace`,
  and `full`).
- Covering Codex session permission prompts (`item/permissions/requestApproval`),
  file edits (`fileChange`), or network-only requests without a command.
- Covering SSH workers (which do not support command review yet) or ACP in this
  rollout.
- Publishing content-hashed (SHA-256) immutable scripts for scheduled
  automations — intentionally split into its own follow-up RFC open for
  discussion.

## Proposal

### Three roles and the "strictest answer wins" rule

Operators assign one explicit role to each enabled `process.exec` plugin. A
plugin cannot choose or upgrade its own role.

| Role | What it is for | Max plugins | Possible answers | Can loosen a decision? | Can stop a command? |
| --- | --- | --- | --- | --- | --- |
| `observe` | Activity logs, security logs, dry-run testing via `exec_audit` | Unlimited | Read-only listener | No | Never (runs in the background) |
| `restrict` | Stricter software, agent, or hardware rules (prod freezes, risk checks) | Multiple | `abstain`, `ask`, `deny` | Never | Yes — by returning `ask` or `deny` (or on timeout/error) |
| `authorize` | External verifier (hardware device/key, wallet, passkey, enterprise service, reviewing agent) | **1** (checked at startup) | `abstain`, `covered` (Step 3+), `require-external-verification`, `deny` | Never over built-in denials | Yes — requires external sign-off (or valid reusable approval in Step 3+) |

All answers combine under one rule — **strictest answer wins**:

1. **Priority order:** `deny`, then `require-external-verification`, then
   `ask`, then `allow`. (`abstain` means "no opinion" and changes nothing.)
2. **Built-in denials stop immediately:** If OpenClaw's own safety rules reject
   the command, it stops right there and no policy plugins run (an `exec_audit`
   entry is still logged for `observe`).
3. **`authorize` runs before default auto-review:** When an `authorize`
   verifier is configured, it checks the locked command first so a valid
   reusable approval (`covered`) or automated external decision is not delayed
   or randomly rejected by default auto-review.
   - `deny` stops the command right away.
   - `abstain` ("not my scope") falls through to OpenClaw's normal rules and
     auto-reviewer.
   - `covered` or `require-external-verification` passes to any enabled
     `restrict` plugins next.
4. **`restrict` plugins always get a final tighten-only pass:** Every enabled
   `restrict` plugin sees the locked command and proposed outcome — including
   allowlisted, saved-approval, `elevated`, `full`, auto-reviewed, and
   `authorize`-covered commands.
   - Any `deny` blocks the command immediately.
   - Multiple `restrict` plugins returning `ask` merge all their reasons into
     **one** prompt — fixing the verified silent-drop bug in
     `src/plugins/trusted-tool-policy.ts` and stopping double prompts.
   - If `authorize` required external sign-off and `restrict` returns `ask`,
     external sign-off stays active with the `restrict` reason attached; if
     `restrict` returns `deny`, the command blocks immediately without starting
     the external sign-off.
5. **Only one `authorize` plugin:** OpenClaw rejects configs that list two
   `authorize` plugins for `process.exec`.

### External handoff UX (no second sign-off UI)

When an `authorize` plugin hands off verification to an external system
(hardware device, wallet app, enterprise service, or reviewing agent):

- **The sign-off happens on the external system, not inside OpenClaw.**
- **Fast automated / agent / `covered` decisions show no UI card at all.** If
  an external reviewing agent or saved approval finishes immediately, the
  command proceeds cleanly with no popup.
- **Interactive waits show a read-only status + cancel card only:** When
  OpenClaw is waiting on an interactive external sign-off (such as approving in
  an external approval app or tapping a hardware device), Control UI reuses the
  existing approval card via `externalResolution` to display:
  - the policy name and external verifier label (e.g., `"Acme Approval App —
    prod-signoff"`),
  - the standard UUID tracking ID (`decisionRef`),
  - normal "Allow" buttons **hidden and disabled** (both in UI and RPC),
  - only **Deny / Cancel** clickable as an emergency stop so the user is never
    staring at a frozen turn.

![](0038/control-ui-mockup.png)

**Figure 1.** OpenClaw Control UI chat thread (`.chat-inline-approval`) during an external verifier check using a test **Acme Approval App** policy: read-only `git status` completes under `observe`, while `python3 scripts/deploy-release.py` pauses in OpenClaw's existing approval card showing `acme-approvals / prod-signoff (authorize)`, exact file lock hash, RFC 9562 UUID `decisionRef`, and only **Deny** active (normal Allow buttons omitted via `allowedDecisions: ["deny"]`).

![](0038/control-ui-approve-page.png)

**Figure 2.** OpenClaw's existing standalone `/approve/:id` review page (`<openclaw-approval-page>`) for the same **Acme Approval App** request, showing the warning notice, locked command, metadata rows (`Host`, `Policy`, `External verifier`, `Command lock`, `Decision ref`, `Proofs stored: None`), and only **Deny** active.

![](0038/control-ui-approvals-page.png)

**Figure 3.** OpenClaw's existing `/settings/approvals` page (`<openclaw-approvals-page>`) with a `Process execution policies` section (showing the test `acme-approvals / prod-signoff (authorize)` policy alongside `restrict` and `observe` policies) above untouched cron `Standing grants` and expandable `Approval history` linked by RFC 9562 UUID `decisionRef`.

### Standard UUID `decisionRef` for real auditing

Every `authorize` outcome (`require-external-verification` completion or
`covered`) carries a standard **UUID (RFC 9562 — UUIDv7 recommended for
time-ordered logs, UUIDv4 accepted)** as `decisionRef`:

- **Strictly validated as a UUID** at the OpenClaw boundary — preventing raw
  proofs, signatures, wallet IDs, or arbitrary blobs from ever entering core.
- **Returned in the execution/approval response** (so callers, UIs, and
  external tools immediately get the exact audit handle).
- **Logged and retained with `exec_audit`** (alongside `subjectDigest`,
  `bindingLevel`, plugin ID, and final decision) so operators can match
  OpenClaw's response, `exec_audit` logs, and the external verifier's private
  receipts 1-to-1.

### Before and after flowcharts

#### Flowchart 1 — Before (Current State)

```mermaid
flowchart TD
  Start["Agent wants to run a command"] --> Path{"Which runner?"}

  subgraph Gateway["Today: OpenClaw exec (Gateway / sandbox / node)"]
    direction TB
    G1["Pre-tool hooks run on raw command text"]
    G2{"Hook asks for approval?"}
    G3["Plugin prompt #1 - 2nd policy silently dropped"]
    G4["Host check: elevated+full, sandbox, and node skip Gateway policy"]
    G6["Auto-reviewer checks command"]
    G7["Exec prompt #2 - possible double prompt; askFallback=full runs on timeout"]
    G8["Run command"]
    G9["Blocked"]

    G1 -->|"block"| G9
    G1 --> G2
    G2 -->|"yes"| G3
    G3 -->|"approved"| G4
    G3 -->|"denied"| G9
    G2 -->|"no"| G4
    G4 -->|"built-in deny"| G9
    G4 -->|"allowlist, saved, elevated+full, or sandbox"| G8
    G4 -->|"auto-review mode"| G6
    G4 -->|"ask mode"| G7
    G6 -->|"allow once"| G8
    G6 -->|"deny"| G9
    G6 -->|"ask"| G7
    G7 -->|"approved or askFallback=full"| G8
    G7 -->|"denied or expired"| G9
  end

  subgraph Codex["Today: Codex app-server"]
    direction TB
    C1{"Codex internal setting"}
    C2["Codex runs directly - full, auto, or untrusted read-only commands skip OpenClaw"]
    C3["Codex asks OpenClaw - PreToolUse hook defaults to 10s timeout"]
    C4["Bridge runs pre-tool hooks and plugin prompt"]
    C5["Return accept or decline to Codex"]

    C1 -->|"skipped by Codex"| C2
    C1 -->|"asks OpenClaw"| C3
    C3 --> C4
    C4 --> C5
  end

  Path -->|"Gateway / sandbox / node"| G1
  Path -->|"Codex harness"| C1
```

#### Flowchart 2 — After (Unified Flow — Staggered Phase A Baseline -> Phase B Expansion)

```mermaid
flowchart TD
  subgraph S1["1. Entry points and 3-level command lock (shell + tree-sitter-bash)"]
    direction TB
    A1["Phase A: Gateway local (incl. elevated/full) | Phase B: sandbox, node, Codex PreToolUse + bridge"]
    A2["Built-in safety checks and sanitized spawn environment"]
    A3["Lock command snapshot and hash - level: exact, command-only, or dynamic + risk flags"]

    A1 --> A2
    A2 -->|"ok to continue"| A3
  end

  subgraph S2["2. Run policies (waiting-policy pauses turn timer) and pick strictest answer"]
    direction TB
    B1{"External verifier enabled? - role: authorize, max 1"}
    B2["External verifier checks locked command - dynamic blocked; allow-always needs exact"]
    B3["Normal OpenClaw rules and auto-reviewer"]
    B4["Enabled restrict plugins check command, binding level, and proposed outcome"]
    B5["Strictest answer wins: deny, external sign-off, ask, allow"]

    B1 -->|"yes"| B2
    B1 -->|"no"| B3
    B2 -->|"abstain"| B3
    B2 -->|"saved approval or external sign-off"| B4
    B3 -->|"allow or ask"| B4
    B4 -->|"abstain, ask, or deny - timeout or error blocks"| B5
  end

  subgraph S3["3. Hand off or prompt, final check, run, and audit (UUID decisionRef)"]
    direction TB
    C1["External handoff (status + Cancel/Deny card in UI while waiting; no card if instant) OR single human prompt"]
    C2["Final check right before launch (no pause) - hash, files, loaded plugin, active turn OR async approval lease"]
    C3["Run locked command and return UUID decisionRef in response"]
    C4["Blocked"]
    C5["Activity log exec_audit - observe plugins get command hash, binding level, UUID decisionRef, and final decision"]

    C1 -->|"approved or external sign-off"| C2
    C1 -->|"denied, cancelled, or expired"| C4
    C2 -->|"still matches"| C3
    C2 -->|"changed, reloaded, or stale"| C4
    C3 -.-> C5
    C4 -.-> C5
  end

  A2 -->|"built-in deny or unhooked runner"| C4
  A3 --> B1
  B2 -->|"deny or dynamic blocked"| C4
  B3 -->|"deny"| C4
  B5 -->|"deny"| C4
  B5 -->|"ask or external sign-off"| C1
  B5 -->|"allow or saved approval"| C2
```

### 3-level command lock (with existing `tree-sitter-bash`)

Empirical testing on `origin/main` (`77ffc8f4bdd2`) proved two real issues:
`prepareSystemRunMutableFileBinding` rejects everyday pipes like
`git log -n 5 | head -n 3` even though `planShellAuthorization` parses them
cleanly, and an ambient `BASH_ENV` variable blocks every command unless checked
against the sanitized spawn environment. Meanwhile, OpenClaw already ships a
bounded `tree-sitter-bash` WASM runtime
(`src/infra/command-explainer/tree-sitter-runtime.ts`, used by
`src/infra/exec-control-command-guard.ts`).

Combining `planShellAuthorization` + `prepareSystemRunMutableFileBinding` +
`tree-sitter-bash` over the **sanitized spawn environment** classifies every
command cleanly into three levels with structured `riskSignals`:

| Binding level | What it means | Verified examples | `restrict` (default `requireExactBinding: false`) | `authorize` (`allow-once`) | `authorize` (`allow-always`, Step 3) |
| --- | --- | --- | --- | --- | --- |
| **`exact`** | Simple command or chain; every binary and script file on disk hashed | `ls -la`, `python3 task.py`, `ls && pwd` | Runs normally | Allowed | Allowed |
| **`command-only`** | Literal pipe parsed cleanly via shell + `tree-sitter-bash` AST, no shell reading the pipe, no unpinned scripts on disk; command + folder + env hash locked | `git log -n 5 \| head -n 3`, `grep -rn foo . \| wc -l` | Runs normally (never breaks everyday pipes) | Allowed | **Blocked** (reusable approvals need `exact`) |
| **`dynamic`** | Shell expansions, `cd` + commands, piping into a shell, active `BASH_ENV`/`ENV`, or unresolved scripts | `echo $(date)`, `cd sub && ./run.sh`, `curl ... \| sh` | Runs with `bindingLevel: "dynamic"` + `riskSignals` (auto-blocks only if operator sets `requireExactBinding: true`) | **Blocked** (asks agent to simplify) | **Blocked** |

### Rules and limits on `restrict` plugins

- **Where `restrict` CAN run:** Gateway local (including `elevated` and `full`)
  in Phase A; `sandbox`, `node` (`PreparedNodeRun`), and rewired Codex in Phase
  B — across every non-denied path.
- **Where `restrict` CANNOT run:** Never after a built-in OpenClaw safety
  denial; never on Codex `item/permissions/requestApproval`, `fileChange`,
  commandless/network-only requests, SSH workers, or ACP.
- **What `restrict` CANNOT do:** Only returns `abstain`, `ask`, or `deny` (no
  `allow`, no `covered`, no editing commands/args/env); requires both
  `contracts.trustedToolPolicies` and explicit `tools.exec.policies` config;
  cannot open prompts directly or call tools; never receives raw secret env
  values or raw stdin; reason strings are trimmed/cleaned for display only;
  **blocks by default** on missing/unloaded/reloaded plugin, timeout, error, or
  invalid output.

### Registration, configuration, and data shapes

OpenClaw extends existing `api.registerTrustedToolPolicy(...)` (currently zero
production callers) with `target: "process.exec"`. Operator config lives under
`tools.exec.policies` (keeping `approvals.exec` for notification routing):

```json5
// Example config shape (not live syntax yet)
{
  tools: {
    exec: {
      mode: "auto",
      policies: [
        { plugin: "deploy-policy", policy: "prod-freeze", role: "restrict", requireExactBinding: false, timeoutMs: 15000 },
        { plugin: "acme-approvals", policy: "prod-signoff", role: "authorize", timeoutMs: 60000 },
        { plugin: "audit-logger", policy: "exec-audit", role: "observe" },
      ],
    },
  },
}
```

Locked command snapshot (`subjectDigest` computed by OpenClaw, never trusted
from a plugin) and verifier answer union:

```ts
type ProcessExecutionSubjectV1 = {
  version: 1;
  capability: "process.exec";
  requestId: string;
  runId: string;
  agentId?: string;
  sessionKey?: string;
  origin: {
    adapter: "gateway-exec" | "gateway-sandbox" | "gateway-node" | "codex-app-server";
    toolCallId?: string;
  };
  process:
    | { invocation: "argv"; argv: string[] }
    | { invocation: "shell"; shell: string; command: string };
  cwd?: string;
  bindingLevel: "exact" | "command-only" | "dynamic";
  riskSignals: {
    hasPipeline: boolean;
    hasCwdChange: boolean;
    hasDynamicExpansion: boolean;
    hasInlineEval: boolean;
    hasScriptOperand: boolean;
    hasShellStartupEnv: boolean;
  };
  environment:
    | { mode: "inherit" | "replace"; names: string[]; valuesDigest: `sha256:${string}` }
    | { mode: "codex-managed" | "codex-user-inherited"; names?: string[]; valuesDigest?: `sha256:${string}` };
  stdin?: { bytes: number; digest: `sha256:${string}` };
  mutableFiles?: Array<{ path: string; digest: `sha256:${string}` }>;
  limits?: { timeoutMs: number; noOutputTimeoutMs?: number; maxOutputBytes?: number };
  subjectDigest: `sha256:${string}`;
};

type ProcessExecAuthorizeEvaluation =
  | { kind: "abstain" }
  | { kind: "deny"; reason?: string; decisionRef?: string } // RFC 9562 UUID
  | { kind: "covered"; grantAuthorizationId: string; decisionRef: string } // Step 3+; RFC 9562 UUID
  | {
      kind: "require-external-verification";
      label: string;
      decisionRef: string; // RFC 9562 UUID
      decisions: Array<"allow-once" | "allow-always">;
    };
```

### Timeouts, turn health, and final check right before launch

| Step / Role | Default | Max operator override | How turns stay healthy | On timeout |
| --- | --- | --- | --- | --- |
| `observe` (`exec_audit`) | Background (0 ms added) | N/A | Runs outside command path; zero delay | Logged/dropped; never blocks |
| `restrict` / `authorize` check (`evaluate`) | **15 seconds** per plugin | Up to **120 seconds (2 min)** per plugin; **120s combined cap** across all plugins | Cancels on `abortSignal`; emits dedicated `"waiting-policy"` phase to pause Gateway & Codex turn timers without flashing fake approval UI | **Blocks command** (names plugin ID + wait time) |
| External sign-off or human `ask` (`ExecApprovalManager`) | **120 seconds** (external) / exec default | Up to **600 seconds (10 min)** | Turn timer paused by `"waiting-approval"`; Codex `hookTimeoutSec` raised above 10s in Step 5 | **Blocks command** (`askFallback` never runs a policy-gated command on timeout) |

Right before starting the process — with **no pause in between** — OpenClaw
verifies loaded plugin instances unchanged, winning `ExecApprovalManager`
allow, exact `subjectDigest` match, files/folder unchanged, non-expiry, **and**:
- for **blocking in-turn waits:** active turn `signal` is still open;
- for **async `/approve` background followups (Telegram/Discord after turn
  ends):** Gateway approval lease (`assertCurrent`) is still valid and Gateway
  is not shutting down.

First final answer wins in every race.

### Staggered rollout: Phase A (External Verifier Demo Baseline) -> Phase B (High-Risk Expansion)

Delivery is intentionally staggered so the **lowest-risk work lands first** and
reaches a **real external verifier demo (such as an external approval app or
hardware verifier) with its own policy in Control UI** before any database
schema addition, multi-host rewiring, or Codex work starts.

#### Phase A — Baseline Minimum (External Verifier Demo Ready in UI — Low Risk, Zero DB Migrations)

- **Step 0 (PR 0) — RFC #73 acceptance & tracking issue (complete):** *(zero runtime risk)*
  RFC 0038 accepted and linked to `openclaw/openclaw#236694`; separate follow-up
  RFC for content-hashed (SHA-256) scheduled script publishing remains split out.
- **Step 1 (PR 1) — Gateway local `observe` + `restrict` foundation:** *(low risk — zero DB or UI changes)*
  - Fix the verified silent-drop bug in `src/plugins/trusted-tool-policy.ts`
    with the strictest-wins rule.
  - Build the 3-level locked command snapshot (`exact` / `command-only` /
    `dynamic` + `riskSignals`) over sanitized spawn env using
    `planShellAuthorization` + `prepareSystemRunMutableFileBinding` + existing
    `tree-sitter-bash` (`src/infra/command-explainer/tree-sitter-runtime.ts`).
  - Extend `registerTrustedToolPolicy` with `target: "process.exec"` and add
    `tools.exec.policies` (`observe` + `restrict`, `requireExactBinding`
    default `false`).
  - Rewire Gateway local (including `elevated`/`full`) through one shared gate;
    keep `askFallback: "full"` working when policies abstain and block on
    timeout when a policy required the prompt; add `"waiting-policy"` turn-timer
    pause; enrich `exec_audit` with `subjectDigest`, `bindingLevel`, and UUID
    `decisionRef`.
  - *Value right away:* operators can dry-run plugins in `observe` on live
    traffic before enabling blocking.
- **Step 2 (PR 2) — External Verifier Demo Milestone: `authorize` one-time sign-off (`allow-once`) + Control UI policy status card:** *(controlled risk — **zero DB schema changes**!)*
  - Enforce normal-Allow lockout inside `ExecApprovalManager` (`["deny"]` only
    over normal UI/RPC while external sign-off is pending).
  - Add single-use host-bound plugin callback enforcing RFC 9562 UUID
    `decisionRef` (returned in responses and logged in `exec_audit`).
  - Wire existing `externalResolution` display fields into **Control UI's
    existing approval card** so an external verifier (such as an external
    approval app or hardware verifier) shows its own policy name, external
    status, UUID `decisionRef`, and **Deny/Cancel** button (with no normal
    "Allow" button). Automated/instant external decisions show no card.
  - Enforce immediate final check right before launch across both blocking
    waits and async `/approve` background leases.
  - **Milestone after Step 2:** working end-to-end **external verifier demo
    with its own policy in Control UI** on Gateway local, with zero DB changes,
    zero Codex changes, and zero impact on existing cron/placement/sandbox/node
    workloads.

#### Phase B — Staggered Expansion (Higher-Risk Pieces After Baseline Is Proven)

- **Step 3 (PR 3) — Reusable approvals (`allow-always` / `covered`):** *(isolated DB risk)*
  Add one purely additive table (`operator_approval_verifier_grants` via
  `CREATE TABLE IF NOT EXISTS`, zero proofs) hooked into `ExecApprovalManager`'s
  `resolveStandingGrantMint` flow, strictly requiring `bindingLevel === "exact"`.
  Existing cron (`operator_approval_standing_grants`) and placement tables stay
  **100% untouched**.
- **Step 4 (PR 4) — Rewire `sandbox` and `node`:** *(isolated runner risk)*
  Plug `host: "sandbox"` (`bash-tools.exec-run.ts`) and `host: "node"`
  (`PreparedNodeRun` in `bash-tools.exec-host-node-phases.ts`) into the proven
  policy gate. SSH workers remain out of scope until they support command
  review.
- **Step 5 (PR 5) — Codex rewiring (`nativeHookRelay` `PreToolUse` + `approval-bridge.ts`):** *(highest external-runner risk — comes dead last)*
  - Plug `tools.exec.policies` into Codex's existing `PreToolUse` hook relay +
    `approval-bridge.ts` (`toolUseId` dedupe), raise `hookTimeoutSec` above its
    10-second default, wire Codex's turn-timer pause, and block startup when
    hooks cannot attach (`managed_hooks_only`, `pluginHarnessToolPolicyRestricted`,
    or unhooked remote Codex).
  - **Hard boundary rule:** **MUST NOT alter Codex's existing security
    boundaries or `homeScope` behavior.** `homeScope: "user"` + `authorize`
    (inherited user shell env) is explicitly flagged as follow-up work rather
    than changing Codex's existing boundary.
  - Codex `item/permissions/requestApproval`, `fileChange`, and
    commandless/network-only requests remain excluded.
- **Separate Follow-Up RFC (Open for Discussion):**
  Content-hashed (SHA-256) immutable script publishing for scheduled
  automations, kept completely separate from RFC 0038.

## Risks and Mitigations (Ordered by Rollout Stage)

| # | Stage | Risk | How we prevent it |
| --- | --- | --- | --- |
| 1 | Phase A (Step 1) | **Breaking everyday shell pipes or `BASH_ENV` hosts** (verified live on `main`) | Bind against sanitized spawn env and use 3-level lock (`exact`, `command-only`, `dynamic`) backed by existing `planShellAuthorization` + `tree-sitter-bash`; default `requireExactBinding: false`. |
| 2 | Phase A (Step 1) | **Bypass on `elevated`, `full`, or allowlists** | Rewire Gateway local (incl. `elevated`/`full`) through one shared gate right after built-in safety checks; keep `askFallback` working only when policies abstain. |
| 3 | Phase A (Step 1) | **Double prompts or silently dropped plugins** (verified live on `main`) | Evaluate once with strictest-wins, merge multiple `ask` reasons into one prompt, and reject >1 `authorize` plugin at startup. |
| 4 | Phase A (Step 1) | **`restrict` plugin loosening safety or self-activating** | Built-in denials stop first; TypeScript + runtime checks block invalid returns; no command/env edits; requires both `contracts.trustedToolPolicies` and explicit config. |
| 5 | Phase A (Step 1) | **Slow checks killing turns or flashing fake approval UI** | 15s default, 120s max override, **120s combined cap**, immediate `abortSignal` cancel, and dedicated `"waiting-policy"` timer-pause phase. |
| 6 | Phase A (Step 2) | **Normal "Allow" bypassing external sign-off** | `ExecApprovalManager` limits normal UI/RPC to `"deny"` during external sign-off; Control UI renders status + Cancel/Deny only; only the single-use plugin callback can approve. |
| 7 | Phase A (Step 2) | **Files or command changing between check and launch, or breaking async `/approve`** | Immediate final check right before launch (no pause) verifying hash, files, folder, loaded plugin, decision, and either active turn (blocking) or Gateway approval lease (async `/approve`). |
| 8 | Phase A (Step 2) | **Leaking secrets, proofs, or unaudited correlation IDs** | Only env names + values hash and stdin size + hash passed; core stores zero proofs/signatures/wallet IDs; `decisionRef` is strictly validated as RFC 9562 UUID, returned in responses, and logged to `exec_audit`. |
| 9 | Phase B (Step 3) | **Harming live cron or placement workloads, or replaying revoked grants** | Leave existing cron and placement tables 100% untouched; add one purely additive `operator_approval_verifier_grants` table; reusable `allow-always` requires `exact` binding; retries never revive closed grants. |
| 10 | Phase B (Step 4) | **`sandbox` or `node` silently skipping policies** | Rewire `host: "sandbox"` and `host: "node"` (`PreparedNodeRun`) into the proven gate in Step 4; block unwired SSH workers when a policy is active. |
| 11 | Phase B (Step 5) | **Codex skipping read-only commands or killing checks at 10s** (verified live on `main`) | Rewire via existing `nativeHookRelay` (`PreToolUse`) + `approval-bridge.ts` (`toolUseId` dedupe), raise `hookTimeoutSec` above 10s, wire Codex turn-timer pause, and block startup if hooks cannot attach. |
| 12 | Phase B (Step 5) | **Accidentally altering Codex's existing security boundaries (`homeScope: "user"`)** | Hard rule: never change Codex's existing `homeScope` or security boundaries; explicitly flag `homeScope: "user"` + `authorize` as follow-up work rather than loosening or altering Codex's boundary. |

## Prototype Evidence and Its Limits

### Early Gateway drills

The redacted drill logs under `./0038/evidence/` came from real local Gateway
runs (not mocks) and back up the core requirements:

| Drill | What happened |
| --- | --- |
| [Immutable one-time automation](./0038/evidence/immutable-once.json) | A real owner signature was verified from a cold read; editing the source file afterward did not change what ran; approval finished before the process ended. |
| [Scheduled standing-grant lifecycle](./0038/evidence/scheduled-standing.json) | Without approval, the run timed out without launching; one signature covered four runs (three without prompting again); revoking it survived a Gateway restart. |
| [Manual standing-grant reuse](./0038/evidence/manual-standing.json) | Two manual runs succeeded under one signature; the second created no prompt; tracking IDs matched across records. |

### Baseline checks verified on `origin/main` (`77ffc8f4bdd2`)

Direct probes on clean `origin/main` (`77ffc8f4bdd2`) verified:

- `prepareSystemRunMutableFileBinding` rejects `git log -n 5 | head -n 3` and
  `grep -rn foo . | wc -l` even though `planShellAuthorization` parses both
  cleanly (`planOk: true`), and ambient `BASH_ENV` blocks every command unless
  checked against the sanitized spawn env;
- OpenClaw already ships a bounded `tree-sitter-bash` WASM runtime
  (`src/infra/command-explainer/tree-sitter-runtime.ts`) usable for AST-level
  command classification;
- `runTrustedToolPolicies` currently returns only the first policy's
  `requireApproval` and silently drops the second policy;
- `approval-presentation.ts` already normalizes `externalResolution`, while
  `ui/` does not render it yet;
- `buildCodexNativeHookRelayConfig` generates `matcher: "(?i)^(?:Bash|exec)$"`
  with `async: false` and a 10-second default timeout (raisable via
  `hookTimeoutSec`), and `processNativeHookRelayInvocation` intercepts and
  denies read-only `Bash` (`cat ~/.ssh/id_rsa`) directly in `PreToolUse`.

These drills and probes verify baseline facts — they do **not** prove the new
runtime is implemented. This design RFC is accepted on the condition that every
item in `Validation` remains mandatory for the implementation PRs tracked in
`openclaw/openclaw#236694`.

## Validation

Implementation PRs must prove at least:

- **Step 1 (Gateway local `observe` + `restrict`):** nothing changes when
  unconfigured; Gateway local (incl. `elevated`/`full`) passes through the
  gate; built-in denials stop first; `askFallback: "full"` works when policies
  abstain and blocks when a policy required the prompt; stacked `ask` merges
  into one prompt; `deny` wins; invalid returns block; 3-level lock +
  `tree-sitter-bash` classifies simple/script (`exact`), literal pipe
  (`command-only`), and dynamic (`dynamic`) over sanitized spawn env;
  `requireExactBinding` defaults to `false`; `"waiting-policy"` pauses turn
  timers without flashing approval UI.
- **Step 2 (External verifier demo baseline — `allow-once` + Control UI):** normal
  UI/RPC "Allow" is blocked while external sign-off is pending while "Deny"
  works; Control UI renders the verifier's policy name, external label, UUID
  `decisionRef`, and Cancel/Deny button only (and renders no card for instant
  automated decisions); `decisionRef` rejects non-UUIDs, appears in responses,
  and persists in `exec_audit`; wrong plugin/run/approval/reloaded/repeated
  callbacks fail; blocking waits and async `/approve` followups both pass final
  pre-launch checks and block on hash/file/plugin/lease drift; zero DB schema
  changes; zero proofs or secrets in core.
- **Step 3 (Reusable approvals):** additive `operator_approval_verifier_grants`
  table leaves existing cron and placement grant tests green untouched;
  `allow-always` requires `exact` binding; `covered` skips repeat sign-offs and
  respects revocation across restarts.
- **Step 4 (`sandbox` + `node`):** `host: "sandbox"` and `host: "node"`
  (`PreparedNodeRun`) pass through the same gate; unwired SSH workers block
  when a policy is active.
- **Step 5 (Codex rewiring):** `PreToolUse` + `approval-bridge.ts` catches
  read-only, `auto`, and `full` Bash without double-checking (`toolUseId`
  dedupe), raises `hookTimeoutSec` above 10s, pauses Codex turn timers, blocks
  startup when hooks cannot attach, leaves existing Codex security boundaries
  and `homeScope` behavior untouched, and keeps `permissions` / `fileChange` /
  commandless requests excluded.

## Rationale

### Stagger Phase A (external verifier demo baseline) before Phase B (DB, `sandbox`/`node`, Codex)

Chosen. Getting a real external verifier demo working on Gateway local +
Control UI in Steps 1–2 requires **zero database schema changes and zero Codex
changes**, proves the end-to-end UX and security contract early, and keeps
higher-risk work (additive DB table, multi-host rewiring, Codex hooks) isolated
in Phase B.

### Standard RFC 9562 UUID for `decisionRef` returned in responses and `exec_audit`

Chosen. Unlike a free-form string, strict UUID validation guarantees no secrets
or proofs can leak into core while giving operators a real, auditable link
between OpenClaw responses, `exec_audit`, and external verifier logs.

### Combine existing shell binding with `tree-sitter-bash` instead of blocking all pipes

Chosen. Verified on `main` that `prepareSystemRunMutableFileBinding` rejects
everyday pipes (`git log | head`). Pairing it with OpenClaw's existing
`tree-sitter-bash` runtime keeps safe pipes working (with `requireExactBinding`
defaulting to `false`) while keeping reusable approvals strictly on `exact`.

### Preserve Codex's existing security boundaries untouched

Chosen. Altering Codex `homeScope` rules inside this RFC risks silently
breaking existing Codex security guarantees. Keeping Codex's boundary intact
and flagging `homeScope: "user"` + `authorize` as explicit follow-up work is
far safer.

### Split content-hashed scheduled script publishing into a separate RFC

Chosen. Keeping immutable SHA-256 script snapshots as its own open discussion
RFC avoids bloating RFC 0038 and lets both proposals move cleanly.

### Reject broad cross-harness resolver, brand-new policy API, and storing proofs in core

Rejected for simplicity and safety: extending `registerTrustedToolPolicy` (zero
current callers) and `ExecApprovalManager` avoids piling on parallel systems,
and keeping cryptographic proofs outside core protects verifier privacy.

## Unresolved questions

1. **Content-hashed (SHA-256) immutable script publishing for scheduled
   automations:** Separate follow-up RFC open for discussion after Phase A/B,
   freezing script bytes by hash when an automation is created.
2. **Codex `homeScope: "user"` + `authorize`:** Follow-up evaluation once Step
   5 lands, ensuring Codex's existing security boundaries are never weakened.
3. **Native mobile/desktop status cards (macOS / iOS / Telegram / Discord):**
   Follow the exact same `externalResolution` status + Cancel/Deny card pattern
   proven in Control UI during Step 2.
