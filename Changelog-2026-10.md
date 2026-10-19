<!-- YJarvis managed wiki page; edit docs/wiki/pages in the application repository. -->

# Changelog 2026-10

### 2026-10-19 · &#91;YJSEC-02B&#47;B1&#93; Add inert current credential registry (&#35;47)

Commit: [07b165d3844a0c003118e9d47f47911cd5415571](https://github.com/YoungJibbit95/YJarvis/commit/07b165d3844a0c003118e9d47f47911cd5415571)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(security): add inert current credential registry for YJSEC-02B B1

&#42; test(security): preserve revocation precedence at lifetime boundaries</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;caller&#95;auth&#47;registry.py</code> | 236 | 0 |
| <code>docs&#47;architecture&#47;local-caller-registry-yjsec-02b1.md</code> | 130 | 0 |
| <code>tests&#47;test&#95;local&#95;caller&#95;auth.py</code> | 5 | 0 |
| <code>tests&#47;test&#95;local&#95;caller&#95;registry.py</code> | 512 | 0 |

### 2026-10-18 · &#91;YJSEC-02A&#93; Add inert local API caller security foundation (&#35;46)

Commit: [32fd26a695d0c690d9e6e82facbed093cb3b88f8](https://github.com/YoungJibbit95/YJarvis/commit/32fd26a695d0c690d9e6e82facbed093cb3b88f8)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(security): add inert local caller authentication foundation

&#42; test(security): close caller ownership and lifespan inventory gaps</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;caller&#95;auth&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;caller&#95;auth&#47;core.py</code> | 128 | 0 |
| <code>docs&#47;architecture&#47;local-api-caller-security-yjsec-02a.md</code> | 228 | 0 |
| <code>docs&#47;security&#47;local-api-route-inventory.json</code> | 120 | 0 |
| <code>tests&#47;test&#95;local&#95;api&#95;inventory.py</code> | 396 | 0 |
| <code>tests&#47;test&#95;local&#95;caller&#95;auth.py</code> | 239 | 0 |

### 2026-10-18 · &#91;YJNX-01A&#93; Add inert Nexus protocol contracts and conformance (&#35;45)

Commit: [bd78c84003b310b72eced2092873a060250c9185](https://github.com/YoungJibbit95/YJarvis/commit/bd78c84003b310b72eced2092873a060250c9185)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.gitattributes</code> | 2 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;canonical.py</code> | 90 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;constants.py</code> | 41 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;messages.py</code> | 221 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;primitives.py</code> | 107 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;types.py</code> | 330 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;nexus&#95;contracts&#47;validation.py</code> | 65 | 0 |
| <code>apps&#47;agent&#47;pyproject.toml</code> | 1 | 0 |
| <code>apps&#47;agent&#47;requirements.txt</code> | 1 | 0 |
| <code>docs&#47;architecture&#47;nexus-python-contracts.md</code> | 199 | 0 |
| <code>tests&#47;fixtures&#47;local-integration-v1&#47;canonicalization.json</code> | 1 | 0 |
| <code>tests&#47;fixtures&#47;local-integration-v1&#47;conformance.json</code> | 1 | 0 |
| <code>tests&#47;fixtures&#47;local-integration-v1&#47;manifest.json</code> | 1 | 0 |
| <code>tests&#47;fixtures&#47;local-integration-v1&#47;scenarios.json</code> | 1 | 0 |
| <code>tests&#47;fixtures&#47;local-integration-v1&#47;wire-v1.schema.json</code> | 1 | 0 |
| <code>tests&#47;nexus&#95;contracts&#47;compare&#95;reference.py</code> | 135 | 0 |
| <code>tests&#47;nexus&#95;contracts&#47;test&#95;conformance.py</code> | 233 | 0 |
| <code>tests&#47;nexus&#95;contracts&#47;test&#95;isolation.py</code> | 105 | 0 |

### 2026-10-18 · fix(security): atomically claim pending approvals before execution (&#35;44)

Commit: [c658187b3297426371163431f9f9eb87ae82e5db](https://github.com/YoungJibbit95/YJarvis/commit/c658187b3297426371163431f9f9eb87ae82e5db)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;db.py</code> | 13 | 3 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;turn&#95;engine.py</code> | 9 | 14 |
| <code>docs&#47;architecture&#47;README.md</code> | 3 | 0 |
| <code>docs&#47;architecture&#47;atomic-approval-claim-yjsec-01.md</code> | 124 | 0 |
| <code>docs&#47;architecture&#47;llm-tool-result-yjcore-01.md</code> | 2 | 0 |
| <code>tests&#47;test&#95;approval&#95;claim.py</code> | 380 | 0 |

### 2026-10-12 · &#91;YJCORE-01&#93; Let the LLM narrate verified tool outcomes (&#35;42)

Commit: [68fa1df76e096dce45ee0c42f39012df0efe27a3](https://github.com/YoungJibbit95/YJarvis/commit/68fa1df76e096dce45ee0c42f39012df0efe27a3)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; test(yjcore-01): characterize approved tool result communication

&#42; feat(yjcore-01): narrate verified pilot outcomes with bounded local completion

&#42; test(yjcore-01): verify default chat isolation and normalize model selection

&#42; fix(core): bind narration claims to completed OS commands</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;agent&#95;service.py</code> | 1 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;llm.py</code> | 31 | 4 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;responses.py</code> | 37 | 34 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;tool&#95;narration.py</code> | 170 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;turn&#95;engine.py</code> | 15 | 1 |
| <code>docs&#47;architecture&#47;llm-tool-result-yjcore-01.md</code> | 238 | 0 |
| <code>tests&#47;test&#95;tool&#95;narration&#95;transport.py</code> | 215 | 0 |
| <code>tests&#47;test&#95;tool&#95;result&#95;communication.py</code> | 533 | 0 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 22 | 3 |

### 2026-10-11 · &#91;YJUX-02&#93; Resolve post-merge UI review findings (&#35;43)

Commit: [bad64ef4b9ce67a11b72f11d930e6bf5603ec761](https://github.com/YoungJibbit95/YJarvis/commit/bad64ef4b9ce67a11b72f11d930e6bf5603ec761)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; &#91;YJUX-02&#93; Resolve post-merge UI review findings

&#42; &#91;YJUX-02&#93; Invalidate microphone proof across Settings device changes</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 3 | 2 |
| <code>apps&#47;desktop&#47;src&#47;settings&#47;IntelligentSettings.tsx</code> | 38 | 5 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 11 | 1 |
| <code>apps&#47;desktop&#47;src&#47;voice&#47;MicrophoneSettings.tsx</code> | 61 | 36 |
| <code>docs&#47;architecture&#47;yjux-02-voice-settings.md</code> | 79 | 11 |
| <code>tests&#47;desktop&#47;microphone-settings.test.cjs</code> | 117 | 9 |
| <code>tests&#47;desktop&#47;microphone-strict-react.test.cjs</code> | 125 | 13 |
| <code>tests&#47;desktop&#47;model-inventory.test.cjs</code> | 48 | 2 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 29 | 2 |
| <code>tests&#47;desktop&#47;voice-pipeline.test.cjs</code> | 23 | 0 |

### 2026-10-11 · &#91;YJUX-02&#93; Fix microphone recovery and redesign intelligent settings (&#35;41)

Commit: [666a9da0482b9b9cd84c1159f4300a46e951bc6b](https://github.com/YoungJibbit95/YJarvis/commit/666a9da0482b9b9cd84c1159f4300a46e951bc6b)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; fix(voice): recover React StrictMode microphone and live device selection

Restore mounted media lifetime after StrictMode effect replay; invalidate
stale getUserMedia completions and make resource cleanup idempotent. Use
current selected device ref for all Voice entry points incl memoized palette.

Provide origin-checked, fixed OS microphone privacy settings IPC, explicit
audio-only permission probe with track cleanup, real diagnostic stages and
safe recorder finalization timeout without changing wakeword&#47;queue&#47;TTS.

Add real react-dom StrictMode mount, Windows&#47;macOS privacy navigation,
exact-device Voice and media regression tests, plus P0 documentation.
This is the first P0-only checkpoint; P1 settings redesign not yet implemented.

&#42; fix(settings): wire existing P0 microphone Voice-test props

Expose and pass through Voice stage&#47;start callback from App to the actual
MicrophoneSettings child, preserving prior Settings behavior before P1.

&#42; test(yjux-02): fix Node navigator descriptor and packaged recovery IPC harness

Keep the real React.StrictMode setup-cleanup-setup test, restoring all global
property descriptors even when tests fail. Load the shipped microphone recovery
module into packaged main&#x27;s VM and assert only trusted renderer access to the
fixed Windows privacy Settings URI, never arbitrary shell input.

&#42; test(yjux-02): flush real analyzer updates through React act in StrictMode

Keep the real StrictMode mount&#47;unmount and signal recognition assertions;
execute the simulated interval inside act so React commits the meter update
before inspection on Node 22 and Windows runners.

&#42; feat(yjux-02): finish source-backed Settings dashboard and model&#47;voice libraries

Replace form-first Settings entry with responsive overview&#47;status cards and
contextual navigation. Display separate real installed Ollama&#47;Whisper&#47;Piper
selection cards and curated installable catalog choices, never conflating file
presence with successful hardware&#47;inference. Wire card installs into the
existing explicitly confirmed SetupInstaller without new download mechanisms.

Add live microphone verification evidence, local draft save&#47;discard&#47;error
states, app navigation warning, preserved custom settings and accessible
voice preview behavior. Expand active Settings and GuidedInstaller regression
tests and document manual hardware boundaries.

&#42; test(yjux-02): assert actual visible JSX choices and unsaved navigation safety

Use rendered text-node concatenation rather than JSON child serialization for
installer cards with adjacent text. Retain Whisper&#47;Piper prefill assertions.
Add explicit save-failure preservation and Settings-to-Chat dirty navigation
rejection&#47;acceptance tests, without reducing any existing coverage.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 5 | 2 |
| <code>apps&#47;desktop&#47;electron&#47;main.cjs</code> | 6 | 1 |
| <code>apps&#47;desktop&#47;electron&#47;microphone-recovery.cjs</code> | 42 | 0 |
| <code>apps&#47;desktop&#47;electron&#47;preload.cjs</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 23 | 6 |
| <code>apps&#47;desktop&#47;src&#47;globals.d.ts</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;src&#47;settings&#47;IntelligentSettings.tsx</code> | 339 | 32 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;GuidedInstaller.tsx</code> | 19 | 2 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 137 | 0 |
| <code>apps&#47;desktop&#47;src&#47;voice&#47;MicrophoneSettings.tsx</code> | 183 | 30 |
| <code>docs&#47;architecture&#47;yjux-02-voice-settings.md</code> | 124 | 0 |
| <code>tests&#47;desktop&#47;guided-setup.test.cjs</code> | 1 | 1 |
| <code>tests&#47;desktop&#47;microphone-recovery.test.cjs</code> | 59 | 0 |
| <code>tests&#47;desktop&#47;microphone-settings.test.cjs</code> | 52 | 3 |
| <code>tests&#47;desktop&#47;microphone-strict-react.test.cjs</code> | 209 | 0 |
| <code>tests&#47;desktop&#47;model-inventory.test.cjs</code> | 117 | 2 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 27 | 0 |
| <code>tests&#47;desktop&#47;voice-pipeline.test.cjs</code> | 47 | 4 |
| <code>tests&#47;packaging&#47;electron-main.test.cjs</code> | 38 | 3 |
| <code>tests&#47;startup&#47;startup.test.cjs</code> | 2 | 1 |

### 2026-10-10 · &#91;YJUX-01&#93; Improve microphone access and discovery-driven settings (&#35;40)

Commit: [16da0c0d72abaa14dfb4d19c394fe7274c2c8dd9](https://github.com/YoungJibbit95/YJarvis/commit/16da0c0d72abaa14dfb4d19c394fe7274c2c8dd9)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(desktop): add audio-only Electron permissions and discoverable device settings

Implement origin-restricted Electron 33 audio media permissions with macOS TCC
and NSMicrophoneUsageDescription; deny camera&#47;display and unrelated origins.
Add exact device selection with local preference, safe Voice capture handoff,
independent real-sample RMS&#47;MediaRecorder diagnostics and opt-in Whisper test.

Present live Ollama tags, bounded managed Whisper&#47;Piper inventories and macOS
system voices through four active settings sections. Preserve advanced fields,
unsaved edits, existing SetupInstaller progress&#47;cancel and approval&#47;voice wiring.
Add OS-permission, media-device, diagnostic, model inventory and regression
tests plus manual-hardware verification instructions.

&#42; test(desktop): exercise new microphone&#47;settings tests in CI and preserve packaged Electron boundary

Keep new production settings separate from the historical, excluded experimental
src&#47;components tree; use src&#47;settings&#47;IntelligentSettings for the active UI.
Update packaged Electron main test stubs for strict microphone permission APIs
and assert trusted audio-only checks; retain all preexisting smoke assertions.
Execute all four new microphone&#47;inventory Node test files on both Ubuntu and
Windows rather than accidentally leaving them outside explicit CI test lists.

&#42; fix(microphone): number only real inputs and verify rendered diagnostics in Node mocks

Filter phantom empty device IDs before assigning privacy-safe microphone
labels. Exercise visibly rendered Whisper latency instead of serialized React
nodes. Supply the browser AbortController to the isolated settings test VM;
retain all existing positive and negative assertions unchanged.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 2 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 10 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;inventory.py</code> | 187 | 0 |
| <code>apps&#47;desktop&#47;electron-builder.cjs</code> | 7 | 1 |
| <code>apps&#47;desktop&#47;electron&#47;main.cjs</code> | 16 | 1 |
| <code>apps&#47;desktop&#47;electron&#47;microphone-permissions.cjs</code> | 70 | 0 |
| <code>apps&#47;desktop&#47;electron&#47;preload.cjs</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 50 | 213 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 9 | 0 |
| <code>apps&#47;desktop&#47;src&#47;globals.d.ts</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;src&#47;settings&#47;IntelligentSettings.tsx</code> | 243 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;modelInventory.ts</code> | 46 | 0 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 34 | 0 |
| <code>apps&#47;desktop&#47;src&#47;voice&#47;MicrophoneSettings.tsx</code> | 284 | 0 |
| <code>apps&#47;desktop&#47;src&#47;voice&#47;microphoneDevices.ts</code> | 63 | 0 |
| <code>docs&#47;architecture&#47;microphone-settings-yjux-01.md</code> | 51 | 0 |
| <code>tests&#47;desktop&#47;microphone-devices.test.cjs</code> | 62 | 0 |
| <code>tests&#47;desktop&#47;microphone-permissions.test.cjs</code> | 107 | 0 |
| <code>tests&#47;desktop&#47;microphone-settings.test.cjs</code> | 213 | 0 |
| <code>tests&#47;desktop&#47;model-inventory.test.cjs</code> | 185 | 0 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 3 | 1 |
| <code>tests&#47;desktop&#47;voice-pipeline.test.cjs</code> | 4 | 1 |
| <code>tests&#47;packaging&#47;electron-main.test.cjs</code> | 37 | 3 |
| <code>tests&#47;startup&#47;startup.test.cjs</code> | 8 | 1 |
| <code>tests&#47;test&#95;setup&#95;inventory.py</code> | 141 | 0 |

### 2026-10-09 · &#91;YJCOM-03&#93; Let the LLM own responses using live OS capabilities (&#35;39)

Commit: [768e1ab0bf38db5e364251adfda1258adbb918dd](https://github.com/YoungJibbit95/YJarvis/commit/768e1ab0bf38db5e364251adfda1258adbb918dd)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(conversation): make normal dialogue LLM-first with live read-only toolkit facts

Route greetings, thanks, readiness, capability and clock&#47;date questions through
existing persona&#47;session Ollama streaming instead of canned Python replies.
Offer two explicit native streaming tool calls: verified local timezone-aware
system datetime and a read-only snapshot grounded in real registry&#47;platform
availability, keeping unwired V2 capabilities clearly unavailable.

Reject unknown, malformed, mixed or repeated OS calls; require real toolkit
facts before any live time or capability claim. Preserve existing learned,
safety, approval and voice lifecycles and keep tool-result summary unchanged.
Add focused LLM-first, frozen-clock, capability and streaming tests.

&#42; fix(llm): preserve JSON helper boundary while adding native streaming tools

Restore the original &#95;extract&#95;json&#95;blob return and remove a sliced suffix
from the old streaming function. No routing, capability, approval or test
behavior changed.

&#42; fix(conversation): preserve V2 domain isolation in live capability discovery

Build the live snapshot from actual Legacy ToolRegistry instances without
importing the independent V2 catalog into the legacy runtime. Mark the
V2 domain explicitly unwired&#47;unavailable, preserving accepted separation.
Correct a session-history integration test to use the existing keyword-only
recording harness; retain every test and safety assertion.

&#42; fix(conversation): keep unverified tool decision text off chat and TTS

Conservatively recognize natural live datetime&#47;capability questions before
starting native model tool selection; withhold all first-pass model content,
reject mixed, missing or mismatched fact calls, and release tokens only after
verified Toolkit data. Ordinary conversation keeps one early-streaming model
request with no declared tools.

Check real backend binaries by registered implementation class: open,
pbpaste, pbcopy or osascript, without claiming OS permission&#47;target readiness.
Reject multiple identical complete native tool call objects while preserving
single-call JSON argument fragmentation.

Add positive&#47;negative WebSocket event-level, cross-platform availability and
native streaming regressions; preserve legacy approval and V2 boundaries.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;agent&#95;service.py</code> | 2 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;llm.py</code> | 87 | 4 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;responses.py</code> | 88 | 9 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;routing&#95;stages.py</code> | 4 | 31 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;runtime&#95;facts.py</code> | 252 | 0 |
| <code>docs&#47;architecture&#47;llm-first-communication-os-facts.md</code> | 67 | 0 |
| <code>tests&#47;test&#95;llm&#95;first&#95;communication.py</code> | 331 | 0 |
| <code>tests&#47;test&#95;llm&#95;readonly&#95;stream.py</code> | 162 | 0 |
| <code>tests&#47;test&#95;reminder&#95;clarification.py</code> | 3 | 1 |
| <code>tests&#47;test&#95;routing&#95;stages.py</code> | 8 | 12 |
| <code>tests&#47;test&#95;runtime&#95;facts.py</code> | 205 | 0 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 3 | 6 |

### 2026-10-09 · &#91;YJCOM-02&#93; Add safe LLM-assisted intent understanding (&#35;38)

Commit: [b0ef65f712109e3ee7a93b21d3a2fd9ae40ef3a4](https://github.com/YoungJibbit95/YJarvis/commit/b0ef65f712109e3ee7a93b21d3a2fd9ae40ef3a4)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(conversation): add opt-in validated semantic pilot and scoped reminder follow-ups

Re-use the default-off legacy planner switch with one bounded structured
Ollama interpretation, an explicit five-tool allowlist, macOS-only support,
grounded argument validation and normal durable Approval. Keep direct,
learned, local and heuristic paths unchanged and fast.

Add expiring per-session, single-field reminder clarifications with verified
time&#47;title, cancellation, context switching and safety re-check before the
existing approval lifecycle; never persist open intent or auto-execute.

Add model mock &#47; negative security and end-to-end reminder tests, update old
optional planner expectations and document opt-in support boundaries.

&#42; test(semantic): avoid reserved pytest request parameter

Rename the parametrized utterance argument only; retain all safety,
model-output and hallucination rejection cases unchanged.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;llm.py</code> | 38 | 41 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;planner.py</code> | 41 | 32 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;routing.py</code> | 68 | 7 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;reminder&#95;clarification.py</code> | 193 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;semantic&#95;pilot.py</code> | 179 | 0 |
| <code>docs&#47;architecture&#47;semantic-tool-understanding-yjcom-02.md</code> | 72 | 0 |
| <code>tests&#47;test&#95;legacy&#95;planner&#95;adapter.py</code> | 67 | 61 |
| <code>tests&#47;test&#95;reminder&#95;clarification.py</code> | 172 | 0 |
| <code>tests&#47;test&#95;routing&#95;stages.py</code> | 13 | 6 |
| <code>tests&#47;test&#95;semantic&#95;pilot.py</code> | 172 | 0 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 20 | 8 |

### 2026-10-09 · &#91;YJCOM-01&#93; Improve natural conversation and response responsiveness (&#35;37)

Commit: [2374d4d5bb0636a36faf0df94a10b3e5b18e079d](https://github.com/YoungJibbit95/YJarvis/commit/2374d4d5bb0636a36faf0df94a10b3e5b18e079d)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; fix(conversation): resolve local intent collisions and improve dialogue flow

Replace substring-based date&#47;readiness matches with complete question
patterns and restrict tool-heuristic fallthrough for ordinary discussion.
Keep safety&#47;learning&#47;approval order and ask one concrete missing-detail
question. Modernize default persona without rewriting old custom profiles.
Use bounded same-session context, overlap independent prompt reads and
publish the first real LLM token immediately; keep later stream&#47;TTS batching.
Add golden routing, persona, memory isolation and first-token regressions.

&#42; test(conversation): assert first-token streaming lifecycle accurately

Streaming deliberately emits the first token immediately, followed by
existing batches. Preserve all content&#47;final-state assertions and match
all three actual token events without skipping or weakening tests.

&#42; fix(conversation): preserve the full legacy tool intent catalog behind the dialogue gate

Keep the existing conversational question filter, but consult the established
pure legacy heuristic for other supported commands not covered by the short
verb list. Preserve learned precedence, safety and approval, unknown &#47;tool
protection, and existing prompt, persona and streaming changes.

Cover every registered ToolRegistry heuristic plus music variants, seven
conversational counterexamples, real approval boundaries, learned triggers,
and safety precedence. Document that local clarification does not persist
an open multi-turn tool intent.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;conversation&#95;helpers.py</code> | 132 | 148 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;db.py</code> | 5 | 3 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;memory.py</code> | 7 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;responses.py</code> | 20 | 4 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;routing.py</code> | 14 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;profile.py</code> | 32 | 11 |
| <code>docs&#47;architecture&#47;conversation-polish-yjcom-01.md</code> | 86 | 0 |
| <code>tests&#47;test&#95;agent&#95;service&#95;fast&#95;reply.py</code> | 45 | 2 |
| <code>tests&#47;test&#95;conversation&#95;prompt&#95;polish.py</code> | 155 | 0 |
| <code>tests&#47;test&#95;routing&#95;stages.py</code> | 163 | 11 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 91 | 2 |

### 2026-10-09 · &#91;YJVOICE-01&#93; Fix wakeword, transcription and voice submission reliability (&#35;36)

Commit: [8266ad3b1b6cd78107518421da708b772cf2baaf](https://github.com/YoungJibbit95/YJarvis/commit/8266ad3b1b6cd78107518421da708b772cf2baaf)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; fix(voice): finalize ordered wakeword and local Whisper input reliably

Add capture-ordered segmented wakeword window, stop-safe per-recorder chunks,
non-blocking final-only transcription, bounded ffmpeg&#47;whisper subprocess
ownership, safe voice chat submission without blind retries, preserved
pending entries across setup checks, visible voice states and MIME-aware uploads.
Keep existing policy&#47;agent&#47;approval flow and TTS unchanged. Add focused
hardware-free recorder&#47;queue&#47;STT regression suites and update wiki docs.

&#42; test(voice): correct callback test harness and classify uncertain 5xx ACKs

Use test-hook useCallback&#x27;s real contract rather than invoking callbacks
on render; allow async Blob.text completion in fake recorder integration.
Treat 5xx&#47;408&#47;429 chat acknowledgements as potentially accepted, requiring
conscious retry, and cover this behavior with regression assertions.

&#42; fix(voice): isolate wake activations and track actual run completion

Bind each capture and ordered STT processor to its own voice activation,
retain valid pre-Stop audio without carrying wakeword state into Restart.
Keep accepted Agent runs busy across socket disconnect and distinguish
terminal run IDs from HTTP ACKs including early websocket completion.
Bound terminal event history, make local message IDs monotonic, snapshot
TTS echo context at capture time and suppress recent short Jarvis echo.
Bound final subprocess reaping and chat acknowledgement waits.
Add focused lifecycle, race, echo, ID, timeout and cancellation tests.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 2 | 2 |
| <code>README.md</code> | 2 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;audio.py</code> | 72 | 4 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;main.py</code> | 1 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;readiness.py</code> | 3 | 1 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 431 | 224 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 38 | 11 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 18 | 0 |
| <code>apps&#47;desktop&#47;src&#47;voice&#47;voiceReliability.ts</code> | 210 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Sprache-und-Audio.md</code> | 25 | 7 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 2 | 1 |
| <code>tests&#47;desktop&#47;voice-pipeline.test.cjs</code> | 535 | 0 |
| <code>tests&#47;desktop&#47;voice-reliability.test.cjs</code> | 213 | 0 |
| <code>tests&#47;test&#95;setup&#95;readiness.py</code> | 11 | 0 |
| <code>tests&#47;test&#95;voice&#95;stt&#95;reliability.py</code> | 236 | 0 |

### 2026-10-09 · &#91;YJBASE-01&#93; Restore green main CI after PR &#35;34 (&#35;35)

Commit: [5009a625a44cfbe8f51f9a4b8f337e28db603c8b](https://github.com/YoungJibbit95/YJarvis/commit/5009a625a44cfbe8f51f9a4b8f337e28db603c8b)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; fix(ci): restore green baseline after PR &#35;34

Restore actual packaging, startup and agent scripts, retaining dist:mac.
Limit initial TypeScript roots to production source while keeping all
unintegrated component files and their future transitive checks.
Withdraw PR34-only tests for as-yet-unimplemented contracts and document
the exact scope&#47;evidence; add real packaging regressions.

Preserve new macOS tooling, native discovery, Voice and persisted data.

&#42; fix(packaging): retain Windows output directory alongside macOS

PR34 moved the shared electron-builder output to release&#47;, but existing
Windows packaged-backend and NSIS smoke tests read release&#47;windows&#47;.
Use platform-specific directories without changing the macOS output.
Add deterministic Windows&#47;macOS config test and document CI failure.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;desktop&#47;electron-builder.cjs</code> | 2 | 1 |
| <code>apps&#47;desktop&#47;tsconfig.json</code> | 2 | 1 |
| <code>docs&#47;architecture&#47;ci-baseline-recovery-yjbase-01.md</code> | 43 | 0 |
| <code>package.json</code> | 6 | 1 |
| <code>tests&#47;packaging&#47;baseline-recovery.test.cjs</code> | 82 | 0 |
| <code>tests&#47;test&#95;agent&#95;service&#95;settings&#95;cache.py</code> | 0 | 39 |
| <code>tests&#47;test&#95;intent&#95;router.py</code> | 0 | 48 |
| <code>tests&#47;test&#95;learning&#95;engine.py</code> | 0 | 60 |
| <code>tests&#47;test&#95;perf&#95;metrics.py</code> | 0 | 81 |

### 2026-10-09 · Update copyright information in LICENSE file

Commit: [ef47245253ded10543a3ff39be8d9e73f0f47601](https://github.com/YoungJibbit95/YJarvis/commit/ef47245253ded10543a3ff39be8d9e73f0f47601)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>LICENSE</code> | 674 | 0 |

### 2026-10-09 · fix: fix macos build (&#35;34)

Commit: [a23613aef7fa6973304b0db39fdd7b923599a0a4](https://github.com/YoungJibbit95/YJarvis/commit/a23613aef7fa6973304b0db39fdd7b923599a0a4)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.gitignore</code> | 38 | 16 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;audio.py</code> | 3 | 9 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;execution&#95;engine.py</code> | 131 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;&#95;&#95;init&#95;&#95;.py</code> | 3 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;confidence.py</code> | 33 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;context&#95;resolver.py</code> | 55 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;parser&#95;fast&#95;rules.py</code> | 14 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;parser&#95;semantic.py</code> | 211 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;intents&#47;router.py</code> | 103 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;native&#95;tools.py</code> | 73 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;schema.py</code> | 24 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;components.py</code> | 49 | 5 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;readiness.py</code> | 5 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;system&#95;telemetry.py</code> | 147 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tools&#47;capability&#95;tools.py</code> | 211 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tools&#47;providers&#47;&#95;&#95;init&#95;&#95;.py</code> | 19 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tools&#47;providers&#47;generic&#95;provider.py</code> | 307 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tools&#47;providers&#47;macos&#95;provider.py</code> | 43 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tools&#47;providers&#47;windows&#95;provider.py</code> | 24 | 0 |
| <code>apps&#47;desktop&#47;electron-builder.cjs</code> | 5 | 2 |
| <code>apps&#47;desktop&#47;electron&#47;packaged.cjs</code> | 2 | 2 |
| <code>apps&#47;desktop&#47;package-mac.mjs</code> | 67 | 0 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 46 | 2 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;ApprovalsPanel.tsx</code> | 61 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;ArcReactor.tsx</code> | 436 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;CommandPalette.tsx</code> | 72 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;DraftBubble.tsx</code> | 32 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;HUDPanel.tsx</code> | 49 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;JarvisChat.tsx</code> | 125 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;LiveClock.tsx</code> | 17 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;MessageBubble.tsx</code> | 55 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;SettingsPanel.tsx</code> | 535 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;SmartHomePanel.tsx</code> | 102 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;SystemStatus.tsx</code> | 32 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;TimelineRow.tsx</code> | 30 | 0 |
| <code>apps&#47;desktop&#47;src&#47;components&#47;Visualizer.tsx</code> | 65 | 0 |
| <code>apps&#47;desktop&#47;src&#47;index.css</code> | 127 | 0 |
| <code>docs&#47;architecture&#47;persistence-migrations.md</code> | 6 | 3 |
| <code>docs&#47;architecture&#47;windows-installer.md</code> | 5 | 3 |
| <code>docs&#47;development.md</code> | 8 | 0 |
| <code>electron-builder.config.js</code> | 18 | 0 |
| <code>package-lock.json</code> | 4 | 1 |
| <code>package.json</code> | 4 | 5 |
| <code>tests&#47;packaging&#47;packaged.test.cjs</code> | 3 | 1 |
| <code>tests&#47;persistence&#47;test&#95;initialization.py</code> | 39 | 1 |
| <code>tests&#47;test&#95;agent&#95;service&#95;settings&#95;cache.py</code> | 39 | 0 |
| <code>tests&#47;test&#95;execution&#95;engine.py</code> | 69 | 0 |
| <code>tests&#47;test&#95;intent&#95;router.py</code> | 48 | 0 |
| <code>tests&#47;test&#95;learning&#95;engine.py</code> | 60 | 0 |
| <code>tests&#47;test&#95;native&#95;tools.py</code> | 70 | 0 |
| <code>tests&#47;test&#95;perf&#95;metrics.py</code> | 81 | 0 |
| <code>tests&#47;test&#95;provider&#95;layer.py</code> | 42 | 0 |
| <code>tests&#47;test&#95;setup&#95;readiness.py</code> | 10 | 0 |

### 2026-10-08 · feat(setup): add verified model and voice installation walkthrough (&#35;33)

Commit: [2537e9362f2aeb97b3a07e80fb11f9156a56b994](https://github.com/YoungJibbit95/YJarvis/commit/2537e9362f2aeb97b3a07e80fb11f9156a56b994)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 2 | 2 |
| <code>CONTRIBUTING.md</code> | 7 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;audio.py</code> | 10 | 3 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;audio&#95;playback.py</code> | 10 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;db.py</code> | 18 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;main.py</code> | 11 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 7 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;components.py</code> | 191 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;downloads.py</code> | 167 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;install&#95;api.py</code> | 47 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;installation.py</code> | 247 | 0 |
| <code>apps&#47;desktop&#47;electron&#47;packaged.cjs</code> | 14 | 2 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 12 | 2 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 16 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;motion.css</code> | 15 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;GuidedInstaller.tsx</code> | 118 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupGate.tsx</code> | 15 | 8 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupStatusView.tsx</code> | 4 | 3 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;installTypes.ts</code> | 24 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 19 | 5 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 1 | 0 |
| <code>docs&#47;architecture&#47;guided-setup.md</code> | 123 | 0 |
| <code>docs&#47;development.md</code> | 3 | 0 |
| <code>tests&#47;desktop&#47;guided-setup.test.cjs</code> | 35 | 0 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 8 | 1 |
| <code>tests&#47;packaging&#47;backend-port.test.cjs</code> | 17 | 0 |
| <code>tests&#47;packaging&#47;packaged.test.cjs</code> | 1 | 1 |
| <code>tests&#47;test&#95;guided&#95;setup.py</code> | 255 | 0 |

### 2026-10-08 · &#91;Windows Desktop&#93; Add installer, Ollama startup and custom titlebar (&#35;32)

Commit: [37deeea6abfc7e1dc5b68d239f7e6e987bf42ffb](https://github.com/YoungJibbit95/YJarvis/commit/37deeea6abfc7e1dc5b68d239f7e6e987bf42ffb)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(desktop): add Windows installer and installed app startup

&#42; fix(desktop): retain the macOS system application menu</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 39 | 0 |
| <code>.gitignore</code> | 2 | 0 |
| <code>CONTRIBUTING.md</code> | 9 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;main.py</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;electron-builder.cjs</code> | 26 | 0 |
| <code>apps&#47;desktop&#47;electron&#47;main.cjs</code> | 59 | 6 |
| <code>apps&#47;desktop&#47;electron&#47;packaged.cjs</code> | 37 | 0 |
| <code>apps&#47;desktop&#47;electron&#47;preload.cjs</code> | 6 | 1 |
| <code>apps&#47;desktop&#47;package.json</code> | 4 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;DesktopFrame.tsx</code> | 22 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;desktop-frame.css</code> | 20 | 0 |
| <code>apps&#47;desktop&#47;src&#47;globals.d.ts</code> | 5 | 0 |
| <code>apps&#47;desktop&#47;src&#47;main.tsx</code> | 2 | 1 |
| <code>apps&#47;desktop&#47;vite.config.ts</code> | 1 | 0 |
| <code>docs&#47;architecture&#47;windows-installer.md</code> | 117 | 0 |
| <code>docs&#47;development.md</code> | 4 | 0 |
| <code>package-lock.json</code> | 2821 | 142 |
| <code>package.json</code> | 3 | 0 |
| <code>packaging&#47;agent.spec</code> | 19 | 0 |
| <code>packaging&#47;agent&#95;entry.py</code> | 23 | 0 |
| <code>packaging&#47;requirements.txt</code> | 2 | 0 |
| <code>scripts&#47;package-windows.mjs</code> | 31 | 0 |
| <code>scripts&#47;smoke-packaged-backend.mjs</code> | 55 | 0 |
| <code>scripts&#47;smoke-windows-installer.ps1</code> | 40 | 0 |
| <code>scripts&#47;startup.cjs</code> | 11 | 1 |
| <code>tests&#47;packaging&#47;electron-main.test.cjs</code> | 88 | 0 |
| <code>tests&#47;packaging&#47;ollama.test.cjs</code> | 26 | 0 |
| <code>tests&#47;packaging&#47;packaged.test.cjs</code> | 48 | 0 |
| <code>tests&#47;startup&#47;startup.test.cjs</code> | 3 | 1 |

### 2026-10-08 · feat(providers): add read-only Windows Start Menu app resolver (&#35;31)

Commit: [b6e4950061c7898d684551890354bd3b16d75a7d](https://github.com/YoungJibbit95/YJarvis/commit/b6e4950061c7898d684551890354bd3b16d75a7d)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 7 | 7 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;windows&#47;app&#95;resolver.py</code> | 143 | 0 |
| <code>docs&#47;architecture&#47;windows-app-resolver.md</code> | 103 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 27 | 0 |
| <code>tests&#47;test&#95;windows&#95;app&#95;resolver.py</code> | 418 | 0 |

### 2026-10-08 · feat(setup): add cross-platform base installers without models (&#35;30)

Commit: [013c5a0347c3843b260c9e4463898360a2062397](https://github.com/YoungJibbit95/YJarvis/commit/013c5a0347c3843b260c9e4463898360a2062397)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.gitattributes</code> | 3 | 0 |
| <code>.gitignore</code> | 1 | 0 |
| <code>README.md</code> | 14 | 1 |
| <code>docs&#47;development.md</code> | 6 | 1 |
| <code>setup&#47;README.md</code> | 163 | 0 |
| <code>setup&#47;activate.ps1</code> | 9 | 0 |
| <code>setup&#47;activate.sh</code> | 9 | 0 |
| <code>setup&#47;common.sh</code> | 37 | 0 |
| <code>setup&#47;install&#95;dependencies.py</code> | 65 | 0 |
| <code>setup&#47;linux.sh</code> | 79 | 0 |
| <code>setup&#47;macos.sh</code> | 37 | 0 |
| <code>setup&#47;windows.bat</code> | 9 | 0 |
| <code>setup&#47;windows.ps1</code> | 145 | 0 |
| <code>tests&#47;test&#95;bootstrap&#95;installers.py</code> | 179 | 0 |

### 2026-10-08 · feat(providers): add isolated Windows semantic clipboard writing (&#35;29)

Commit: [b18434105376993978411d29e6b5ba40da4b14a6](https://github.com/YoungJibbit95/YJarvis/commit/b18434105376993978411d29e6b5ba40da4b14a6)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 7 | 7 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;windows&#47;clipboard&#95;write.py</code> | 112 | 0 |
| <code>docs&#47;architecture&#47;windows-clipboard-write-provider.md</code> | 126 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 62 | 1 |
| <code>tests&#47;test&#95;windows&#95;clipboard&#95;write&#95;provider.py</code> | 383 | 0 |

### 2026-10-08 · docs: reflect merged isolated Windows clipboard-read provider (&#35;28)

Commit: [1cf5d54e06a227d211fe98a41061bb1368d3274a](https://github.com/YoungJibbit95/YJarvis/commit/1cf5d54e06a227d211fe98a41061bb1368d3274a)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>docs&#47;wiki&#47;README.md</code> | 14 | 2 |
| <code>docs&#47;wiki&#47;metadata.json</code> | 1 | 1 |
| <code>docs&#47;wiki&#47;pages&#47;Architektur.md</code> | 3 | 2 |
| <code>docs&#47;wiki&#47;pages&#47;Funktionen.md</code> | 2 | 1 |
| <code>docs&#47;wiki&#47;pages&#47;Plattformstatus.md</code> | 2 | 1 |
| <code>docs&#47;wiki&#47;pages&#47;Release-Notes.md</code> | 4 | 1 |
| <code>docs&#47;wiki&#47;pages&#47;Roadmap.md</code> | 5 | 5 |
| <code>docs&#47;wiki&#47;pages&#47;Tools-und-Integrationen.md</code> | 18 | 2 |

### 2026-10-08 · &#91;YJUX-V01&#93; Restore Jarvis visual identity and core product experience (&#35;27)

Commit: [71d7bbc6c550e0c85decab98dffdb055ee3b4200](https://github.com/YoungJibbit95/YJarvis/commit/71d7bbc6c550e0c85decab98dffdb055ee3b4200)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; feat(ui): restore Jarvis presence and product identity

&#42; fix(desktop): keep connection and action failures visible</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 2 | 2 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 253 | 232 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;ActionReview.tsx</code> | 38 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;AppFeedback.tsx</code> | 34 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;AppShell.tsx</code> | 9 | 10 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;InterfaceIcon.tsx</code> | 9 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;PresenceStage.tsx</code> | 41 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;app-shell.css</code> | 60 | 232 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;presence.css</code> | 62 | 0 |
| <code>apps&#47;desktop&#47;src&#47;design-system&#47;tokens.css</code> | 38 | 30 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;AcceleratorProfileView.tsx</code> | 1 | 1 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;ModelCatalogBrowser.tsx</code> | 13 | 6 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupGate.tsx</code> | 25 | 15 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 112 | 103 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 200 | 896 |
| <code>docs&#47;architecture&#47;yjarvis-ui-vision.md</code> | 181 | 0 |
| <code>tests&#47;desktop&#47;accelerator-profile.test.cjs</code> | 1 | 1 |
| <code>tests&#47;desktop&#47;load-setup.cjs</code> | 2 | 2 |
| <code>tests&#47;desktop&#47;product-presentation.test.cjs</code> | 225 | 0 |

### 2026-10-08 · &#91;Docs&#93; Establish technical wiki and automatic commit changelog (&#35;26)

Commit: [7419614bfa3ce97e038db9c0bec06f24c5b3acb6](https://github.com/YoungJibbit95/YJarvis/commit/7419614bfa3ce97e038db9c0bec06f24c5b3acb6)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; docs: establish reviewed technical wiki and commit changelog

&#42; ci: fetch complete history for documentation ledger tests

&#42; fix(docs): keep commit prose inert during wiki validation</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 4 | 0 |
| <code>.github&#47;workflows&#47;wiki-documentation.yml</code> | 97 | 0 |
| <code>docs&#47;development.md</code> | 10 | 0 |
| <code>docs&#47;wiki&#47;README.md</code> | 75 | 0 |
| <code>docs&#47;wiki&#47;metadata.json</code> | 5 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;API.md</code> | 47 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Architektur.md</code> | 62 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Chat-und-Desktop.md</code> | 46 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Dependencies.md</code> | 75 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Dokumentationspflege.md</code> | 63 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Entwicklung.md</code> | 66 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Funktionen.md</code> | 32 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Gedaechtnis-und-Routinen.md</code> | 40 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Home.md</code> | 50 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Installation-Windows.md</code> | 86 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Installation-macOS.md</code> | 73 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Plattformstatus.md</code> | 33 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Release-Notes.md</code> | 61 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Roadmap.md</code> | 71 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Setup.md</code> | 83 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Sicherheit-und-Daten.md</code> | 51 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Sprache-und-Audio.md</code> | 50 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Tools-und-Integrationen.md</code> | 67 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;Troubleshooting.md</code> | 35 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;YJarvis-Documentation-and-Wiki.md</code> | 36 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;&#95;Footer.md</code> | 4 | 0 |
| <code>docs&#47;wiki&#47;pages&#47;&#95;Sidebar.md</code> | 32 | 0 |
| <code>scripts&#47;build&#95;wiki.py</code> | 154 | 0 |
| <code>tests&#47;documentation&#47;test&#95;wiki&#95;builder.py</code> | 97 | 0 |

### 2026-10-08 · feat(providers): add isolated Windows semantic clipboard reading (&#35;25)

Commit: [9d56454027570d9f338073d349a66a2b0b7a64fe](https://github.com/YoungJibbit95/YJarvis/commit/9d56454027570d9f338073d349a66a2b0b7a64fe)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 7 | 7 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;windows&#47;clipboard&#95;read.py</code> | 96 | 0 |
| <code>docs&#47;architecture&#47;windows-clipboard-read-provider.md</code> | 100 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 56 | 1 |
| <code>tests&#47;test&#95;windows&#95;clipboard&#95;provider.py</code> | 318 | 0 |

### 2026-10-08 · feat(setup): add read-only Windows accelerator profile (&#35;24)

Commit: [da5bd07a9836b53461161bb7747fa26ed83fc32a](https://github.com/YoungJibbit95/YJarvis/commit/da5bd07a9836b53461161bb7747fa26ed83fc32a)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 2 | 2 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;accelerator&#95;profile.py</code> | 28 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;accelerators.py</code> | 105 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 7 | 0 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 7 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;AcceleratorProfileView.tsx</code> | 55 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;HardwareProfileView.tsx</code> | 2 | 1 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;acceleratorProfile.ts</code> | 41 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 5 | 0 |
| <code>docs&#47;architecture&#47;windows-accelerator-profile.md</code> | 142 | 0 |
| <code>tests&#47;desktop&#47;accelerator-profile.test.cjs</code> | 72 | 0 |
| <code>tests&#47;desktop&#47;hardware-profile.test.cjs</code> | 1 | 1 |
| <code>tests&#47;test&#95;accelerator&#95;profile.py</code> | 264 | 0 |

### 2026-10-08 · feat(providers): add isolated Windows semantic URL opening (&#35;23)

Commit: [bd1f92d671ec43957e52c51ea3b673ea53ed549d](https://github.com/YoungJibbit95/YJarvis/commit/bd1f92d671ec43957e52c51ea3b673ea53ed549d)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 7 | 7 |
| <code>CONTRIBUTING.md</code> | 10 | 10 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;windows&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;providers&#47;windows&#47;url&#95;open.py</code> | 27 | 0 |
| <code>docs&#47;architecture&#47;windows-url-provider.md</code> | 86 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 59 | 5 |
| <code>tests&#47;test&#95;windows&#95;url&#95;provider.py</code> | 167 | 0 |

### 2026-10-08 · feat(setup): add read-only baseline hardware profile (&#35;22)

Commit: [e79893fd17bd4fe967b9a31873d9744d7d050e76](https://github.com/YoungJibbit95/YJarvis/commit/e79893fd17bd4fe967b9a31873d9744d7d050e76)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 4 | 4 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;hardware&#95;profile.py</code> | 20 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;main.py</code> | 1 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 8 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;hardware.py</code> | 105 | 0 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 7 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;HardwareProfileView.tsx</code> | 57 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupGate.tsx</code> | 2 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupStatusView.tsx</code> | 2 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;hardwareProfile.ts</code> | 34 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 8 | 0 |
| <code>docs&#47;architecture&#47;baseline-hardware-profile.md</code> | 127 | 0 |
| <code>tests&#47;desktop&#47;hardware-profile.test.cjs</code> | 65 | 0 |
| <code>tests&#47;desktop&#47;load-setup.cjs</code> | 17 | 0 |
| <code>tests&#47;desktop&#47;model-catalog.test.cjs</code> | 1 | 14 |
| <code>tests&#47;test&#95;hardware&#95;profile.py</code> | 206 | 0 |

### 2026-10-08 · feat(runtime): add semantic provider registry and availability (&#35;21)

Commit: [16f4be575a627edcc0084541e36a56be77a21d69](https://github.com/YoungJibbit95/YJarvis/commit/16f4be575a627edcc0084541e36a56be77a21d69)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 10 | 10 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;provider&#95;registry.py</code> | 51 | 0 |
| <code>docs&#47;architecture&#47;capability-provider-registry.md</code> | 75 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 32 | 13 |
| <code>tests&#47;test&#95;provider&#95;registry.py</code> | 194 | 0 |

### 2026-10-08 · feat(setup): add read-only model catalog browser (&#35;20)

Commit: [28c30f6f460076e4f5f0c049b256a53a0541288b](https://github.com/YoungJibbit95/YJarvis/commit/28c30f6f460076e4f5f0c049b256a53a0541288b)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;workflows&#47;ci.yml</code> | 4 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 6 | 0 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 7 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;ModelCatalogBrowser.tsx</code> | 82 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupGate.tsx</code> | 2 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupStatusView.tsx</code> | 2 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;modelCatalog.ts</code> | 85 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 18 | 0 |
| <code>docs&#47;architecture&#47;model-catalog-browser.md</code> | 103 | 0 |
| <code>tests&#47;desktop&#47;model-catalog.test.cjs</code> | 100 | 0 |
| <code>tests&#47;test&#95;model&#95;catalog&#95;api.py</code> | 54 | 0 |

### 2026-10-08 · feat(runtime): add isolated semantic tool execution kernel (&#35;19)

Commit: [ac5b73d59513d8835cc59f495c8931d99a62d0cb](https://github.com/YoungJibbit95/YJarvis/commit/ac5b73d59513d8835cc59f495c8931d99a62d0cb)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 7 | 5 |
| <code>CONTRIBUTING.md</code> | 10 | 8 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;tool&#95;runtime.py</code> | 38 | 0 |
| <code>docs&#47;architecture&#47;semantic-tool-runtime-kernel.md</code> | 71 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 82 | 15 |
| <code>tests&#47;test&#95;tool&#95;runtime.py</code> | 157 | 0 |

### 2026-10-08 · feat(setup): introduce curated offline model catalog (&#35;17)

Commit: [210da7cd5f3f104af40ef07a24c9aba0564a4f32](https://github.com/YoungJibbit95/YJarvis/commit/210da7cd5f3f104af40ef07a24c9aba0564a4f32)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;bundled&#95;model&#95;catalog.py</code> | 75 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;model&#95;catalog.py</code> | 109 | 0 |
| <code>docs&#47;architecture&#47;model-catalog.md</code> | 148 | 0 |
| <code>tests&#47;test&#95;model&#95;catalog.py</code> | 197 | 0 |

### 2026-10-08 · refactor(domain): establish semantic capability catalog lookup (&#35;18)

Commit: [b275eb6c52250d6f76246da58695a5dd709d21d6](https://github.com/YoungJibbit95/YJarvis/commit/b275eb6c52250d6f76246da58695a5dd709d21d6)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 5 | 4 |
| <code>CONTRIBUTING.md</code> | 8 | 8 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;capability&#95;catalog.py</code> | 55 | 23 |
| <code>docs&#47;architecture&#47;semantic-capability-catalog.md</code> | 65 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 6 | 3 |
| <code>tests&#47;test&#95;capability&#95;catalog.py</code> | 65 | 1 |

### 2026-10-08 · feat(setup): add read-only readiness inspection and first-run gate (&#35;15)

Commit: [b553e44a52d37d37ec6a2bb0baae64f366c0ee44](https://github.com/YoungJibbit95/YJarvis/commit/b553e44a52d37d37ec6a2bb0baae64f366c0ee44)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;main.py</code> | 2 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;api.py</code> | 24 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;setup&#95;readiness.py</code> | 112 | 0 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 40 | 12 |
| <code>apps&#47;desktop&#47;src&#47;api.ts</code> | 11 | 2 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;AppShell.tsx</code> | 8 | 4 |
| <code>apps&#47;desktop&#47;src&#47;main.tsx</code> | 2 | 2 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupGate.tsx</code> | 71 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;SetupStatusView.tsx</code> | 58 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;setup.css</code> | 76 | 0 |
| <code>apps&#47;desktop&#47;src&#47;setup&#47;types.ts</code> | 35 | 0 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 1 | 0 |
| <code>docs&#47;architecture&#47;setup-readiness.md</code> | 130 | 0 |
| <code>tests&#47;test&#95;setup&#95;readiness.py</code> | 193 | 0 |

### 2026-10-08 · feat(domain): add typed capability output contracts (&#35;16)

Commit: [eab13268f3358576741115a97b310be6b277d415](https://github.com/YoungJibbit95/YJarvis/commit/eab13268f3358576741115a97b310be6b277d415)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 4 | 4 |
| <code>CONTRIBUTING.md</code> | 8 | 8 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;capability&#95;catalog.py</code> | 27 | 22 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;tool&#95;outputs.py</code> | 51 | 0 |
| <code>docs&#47;architecture&#47;semantic-tool-spec.md</code> | 3 | 2 |
| <code>docs&#47;architecture&#47;typed-tool-inputs.md</code> | 3 | 0 |
| <code>docs&#47;architecture&#47;typed-tool-outputs.md</code> | 107 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 8 | 2 |
| <code>tests&#47;domain&#47;test&#95;tool&#95;outputs.py</code> | 101 | 0 |
| <code>tests&#47;fixtures&#47;tool&#95;contract&#95;baseline&#95;05b1.json</code> | 43 | 0 |
| <code>tests&#47;fixtures&#47;tool&#95;outputs.json</code> | 20 | 0 |
| <code>tests&#47;test&#95;capability&#95;catalog.py</code> | 30 | 1 |

### 2026-10-08 · feat(domain): add typed capability input contracts (&#35;13)

Commit: [a79cc256ae0d4bc2df4f0a631812f5a1f7d83b97](https://github.com/YoungJibbit95/YJarvis/commit/a79cc256ae0d4bc2df4f0a631812f5a1f7d83b97)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 4 | 4 |
| <code>CONTRIBUTING.md</code> | 8 | 8 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;capability&#95;catalog.py</code> | 31 | 22 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;tool&#95;inputs.py</code> | 133 | 0 |
| <code>docs&#47;architecture&#47;semantic-tool-spec.md</code> | 3 | 0 |
| <code>docs&#47;architecture&#47;typed-tool-inputs.md</code> | 101 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 11 | 2 |
| <code>tests&#47;domain&#47;test&#95;tool&#95;inputs.py</code> | 206 | 0 |
| <code>tests&#47;fixtures&#47;tool&#95;inputs.json</code> | 20 | 0 |
| <code>tests&#47;test&#95;capability&#95;catalog.py</code> | 22 | 2 |

### 2026-10-08 · feat(ui): extract application shell and responsive navigation (&#35;14)

Commit: [65a3d974adb4f8e2e9ba72fe5d47a5b9b44b95ab](https://github.com/YoungJibbit95/YJarvis/commit/65a3d974adb4f8e2e9ba72fe5d47a5b9b44b95ab)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 19 | 67 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;AppShell.tsx</code> | 131 | 0 |
| <code>apps&#47;desktop&#47;src&#47;app&#47;app-shell.css</code> | 236 | 0 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 1 | 285 |
| <code>docs&#47;architecture&#47;product-application-shell.md</code> | 112 | 0 |

### 2026-10-07 · feat(ui): establish YJUX-00A design tokens and native primitives (&#35;12)

Commit: [1c9a338137c6211f88f88239d82cfb189d47ef7d](https://github.com/YoungJibbit95/YJarvis/commit/1c9a338137c6211f88f88239d82cfb189d47ef7d)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;desktop&#47;src&#47;design-system&#47;primitives.css</code> | 109 | 0 |
| <code>apps&#47;desktop&#47;src&#47;design-system&#47;tokens.css</code> | 44 | 0 |
| <code>apps&#47;desktop&#47;src&#47;styles.css</code> | 18 | 104 |
| <code>docs&#47;architecture&#47;product-experience-foundations.md</code> | 111 | 0 |

### 2026-10-07 · feat(domain): add inert semantic tool specs and legacy capability catalog (&#35;11)

Commit: [35a04e43598611e6cfc5c67ccafa05ae9915ad74](https://github.com/YoungJibbit95/YJarvis/commit/35a04e43598611e6cfc5c67ccafa05ae9915ad74)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 5 |
| <code>CONTRIBUTING.md</code> | 10 | 9 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;&#95;&#95;init&#95;&#95;.py</code> | 3 | 1 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;capability&#95;catalog.py</code> | 63 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;tool&#95;spec.py</code> | 30 | 0 |
| <code>docs&#47;architecture&#47;semantic-tool-spec.md</code> | 115 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 5 | 0 |
| <code>tests&#47;domain&#47;test&#95;tool&#95;spec.py</code> | 90 | 0 |
| <code>tests&#47;test&#95;capability&#95;catalog.py</code> | 102 | 0 |

### 2026-10-07 · fix(startup): confirm Ollama health before taking local ownership (&#35;10)

Commit: [bc18eb2fd11cc753e110acdf3d9a4472edf3950c](https://github.com/YoungJibbit95/YJarvis/commit/bc18eb2fd11cc753e110acdf3d9a4472edf3950c)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 9 | 9 |
| <code>docs&#47;architecture&#47;ollama-reuse-reliability.md</code> | 70 | 0 |
| <code>scripts&#47;startup.cjs</code> | 8 | 1 |
| <code>tests&#47;startup&#47;startup.test.cjs</code> | 120 | 4 |

### 2026-10-07 · &#91;YJ2-04B&#93; Isolate legacy planner adapter (&#35;9)

Commit: [662c6e73c40a6a5fba194b9cb9f81c2df151339c](https://github.com/YoungJibbit95/YJarvis/commit/662c6e73c40a6a5fba194b9cb9f81c2df151339c)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; test(planning): characterize legacy planner fallback and learning resolution

&#42; refactor(planning): isolate legacy planner behind a small adapter</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 5 | 5 |
| <code>CONTRIBUTING.md</code> | 8 | 8 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;planner.py</code> | 58 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;routing.py</code> | 4 | 40 |
| <code>docs&#47;architecture&#47;README.md</code> | 9 | 0 |
| <code>docs&#47;architecture&#47;deterministic-routing-stages.md</code> | 4 | 0 |
| <code>docs&#47;architecture&#47;legacy-planner-adapter.md</code> | 61 | 0 |
| <code>tests&#47;test&#95;legacy&#95;planner&#95;adapter.py</code> | 198 | 0 |
| <code>tests&#47;test&#95;routing&#95;stages.py</code> | 4 | 3 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 2 | 2 |

### 2026-10-07 · &#91;YJ2-04A&#93; Extract deterministic routing stages (&#35;8)

Commit: [db6dd6738e8d55a61fbcc0af7ef364d80fbd9d31](https://github.com/YoungJibbit95/YJarvis/commit/db6dd6738e8d55a61fbcc0af7ef364d80fbd9d31)

<details><summary>Commit-Beschreibung</summary>

<pre>Externally reviewed and explicitly approved by the user.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 5 | 5 |
| <code>CONTRIBUTING.md</code> | 8 | 7 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;routing.py</code> | 39 | 115 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;routing&#95;stages.py</code> | 158 | 0 |
| <code>docs&#47;architecture&#47;README.md</code> | 9 | 0 |
| <code>docs&#47;architecture&#47;deterministic-routing-stages.md</code> | 77 | 0 |
| <code>tests&#47;test&#95;routing&#95;stages.py</code> | 252 | 0 |

### 2026-10-07 · &#91;YJW-00B&#93; Enable native Windows text&#47;core startup (&#35;7)

Commit: [399ce0b580ac64419cf53ee09d3c2cafafbe5906](https://github.com/YoungJibbit95/YJarvis/commit/399ce0b580ac64419cf53ee09d3c2cafafbe5906)

<details><summary>Commit-Beschreibung</summary>

<pre>Externally reviewed and explicitly approved by the user.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.env.example</code> | 3 | 1 |
| <code>.github&#47;workflows&#47;ci.yml</code> | 10 | 0 |
| <code>AGENTS.md</code> | 6 | 6 |
| <code>CONTRIBUTING.md</code> | 10 | 10 |
| <code>apps&#47;desktop&#47;electron&#47;main.cjs</code> | 27 | 104 |
| <code>apps&#47;desktop&#47;package.json</code> | 1 | 1 |
| <code>docs&#47;architecture&#47;README.md</code> | 7 | 0 |
| <code>docs&#47;architecture&#47;windows-core-startup.md</code> | 77 | 0 |
| <code>docs&#47;development.md</code> | 80 | 9 |
| <code>package.json</code> | 5 | 4 |
| <code>scripts&#47;dev.mjs</code> | 77 | 0 |
| <code>scripts&#47;startup.cjs</code> | 146 | 0 |
| <code>tests&#47;startup&#47;startup.test.cjs</code> | 223 | 0 |

### 2026-10-07 · &#91;YJW-00A&#93; Establish Windows test and CI baseline (&#35;6)

Commit: [495a6c63dde1b9bdc2fd3c657fdd1e1d5cd0574d](https://github.com/YoungJibbit95/YJarvis/commit/495a6c63dde1b9bdc2fd3c657fdd1e1d5cd0574d)

<details><summary>Commit-Beschreibung</summary>

<pre>Externally reviewed and accepted Windows test and CI baseline.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;pull&#95;request&#95;template.md</code> | 3 | 3 |
| <code>.github&#47;workflows&#47;ci.yml</code> | 78 | 0 |
| <code>AGENTS.md</code> | 6 | 5 |
| <code>CONTRIBUTING.md</code> | 13 | 10 |
| <code>docs&#47;architecture&#47;README.md</code> | 7 | 0 |
| <code>docs&#47;architecture&#47;windows-test-ci-baseline.md</code> | 75 | 0 |
| <code>docs&#47;development.md</code> | 47 | 7 |
| <code>requirements-dev.txt</code> | 3 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 40 | 5 |
| <code>tests&#47;test&#95;tool&#95;security.py</code> | 4 | 2 |

### 2026-10-07 · &#91;YJ2-03&#93; Extract TurnEngine orchestration shell (&#35;5)

Commit: [65490d251a24287dba1329dfaa8c70102a5e41e6](https://github.com/YoungJibbit95/YJarvis/commit/65490d251a24287dba1329dfaa8c70102a5e41e6)

<details><summary>Commit-Beschreibung</summary>

<pre>&#42; test(orchestration): characterize legacy turn and approval lifecycle

&#42; refactor(orchestration): extract behavior-preserving TurnEngine shell</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>AGENTS.md</code> | 13 | 5 |
| <code>CONTRIBUTING.md</code> | 26 | 13 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;agent&#95;service.py</code> | 25 | 592 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;responses.py</code> | 268 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;legacy&#95;routing.py</code> | 213 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;orchestration&#47;turn&#95;engine.py</code> | 171 | 0 |
| <code>docs&#47;architecture&#47;02&#95;WINDOWS&#95;CROSS&#95;PLATFORM&#95;ARCHITECTURE&#95;ADDENDUM.md</code> | 286 | 0 |
| <code>docs&#47;architecture&#47;README.md</code> | 14 | 0 |
| <code>docs&#47;architecture&#47;turn-engine-shell.md</code> | 126 | 0 |
| <code>tests&#47;test&#95;turn&#95;lifecycle.py</code> | 480 | 0 |

### 2026-10-06 · Merge pull request &#35;4 from YoungJibbit95&#47;yjv2&#47;02-persistence-migrations

Commit: [ffe58b2d9259129641244524689165c08d548c84](https://github.com/YoungJibbit95/YJarvis/commit/ffe58b2d9259129641244524689165c08d548c84)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;db.py</code> | 7 | 111 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;&#95;&#95;init&#95;&#95;.py</code> | 6 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;errors.py</code> | 13 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;migrations&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;migrations&#47;v001&#95;baseline.py</code> | 101 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;registry.py</code> | 42 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;runner.py</code> | 111 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;schema.py</code> | 67 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;sql.py</code> | 71 | 0 |
| <code>docs&#47;architecture&#47;persistence-migrations.md</code> | 222 | 0 |
| <code>tests&#47;fixtures&#47;legacy&#95;v1&#95;schema.sql</code> | 109 | 0 |
| <code>tests&#47;persistence&#47;conftest.py</code> | 98 | 0 |
| <code>tests&#47;persistence&#47;test&#95;database&#95;integration.py</code> | 125 | 0 |
| <code>tests&#47;persistence&#47;test&#95;fail&#95;closed.py</code> | 152 | 0 |
| <code>tests&#47;persistence&#47;test&#95;initialization.py</code> | 84 | 0 |
| <code>tests&#47;persistence&#47;test&#95;registry&#95;atomicity.py</code> | 143 | 0 |
| <code>tests&#47;persistence&#47;test&#95;sqlite&#95;transactions.py</code> | 140 | 0 |

### 2026-10-06 · test(persistence): prove legacy preservation, atomic rollback and WAL compatibility

Commit: [6d683e512f912924859977da91912aa831e145ed](https://github.com/YoungJibbit95/YJarvis/commit/6d683e512f912924859977da91912aa831e145ed)

<details><summary>Commit-Beschreibung</summary>

<pre>Add independent frozen V1 fixtures and real-file tests for fresh&#47;adopted databases, existing Database APIs, FTS triggers, version ordering, failures and concurrent starts. Document conservative recognition, transaction ownership and recovery limits.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>docs&#47;architecture&#47;persistence-migrations.md</code> | 222 | 0 |
| <code>tests&#47;fixtures&#47;legacy&#95;v1&#95;schema.sql</code> | 109 | 0 |
| <code>tests&#47;persistence&#47;conftest.py</code> | 98 | 0 |
| <code>tests&#47;persistence&#47;test&#95;database&#95;integration.py</code> | 125 | 0 |
| <code>tests&#47;persistence&#47;test&#95;fail&#95;closed.py</code> | 152 | 0 |
| <code>tests&#47;persistence&#47;test&#95;initialization.py</code> | 84 | 0 |
| <code>tests&#47;persistence&#47;test&#95;registry&#95;atomicity.py</code> | 143 | 0 |
| <code>tests&#47;persistence&#47;test&#95;sqlite&#95;transactions.py</code> | 140 | 0 |

### 2026-10-06 · feat(persistence): add atomic migration runner and safe V1 adoption

Commit: [41c0f3f1c0d66fe45dfc62d72d4e90c78f897d11](https://github.com/YoungJibbit95/YJarvis/commit/41c0f3f1c0d66fe45dfc62d72d4e90c78f897d11)

<details><summary>Commit-Beschreibung</summary>

<pre>Extract the frozen legacy schema, validate full schema&#47;history&#47;integrity before adoption, and commit each pending batch atomically. Preserve existing Database CRUD&#47;defaults and keep Domain Contracts isolated.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;db.py</code> | 7 | 111 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;&#95;&#95;init&#95;&#95;.py</code> | 6 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;errors.py</code> | 13 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;migrations&#47;&#95;&#95;init&#95;&#95;.py</code> | 1 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;migrations&#47;v001&#95;baseline.py</code> | 101 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;registry.py</code> | 42 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;runner.py</code> | 111 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;schema.py</code> | 67 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;persistence&#47;sql.py</code> | 71 | 0 |

### 2026-10-06 · Merge pull request &#35;3 from YoungJibbit95&#47;yjv2&#47;01-domain-contracts

Commit: [f94799134a703920fef9e8d594a34b844a7afcfb](https://github.com/YoungJibbit95/YJarvis/commit/f94799134a703920fef9e8d594a34b844a7afcfb)

Keine Dateiänderungen gegenüber dem ersten Parent.

### 2026-10-06 · test(domain): cover contract boundaries, DAG validation and runtime isolation

Commit: [491e03de101f9d858d638e6542867f4dbf1b2ae8](https://github.com/YoungJibbit95/YJarvis/commit/491e03de101f9d858d638e6542867f4dbf1b2ae8)

<details><summary>Commit-Beschreibung</summary>

<pre>Document the Pydantic choice, validation semantics, mutation limits and YJ2-01 no-runtime-integration boundary.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>docs&#47;architecture&#47;domain-contracts-v2.md</code> | 209 | 0 |
| <code>tests&#47;domain&#47;conftest.py</code> | 70 | 0 |
| <code>tests&#47;domain&#47;test&#95;action.py</code> | 93 | 0 |
| <code>tests&#47;domain&#47;test&#95;contract&#95;boundaries.py</code> | 140 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 101 | 0 |
| <code>tests&#47;domain&#47;test&#95;plan.py</code> | 135 | 0 |
| <code>tests&#47;domain&#47;test&#95;policy&#95;observation.py</code> | 77 | 0 |
| <code>tests&#47;domain&#47;test&#95;turn.py</code> | 65 | 0 |

### 2026-10-06 · feat(domain): add isolated V2 contracts and deterministic validation

Commit: [22512e84e27d76739503f3c89a90de4617d4f4cf](https://github.com/YoungJibbit95/YJarvis/commit/22512e84e27d76739503f3c89a90de4617d4f4cf)

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;&#95;&#95;init&#95;&#95;.py</code> | 23 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;action.py</code> | 42 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;common.py</code> | 115 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;observation.py</code> | 28 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;plan.py</code> | 93 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;policy.py</code> | 23 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;turn.py</code> | 48 | 0 |

### 2026-10-06 · &#91;YJ2-01&#93; Introduce V2 domain contracts (&#35;2)

Commit: [744fd50e499acd0656b9592cbf4b3e6805e97e57](https://github.com/YoungJibbit95/YJarvis/commit/744fd50e499acd0656b9592cbf4b3e6805e97e57)

<details><summary>Commit-Beschreibung</summary>

<pre>Introduce isolated V2 domain records and focused validation&#47;isolation tests without wiring them into the legacy runtime.

Externally reviewed and explicitly accepted by the user. Preserve the accepted UUID, nonempty-plan, tuple&#47;JSON-array, DAG, observation error-code and no-execution-authority decisions.

YJ2-02 is authorized only after all four baseline checks pass on this main commit.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;&#95;&#95;init&#95;&#95;.py</code> | 23 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;action.py</code> | 42 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;common.py</code> | 115 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;observation.py</code> | 28 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;plan.py</code> | 93 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;policy.py</code> | 23 | 0 |
| <code>apps&#47;agent&#47;jarvis&#95;agent&#47;domain&#47;turn.py</code> | 48 | 0 |
| <code>docs&#47;architecture&#47;domain-contracts-v2.md</code> | 209 | 0 |
| <code>tests&#47;domain&#47;conftest.py</code> | 70 | 0 |
| <code>tests&#47;domain&#47;test&#95;action.py</code> | 93 | 0 |
| <code>tests&#47;domain&#47;test&#95;contract&#95;boundaries.py</code> | 140 | 0 |
| <code>tests&#47;domain&#47;test&#95;domain&#95;isolation.py</code> | 101 | 0 |
| <code>tests&#47;domain&#47;test&#95;plan.py</code> | 135 | 0 |
| <code>tests&#47;domain&#47;test&#95;policy&#95;observation.py</code> | 77 | 0 |
| <code>tests&#47;domain&#47;test&#95;turn.py</code> | 65 | 0 |

### 2026-10-06 · &#91;YJ2-00&#93; Establish baseline CI and architecture guardrails (&#35;1)

Commit: [76180f594319a076a6d8e8be74ee4584c6e9d029](https://github.com/YoungJibbit95/YJarvis/commit/76180f594319a076a6d8e8be74ee4584c6e9d029)

<details><summary>Commit-Beschreibung</summary>

<pre>Establish Python tests&#47;lint and desktop typecheck&#47;build CI, preserve the supplied V2 architecture, and document development setup and one-step external-review guardrails.

Includes two type-only Web Audio corrections; no intentional runtime behavior changes or runtime dependency upgrades.

Merged following the user&#x27;s explicit acceptance of the external YJ2-00 review. YJ2-01 remains gated on all four checks passing on this main commit.</pre>

</details>

| Geänderter Pfad | Hinzugefügt | Entfernt |
|---|---:|---:|
| <code>.github&#47;pull&#95;request&#95;template.md</code> | 65 | 0 |
| <code>.github&#47;workflows&#47;ci.yml</code> | 118 | 0 |
| <code>.gitignore</code> | 5 | 0 |
| <code>.nvmrc</code> | 1 | 0 |
| <code>.python-version</code> | 1 | 0 |
| <code>AGENTS.md</code> | 25 | 0 |
| <code>CONTRIBUTING.md</code> | 80 | 0 |
| <code>README.md</code> | 30 | 5 |
| <code>apps&#47;desktop&#47;package.json</code> | 1 | 0 |
| <code>apps&#47;desktop&#47;src&#47;App.tsx</code> | 2 | 2 |
| <code>docs&#47;architecture&#47;README.md</code> | 30 | 0 |
| <code>docs&#47;architecture&#47;YJarvis&#95;V2&#95;Architecture&#95;and&#95;Browser&#95;Agent&#95;Master&#95;Prompt.md</code> | 3338 | 0 |
| <code>docs&#47;development.md</code> | 205 | 0 |
| <code>package.json</code> | 1 | 0 |
| <code>pytest.ini</code> | 3 | 0 |
| <code>requirements-dev.txt</code> | 3 | 0 |
| <code>ruff.toml</code> | 8 | 0 |
| <code>tests&#47;test&#95;repository&#95;guardrails.py</code> | 39 | 0 |



---
Fachlich geprüft: 2026-10-08 · [Quellstand 7419614bfa3c](https://github.com/YoungJibbit95/YJarvis/commit/7419614bfa3ce97e038db9c0bec06f24c5b3acb6). Git-Historie veröffentlicht bis [07b165d3844a](https://github.com/YoungJibbit95/YJarvis/commit/07b165d3844a0c003118e9d47f47911cd5415571).
