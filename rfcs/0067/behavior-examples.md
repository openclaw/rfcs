# RFC 0067: complete behavior examples for review

These documents demonstrate the RFC's proposed owner-section compatibility route.
They retain the current `agentprofiles.io/v1` envelope and empty `spec.common`.
Their owner fields are proposals, not implemented OpenClaw configuration.
Passing the portable schema proves only the envelope and opaque section shape.
It does not prove owner validation, resolution, runtime support, or deployment.

The target common-field layout remains subject to the RFC's compatibility and
independent-consumer decisions. The owner carrier is not a second permanent
source. Do not publish either form as an accepted extension before review.
Namespace names below identify proposed owners, not vendor endorsement.

These examples adapt the 2 December research inputs. OpenClaw source links pin
`bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9`. Native Codex links pin
`414782450952a196bbb64b1605a458c2531c47b6`. They require refresh against the
selected implementation revisions. The recorded preparation evidence was not
re-executed for this RFC. No live model call is claimed.

Each YAML block is a separate pack's complete `profile.yaml`. Parent references
identify another listed pack. Attribution links are prose because the current
v1 metadata schema does not support `sources`. Repeated audio values are
expanded because the current parser rejects YAML anchors.

## Scoped embedded root

The authored `base.yml` would package as `profile.yaml`. These are the research
Code Mode and Tool Search defaults. No voice, reasoning, or compactor is added.
Root origin must survive inheritance. Model fallback can still change Tool
Search 8/20 to 5/10 before explicit user configuration wins.

