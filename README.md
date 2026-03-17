# Lyncs AI — Complete System Design Documentation

**Classification:** Production Architecture · Active Version · March 2026
**Source Authority:** Synthesized from four verified architecture and engineering documents

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Design Goals & Principles](#2-design-goals--principles)
3. [System Architecture Overview](#3-system-architecture-overview)
4. [Core Dual-Path Architecture](#4-core-dual-path-architecture)
5. [Real-Time Voice Pipeline](#5-real-time-voice-pipeline)
6. [Agentic Navigation Engine](#6-agentic-navigation-engine)
   - 6.1 [Route Registry — Source of Truth](#61-route-registry--source-of-truth)
   - 6.2 [Scoring Engine](#62-scoring-engine)
   - 6.3 [Disambiguation & Navigation Suggestion Card](#63-disambiguation--navigation-suggestion-card)
   - 6.4 [Navigation Memory](#64-navigation-memory)
7. [Robust Form Filling Engine](#7-robust-form-filling-engine)
   - 7.1 [Universal DOM Scanner](#71-universal-dom-scanner)
   - 7.2 [Execution Orchestrator](#72-execution-orchestrator)
   - 7.3 [6-Tier Field Discovery Cascade](#73-6-tier-field-discovery-cascade)
   - 7.4 [Create Mode vs Edit Mode — ID Parameter Routing](#74-create-mode-vs-edit-mode--id-parameter-routing)
   - 7.5 [In-Page Interaction Support](#75-in-page-interaction-support)
8. [Robust Execution Tool Registry](#8-robust-execution-tool-registry)
9. [Sensor–Think–Act Pipeline](#9-sensorthinkact-pipeline)
10. [Active Component Map](#10-active-component-map)
11. [Technology Stack](#11-technology-stack)
12. [Performance Benchmarks](#12-performance-benchmarks)
13. [Security & Compliance](#13-security--compliance)

---

## 1. Executive Summary

Lyncs AI is a **multimodal, real-time agentic assistant** deeply integrated into the Lyncs ERP ecosystem. It is engineered to increase operational efficiency by automating high-frequency enterprise tasks — navigation, record creation, record editing, and form filling — through continuous voice interaction and autonomous DOM control.

The system replaces the traditional **"Stop-and-Process"** voice architecture (STT → LLM → TTS) with a **continuous, low-latency audio-to-audio pipeline** powered by the GPT-4o Realtime API. This provides a zero-latency, "Human-in-the-loop" experience where the AI reasons over live audio without discrete transcription or synthesis steps.

Lyncs AI operates as a **Multimodal Human-AI Bridge** across two integrated communication pathways:

- **Pathway A — Real-Time Voice** for immediate, sub-second voice-to-voice interaction
- **Pathway B — Neural Bridge** for complex, multi-step Copilot-style planned execution

The system's intelligence is anchored by two dedicated engines: the **Agentic Navigation Engine** for deterministic intent-to-route resolution, and the **Robust Form Filling Engine** for reliable DOM-level UI interaction — supporting both record creation and record editing flows across all ERP modules.

> This document covers the **active production implementation** as of March 2026. All components described are verified to be in the current production path.

---

## 2. Design Goals & Principles

The architecture is governed by four non-negotiable engineering principles.

### Zero Latency

Sub-second response times for all voice and UI interactions. The system targets audio Time-to-First-Byte (TTFB) under 800ms and UI interaction execution under 100ms. Every architectural decision — from WebRTC transport to in-memory audio processing — is made in service of this goal.

### Multimodality

Concurrent, simultaneous support for voice input, text interaction, and live visual UI feedback. Voice, chat, and autonomous DOM control operate in parallel at all times without forcing the user into a single interaction mode.

### Deterministic Guardrails

Navigation and data entry are resolved using **structured registries** rather than relying on LLM inference. The `routeRegistry.ts` is the single source of truth for all routing decisions. The form-filling cascade uses physical DOM inspection — not model guesses — to locate input targets. If the scoring engine cannot produce a match with sufficient confidence, it explicitly asks the user for clarification rather than taking a wrong action.

### Resilience

Graceful, transparent fallbacks for network interruptions (WebRTC disconnection) and external API unavailability. The system degrades gracefully rather than failing hard, ensuring uninterrupted ERP operations.

---

## 3. System Architecture Overview

Lyncs AI operates across three architectural tiers: the **Client Tier** (React browser), the **Transport Tier** (WebRTC + WebSocket), and the **Agent Tier** (Python workers + LLM).

```mermaid
graph TB
    subgraph ClientTier["Client Tier — React Application"]
        direction TB
        Chat["DoubtBot & ProChat UI\nText chat + voice interface"]
        VC["VoiceControl Provider\nAudio capture + transcript display"]
        FF["RobustFormFiller Engine\nCreate & Edit DOM execution"]
        LKC["LiveKit Client SDK\nWebRTC session management"]
        Reg["routeRegistry.ts\nSemantic route map · permissions · roles"]
        Scorer["routeScorer.ts\n100-pt scoring engine"]
        NavCard["NavigationSuggestionCard.tsx\nDisambiguation UI"]
        NavMem["navigationMemory.ts\nQuery → Route memory cache"]
    end

    subgraph TransportTier["Transport Tier"]
        direction LR
        Audio["Continuous Audio Stream\nPCM16 · 24kHz Mono"]
        JSON["Structured Action Frames\nJSON Commands via Data Channel"]
        REST["RAG & Auth Calls\nHTTP REST"]
    end

    subgraph AgentTier["Agent Tier — Python Backend"]
        direction TB
        Agent["livekit_agent.py\nRealtime Worker + Tool Orchestrator"]
        Bridge["ws_router.py\nNeural Bridge · FastAPI WebSocket"]
        LLM["GPT-4o Realtime API\nMultimodal Inference"]
        FastAPI["main.py\nFastAPI — RAG · ERP · Auth"]
        RAG["Qdrant Vector DB\nRAG Documentation Store"]
    end

    Chat <--> VC
    VC <--> LKC
    Reg --> Scorer --> NavCard
    NavCard --> NavMem
    NavMem --> Reg
    LKC <--> Audio
    LKC <--> JSON
    VC <--> REST
    Audio <--> Agent
    JSON <--> Agent
    Agent <--> LLM
    Agent <--> Bridge
    Bridge <--> FastAPI
    REST <--> FastAPI
    FastAPI <--> RAG
    FF <--> VC

    style ClientTier fill:#0d1117,stroke:#388bfd,color:#c9d1d9
    style TransportTier fill:#161b22,stroke:#6e7681,color:#8b949e
    style AgentTier fill:#0d1117,stroke:#3fb950,color:#c9d1d9
```

---

## 4. Core Dual-Path Architecture

The production system operates via **two distinct but integrated communication pathways** running concurrently and independently — each optimized for a different class of user interaction.

```mermaid
graph LR
    User(["👤 User"])

    subgraph PathA["Pathway A — Real-Time Voice (LiveKit WebRTC)"]
        direction TB
        Mic["Microphone Capture\nuseLiveKitVoice.ts"]
        SFU["LiveKit SFU\nCloud Media Server"]
        Worker["livekit_agent.py\nRealtime Worker"]
        OAI["GPT-4o Realtime API"]
        AudioOut["Audio Delta → AudioSource\nLiveKit Room Playback"]
        DataOut["JSON Action Frame\nWebRTC Data Channel"]
    end

    subgraph PathB["Pathway B — Neural Bridge (FastAPI WebSocket)"]
        direction TB
        Intent["User Intent\nDoubtBot / Chat"]
        NB["useNeuralBridge.ts\nWebSocket Hook"]
        WS["ws_router.py\nNeural Bridge Hub"]
        Orch["OrchestratorAgentV2\nPlan + Execute + Heal"]
        Plan["Execution Plan\nStep-by-step sequence"]
        Frontend["Frontend Hook\nuseNeuralBridge.ts"]
    end

    subgraph Execution["Shared Execution Layer"]
        RFF["RobustFormFiller.ts\nCreate Mode + Edit Mode\nDOM Execution Engine"]
    end

    User -->|voice| Mic
    Mic --> SFU --> Worker
    Worker <--> OAI
    OAI -->|audio delta| AudioOut
    OAI -->|tool call| DataOut
    DataOut --> RFF

    User -->|text / chat| Intent
    Intent --> NB --> WS --> Orch
    Orch --> Plan --> Frontend --> RFF

    style PathA fill:#0d1117,stroke:#388bfd,color:#c9d1d9
    style PathB fill:#0d1117,stroke:#9e6a03,color:#c9d1d9
    style Execution fill:#161b22,stroke:#3fb950,color:#c9d1d9
```

### Pathway A — Real-Time Voice

**Purpose:** Ultra-low latency, voice-to-voice interaction for immediate single-step commands.

| Attribute | Detail |
|---|---|
| Transport | LiveKit WebRTC (PCM16 Audio + Data Channel) |
| Backend Worker | `app/livekit_agent.py` |
| Signal Flow | Mic → LiveKit SFU → Agent Worker → GPT-4o Realtime API → Audio Delta → AudioSource |
| Tool Execution | Immediate actions — Navigate, Create Fill, Edit Fill — via WebRTC Data Channels |
| Latency Target | Voice TTFB < 800ms |

### Pathway B — Neural Bridge

**Purpose:** Complex, multi-step Copilot-style tasks requiring planning, sequencing, and user confirmation.

| Attribute | Detail |
|---|---|
| Transport | FastAPI WebSocket (`/agent/ws`) |
| Backend Router | `app/ws_router.py` |
| Signal Flow | User Intent → Neural Bridge WS → OrchestratorAgentV2 → Execution Plan → Frontend Hook |
| Tool Execution | Planned sequences with confirmation steps and rollback support |
| Mode | Copilot — multi-step, confirmable, undoable |

---

## 5. Real-Time Voice Pipeline

### Technical Specifications

| Parameter | Value |
|---|---|
| Audio Format | Mono PCM16 at 24kHz |
| Source Sample Rate | 48kHz (resampled using `audioop`) |
| Turn Detection | Server-side VAD · 500ms silence threshold |
| Interruption Support | Native — `speech_started` event triggers `response.cancel` |
| Transcription Latency | Sub-300ms |
| Audio TTFB | Sub-800ms |
| VAD Accuracy | 98% |
| Audio Fidelity | 24kHz Mono — professional studio quality for speech |

### End-to-End Signal Flow

```mermaid
sequenceDiagram
    participant User as 👤 User
    participant VC as VoiceControl.tsx
    participant LK as LiveKit SFU
    participant Agent as livekit_agent.py
    participant OAI as GPT-4o Realtime API
    participant RFF as RobustFormFiller.ts

    User->>VC: Speaks into microphone
    VC->>LK: Publishes LocalAudioTrack (PCM16 48kHz)
    LK->>Agent: Streams audio frames
    Agent->>Agent: Resample 48kHz → 24kHz (audioop)
    Agent->>OAI: Pipe raw PCM bytes (WebSocket)

    Note over OAI: Multimodal inference — audio-to-audio

    alt Simple voice response
        OAI-->>Agent: Audio delta events (streaming)
        Agent->>Agent: Priority queue → AudioSource
        Agent->>LK: Publish response audio
        LK->>VC: Playback to user speaker
        OAI-->>Agent: Transcription text
        Agent->>VC: transcript payload (display)
    else Tool call — Create or Edit Form
        OAI-->>Agent: function_call (fill_form · mode · id?)
        Agent->>RFF: JSON action frame via Data Channel
        RFF->>RFF: Mode check → Create or Edit cascade
        RFF->>RFF: 6-tier DOM discovery → inject value
        Agent->>OAI: Tool result → continue response
        OAI-->>Agent: Audio delta (confirmation speech)
        Agent->>LK: Publish response audio
    end

    Note over User,RFF: Total TTFB: sub-800ms
```

### Interruption Handling

When the server-side VAD detects `speech_started` while an audio response is actively playing, the agent immediately sends `response.cancel` to the model. This allows the user to interrupt the AI mid-sentence — a native capability of the GPT-4o Realtime API that eliminates the "wait your turn" limitation of legacy sequential pipelines.

---

## 6. Agentic Navigation Engine

The navigation system is designed for **Deterministic Intent Resolution**. The AI never constructs a URL from inference — it always resolves intent against the structured route registry. If confidence is insufficient, it asks for clarification rather than acting on a guess.

```mermaid
flowchart TD
    Query(["👤 User: 'Take me to users'"])

    Scorer["routeScorer.ts\n100-point scoring engine\nEvaluates every registered route"]

    subgraph Scoring["Scoring Factors"]
        S1["Title Match · +50 pts"]
        S2["Keyword Hit · +45 pts per hit"]
        S3["Synonym Match · +60 pts max\n'hire' → Create User"]
        S4["Context Bonus · +15 pts\nif route matches current module"]
        S5["Memory Hit · Instant resolution\nskips scoring entirely"]
    end

    Check{"Score\nthreshold?"}

    Clear["Score ≥ 40\nClear winner\ngap > 15 pts"]
    Ambiguous["Multiple matches\ngap < 15 pts"]
    NoMatch["Score < 40\nNo confident match"]

    NavCard["NavigationSuggestionCard.tsx\nRender disambiguation UI\nDescriptions + module badges + confidence scores"]
    Memory["navigationMemory.ts\nSave chosen route\nfor instant future recall"]
    Navigate["React Router\nexecute navigate(path)\nDeterministic routing"]
    Ask(["Ask user for clarification"])

    Query --> Scorer
    Scoring --> Scorer
    Scorer --> Check
    Check -- Clear --> Navigate
    Check -- Ambiguous --> NavCard
    Check -- No Match --> Ask
    NavCard -->|User selects| Memory
    Memory --> Navigate

    style Query fill:#1f6feb,stroke:#388bfd,color:#fff
    style Navigate fill:#238636,stroke:#2ea043,color:#fff
    style Ask fill:#9e6a03,stroke:#d29922,color:#fff
    style NavCard fill:#0d1117,stroke:#388bfd,color:#c9d1d9
    style Memory fill:#161b22,stroke:#6e7681,color:#8b949e
```

### 6.1 Route Registry — Source of Truth

`routeRegistry.ts` is the authoritative map of all valid application routes. Every entry contains structured metadata consumed by the scoring engine.

| Field | Type | Purpose |
|---|---|---|
| `id` | `string` | Technical identifier (e.g., `"create_audit"`) |
| `path` | `string` | Application route path (e.g., `"/audits/create"`) |
| `module` | `string` | Grouping for contextual scoring bonuses |
| `keywords` | `string[]` | Targeted terms for fuzzy matching (e.g., `"hire"` → Create User) |
| `synonyms` | `string[]` | Natural language phrases (e.g., `"fix my settings"` → `/settings/profile`) |
| `roles` | `string[]` | Permission-based filtering — unauthorized paths are hidden from the AI |

### 6.2 Scoring Engine

`routeScorer.ts` evaluates every registered route against the user's query using a **100-point weighted scale**.

| Signal | Points | Description |
|---|---|---|
| Title Match | +50 | Direct match against the route's display name |
| Keyword Hit | +45 per hit | Match against the route's targeted keyword list |
| Synonym Match | +60 max | Match against natural language phrase synonyms |
| Context Bonus | +15 | Route belongs to the user's currently active module |
| Memory Hit | Instant | User previously chose this route for the same query — skips scoring entirely |

> **Minimum confidence threshold: 40 points.** If no route exceeds this threshold, the system explicitly requests clarification rather than navigating incorrectly.

### 6.3 Disambiguation & Navigation Suggestion Card

When the scoring engine finds multiple close matches with a score gap of less than 15 points, it renders the **NavigationSuggestionCard** component rather than auto-navigating.

The card presents:
- Route name and description
- Module badge for visual context grouping
- Confidence score for transparency
- Clickable selection that triggers immediate navigation and memory persistence

### 6.4 Navigation Memory

`navigationMemory.ts` persists user-confirmed route choices. When a query is resolved through user selection, the mapping is saved. On subsequent identical or near-identical queries, the memory system resolves the route **instantly**, bypassing the scoring engine entirely — a zero-latency shortcut for frequently used navigation paths.

---

## 7. Robust Form Filling Engine

The form filling engine (`src/formFilling`) enables the AI to reliably populate complex ERP forms including those rendered inside dynamic modals, multi-step wizards, and — critically — **record edit views where existing data must be pre-populated and updated using route-specific ID parameters**.

### 7.1 Universal DOM Scanner

`domScanner.ts` is the "eyes" of the form filling system. It performs a full live scan of the DOM to identify every interactable element before any fill operation begins.

**Modal Detection:** The scanner prioritizes elements within `[role="dialog"]` containers, `fixed` CSS overlay layers, and Radix Portal content — ensuring form fields rendered inside modals are discovered even when they exist outside the main document tree.

**Component Detection:** Generic DOM elements are mapped to their logical React component types. A `<div>` with a specific structure is classified as a `SearchableDropdown`; a `<button>` group is classified as a `DatePicker`. This component-level awareness enables the executor to use the correct interaction strategy.

**Anti-Looping Guard:** Elements inside the chat container (`#doubt-bot-container`) are automatically excluded from all scan results. This prevents the AI from interacting with its own UI — a critical safeguard against self-referential feedback loops.

### 7.2 Execution Orchestrator

`RobustFormFiller.ts` (1055 lines) coordinates the complete form-filling process from scan to confirmation.

**Initialization:** Automatically re-triggers `domScanner` on modal open and on every route change, ensuring the field index is always fresh and accurate.

**Resolution:** Maps AI-provided natural-language labels (e.g., `"Full Name"`) to physical DOM elements (e.g., `input[name="full_name"]`) using the 6-tier discovery cascade.

**Interaction:** Performs clicks, text input, dropdown selection, date picking, and state updates. Where React's synthetic event system would reject programmatic input, the engine uses native `HTMLInputElement` prototype setters to bypass React's event delegation and ensure state synchronization.

**Multi-Step Support:** Detects wizard-style "Next" buttons and automatically tracks progress across multi-page form flows, advancing pages without user intervention.

### 7.3 6-Tier Field Discovery Cascade

When a field resolution is requested, the engine walks through six strategies in priority order, stopping at the first successful match.

```mermaid
flowchart TD
    INPUT(["fill_form called\nfield_name + value + mode (create/edit)"])

    T1["Tier 1 — Exact ID Match\ndocument.getElementById(field_name)"]
    T2["Tier 2 — Exact Name Attribute\nquerySelectorAll('[name=field_name]')"]
    T3["Tier 3 — Label Text Match\nLoop label elements → for= → linked input"]
    T4["Tier 4 — Placeholder Match\n[placeholder contains field_name]"]
    T5["Tier 5 — Fuzzy Label Match\nLevenshtein distance threshold\nvariations + common aliases"]
    T6["Tier 6 — ARIA / Data Attribute Match\n[aria-label] · [data-field] · [data-testid]"]

    FOUND(["✅ Element resolved\nReact prototype bypass → inject value\nVisual highlight → green / blue / red"])
    FAIL(["❌ Field not found\nFillResult.error — log and skip"])

    INPUT --> T1
    T1 -- Found --> FOUND
    T1 -- Miss --> T2
    T2 -- Found --> FOUND
    T2 -- Miss --> T3
    T3 -- Found --> FOUND
    T3 -- Miss --> T4
    T4 -- Found --> FOUND
    T4 -- Miss --> T5
    T5 -- Found --> FOUND
    T5 -- Miss --> T6
    T6 -- Found --> FOUND
    T6 -- Miss --> FAIL

    style INPUT fill:#1f6feb,stroke:#388bfd,color:#fff
    style FOUND fill:#238636,stroke:#2ea043,color:#fff
    style FAIL fill:#da3633,stroke:#f85149,color:#fff
```

### 7.4 Create Mode vs Edit Mode — ID Parameter Routing

The form filling engine supports two distinct operational modes, differentiated by the presence or absence of a record ID parameter in the route. This is a critical capability for ERP workflows where the same form component serves both record creation and record editing.

```mermaid
flowchart TD
    INTENT(["AI Intent: Fill form\ne.g. 'Update the project budget to 85000'"])

    MODE{"Route contains\nID parameter?"}

    CREATE["CREATE MODE\nRoute: /projects/create\nNo ID in URL\nAll fields start empty\nStandard field resolution cascade"]

    EDIT["EDIT MODE\nRoute: /projects/edit/:id\nRecord ID present in URL\nExisting values pre-populated\nAI targets only the changed field(s)"]

    subgraph EditBehavior["Edit Mode Behavior"]
        E1["Extract record ID from route params\ne.g. /projects/edit/PRJ-00142"]
        E2["domScanner re-scans to capture\npre-filled existing field values"]
        E3["AI diff: current value vs target value\nOnly mutate fields that need to change"]
        E4["Inject new value using prototype bypass\nPreserve unchanged fields exactly"]
        E5["Visual feedback: Blue highlight\n(Update — not green Create)"]
    end

    subgraph ModuleExamples["Project Module — ID Parameter Examples"]
        P1["Project Detail Edit\n/projects/edit/:projectId"]
        P2["Project Task Edit\n/projects/:projectId/tasks/edit/:taskId"]
        P3["Project Budget Edit\n/projects/:projectId/budget/edit/:budgetId"]
        P4["Project Member Edit\n/projects/:projectId/members/edit/:memberId"]
    end

    INTENT --> MODE
    MODE -- No ID --> CREATE
    MODE -- ID present --> EDIT
    EDIT --> EditBehavior
    EditBehavior --> ModuleExamples

    style INTENT fill:#1f6feb,stroke:#388bfd,color:#fff
    style CREATE fill:#238636,stroke:#2ea043,color:#fff
    style EDIT fill:#388bfd,stroke:#1f6feb,color:#fff
    style EditBehavior fill:#0d1117,stroke:#388bfd,color:#c9d1d9
    style ModuleExamples fill:#161b22,stroke:#9e6a03,color:#8b949e
```

**Create Mode** — Activated when the route contains no record identifier (e.g., `/projects/create`). All form fields are empty at page load. The filler executes the standard discovery cascade and injects all provided values.

**Edit Mode** — Activated when the route contains a record ID parameter (e.g., `/projects/edit/:projectId`). The existing record has already been fetched and pre-populated into the form by the application. The filler re-scans the DOM to capture current values, then surgically updates only the specific field(s) the user intends to change — leaving all other pre-populated values intact.

The distinction matters because in edit mode, fields that appear "empty" may in fact be controlled React inputs whose values are held in component state rather than DOM `value` attributes. The engine's native prototype bypass handles this correctly in both modes.

**Project Module ID Parameters** — The project module uses nested route parameters to support editing at multiple hierarchy levels within a single project. Each edit route carries a distinct ID parameter identifying the specific record to be mutated.

### 7.5 In-Page Interaction Support

Beyond structured form filling, the engine supports real-time interaction with general UI elements across the entire page.

**Buttons & Links:** The AI can target any `<button>` or `<a href>` element by its visible text — for example, "Click Logout" or "Open Settings" — by scanning matching tags across the live DOM.

**Switches & Toggles:** Radix UI-based toggle elements are detected via `[role="switch"]` and `[data-state]` attributes, enabling the AI to flip feature flags and settings switches reliably.

**Visual Feedback:** Every interaction — regardless of type — is accompanied by a high-visibility highlight overlay:
- **Green** — Successful field population (Create mode)
- **Blue** — Successful field update (Edit mode / existing value changed)
- **Red** — Interaction error or field not found

This continuous visual feedback ensures the user always has a clear, real-time view of every action the AI takes on their behalf.

---

## 8. Robust Execution Tool Registry

The agent controls the live browser UI through **11 specialized tools**. Each tool maps to a specific targeted subsystem in the frontend execution layer.

| Tool | Action | Mode | Targeted System |
|---|---|---|---|
| `fill_form` | Populates forms and wizards | Create + Edit | `RobustFormFiller.ts` |
| `click_button` | Interacts with UI buttons and tabs | — | DOM Native / React Proxy |
| `toggle_switch` | Flips Radix-based UI switches | — | DOM `[data-state]` |
| `scroll_page` | Smooth page scrolling — up, down, to top | — | Browser Environment |
| `get_current_context` | Fetches the active page state and visible fields | — | Frontend State |
| `search_records` | Queries the ERP database | — | FastAPI → ERP Engine |
| `navigate_to_page` | Semantic route resolution → client navigation | — | `routeRegistry.ts` |
| `create_record` | Initiates record creation workflow | Create | Frontend + ERP |
| `confirm_action` | Requests explicit user confirmation | — | Frontend Modal |
| `get_help` | RAG-powered knowledge base retrieval | — | Qdrant → FastAPI |
| `resolveNavigation` | Fuzzy fallback navigation — typos and conceptual matches | — | `routeRegistry.ts` + `routeScorer.ts` |

**Tool Execution Reliability:** 94% via deterministic registry mapping
**Command Execution Latency:** < 50ms (local DOM execution)

---

## 9. Sensor–Think–Act Pipeline

The unified production interaction model follows a **Sense → Think → Act → Execute** cycle. This four-stage model is the common pattern connecting both Pathway A (Voice) and Pathway B (Neural Bridge) through the shared execution layer.

```mermaid
flowchart LR
    subgraph Sense["1 · SENSE"]
        DS["domScanner.ts\nScans active page + modals\nCaptures component types\nAnti-loop guard active"]
        PC["useLiveKitVoice.ts\nSends page_context payload\nURL + Title every 1 second\n+ on every route change"]
    end

    subgraph Think["2 · THINK"]
        direction TB
        V["Voice Mode\nlivekit_agent.py\nGPT-4o Realtime API\ndirect audio inference"]
        N["Neural Mode\nws_router.py\nOrchestratorAgentV2\nstep-by-step plan generation"]
    end

    subgraph Act["3 · ACT"]
        CMD["Structured Command\nFILL_FORM (create/edit) · CLICK\nNAVIGATE · TOGGLE · SCROLL\nJSON Action Frame"]
    end

    subgraph Execute["4 · EXECUTE"]
        LKH["useLiveKitVoice.ts\nor\nuseNeuralBridge.ts\nReceives the action frame"]
        RFF["RobustFormFiller.ts\nCreate or Edit mode\nLocates element → bypass interaction"]
        UI["Visual Feedback\nGreen (Create) · Blue (Edit) · Red (Error)\nProgressIndicator · SuccessToast"]
    end

    DS --> Think
    PC --> Think
    Think --> CMD
    CMD --> LKH
    LKH --> RFF
    RFF --> UI

    style Sense fill:#0d1117,stroke:#388bfd,color:#c9d1d9
    style Think fill:#0d1117,stroke:#9e6a03,color:#c9d1d9
    style Act fill:#161b22,stroke:#6e7681,color:#8b949e
    style Execute fill:#0d1117,stroke:#3fb950,color:#c9d1d9
```

**Sense** — `domScanner.ts` continuously scans the active page — including modals and dynamic overlays — to identify all interactable elements, classify them by component type, and exclude the AI's own chat container from scope. Simultaneously, `useLiveKitVoice.ts` sends a `page_context` payload to the backend every second and on every route change.

**Think** — In Voice mode, `livekit_agent.py` processes audio directly through GPT-4o Realtime. In Neural (Copilot) mode, `ws_router.py` passes intent to `OrchestratorAgentV2`, which generates a structured step-by-step execution plan.

**Act** — The backend emits a typed command payload — `FILL_FORM` (with create or edit flag), `CLICK`, `NAVIGATE`, `TOGGLE`, or `SCROLL` — as a JSON frame delivered through either the WebRTC data channel or the Neural Bridge WebSocket.

**Execute** — The receiving hook dispatches the frame to `RobustFormFiller.ts`, which selects the appropriate execution mode (create or edit), runs the 6-tier discovery cascade, performs the bypass-level DOM interaction, and renders immediate visual feedback.

---

## 10. Active Component Map

All components listed here are verified active in the production path as of March 2026.

### Sensors — Inputs & Context

| Component | File | Role |
|---|---|---|
| DOM Scanner | `formFilling/scanner/domScanner.ts` | Scans active page + modals; classifies component types; applies anti-loop guard |
| Route Registry | `navigation/routeRegistry.ts` | Authoritative semantic map of all routes, keywords, synonyms, and role permissions |
| Scoring Engine | `navigation/routeScorer.ts` | 100-point weighted scoring against all registered routes |
| Navigation Memory | `navigation/navigationMemory.ts` | Persists query→route choices for instant future recall |
| Voice Capture | `components/VoiceControl/VoiceControl.tsx` | Captures real-time microphone audio; displays transcription tracks |

### Thinking — Backend Intelligence

| Component | File | Role |
|---|---|---|
| Realtime Orchestrator | `app/livekit_agent.py` | Manages GPT-4o Realtime state, WebRTC data frames, 11-tool dispatch |
| Neural Bridge Hub | `app/ws_router.py` | Connects frontend to OrchestratorAgentV2 for Copilot-mode planning |
| FastAPI Entry | `app/main.py` | Primary entry point — RAG queries, ERP search, LiveKit token vending |

### Actuators — Communication & Logic

| Component | File | Role |
|---|---|---|
| WebRTC Hook | `hooks/useLiveKitVoice.ts` | Manages full WebRTC audio and data channel tunnel; sends `page_context` |
| Neural Bridge Hook | `hooks/useNeuralBridge.ts` | Decodes `AGENT_ACTION` and `EXECUTION_PLAN` messages into UI interactions |
| WebSocket Context | `contexts/WebSocketContext.tsx` | Centralized React context provider for the Neural Bridge WebSocket |
| Nav Suggestion Card | `components/NavigationSuggestionCard.tsx` | Disambiguation UI — rendered when scoring gap < 15 points |

### Effectors — UI Execution

| Component | File | Role |
|---|---|---|
| Form Filler | `formFilling/core/RobustFormFiller.ts` | Primary DOM execution engine — create and edit mode form filling |
| DOM Scanner | `formFilling/scanner/domScanner.ts` | Locates physical elements from AI-provided labels; modal-aware |
| Field Highlight | `formFilling/feedback/FieldHighlight.tsx` | Green / Blue / Red visual overlay per interaction outcome |
| Progress Indicator | `formFilling/feedback/ProgressIndicator.tsx` | "X of Y fields filled" progress bar |
| Success Toast | `formFilling/feedback/SuccessToast.tsx` | Completion notification on full form fill |

---

## 11. Technology Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Frontend Language** | TypeScript | Type safety for all client-side code |
| **Backend Language** | Python 3.10 | AI ecosystem compatibility and async I/O |
| **Real-Time Communication** | LiveKit WebRTC | Low-latency audio streaming and JSON data channel |
| **AI Model** | GPT-4o Realtime API | Multimodal inference — Voice-to-Voice, native audio I/O |
| **STT / TTS** | OpenAI Whisper / OpenAI Audio | Built into the Realtime API loop — no separate services required |
| **Audio Resampling** | `audioop` (Python stdlib) | 48kHz PCM → 24kHz Mono conversion for Realtime API |
| **Vector Database** | Qdrant | Storage and retrieval of RAG documentation embeddings |
| **Web Framework** | FastAPI | High-concurrency REST and WebSocket routing |
| **UI Component Library** | Radix UI | Switch, dialog, and portal components targeted by the DOM engine |

---

## 12. Performance Benchmarks

### Production Targets

| Metric | Target | Component Responsible |
|---|---|---|
| Voice Time-to-First-Byte (TTFB) | < 800ms | `livekit_agent.py` + GPT-4o Realtime API |
| Audio Latency (Global Average) | 250ms – 400ms | LiveKit WebRTC + GPT-4o |
| Transcription Latency | < 300ms | GPT-4o Realtime (Whisper built-in) |
| Form Discovery | < 150ms | `domScanner.ts` |
| Command Execution | < 50ms | `RobustFormFiller.ts` (local DOM) |
| Route Resolution — Cached | < 20ms | `navigationMemory.ts` (Memory Hit) |
| Route Resolution — Scored | < 20ms | `routeRegistry.ts` + `routeScorer.ts` |
| UI Interaction Latency | < 100ms | Local browser execution |

### Reliability Metrics

| Metric | Value | Mechanism |
|---|---|---|
| VAD Accuracy | 98% | Server-side VAD filtering |
| Tool Execution Reliability | 94% | Deterministic registry mapping |
| Audio Fidelity | High | 24kHz Mono — professional studio quality for speech |

### Scalability

Concurrent user capacity scales horizontally via the **LiveKit SFU** cloud infrastructure and FastAPI worker processes. No per-user state is held in the Python worker beyond the active voice session.

---

## 13. Security & Compliance

### Authentication

All LiveKit token requests (`/livekit/token`) are protected by enterprise session cookies. No unauthenticated client can obtain a valid room token or connect to the voice pipeline.

### Privacy

No audio files are recorded or persisted at any point. All audio processing occurs **in-memory and in-transit** only — raw PCM bytes are forwarded to the OpenAI Realtime API WebSocket and immediately discarded. No audio reaches persistent storage.

### Role-Based Access Control

The AI agent only surfaces routes available to the current user's role metadata. The `routeRegistry.ts` includes a `roles` field per route entry. The scoring engine filters all routes against this permission boundary before evaluation — meaning the AI cannot navigate, suggest, or reference pages the current user is not authorized to access, even if explicitly instructed.

---

## Deployment Note

> This architecture represents **Phase 1: UI Hub** deployment. The system is fully isolated from core ERP business logic, communicating exclusively through standardized WebRTC interfaces and REST APIs. This isolation boundary ensures the AI layer can be updated, scaled, or replaced independently of the ERP data layer.

---

*Lyncs AI — Complete System Design Documentation*
*Active Production Version — March 2026*
*Sources: Lyncs AI System Design · Lyncs AI Production System Design · Lyncs AI Pro Architecture Master · Lyncs AI Navigation & Form Filling Systems*
