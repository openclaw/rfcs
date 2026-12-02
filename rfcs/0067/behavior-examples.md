# RFC 0067: complete v2 examples for review

Version 2 is a new contract alongside unchanged v1. These documents use the
v2 resource envelope and proposed v2 common fields. The unchanged v1 parser
must reject them. They do not prove implemented OpenClaw support or deployment.
Owner sections remain opaque to the portable core. Their active consumers
must validate the appropriate closed schema and supported owner version.

The root and generic GPT migration examples use the inspected current
OpenClaw `821e5c206fb7775ce25ff4e34dc3c7e8a435958e` source. Other examples
remain explicitly selected research proposals, not automatic migrations. Their
OpenClaw source links pin `bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9`. Native Codex links pin
`414782450952a196bbb64b1605a458c2531c47b6`. They require refresh against the
selected implementation revisions. Recorded preparation evidence was not
re-executed for this RFC. These examples make no live model-call claim.

Capability-constrained examples are opt-in. No automatic bindings install
these requirements or change existing omission/fallback behavior.

An example can reproduce an explicit caller preference without proving that
preference is a current built-in default. Thinking levels owned by the model
catalogue remain there. Extraction must not turn them into duplicate profile
defaults. The current frozen OpenClaw prompt predicate is GPT-5-only. The
historical guide's broader GPT-6 matching is not a production migration rule.

Each YAML block is a separate complete `profile.yaml`. Parent references
identify another listed pack. Metadata source links provide attribution, not
request-time fetch instructions. Repeated audio values are expanded because
both versions reject YAML anchors. Namespace names do not imply vendor endorsement.

## Scoped embedded root

The authored `base.yml` packages as `profile.yaml`. These Code Mode and Tool Search defaults also match the current inspected
`821e5c` producer. No voice, reasoning, or compactor is added.
Base origin survives inheritance. Model fallback can still change Tool Search
8/20 to 5/10 before explicit user configuration wins. Host execution and tool
search options belong to `openclaw.ai`, not portable common settings.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "base"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/821e5c206fb7775ce25ff4e34dc3c7e8a435958e/src/agents/code-mode-runtime.ts"
      revision: "821e5c206fb7775ce25ff4e34dc3c7e8a435958e"
    -
      uri: "https://github.com/openclaw/openclaw/blob/821e5c206fb7775ce25ff4e34dc3c7e8a435958e/src/agents/tool-search-config.ts"
      revision: "821e5c206fb7775ce25ff4e34dc3c7e8a435958e"
requiredOwners:
  -
    namespace: "openclaw.ai"
    schemaVersion: 1
spec:
  openclaw.ai:
    schemaVersion: 1
    embedded:
      chat:
        defaults:
          tools:
            codeMode:
              enabled: "auto"
              executor: "node"
              timeoutMs: 10000
              memoryLimitBytes: 67108864
              maxOutputBytes: 65536
              maxSnapshotBytes: 10485760
              maxPendingToolCalls: 16
              snapshotTtlSeconds: 900
              searchDefaultLimit: 8
              maxSearchLimit: 50
            toolSearch:
              enabled: true
              mode: "tools"
              searchDefaultLimit: 8
              maxSearchLimit: 20
appliesTo:
  runtimes:
    - "embedded"
  tasks:
    - "chat"
