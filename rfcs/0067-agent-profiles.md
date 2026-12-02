---
title: Agent Profiles for Model and Provider Behavior
authors:
  - osolmaz
  - vincentkoc
created: 2026-06-17
last_updated: 2026-12-02
status: accepted
issue: https://github.com/openclaw/openclaw/issues/204354
rfc_pr: https://github.com/openclaw/rfcs/pull/18
---

# Proposal: Agent Profiles for Model and Provider Behavior

## Summary

Extract model and provider execution behavior into validated Agent Profiles,
while preserving the selected model, route, account, runtime, and observable
behavior. A host selects one profile and resolves its explicit parent chain.
Profiles supply scoped defaults, complete prompt contributions, and typed task
behavior. Existing catalogues retain factual authority. Existing adapters retain
protocol translation, authorization, and lifecycle enforcement. This revision
expands the original Lean proposal to chat, decisions, synthesis, transcription,
and realtime operation. It does not publish a schema version or implement a runtime.

## Motivation

The June proposal addressed `experimental.localModelLean`, model-specific
prompts, and thinking defaults. Its distinction between identity, behavior,
drivers, and serving presets remains useful. The November revision clarified
pack materialization and preserved explicit Lean opt-outs.

Prompt text, tool presentation, generation defaults, compaction preferences,
and audio defaults now span multiple owners. Operators cannot inspect one
resolved explanation of their behavior. A boolean for local models cannot
represent these differences.

Extraction must preserve those differences. The same model name can identify
routes with different limits, native controls, and account availability.
A compact prompt is not a context compactor. Native runtimes retain their own
instruction and session lifecycles. Corrections to existing behavior remain
separate, explicitly reviewed changes.

## Goals

- Define deterministic resolution for already selected execution context.
- Preserve catalogue facts, explicit settings, prompt bytes, and native behavior.
- Represent each task without treating every operation as chat.
- Preserve complete instructions, their matching predicates, and cache placement.
- Retain field origin through inheritance, overrides, and adapter adjustment.
- Define bounded loading, validation, immutable snapshots, and actionable errors.
- Require parity and real-path proof before removing each old producer.
- Keep normative schemas in the Agent Profiles repository.
- Resolve compatibility before changing schema or protocol versions.

## Non-Goals

- Agent identities, personas, business objectives, or workspace configuration.
- Credentials, account selection, permissions, approvals, or tool authorization.
- A replacement catalogue, provider registry, or account discovery mechanism.
- Arbitrary payloads, command arguments, executable hooks, or prompt languages.
- Local engine tuning or a Serving Preset implementation.
- New distribution infrastructure or request-time downloads.
- Silent corrections to defaults, route support, or fallback behavior.
- Claims that research examples prove live inference or shipped support.

## Proposal

### 1. Version decision and current contract

Version 2 is a new contract alongside unchanged v1. Keep the existing v1
schemas, parser behavior, fixtures, documentation, and resource meaning intact.
A v1 document never acquires v2 semantics implicitly.

