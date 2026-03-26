# ReMind System Design & Architecture

This document contains the comprehensive system design diagrams for the **ReMind** Chrome Extension, spanning all its core sub-modules: TraceBack, AdaptiveFocus, ReZone, ZenPet, and HTMLCon.

## 1. Use Case Diagram

Because Mermaid does not have a native `usecaseDiagram` mode, this is modeled as a Flowchart indicating actors and actions.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#d1d5db', 'primaryTextColor': '#1f2937', 'lineColor': '#9ca3af', 'fontFamily': 'Inter, system-ui, sans-serif'}}}%%
flowchart LR
    classDef default fill:#ffffff,stroke:#d1d5db,stroke-width:1px,color:#1f2937;
    classDef actor fill:#f3f4f6,stroke:#9ca3af,stroke-width:1px,color:#1f2937,font-weight:600;
    classDef system fill:#eff6ff,stroke:#60a5fa,stroke-width:1.5px,color:#1e40af,font-weight:600;
    classDef action fill:#fdf8f6,stroke:#fbbf24,stroke-width:1px,color:#92400e;

    %% Actors
    User((User)):::actor
    ChromeAPI((Chrome Browser API)):::system
    AIModels((Local AI Models\nGemini/Transformers)):::system

    %% TraceBack Feature
    subgraph TraceBack [TraceBack Module]
        direction TB
        UC1([Capture Active Tab]):::action
        UC2([Search Browsing History]):::action
    end

    %% AdaptiveFocus Feature
    subgraph AdaptiveFocus [AdaptiveFocus Module]
        direction TB
        UC3([Adapt Text for Dyslexia]):::action
        UC4([Adapt Text for ADHD]):::action
    end

    %% ReZone Feature
    subgraph ReZone [ReZone Module]
        direction TB
        UC5([Track Focus & Drifts]):::action
        UC6([Redirect from Distractions]):::action
    end

    %% ZenPet Feature
    subgraph ZenPet [ZenPet Module]
        direction TB
        UC7([Interact with Virtual Pet]):::action
        UC8([AI Rewrite/Proofread]):::action
    end

    %% HTMLCon Feature
    subgraph HTMLCon [HTMLCon Module]
        direction TB
        UC9([Crop Screen & Convert UI]):::action
    end

    %% User Interactions
    User --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6 & UC7 & UC8 & UC9

    %% System Interactions
    UC1 -->|Tab Capture/Storage| ChromeAPI
    UC1 -->|Embedding Generation| AIModels
    UC2 -->|Semantic Matching| AIModels
    UC3 -->|Text Summarization| AIModels
    UC4 -->|Text Formatting| AIModels
    UC5 -->|Tab Visibility Events| ChromeAPI
    UC6 -->|Content Relevance Check| AIModels
    UC8 -->|Text Modification| AIModels
    UC9 -->|Visible Tab Capture| ChromeAPI
```

**Explanation**: 
The **User** is the primary actor who configures and interacts with the various features. 
**Chrome Browser API** serves as an external actor (system) providing tab visibility, capturing capabilities, and storage. 
**Local AI Models** act as the cognitive backend, fulfilling requests for semantic embeddings (via an Offscreen Document running Transformers.js) and text processing/classification (via the experimental Chrome `window.ai` Gemini Nano Prompt and Summarizer APIs).

---

## 2. Sequence Diagram

This sequence diagram illustrates the core background workflow: **Automated Tab Capture and Semantic Embedding**. This is the foundational loop of the TraceBack feature.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontFamily': 'Inter, system-ui, sans-serif', 'primaryColor': '#ffffff', 'primaryBorderColor': '#d1d5db', 'actorBkg': '#f3f4f6', 'actorBorder': '#9ca3af', 'signalColor': '#4b5563', 'signalTextColor': '#374151', 'noteBkgColor': '#fdf8f6', 'noteBorderColor': '#fbbf24', 'noteTextColor': '#92400e'}}}%%
sequenceDiagram
    autonumber
    actor User
    participant Chrome as Chrome API (Tabs)
    participant BG as Background ServiceWorker
    participant CS as Content Script
    participant Store as StorageManager
    participant Offscreen as Offscreen AI Worker

    Note over BG,Chrome: Auto-Capture Interval (15s) or Manual Trigger
    BG->>Chrome: Query active tab details
    Chrome-->>BG: Return Tab (ID, URL, Title)
    
    alt is URL Valid for Capture?
        BG->>Chrome: captureVisibleTab()
        Chrome-->>BG: Return Base64 Screenshot Image
        
        BG->>CS: Send request: extractText
        CS-->>BG: Return Extracted DOM Text
        
        BG->>Store: saveCapture(URL, Title, Screenshot, Text)
        Store-->>BG: Return new Capture ID
        
        Note over BG,Offscreen: Asynchronous AI Processing
        BG->>Offscreen: postMessage: analyze_capture (Text Payload)
        
        Note over Offscreen: Transformers.js loads model & chunk text
        Offscreen->>Offscreen: Generate Math Dense Vector
        
        Offscreen-->>BG: Return analysis_complete (Vector Array)
        
        BG->>Store: updateCapture(Capture ID, Vector Embedding)
        Store-->>BG: Confirm Update Success
        
        BG->>Store: Publish event: "Semantic Index Updated"
    else Invalid URL (e.g., chrome://)
        BG->>BG: Ignore tab and abort capture
    end
```