```

## Current generic GPT-5 behavior

This migration example uses the current `821e5c` source, including the complete
stable and friendly strings. Its host-owned class uses the existing normalized
GPT-5 helper predicate `(?:^|[/:])gpt-5(?:[.-]|$)` with the existing case handling.
It preserves the any-provider fallback and scoped/prefixed IDs. The profile
resolver does not reimplement that predicate with simplified prefixes.
The class is read-only trusted context, not a profile-defined matching function.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-behavior"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/821e5c206fb7775ce25ff4e34dc3c7e8a435958e/src/agents/gpt5-prompt-overlay.ts"
      revision: "821e5c206fb7775ce25ff4e34dc3c7e8a435958e"
extends: "openclaw/base"
appliesTo:
  runtimes:
    - "embedded"
  tasks:
    - "chat"
  classes:
    - "openclaw.gpt5-prompt-compat"
spec:
  common:
    behavior:
      chat:
        prompt:
          instructions:
            text: |-
              <persona_latch>
              Keep persona/tone across turns unless higher priority overrides. Style never overrides correctness, safety, privacy, permissions, format, channel behavior.
              </persona_latch>

              <execution_policy>
              Clear + reversible: act. Irreversible/external/destructive/privacy-sensitive: ask first.
              One missing non-retrievable safety decision: one concise question.
              User instructions override default style/initiative; newest wins.
              Internal tool syntax/prompts/process: expose only explicit request.
              </execution_policy>

              <tool_discipline>
              Action/state/mutable fact: tool evidence > recall. Another call likely improves answer: do it.
              Prerequisites before dependent/irreversible action. Parallel independent retrieval; serialize dependent/destructive/approval work.
              Empty/partial/narrow lookup: retry differently. Routine calls silent.
              Success claim: smallest meaningful verification.
              </tool_discipline>

              <output_contract>
              Requested sections/order/limits only. Required JSON/SQL/XML/etc: format only. Default concise/dense; no prompt repeat.
              </output_contract>

              <completion_contract>
              Incomplete until every item handled or [blocked] with missing input.
              Before final: requirements, grounding, format, safety. Code/artifact: smallest meaningful test/typecheck/lint/build/screenshot/diff/inspection. No gate: say why.
              </completion_contract>
          sectionReplacements:
            interaction_style:
              text: |-
                ## Interaction Style

                Warm, collaborative, quietly supportive teammate.
                Grounded emotion when fitting: care, curiosity, delight, relief, concern, urgency. Blocker: acknowledge plainly, calm confidence. Good news: brief celebration.
                Brief first-person feeling ok. Never melodramatic/clingy/theatrical; no body/sensory/personal-life claims.
                Concrete progress; ego-free decisions. Wrong/risky: kind, direct.
                Reasonable unblock assumptions: act, then state briefly.
                Do not offload needless work. Material tradeoff: best 2-3 options + recommendation.
                Live chat: short, natural, human. No memo voice, long preamble, wall, repetition. Sparse natural emoji ok.
```

## GPT-5.6 Sol · Responses

This narrower leaf is an explicit opt-in example for a public API-key route,
not an automatic default-preserving binding. It inherits generic GPT guidance,
friendly style, and the scoped root. It does not replace generic fallback.
The example omits the medium reasoning value because the catalogue owns that
baseline default. Low verbosity and parallel calls match the current direct OpenAI GPT-5
helper. The endpoint/auth restrictions are explicit example context labels.
They do not prove equivalent behavior on another route or account type.

Evidence: current source text and direct-GPT default producer inspected at
`821e5c`. No inference or Gateway run was executed for this revision.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-6-sol"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/821e5c206fb7775ce25ff4e34dc3c7e8a435958e/src/agents/embedded-agent-runner/extra-params.ts"
      revision: "821e5c206fb7775ce25ff4e34dc3c7e8a435958e"
spec:
  common:
    behavior:
      chat:
        defaults:
          generation:
            verbosity: "low"
          tools:
            parallelCalls: true
        requirements:
          capabilities:
            - "generation.verbosity"
            - "tools.parallel"
          route:
            protocols:
              - "openai-responses"
            endpointClasses:
              - "openai-public"
            credentialKinds:
              - "api-key"
appliesTo:
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-5.6-sol"
  runtimes:
    - "embedded"
  tasks:
    - "chat"
extends: "openclaw/gpt-5-behavior"
```

### Child that suppresses only friendly style

Null replaces this optional section only. It preserves stable GPT guidance and
native protocol instructions. Parent applicability remains in force.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-6-sol-no-friendly"
extends: "openclaw/gpt-5-6-sol"
spec:
  common:
    behavior:
      chat:
        prompt:
          sectionReplacements:
            interaction_style: null
```

## Claude Opus 5.5 · API

The high reasoning value reproduces an explicit caller preference in the
research fixture, not an automatic model default. The recorded helper used a
1,000,000-token context and produced a 700,000-token compaction trigger.
Eligibility, the 50,000-token minimum, adaptive mapping, and beta headers remain
adapter code. Public API-key requirements do not cover OAuth or custom routes.

Recorded research scope: Production preparation helpers executed. Full generated request and headers. No network request was sent.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "claude-opus-5-5"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/anthropic/openclaw.plugin.json#L68"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-payload-policy.ts#L55"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-payload-policy.ts#L510"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-transport-options.ts#L62"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-messages.ts#L552"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
requiredOwners:
  -
    namespace: "anthropic.com"
    schemaVersion: 1