The normative owner is [agentprofiles/agentprofiles](https://github.com/agentprofiles/agentprofiles).
The inspected baseline is
[`7e60151883d145c55281c270a4465a84ab100cf4`](https://github.com/agentprofiles/agentprofiles/tree/7e60151883d145c55281c270a4465a84ab100cf4).
Its package declares `0.1.0`. Resource API versions, registry schema versions,
and npm package versions are distinct. Package metadata alone does not prove
an npm release or deployed site revision.

The current reference library parses and validates v1 resources and registries.
It does not load packs, read prompt files, resolve inheritance, or select
profiles at runtime. Do not describe those future capabilities as shipped.

The current [v1 specification](https://github.com/agentprofiles/agentprofiles/blob/7e60151883d145c55281c270a4465a84ab100cf4/docs/specification.md)
requires `spec.common` and permits only `systemPrompt` and `thinkingLevel`
inside it. Version 2 introduces optional common descriptors, task behavior,
applicability, and explicit requirements under its own schema. The v1 parser
continues to reject v2 documents and unknown v1 common fields.

| Contract | Version 1, unchanged | Version 2 |
| --- | --- | --- |
| Resource | `agentprofiles.io/v1` | `agentprofiles.io/v2` |
| Registry | `schemaVersion: 1` | `schemaVersion: 2` |
| Common section | Required, two existing fields | Optional descriptors and task-specific behavior |
| Selection | Artifact, model, family, size, fallback | Artifact, exact model/route, declared class/family, trusted size, baseline |
| Prompt source | Existing `systemPrompt` semantics | Complete contribution slots and explicit optional suppression |
| Owner sections | Opaque JSON objects | Opaque JSON objects with consumer-owned version contracts |
| YAML | No anchors or multiple documents | Same restriction |

Core types, schemas, and resolvers must not define consumer-specific fields.
Each new common field needs portable semantics across independent harnesses.
The same file cannot declare both v1 and v2 meanings. A migration produces a
new explicit v2 resource and reports changed selection or behavior before use.
Unsupported versions fail clearly instead of falling back to another schema.

Keep one authoritative location for each behavior field. Portable behavior
lives in common. OpenClaw tool execution and search controls stay in its owner
section. Do not maintain duplicate common and owner copies with hidden precedence.
This RFC authorizes no package release or runtime wire-protocol version change.

### 2. Ownership and factual authority

| Owner | Authority |
| --- | --- |
| Catalogue and capability registries | Identity, aliases, family, trusted size, limits, prices, availability, route capabilities |
| Host selection and configuration | Model, provider, endpoint, account, runtime, task, binding policy, explicit overrides |
| Profile | Scoped defaults, complete prompt sources, task settings, explicit requirements |
| Provider/runtime adapter | Encoding, clamping, omission, errors, retry, streaming, replay, lifecycle |
| Host authorization | Actual tools, permissions, approvals, workspace access, external effects |
| Serving owner | Local deployment, engine flags, hardware, KV memory settings |

A profile cannot select another model, endpoint, account, or runtime. Generic
model/provider descriptors are optional information for other consumers.
OpenClaw ignores descriptor copies as catalogue overrides. Missing price or
family remains unknown. Changing transport cannot preserve stale route facts
solely because the wire model name matches.

Authentication selectors such as `provider/model@account` remain separate.
Typed cache and service-tier preferences may become data. Their native headers,
cache markers, encoding, and supported values remain adapter responsibilities.
Server launch flags and KV memory tuning remain outside this proposal.

### 3. Resource, pack, and materialization

Retain the resource envelope:

```yaml
apiVersion: agentprofiles.io/v2
kind: AgentProfile
metadata:
  namespace: openclaw
  name: base
spec:
  openclaw.ai:
    schemaVersion: 1
```

This is the v2 envelope. Both v2 and the owner contract require implementation
and conformance proof. It is not loadable by the unchanged v1 parser. See the complete
[review examples](0067/behavior-examples.md).

A pack contains one `profile.yaml` and its referenced files. `base.yml` denotes
the authored root data. Packaging emits that data as the root pack's
`profile.yaml`, without maintaining a second copy.

Materialization runs before requests:

1. Parse one JSON-compatible YAML document and validate version, kind, and names.
2. Derive ID as `metadata.namespace/metadata.name`, using the normative name grammar.
3. Resolve optional `extends` as one fully qualified profile ID.
4. Load ancestors and files against each declaring ancestor's pack root.
5. Validate portable fields and preserve ordered raw owner sections.
6. Let active owners validate and resolve their own fields.
7. Publish an immutable snapshot after all required checks pass.

Reject duplicate IDs, cycles, missing parents, invalid namespaces, unknown
binding targets, and ambiguous bindings. A child cannot change the resource
root of an inherited file source.

Bindings are separate host-owned inputs. Installing a pack adds no automatic
binding or priority. Installed content requires explicit installation and
immutable package identity or equivalent content pinning. Attribution URLs
are documentation, never request-time fetch instructions.

### 4. Selection and applicability

The host first selects provider, canonical and wire model, API, endpoint class,
account/auth mode, runtime, and task. That context is read-only. Unknown facts
remain unknown.

Explicit agent selection wins over an explicit global default. `auto` invokes
host bindings. Explicit selections still pass applicability and support checks.
The v2 registry uses these automatic tiers:

| Tier | Category | Selectors |
| --- | --- | --- |
| 1 | Exact artifact | Exact immutable artifact identity with required route constraints |
| 2 | Exact model/route | Exact canonical model with required route facts |
| 3 | Declared class/family | Provider-scoped canonical family or host-declared behavioral class |
| 4 | Trusted size | Attributed structured total-parameter size class |
| 5 | Baseline | Named host fallback |

Artifact identity precedes exact model matching. Provider-scoped family and
declared behavioral class share tier 3. Multiple matching bindings in the
winning tier are an error. Declaration order, longest-prefix selection, other
specificity guesses, and profile-authored priority cannot resolve the conflict.

Existing public v1 registries retain artifact-before-model precedence. The
v2 registry identifies its contract with `schemaVersion: 2`. Migration must
report any changed winner or new ambiguity before activation. A host
chooses one registry version explicitly, without combining their bindings.

Applicability constrains, but never ranks, a profile. Before tier selection,
evaluate each matching binding and its complete candidate ancestry. Known-false
or unknown predicates exclude that automatic candidate, with a diagnostic reason.
Choose the highest remaining tier, then reject equal-tier ambiguity. If no
candidate qualifies, evaluate the baseline under the same applicability rules.
An explicit profile with false or unknown applicability produces an error.

Dimensions combine with AND. Alternatives within a dimension combine with OR.
All ancestor constraints must hold. Children cannot widen parent applicability.
Trusted host-declared `classes` can express an existing predicate that literal
model selectors cannot reproduce. The profile cannot define or execute that predicate.
After selection, unmet requirements fail the operation. They never restart
selection or cause fallback to a weaker profile.

Use exact IDs and literal prefixes, not arbitrary regex. For example, exact
`gpt-5` plus prefixes `gpt-5-` and `gpt-5.` excludes `gpt-50`. The frozen
implementation baseline has GPT-5-only prompt matching. The historical guide
also discussed GPT-6, which must not expand the migration predicate. Verify
every binding against the selected implementation revision. `appliesTo.modelIds` tests the provider-owned resolved wire model ID after the
provider's existing normalization. The profile resolver must preserve remaining
case, nested paths, dates, and quantization tags. It cannot strip prefixes,
lowercase identifiers, or introduce aliases. Exact canonical-model bindings use
separate canonical identity facts. A gateway wire ID such as
`openai/gpt-5.6-sol` differs from `gpt-5.6-sol` unless the provider already
normalizes it. The current GPT helper also accepts scoped and case-varied
names through its own predicate. Extraction fixtures must preserve that
behavior rather than assuming literal-prefix rules reproduce its regex.

Retain total-parameter size classes: tiny at most 1 billion, small above 1
through 20 billion, medium above 20 through 50 billion, large above 50 billion.
Mixture-of-experts active parameters do not replace total parameters. Bare
model names do not establish trusted size. Size metadata does not require an
empty size profile or prove that Lean behavior is appropriate.

### 5. One ancestry and explicit field origin

Select one leaf, then materialize its root-to-child chain. Other matching
profiles contribute nothing. Combining size and family behavior requires
explicit ancestry.

| Value | Rule |
| --- | --- |
| Missing field | Inherit value and origin |
| Scalar or list | Replace, including valid false, zero, or empty list |
| Known settings object | Merge only declared fields |
| Prompt source | Replace the complete source |
| Compaction strategy | Replace the complete strategy |
| Changed task mode | Replace the complete task block |
| Domain section | Core preserves ancestry, owner applies its declared rules |

An empty settings object supplies no fields. It is not deletion. Empty required
unions are invalid. Owners validate final results. Related fields form atomic
choices when partial inheritance would be invalid, such as audio encoding,
sample rate, and channel count.

The proposed prompt contract uses explicit `null` to suppress an inherited
optional contribution. Null is not a universal deletion operator. Required
protocol instructions cannot be disabled. Other settings use an owner-defined
`enabled` field or supported disabled mode. Invalid null values fail validation.

Track source profile, ancestor, pack identity, base origin, explicit config,
runtime override, and adapter adjustment per field. Inheriting base data keeps
`origin=base`. A leaf that writes the same value records authored origin instead.
Report requested, effective, and native values separately. Explain selection
and ancestry without injecting diagnostics into model-visible text. Default
diagnostics omit prompt contents, credentials, and private paths.

### 6. Root defaults and host configuration

`openclaw/base` starts with verified embedded-chat defaults only. It does not
invent universal voice, reasoning, or compaction defaults. Each additional task
or runtime scope needs its own proof.

The first candidate includes Code Mode and Tool Search. The research sequence
is base Tool Search 8/20, model-specific compact fallback 5/10, then explicit user
configuration. Preserve base origin so model fallback still applies. Passing
base data as ordinary authored configuration would change that behavior.

| Existing configuration | Research behavior to refresh and preserve |
| --- | --- |
| Tool Search omitted | Enabled with applicable defaults |
| Tool Search `{}` | Disabled |
| Code Mode omitted | Auto |
| Global Code Mode options without enablement | Can resolve disabled |
| Agent Code Mode options without enablement | Inherit activation, preserving model-specific precedence |

These are host configuration semantics, distinct from an empty profile settings
object. Ordinary profile defaults remain below explicit global/model/agent
settings, followed by supported session/run/call overrides. Existing owners
retain precedence among explicit scopes. Capabilities and hard limits still bind.

Load root data once per snapshot. Remove each fallback constant only when its
owner migrates with parity proof. Keep safety and protocol constraints in code.
Do not retain YAML defaults and hidden code defaults as competing authorities.

### 7. Logical fields and task boundaries

The v2 portable layout separates optional `common.model`, `common.provider`,
and `common.behavior`. Common fields express shared semantics, not one
consumer's options. The review examples use that layout. Code Mode execution
settings and Tool Search remain in `openclaw.ai`.

| Logical block | Profile behavior | Existing owner retains |
| --- | --- | --- |
| `behavior.chat` | Reasoning/generation defaults, tool presentation, prompt contributions, compaction preferences | Actual tools, protocol lowering, authorization, transcript/session lifecycle |
| `behavior.decision` | Typed reasoning preference where supported | Input/question kinds, encoding, probability/score semantics, bounds, abstention, admission |
| `behavior.synthesis` | Voice, delivery direction, speed, format | Native units, supported voices, text carrier, target conversion |
| `behavior.transcription` | Batch/streaming, language, recognition hint, input audio, segmentation | Framing, endpointing meaning, interim/final events, stream lifecycle |
| `behavior.realtime` | Conversation/delegation mode, voice, audio, turn detection | Tools versus delegation protocol, response creation, interruption, resumption |

Each task has a closed schema. A missing task block adds no task behavior.
Changing tasks cannot import chat prompts, tools, sampling, or compaction.
Questions, rubrics, consumer thresholds, and current task text remain caller inputs.

Each native responsibility uses one canonical namespace and versioned owner
schema. The core does not type, default, or merge those fields. Active adapters
validate their own sections. Unknown optional namespaces can remain opaque.
A top-level `requiredOwners` array declares each required adapter as a
`{namespace, schemaVersion}` pair. Entries must be unique and use a positive
integer version. Unlike ordinary lists, these obligations accumulate across
the complete ancestry by namespace. Repeating the same version is idempotent.
Different versions for one namespace are a resolution error. A child cannot
remove or weaken an inherited owner requirement in v2.
The host must register and validate that owner's section at
the specified version before execution. Missing adapters, absent sections,
unsupported versions, and invalid required sections produce unsupported results.
An ignored optional namespace contributes neither settings nor capabilities.
Only authoritative route/runtime capability data can satisfy a capability
requirement. A profile or opaque section cannot assert its own support.
Do not add competing fields, generic payload bags, or arbitrary command flags.

### 8. Complete prompts and native carriers

| Field | Meaning | Current internal contribution |
| --- | --- | --- |
| `instructions` | Complete static model/provider guidance | `stablePrefix` |
| `sectionReplacements` | Complete replacement of each named section | `sectionOverrides` |
| `runtimeInstructions` | Existing run/session-dependent guidance | `dynamicSuffix` |

Keep loaded source lossless, including whitespace and Unicode. Separately,
preserve the current renderer's normalization, ordering, section identity,
cache placement, and matching predicates. Source equality and rendered-byte
parity are different checks. Extraction must not bypass an existing renderer
or start applying a different normalization rule. GPT XML-like markers remain literal text inside one
contribution. There is no XML merger or new component language.

Friendly interaction style remains separate. Disabling it cannot remove stable
GPT behavior, tool protocol, or native instructions. Static contributions use
one inline text or bounded pack-local file source. Dynamic contributions retain
their existing provider hooks. A runtime instruction override is valid only
for an existing owner-supported slot. It cannot execute code, interpolate state,
or remove unrelated protocol guidance. The current `tool_call_style` section
can contain approval instructions. Defer its replacement until a separately
reviewed owner change protects that protocol guidance. Adapters must reject
unqualified replacements for sections containing authority or protocol text.

Native instruction files, saved-thread instructions, start/resume, and per-turn
overrides keep their current owners. Their carriers differ from embedded prompts.
A uniform source representation does not imply identical native placement.

### 9. Typed compaction

A strategy declares its mode, owner-supported trigger, optional instructions,
and permitted options. Replace it as a unit. Do not inherit a trigger or prompt
into a different strategy.

Triggers distinguish `input-tokens` from `total-tokens`. Specify either a positive
token count or a context fraction with `0 < fraction <= 1`. The adapter records
the effective context budget, rounding, and native clamping. Exact formulas
remain owner-defined and must match the old path.

Automatic and manual paths declare instruction support separately. Unsupported
required instructions produce a visible unsupported result. Omission preserves
existing behavior. A profile cannot invent an instruction carrier for a remote
service that does not accept one.

| Path | Required distinction |
| --- | --- |
| Embedded chat | Context-engine owner, trigger, guards, fallback, resulting history |
| Anthropic native | Input-token trigger and supported instruction carrier |
| Native Codex remote | Total-token accounting and remote protocol |
| Native Codex inline fallback | Separate local prompt and history behavior |
| Native Claude and other runtimes | Actual supported controls, carriers, and lifecycle |

Compact tool serialization is not compaction. Conflicting research defaults for
compaction quality guards must be refreshed and preserved per active path.
Corrections require a separate behavior change.

### 10. Preferences, requirements, and native outcomes

Ordinary fields remain defaults under existing explicit overrides. Requirements
are must-haves checked against the selected route and runtime. They cannot grant
a capability or select a new route.

An unsupported requirement stops before dispatch with the profile, field,
required capability, and bounded selected-context explanation. It must not
silently switch model, provider, account, endpoint, or runtime.

For ordinary defaults, preserve existing clamping, omission, errors, and fallback.
Extraction does not introduce new rejection policy. Keep requested semantic,
effective semantic, and native values distinct. Native policy can map requested
`off` to enabled behavior, which must remain visible.

Route/auth predicates describe context without storing credentials. Both gateway and downstream support constrain gateway
behavior. An OpenAI-compatible
protocol label alone proves neither tool support nor context capacity.

### 11. Loading bounds and lifecycle

Validate built-ins at startup. Validate installed content at installation,
restart, or explicit reload. Publish the new snapshot atomically only after
validation. Failed reload retains the previous valid snapshot and reports the
failure. Active requests retain their original immutable snapshot.

Proposed limits are 256 KiB per resource, 1 MiB per prompt, 16 MiB per pack,
128 referenced prompt files per pack, and 32 profiles per ancestry. These are
review proposals requiring fixtures, not current product limits. Measure raw
bytes before decoding. Hosts may impose stricter documented admission bounds.

Resolve paths against the declaring pack root. Reject absolute paths, URI
schemes, backslashes, NUL, `..` segments, symlink components, non-regular files,
missing files, invalid UTF-8, duplicate keys, custom tags, aliases, and multiple
documents. Verify containment against the opened resource so path replacement
cannot bypass the boundary.

Preserve line endings and Unicode after decoding. Preserve the YAML scalar's
terminal newline semantics. Do not print arbitrary file contents on failure.
Cache identity includes the immutable snapshot, ancestry, source bytes, and
adapter contract. Reload affects the next eligible run/session under its owner.
It does not rewrite saved native threads or mutate active runs.

### 12. Migration and proof

1. Accept normative decisions and compatibility policy.
2. Land canonical schemas, conformance fixtures, and support documentation.
3. Land a loader/resolver foundation with one narrowly proved real caller.
4. Migrate the scoped root and each parent before dependent children.
5. Migrate one profile ID per PR with source files, adapter handoff, and tests.
6. Remove each displaced producer after parity and real-path proof.
7. Publish accurate docs through the existing site route.

Every extraction demonstrates:

```text
old producer -> authored data -> one resolved behavior -> existing adapter
             -> equivalent output -> obsolete producer removed
```

Freeze the actual implementation revision. Historical examples are not the
current coverage denominator. Refresh static declarations, aliases, dynamic
discovery, native menus, and all relevant task/route/auth branches.

Each coverage row records provider, canonical/wire model, task, runtime, API,
endpoint class, auth mode, capability variant, producer, profile, parent,
adapter, and proof state. Missing access stays UNKNOWN. Enumerate meaningful
branches, not a blind Cartesian product.

Compare identical inputs across:

- Catalogue facts, route, account availability, and explicit overrides.
- Complete prompts, tool names/schemas/order, cache boundaries, repeated turns.
- Native payloads, redacted headers, arguments, flags, and session frames.
- Requested/effective/native values and field origin.
- Compaction thresholds, manual paths, fallback, and resulting history.
- Decision encoding, scoring, abstention, and question-level failures.
- Audio formats, rates, voices, segmentation, interruption, target conversion.
- Retry, cancellation, timeout, unavailability, teardown, and session reuse.

Preserve existing tests unless objectively obsolete, with replacement proof.
Test absent/empty/false/zero, mixed explicit scopes, and unsupported paths.
Do not normalize changed prompts, routes, tools, thresholds, or errors away.

Native implementers and reviewers must inspect the selected runtime source.
Prepared arguments and static calculations are not executed runtime proof.
Cover start/resume, saved instructions, native files, per-turn overrides,
remote/inline compaction, cancellation, and events. Apply the same rule to
native Claude and every other discovered runtime.

Doctor owns legacy migration. Preserve Lean true and false at default and
agent scope. Explicit false survives inherited true and automatic size bindings.
Use a non-Lean profile only if other effective behavior also remains unchanged.
Otherwise leave configuration unchanged and report the conflict. Validate
idempotence. Steady-state runtime must not read competing legacy/canonical shapes.

Decision adapters retain input kinds, probability semantics, bounds, abstention,
and admission. Independent relevance scores must not become a distribution.
Consumer rubrics and thresholds remain outside profiles. Audio adapters retain
distinct synthesis, recognition, and conversation semantics and native units.
Refresh the research conflict between exported OpenAI `alloy` and active
`coral` defaults. Correct it separately if desired.

Retained code needs a named protocol, validation, authority, or lifecycle role.
Record production and test changes separately. Review and CI cover the final
head. One profile's success does not qualify every route of its provider.

### 13. Canonical specification, site, and completion

Context-engine integration must preserve the host-produced snapshot boundary in
[RFC 0008](https://github.com/openclaw/rfcs/blob/c7a41c67ebabab7c4b7079aee7c1c6ba4ec90692/rfcs/0008-context-engine-runtime-settings.md).
Consumer-mutated data cannot change model selection or routing. This extraction
does not depend on an unrelated context-engine or identity architecture rewrite.

Keep normative schemas, fixtures, and reference contracts in the Agent Profiles
repository. Generate consumer copies where necessary. Do not hand-maintain
competing schemas in OpenClaw, examples, and the website.

The site distinguishes proposed syntax, accepted syntax, parser support,
adapter support, and live-qualified behavior. Preserve usable v1 documentation.
Document migration and version rejection before showing changed syntax as stable.
Build the exact publication head, review rendered examples, deploy through the
existing route, and verify served content and representative schema URLs.
Report source merge, deployment, and served revision separately. Website
authority does not imply an npm release.

Preserve original authorship. Historical Onur and Mitchell work supplies useful
ideas without proving this expanded contract. Verify original PRs/commits and
authors before public credit or supersession. Close distinct issues only with
their own outcomes and concrete successor links.

Completion requires accepted decisions, qualified schemas/examples, tested
adapters, covered rows, removed obsolete producers, and verified documentation.
Drafts, schema checks, static calculations, and live execution remain separate
evidence levels.

## Rationale

### Preserve one factual authority

A second catalogue would drift from discovery, account availability, and route
support. Informational descriptors can help other consumers without gaining
factual authority in OpenClaw. Facts and defaults therefore use different precedence.

### Resolve one explicit ancestry

Implicit overlays make output depend on every matching rule and ordering.
A selected leaf and explicit parents are easier to inspect and compare.
Equal-tier errors expose conflicts instead of hiding arbitrary winners.

### Keep adapters executable and tasks distinct

Protocol lowering, replay, and lifecycle require algorithms and live state.
Closed data fields can supply defaults without turning those algorithms into
payload bags. Distinct task blocks prevent chat assumptions from leaking into
decisions, recognition, and voice sessions.

### Add v2 without changing v1

Opaque domains permit owner-specific work without rewriting the portable
contract. Portable fields need independent consumers and agreed semantics.
Version 2 makes changed semantics explicit. It does not eliminate the need
for portable field meanings or independent consumer evidence.

### Prove extraction before tuning

Changing a default while relocating it makes regressions hard to attribute.
Parity first provides a reliable baseline for separately reviewed improvements.

## Unresolved questions

These decisions block their implementation, not preparation of this draft:

1. Review the v2 schemas and migration fixtures alongside unchanged v1.
   Confirm the independent-harness meaning of each new common field.
2. Review artifact-before-model precedence and equal-tier ambiguity fixtures.
   Confirm that literal-prefix length never acts as another priority tier.
3. Approve owner namespaces, closed fields, required-owner declaration, and
   null/disable rules. Examples do not establish vendor endorsement.
4. Approve loader bounds and reload/session behavior with conformance fixtures.
5. Refresh source examples against the implementation baseline and separate
   source corrections from extraction.
6. Complete the required maintainer discussion and acceptance. Then reference
   the existing implementation umbrella [issue](https://github.com/openclaw/openclaw/issues/204354),
   set frontmatter to `accepted`, and merge through the
   RFC lifecycle. Do not merge this document while it remains draft.