**Explanation**: 
The **Background Service Worker** operates on a scheduled interval. It requests the active tab details and visual capture from the **Chrome API**, and parses text content via an injected **Content Script**. It instantly caches the raw details into the **StorageManager** (typically `chrome.storage.local` or IndexedDB). In an asynchronous, non-blocking flow, it sends the parsed text to the **Offscreen Document** which safely executes heavy AI tasks (Transformers.js) without pausing the background worker. The generated vector embeddings are then saved back to the storage, enabling future semantic similarity searches.

---

## 3. Data Flow Diagrams (DFD)

### DFD Level 1: Context Diagram

Provides a high-level system overview showing external entities and major data flows.

```mermaid
---
title: Level-1 DFD
---
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#d1d5db', 'primaryTextColor': '#1f2937', 'lineColor': '#9ca3af', 'fontFamily': 'Inter, system-ui, sans-serif'}}}%%
flowchart LR
    classDef default fill:#ffffff,stroke:#d1d5db,stroke-width:1px,color:#1f2937;
    classDef actor fill:#f3f4f6,stroke:#9ca3af,stroke-width:1px,color:#1f2937,font-weight:600;
    classDef system fill:#eff6ff,stroke:#60a5fa,stroke-width:1.5px,color:#1e40af,font-weight:600;

    User([User]):::actor
    
    subgraph Level_1_Context [System Boundary]
        direction TB
        System((ReMind Extension)):::system
    end
    
    Chrome([Chrome APIs]):::system
    LocalAI([Local AI Models]):::system

    User -->|UI Interactions| System
    System -->|Visual Output| User

    System -->|Requests| Chrome
    Chrome -->|DOM & Captures| System

    System -->|Prompt/Raw Text| LocalAI
    LocalAI -->|Analysis/Embeddings| System
```

**Explanation**: 
The Level 1 DFD treats the entire ReMind Extension as a single system process. It demonstrates that the software essentially bridges user queries/intents with raw browser data streams (Chrome output) and local cognitive evaluations (AI outputs).

---

### DFD Level 2: Sub-Process Breakdown

Breaks down the ReMind System process into its 5 distinct core modules (Features) and central data storage.