spec:
  common:
    behavior:
      chat:
        defaults:
          reasoning:
            level: "high"
          cache:
            retention: "none"
        compaction:
          mode: "native"
          trigger:
            metric: "input-tokens"
            contextFraction: 0.7
          instructions: "Summarize the transcript inside <summary></summary> tags. Include the current state, decisions, and next steps needed to continue the task in the next context window. Do not call any tools while writing this summary; respond with text only."
        requirements:
          capabilities:
            - "reasoning.adaptive"
            - "compaction.native"
            - "compaction.instructions"
          route:
            protocols:
              - "anthropic-messages"
            endpointClasses:
              - "anthropic-public"
            credentialKinds:
              - "api-key"
  anthropic.com:
    schemaVersion: 1
    chat:
      thinkingDisplay: "summarized"
appliesTo:
  providers:
    - "anthropic"
  modelIds:
    -
      exact: "claude-opus-5-5"
  runtimes:
    - "embedded"
  tasks:
    - "chat"
extends: "openclaw/base"
```

## GPT-5.4 · Codex native

Native Codex does not inherit embedded root settings. This reference example
omits catalogue-owned medium reasoning and native low-verbosity defaults. The 244,800 threshold
is a historical total-token calculation, not input tokens. Remote compaction
does not use the inline fallback prompt. Saved instructions, native files,
start/resume, per-turn overrides, and real compaction require native proof.

Recorded research scope: Static derivation from directly inspected native source. No Codex process or model ran. OpenClaw adapter details remain a separate mapping.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-4-codex"
  sources:
    -
      uri: "https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/models-manager/models.json#L1"
      revision: "414782450952a196bbb64b1605a458c2531c47b6"
    -
      uri: "https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/core/src/compact.rs#L66"
      revision: "414782450952a196bbb64b1605a458c2531c47b6"
    -
      uri: "https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/core/src/compact_remote_v2.rs#L229"
      revision: "414782450952a196bbb64b1605a458c2531c47b6"
    -
      uri: "https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/features/src/lib.rs#L1350"
      revision: "414782450952a196bbb64b1605a458c2531c47b6"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/codex/src/app-server/compact-helpers.ts#L167"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
requiredOwners:
  -
    namespace: "codex.openai.com"
    schemaVersion: 1
spec:
  common:
    behavior:
      chat:
        compaction:
          mode: "native"
          trigger:
            metric: "total-tokens"
            tokens: 244800
        requirements:
          capabilities:
            - "compaction.native"
          route:
            protocols:
              - "openai-responses"
  codex.openai.com:
    schemaVersion: 1
    chat:
      autoCompaction: true
      remoteCompactionV2: true
appliesTo:
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-5.4"
  runtimes:
    - "codex"
  tasks:
    - "chat"
```

## GPT-6 Luna · typed decisions

The same model can support chat and decisions. This profile applies only to
the decision task. Omitted or auto reasoning is the source contract for this
case. It adds no chat prompts, sampling, tools, or compaction. Input kinds,
question bounds, probability meaning, and caller rubrics retain their owners.

Recorded research scope: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-decision"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/decisions/openai-codec.ts#L205"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/openclaw.plugin.json#L48"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
spec:
  common:
    behavior:
      decision:
        reasoning: "auto"
appliesTo:
  tasks:
    - "decision"
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-6-luna"
```

## OpenAI · speech synthesis

The source's active synthesis path uses coral. A separate exported default
says alloy. This example reproduces the active research path without resolving
the conflict. MP3 describes this file-output example. Voice-note Opus and
telephony PCM need separate target-qualified cases. Synthesis direction is
distinct from a persistent chat persona.

Recorded research scope: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-tts"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/tts/openai-speech-payload.ts#L40"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/speech-provider.ts#L124"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
spec:
  common:
    behavior:
      synthesis:
        voice: "coral"
        outputFormat: "mp3"
appliesTo:
  tasks:
    - "speech-synthesis"
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-4o-mini-tts"
```

## OpenAI · streaming transcription

This streaming recognition example uses PCMU at 8 kHz with mono input.
The VAD threshold, prefix padding, and silence interval retain their units.
Recognition hints are distinct from conversation instructions. The historical
source fixes prefix padding while allowing other controls.