Sources: [Code Mode](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/agents/code-mode-runtime.ts#L96),
[Tool Search](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/agents/tool-search-config.ts#L5).

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "base"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    appliesTo:
      runtimes:
        - "embedded"
      tasks:
        - "chat"
    behavior:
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
```

## GPT-5.6 Sol · Responses

The complete GPT guidance remains one source. The friendly section remains
separate. Code Mode and Tool Search defaults inherit from the scoped root,
with base origin, rather than becoming authored leaf values. The source case
covers direct OpenAI. It does not establish equivalent defaults for every
provider carrying a GPT model. Native compaction here is a research candidate,
not a claim that all Responses routes support the same path.

Recorded evidence: Production preparation helpers executed. Full policy output and empty-input payload transformation fixture. No inference or Gateway run.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-6-sol"
spec:
  common: {}
  openai.com:
    schemaVersion: 1
    chat:
      store: true
  openclaw.ai:
    schemaVersion: 1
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
    behavior:
      chat:
        defaults:
          reasoning:
            level: "medium"
          generation:
            verbosity: "low"
          tools:
            parallelCalls: true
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
        compaction:
          mode: "native"
          trigger:
            metric: "input-tokens"
            contextFraction: 0.7
        requirements:
          capabilities:
            - "reasoning.effort"
            - "generation.verbosity"
            - "tools.parallel"
            - "prompt.contribution"
            - "compaction.native"
          route:
            protocols:
              - "openai-responses"
extends: "openclaw/base"
```

Source contracts: [extensions/openai/openclaw.plugin.json](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/openclaw.plugin.json#L219), [src/agents/gpt5-prompt-overlay.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/agents/gpt5-prompt-overlay.ts#L20), [src/agents/embedded-agent-runner/extra-params.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/agents/embedded-agent-runner/extra-params.ts#L227), [packages/ai/src/transports/openai-responses-payload-policy.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/openai-responses-payload-policy.ts#L164), [src/agents/model-thinking-default-core.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/agents/model-thinking-default-core.ts#L75).

### Child that suppresses only friendly style

The null replaces this optional section only. It does not remove the inherited
GPT guidance or native protocol instructions. Parent applicability remains in force.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-6-sol-no-friendly"
extends: "openclaw/gpt-5-6-sol"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    behavior:
      chat:
        prompt:
          sectionReplacements:
            interaction_style: null
```

## Claude Opus 5.5 · API

This records a high reasoning preference and native compaction with its full
instruction text. Public API-key route requirements do not cover OAuth,
gateways, or custom endpoints. The recorded helper used a 1,000,000-token
context and produced a 700,000-token trigger. Eligibility, the 50,000-token
minimum, native adaptation, and beta headers remain adapter code.

Recorded evidence: Production preparation helpers executed. Full generated request and headers. No network request was sent.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "claude-opus-5-5"
spec:
  common: {}
  anthropic.com:
    schemaVersion: 1
    chat:
      thinkingDisplay: "summarized"
  openclaw.ai:
    schemaVersion: 1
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
extends: "openclaw/base"
```

Source contracts: [extensions/anthropic/openclaw.plugin.json](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/anthropic/openclaw.plugin.json#L68), [packages/ai/src/transports/anthropic-payload-policy.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-payload-policy.ts#L55), [packages/ai/src/transports/anthropic-payload-policy.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-payload-policy.ts#L510), [packages/ai/src/transports/anthropic-transport-options.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-transport-options.ts#L62), [packages/ai/src/transports/anthropic-messages.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/packages/ai/src/transports/anthropic-messages.ts#L552).

## GPT-5.4 · Codex native

This is native Codex, so it does not inherit embedded root settings. The
244,800 threshold is a historical total-token calculation, not input tokens.
The remote compaction path does not use the local inline summary prompt.
Start/resume, saved instructions, native files, per-turn overrides, and native
compaction lifecycle still require source inspection and real-path proof.

Recorded evidence: Static derivation from directly inspected native source. No Codex process or model ran. OpenClaw adapter details remain a separate mapping.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "gpt-5-4-codex"
spec:
  common: {}
  openai.com:
    schemaVersion: 1
  codex.openai.com:
    schemaVersion: 1
    chat:
      autoCompaction: true
      remoteCompactionV2: true
  openclaw.ai:
    schemaVersion: 1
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
    behavior:
      chat:
        defaults:
          reasoning:
            level: "medium"
          generation:
            verbosity: "low"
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
```

Source contracts: [codex-rs/models-manager/models.json](https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/models-manager/models.json#L1), [codex-rs/core/src/compact.rs](https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/core/src/compact.rs#L66), [codex-rs/core/src/compact_remote_v2.rs](https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/core/src/compact_remote_v2.rs#L229), [codex-rs/features/src/lib.rs](https://github.com/openai/codex/blob/414782450952a196bbb64b1605a458c2531c47b6/codex-rs/features/src/lib.rs#L1350), [extensions/codex/src/app-server/compact-helpers.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/codex/src/app-server/compact-helpers.ts#L167).

## GPT-6 Luna · typed decisions

The same model can support chat and decisions. This profile applies only to
the decision task. Omitted or auto reasoning is the source contract for this
case. It adds no chat prompts, sampling, tools, or compaction. Input kinds,
question bounds, probability meaning, and caller rubrics stay with their owners.

Recorded evidence: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-decision"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    appliesTo:
      tasks:
        - "decision"
      providers:
        - "openai"
      modelIds:
        -
          exact: "gpt-6-luna"
    behavior:
      decision:
        reasoning: "auto"
```

Source contracts: [src/decisions/openai-codec.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/decisions/openai-codec.ts#L205), [extensions/openai/openclaw.plugin.json](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/openclaw.plugin.json#L48).

## OpenAI · speech synthesis

The source's active synthesis path uses coral. A separate exported default
says alloy. This example preserves the active research path without resolving
the conflict. MP3 describes this example's file output. Voice-note Opus and
telephony PCM require their own target-qualified cases. Delivery direction
must not become a persistent chat persona.

Recorded evidence: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-tts"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    appliesTo:
      tasks:
        - "speech-synthesis"
      providers:
        - "openai"
      modelIds:
        -
          exact: "gpt-4o-mini-tts"
    behavior:
      synthesis:
        voice: "coral"
        outputFormat: "mp3"
```

Source contracts: [src/tts/openai-speech-payload.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/src/tts/openai-speech-payload.ts#L40), [extensions/openai/speech-provider.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/speech-provider.ts#L124).

## OpenAI · streaming transcription

This streaming recognition example uses PCMU at 8 kHz with mono input.
The VAD threshold, prefix padding, and silence interval retain their units.
Language and recognition hints are distinct from conversation instructions.
The current source fixes prefix padding while allowing other controls.

Recorded evidence: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-stt"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    appliesTo:
      tasks:
        - "transcription"
      providers:
        - "openai"
      modelIds:
        -
          exact: "gpt-4o-transcribe"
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
```

Source contracts: [extensions/openai/realtime-transcription-provider-factory.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/realtime-transcription-provider-factory.ts#L105).

## OpenAI · realtime conversation

This direct conversational bridge uses PCMU at 8 kHz in both directions.
The browser/Gateway PCM16 24 kHz route is different. Null noise reduction is
an explicit native meaning here, not a generic inheritance deletion. Response
creation and interruption retain their existing owner and lifecycle.

Recorded evidence: Existing preparation function executed without a network connection. The YAML remains a proposal.

```yaml
apiVersion: "agentprofiles.io/v1"
kind: "AgentProfile"
metadata:
  namespace: "openclaw"
  name: "openai-realtime"
spec:
  common: {}
  openclaw.ai:
    schemaVersion: 1
    appliesTo:
      tasks:
        - "realtime"
      providers:
        - "openai"
      modelIds:
        -
          exact: "gpt-realtime-2.1"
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
```

Source contracts: [extensions/openai/realtime-voice-session-policy.ts](https://github.com/openclaw/openclaw/blob/bd3d7a65e1c1c6c481ad8a5101aeb3bfdac52bc9/extensions/openai/realtime-voice-session-policy.ts#L384).

## Required conformance cases

Before these owner contracts can ship, cover:

- Unsupported owner/version or required capability, with no route substitution.
- Missing, false, zero, empty object, empty list, and supported task-specific null.
- Base-origin 8/20, model fallback 5/10, then explicit user values.
- Exact-tier artifact/model ambiguity and unknown class/size metadata.
- One-parent inheritance, constraints from all ancestors, and mode replacement.
- Full prompt bytes and friendly suppression without deleting stable guidance.
- Parent-local file roots, invalid UTF-8, path escape, symlinks, size limits, cycles.
- Native input-token versus total-token triggers, automatic/manual support.
- Decision and audio tasks without inherited chat behavior.
- Route-qualified formats, auth branches, cancellation, resumption, and teardown.

The portable v1 schema intentionally does not validate these owner semantics.
The owning adapter needs a closed schema and production-path parity tests.