```mermaid
---
title: Level-2 DFD
---
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#d1d5db', 'primaryTextColor': '#1f2937', 'lineColor': '#9ca3af', 'fontFamily': 'Inter, system-ui, sans-serif'}}}%%
flowchart LR
    classDef default fill:#ffffff,stroke:#d1d5db,stroke-width:1px,color:#1f2937;
    classDef actor fill:#f3f4f6,stroke:#9ca3af,stroke-width:1px,color:#1f2937,font-weight:600;
    classDef system fill:#eff6ff,stroke:#60a5fa,stroke-width:1.5px,color:#1e40af,font-weight:600;
    classDef action fill:#fdf8f6,stroke:#fbbf24,stroke-width:1px,color:#92400e;
    classDef db fill:#f0fdf4,stroke:#86efac,stroke-width:1px,color:#166534;

    subgraph Entities [External Actors]
        direction TB
        User([User]):::actor
    end

    subgraph Core [ReMind Core Modules]
        direction TB
        P1((TraceBack)):::action
        P2((AdaptiveFocus)):::action
        P3((ReZone)):::action
        P4((ZenPet)):::action
        P5((HTMLCon)):::action
    end

    subgraph Backend [System Services & Storage]
        direction TB
        Chrome([Chrome APIs]):::system
        LocalAI([Local AI Models]):::system
        DB[(Extension Storage)]:::db
    end

    %% Flow Definitions
    User -->|Search| P1
    P1 -->|Capture| Chrome
    Chrome -->|Screenshots| P1
    P1 -->|Save Captures| DB
    P1 -->|Embeddings| LocalAI

    User -->|Adaptation Prefs| P2
    Chrome -->|DOM| P2
    P2 -->|Prompts| LocalAI
    LocalAI -->|Accessible Text| P2

    Chrome -->|Tab Events| P3
    P3 -->|Goal Check| DB
    P3 -->|Context| LocalAI
    LocalAI -->|Classification| P3
    P3 -->|Alerts| User

    User -->|Commands| P4
    P4 -->|Pet State| DB
    P4 -->|Modification| LocalAI

    User -->|Crop Box| P5
    P5 -->|Capture Tab| Chrome
    P5 -->|Save Image| DB
```

**Explanation**: 
The Level 2 diagram splits routing logic per feature:
1. **TraceBack** focuses on memory captures, talking heavily to storage and AI for semantic indices.
2. **AdaptiveFocus** rewrites real-time DOM directly for accessibility.
3. **ReZone** monitors tab visibility events mapping them against local user goals, using AI to classify distractions.
4. **ZenPet** persists virtual currency data whilst piping AI instructions to modify browser selections.
5. **HTMLCon** handles programmatic screenshots and offscreen cropping.
All modules share the core **Local Extension Storage** for syncing state.

---

### DFD Level 3: TraceBack Data Flow Detail

Focuses entirely on the deepest system in the extension: **TraceBack Module (1.0)**.

```mermaid
---
title: Level-3 DFD
---
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#ffffff', 'primaryBorderColor': '#d1d5db', 'primaryTextColor': '#1f2937', 'lineColor': '#9ca3af', 'fontFamily': 'Inter, system-ui, sans-serif'}}}%%
flowchart LR
    classDef default fill:#ffffff,stroke:#d1d5db,stroke-width:1px,color:#1f2937;
    classDef system fill:#eff6ff,stroke:#60a5fa,stroke-width:1.5px,color:#1e40af,font-weight:600;
    classDef action fill:#fdf8f6,stroke:#fbbf24,stroke-width:1px,color:#92400e;
    classDef db fill:#f0fdf4,stroke:#86efac,stroke-width:1px,color:#166534;

    Chrome([Chrome<br/>APIs]):::system
    UI([User<br/>Interface]):::system
    Offscreen([Offscreen<br/>AI]):::system

    D1[(Raw<br/>Captures)]:::db
    D2[(Vector<br/>Index)]:::db
    
    P1((Extract<br/>Tab)):::action
    P2((AI<br/>Vectorize)):::action
    P3((Query<br/>Engine)):::action
    P4((Search<br/>Ranker)):::action

    %% Ultra-compact Flow
    Chrome -->|Data| P1
    P1 -->|Meta| D1
    
    P1 -->|Text| P2
    P2 <-->|Gen| Offscreen
    P2 -->|Save| D2
    
    UI -->|Search| P3
    P3 <-->|Embed| Offscreen
    P3 -->|Vector| P4
    
    D1 -->|Filter| P4
    D2 -->|Match| P4
    
    P4 -->|Results| UI
```

**Explanation**:
This Level 3 DFD dissects TraceBack. 
Sub-process **1.1** handles the ingestion of page snapshots and structure from Chrome. Waitlisted text is piped into **1.2** which orchestrates the communication with the Offscreen Worker to generate dense vector embeddings, saving them to the Vector Index DB.
When a user launches a search (**1.3**), the query is vectorized in the same manner. Finally, **1.4** pulls both the raw properties (for keyword/recency filtering) and vectors (for Cosine Similarity) from storage, running a mathematical ranking algorithm to return the best results to the front-end sidebar.