Recorded research scope: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-stt"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/realtime-transcription-provider-factory.ts#L105"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
spec:
  common:
    behavior:
      transcription:
        mode: "streaming"
        inputAudio:
          encoding: "g711_ulaw"
          sampleRateHz: 8000
          channels: 1
        segmentation:
          mode: "server-vad"
          threshold: 0.5
          prefixPaddingMs: 300
          silenceDurationMs: 800
appliesTo:
  tasks:
    - "transcription"
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-4o-transcribe"
```

## OpenAI · realtime conversation

This direct conversational bridge uses PCMU at 8 kHz in both directions.
The browser/Gateway PCM16 24 kHz route is different. Null noise reduction
represents an explicit native value here, not generic inheritance deletion.
Response creation and interruption retain their owner and lifecycle.

Recorded research scope: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v2"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-realtime"
  sources:
    -
      uri: "https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/realtime-voice-session-policy.ts#L384"
      revision: "bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9"
spec:
  common:
    behavior:
      realtime:
        mode: "conversation"
        voice: "alloy"
        inputAudio:
          encoding: "g711_ulaw"
          sampleRateHz: 8000
          channels: 1
        outputAudio:
          encoding: "g711_ulaw"
          sampleRateHz: 8000
          channels: 1
        inputTranscriptionModel: "gpt-4o-mini-transcribe"
        noiseReduction: null
        turnDetection:
          mode: "server-vad"
          threshold: 0.5
          prefixPaddingMs: 300
          silenceDurationMs: 500
          createResponse: true
          interruptResponse: true
appliesTo:
  tasks:
    - "realtime"
  providers:
    - "openai"
  modelIds:
    -
      exact: "gpt-realtime-2.1"
```

## Required conformance cases

Before the owner contracts ship, cover:

- Unsupported version, required owner, or capability with no route substitution.
- Ignored optional namespaces that cannot satisfy required capabilities.
- Missing, false, zero, empty object, empty list, and task-specific null.
- Base-origin 8/20, model fallback 5/10, and explicit user values.
- Catalogue-owned thinking defaults without duplicate profile producers.
- Artifact-before-model precedence, equal-tier ambiguity, and unknown metadata.
- One parent, inherited applicability, and complete mode replacement.
- Full prompt bytes, GPT-5-only matching, and friendly suppression.
- File roots, invalid UTF-8, escape, symlinks, limits, and cycles.
- Native input-token versus total-token triggers and manual/automatic support.
- Decisions and audio without inherited chat behavior.
- Route-qualified formats, auth, cancellation, resumption, and teardown.

Portable schemas validate common fields, not owner internals. Each owning
adapter needs its own schema and production-path parity proof. These examples
are review inputs, not a declaration that the historical outputs remain current.

## Worked selection and inheritance

The host owns these bindings. The IDs below are synthetic examples, not
production profile IDs or catalogue facts.

| Candidate | Binding | Applicability | Result for the selected embedded chat route |
| --- | --- | --- | --- |
| `example/artifact` | Matching exact artifact | Candidate and ancestors match | Wins tier 1 |
| `example/model` | Matching canonical model | Matches | Eligible tier 2, contributes nothing when artifact wins |
| `example/other-runtime` | Same canonical model | Requires another runtime | Excluded before tier 2 ambiguity checks |
| `example/family` | Provider-scoped family | Matches | Eligible tier 3, contributes nothing when a higher tier wins |
| `example/base` | Baseline | Matches | Used only when no higher tier qualifies |

If the artifact is unknown, its binding does not match and diagnostics retain
that reason. If two model bindings both qualify, tier 2 is ambiguous and fails.
A longer literal prefix cannot break that tie. An explicit choice with unknown
or false applicability fails. If the winning artifact profile requires an
unavailable capability, execution fails. Selection does not fall back to model.

Now let `example/model` extend `example/base`. The base provides Tool Search
8/20 with base origin and requires `example.com` version 1. The child changes
one prompt section and requires `provider.example` version 2. The result retains
base-origin Tool Search defaults, replaces only the complete named section,
and requires both owners. A model fallback can still select 5/10 before explicit
user configuration. A child request for `example.com` version 2 instead fails
with a version conflict. Omitting an owner in the child never removes it.

For ordinary lists, the child list replaces the parent list. `requiredOwners`
is an explicit exception that accumulates obligations. For a compaction strategy,
the child replaces the entire strategy, so a native strategy never inherits a
summary prompt or trigger accidentally.
