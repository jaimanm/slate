Created and switched to **`codex/slate-mvp`** for initial development. I also updated the [README.md](README.md) with those four paragraphs and preserved the original documentation in [TLDRAW_STARTER.md](TLDRAW_STARTER.md).

Committed locally as `9ba649c`. Everything is still on the local branch, with GitHub's `main` unchanged.

## How close is the starter kit to Slate?

After diving into the actual implementation, I think **the starter kit gives us an excellent foundation for Slate.** It already solves several of the harder whiteboard-specific engineering problems you described.

The biggest missing piece is the continuous, conversational relationship between the user, the AI, and the whiteboard.

Here's my assessment of the existing implementation against your vision.

| Feature | Current state | Progress |
|---|---|---|
| Interactive infinite whiteboard | Fully implemented | 🟢 |
| Freehand drawing and annotation | Fully implemented | 🟢 |
| AI creating and editing canvas objects | Fully implemented | 🟢 |
| AI visual understanding | Screenshots and structured data | 🟢 |
| Viewport-aware context | Already implemented | 🟢 |
| Awareness of off-screen objects | Simplified spatial context | 🟢 |
| AI monitoring user edits | Recorded between requests | 🟡 |
| Continuous visual awareness | Request-based snapshots | 🟡 |
| AI drawing progressively | Streaming actions | 🟢 |
| Conversational memory | Text-based history | 🟡 |
| Voice input and output | Missing | 🔴 |
| Live multimodal AI session | Missing | 🔴 |
| Natural conversational interruptions | Missing | 🔴 |
| Synchronized speech and drawing | Missing | 🔴 |
| Persistent whiteboard | Browser storage | 🟢 |
| Multiple saved whiteboards | Missing | 🔴 |
| Multiplayer collaboration | Missing | 🔴 |

## 1. The whiteboard itself

**I would consider this essentially solved for the MVP.**

The project already uses tldraw, which provides the foundation for:

- Infinite panning and zooming.
- Freehand drawing.
- Shapes, arrows, text, and sticky notes.
- Selection, resizing, rotation, and grouping.
- Undo and redo.
- Local document persistence.

You mentioned potentially simplifying the project by removing the infinite canvas. I actually wouldn't bother. We already get that functionality through tldraw.

Similarly, I wouldn't spend time building a custom scene graph, rendering engine, or viewport virtualization system yet.

We can focus our engineering effort on the AI experience.

## 2. How the AI understands the whiteboard

This is probably the most impressive part of the starter kit. It already implements something very close to the contextual awareness strategy you described.

The agent assembles several different representations of the whiteboard whenever it makes a request.

| Context | What the AI receives |
|---|---|
| Screenshot | A JPEG of its current canvas view |
| Visible shapes | Object IDs, types, positions, dimensions, and text |
| Off-screen shapes | Spatial clusters and object counts |
| Selected shapes | IDs of objects the user has selected |
| User viewport | Where the user is looking |
| Agent viewport | Where the AI is looking |
| User actions | What the user has created, modified, or deleted |
| Chat history | Previous messages and agent actions |
| Canvas issues | Potential problems with the drawing or layout |
| Explicit context | Shapes or regions the user has pointed out |

All of this is configured in [AgentModeDefinitions.ts](client/modes/AgentModeDefinitions.ts).

### Viewport prioritization

Your original idea was for the AI to prioritize what's currently visible while retaining secondary awareness of the rest of the board.

The starter kit already does this.

```mermaid
flowchart TD
    A[Entire whiteboard] --> B[Inside agent viewport]
    A --> C[Outside agent viewport]
    B --> D[Visual screenshot]
    B --> E[Structured shape information]
    C --> F[Spatial clusters and counts]
    D --> G[AI context]
    E --> G
    F --> G
    H[User selection and recent edits] --> G
```

For example, imagine you have a whiteboard containing three different math problems.

You're currently zoomed in on the second problem.

The AI receives a visual representation and structured descriptions of the second problem. It also knows there are groups of objects elsewhere on the board and can move its own viewport to investigate them.

One limitation is that the off-screen representation contains spatial information and counts, so the AI won't necessarily know what the other problems are about until it inspects them.

Relevant implementations:

- [ScreenshotPartUtil.ts](client/parts/ScreenshotPartUtil.ts)
- [BlurryShapesPartUtil.ts](client/parts/BlurryShapesPartUtil.ts)
- [PeripheralShapesPartUtil.ts](client/parts/PeripheralShapesPartUtil.ts)
- [SelectedShapesPartUtil.ts](client/parts/SelectedShapesPartUtil.ts)

### Tracking user activity

The starter kit also listens for changes you make to the canvas.

[AgentUserActionTracker.ts](client/agent/managers/AgentUserActionTracker.ts) records when you create, modify, or delete shapes. It distinguishes your actions from the AI's own actions.

This is incredibly useful for Slate.

**The limitation is when that information reaches the AI.** Currently, these changes accumulate locally and are incorporated into the next request.

We need to make that information available throughout a live conversation.

## 3. How the AI manipulates the whiteboard

The starter kit already contains an extensive set of actions the AI can perform.

| Category | Available actions |
|---|---|
| Drawing | Freehand pen strokes |
| Creation | Create shapes, text, arrows, and notes |
| Editing | Update, label, move, and delete objects |
| Layout | Align, distribute, stack, and resize |
| Transformation | Rotate and reorder objects |
| Navigation | Change the AI's viewport |
| Reasoning | Think, review work, and request more detail |
| Planning | Maintain a todo list |
| Communication | Send messages |
| Inspection | Count matching shapes |

You can see these in the [actions directory](client/actions).

The AI produces structured instructions that the frontend converts into native tldraw objects.

A simplified example would look like this:

```json
{
  "_type": "create",
  "shape": {
    "_type": "rectangle",
    "x": 100,
    "y": 200,
    "w": 300,
    "h": 150,
    "text": "Photosynthesis"
  }
}
```

The important consequence is that the resulting drawing remains editable. You can move the rectangle, change its text, connect it to another object, or ask the AI to modify it later.

This directly supports your goal of producing something useful and persistent after the conversation ends.

### Progressive drawing

The existing agent can even start rendering certain actions before the model finishes generating them.

For example, [PenActionUtil.ts](client/actions/PenActionUtil.ts) supports partially generated pen strokes.

This means we already have some of the infrastructure needed to make the AI appear to draw alongside you.

### Reviewing changes

There's also an existing system for displaying and accepting or rejecting groups of AI-generated changes.

That's particularly valuable in a collaborative environment where the AI might misunderstand something or modify work you wanted to keep.

I'd preserve that capability.

## 4. How the current AI architecture works

This is where the biggest architectural difference appears.

The existing application follows a request-and-response model with streaming output.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Whiteboard
    participant W as Cloudflare Worker
    participant M as AI Model

    U->>C: Type a message
    C->>C: Capture canvas and context
    C->>W: POST /stream
    W->>M: Send assembled prompt
    M-->>W: Stream structured actions
    W-->>C: Stream actions
    C->>C: Apply canvas changes
    C-->>U: Display response
    Note over C,M: Request ends
```

The agent can schedule additional requests to review or continue its work, but each request is a separate interaction with the model.

The main files involved are:

| File | Responsibility |
|---|---|
| [TldrawAgent.ts](client/agent/TldrawAgent.ts) | Coordinates the agent and executes requests |
| [AgentRequestManager.ts](client/agent/managers/AgentRequestManager.ts) | Manages requests, scheduling, and cancellation |
| [worker.ts](worker/worker.ts) | Handles incoming backend requests |
| [AgentService.ts](worker/do/AgentService.ts) | Communicates with AI providers |
| [buildSystemPrompt.ts](worker/prompt/buildSystemPrompt.ts) | Constructs model instructions |
| [models.ts](shared/models.ts) | Defines supported models |

It currently supports regular Anthropic, OpenAI, and Gemini model requests.

There is no live audio session, microphone processing, or persistent connection to a multimodal model.

## 5. What Slate needs to do differently

Here's the architecture I envision for Slate.

```mermaid
flowchart LR
    U[User]

    subgraph Slate
        A[Microphone]
        B[Speaker]
        C[tldraw whiteboard]
        D[Canvas context manager]
        E[Canvas action executor]
        F[Live session manager]
    end

    G[Live multimodal AI]

    U -->|Speech| A
    A --> F
    F --> B
    B -->|Speech| U

    U <-->|Draw and edit| C
    C --> D
    D --> F
    F --> E
    E --> C

    F <-->|Persistent connection| G
```

The AI maintains an active session throughout the conversation. It receives audio, relevant canvas updates, and visual context. It can respond through speech, canvas actions, or both.

The existing starter kit provides much of the canvas context manager and action executor shown above.

The live session manager is the major new component.

### What this difference actually feels like

Imagine you're learning calculus.

**Current starter kit**

1. You draw a parabola.
2. You type, "Can you explain the derivative of this?"
3. The AI receives a snapshot.
4. It generates an explanation and draws a tangent line.
5. You type another message to continue.

**Slate**

1. You start a conversation and draw a parabola.
2. You ask aloud, "How do I find the slope at this point?"
3. You circle a point while speaking.
4. The AI recognizes the point and begins explaining.
5. As it speaks, it draws a tangent line through that point.
6. You interrupt, "Wait, what happens if I move over here?"
7. You mark another point.
8. The AI stops its previous explanation, recognizes the new point, and adjusts the drawing.
9. You continue working together until you understand the concept.
10. You finish the conversation with an annotated, editable explanation you can revisit.

That interaction is what I would optimize the entire MVP around.

## 6. The hardest engineering problems remaining

I see four particularly important challenges.

### A. Continuous contextual awareness

We need to decide when and how the AI receives updates.

Sending the entire canvas for every pen movement would be expensive and inefficient. Sending updates too infrequently would make the AI feel disconnected.

I'd start with a combination of:

- Structured updates when objects change.
- Visual snapshots after meaningful drawing activity.
- Viewport updates when the user pans or zooms.
- Selection and pointing information.
- Immediate context refreshes when the AI needs more information.

Much of the information collection already exists.

### B. Synchronizing speech and drawing

Suppose the AI says:

> “Let's draw a triangle here. Now, this side is the hypotenuse.”

We want the triangle to appear when it describes the triangle, and the appropriate side to be highlighted when it mentions the hypotenuse.

If the AI finishes speaking before the drawing appears, the experience will feel disconnected.

I think this will be one of Slate's most important product engineering challenges.

### C. Handling interruptions and simultaneous editing

The user should be able to interrupt the AI verbally or modify the whiteboard while it is working.

The starter kit already has request cancellation and action tracking. However, its streaming implementation can temporarily apply and reverse incomplete changes, and it runs agent edits with shape locks and normal undo history bypassed.

That deserves particular attention when introducing simultaneous work.

We need clear behavior for situations such as:

- The user moves an object the AI is editing.
- The user interrupts an explanation halfway through a drawing.
- The user deletes an object the AI is about to reference.
- The AI receives an outdated view of the board.

### D. Teaching the AI when to participate

This is more of a product challenge than an infrastructure challenge.

The AI needs to understand when to:

- Speak.
- Draw.
- Highlight something temporarily.
- Ask a clarifying question.
- Wait for the user to finish.
- Leave existing work alone.

For instance, if I'm working through a math problem silently, I don't necessarily want the AI to immediately solve it for me.

Getting this behavior right will have a huge impact on how natural Slate feels.

## 7. What I would keep, change, and build

| Component | Recommendation |
|---|---|
| React and TypeScript | Keep |
| tldraw | Keep |
| Infinite canvas | Keep |
| Shape conversion utilities | Keep |
| Canvas action utilities | Keep and adapt |
| Screenshot generation | Keep and optimize |
| User action tracking | Keep and extend |
| Viewport awareness | Keep and extend |
| Browser persistence | Keep for MVP |
| Existing text chat | Keep as an optional fallback |
| Existing request architecture | Add a separate live session path |
| Cloudflare Worker | Retain for backend responsibilities initially |
| Live audio processing | Build |
| Live multimodal connection | Build |
| Conversational interruption handling | Build |
| Speech and drawing coordination | Build |
| Slate-specific interface | Build |

I would avoid rewriting the starter kit from scratch. Its modular architecture makes it particularly suitable for what we're trying to accomplish.

## 8. My recommended MVP roadmap

I'd prioritize getting a working version into your hands as quickly as possible.

### Phase 1 — Live conversation

- Connect a live multimodal model.
- Capture microphone audio.
- Play spoken responses.
- Support natural interruptions.
- Add start, mute, and end conversation controls.

**Milestone:** You can have a natural spoken conversation while using the whiteboard.

### Phase 2 — Let the AI see

- Connect the existing screenshot system to the live session.
- Send relevant shape and viewport information.
- Track recent edits and selections.
- Allow the AI to understand references to visible objects.

**Milestone:** You can draw something, ask "What did I just draw?", and receive an accurate spoken response.

### Phase 3 — Let the AI draw

- Expose the existing canvas actions as tools for the live model.
- Enable shape creation, text, arrows, and freehand drawing.
- Support modifying existing objects.
- Provide feedback to the AI about completed actions.

**Milestone:** You can verbally ask the AI to illustrate or modify something, and it does so directly on your board.

### Phase 4 — Make it feel collaborative

- Coordinate speech with canvas edits.
- Handle interruptions during drawing.
- Add temporary pointing and highlighting.
- Improve awareness of simultaneous user activity.
- Refine when the AI should speak or act.

**Milestone:** You can work through an entire problem together without touching a keyboard.

### Phase 5 — Make it a usable product

- Design the Slate interface.
- Save and reopen individual boards.
- Export completed work.
- Improve session recovery.
- Refine tablet and stylus interactions.

I'd defer accounts, multiplayer, cloud synchronization, native iPad development, dedicated hardware, and custom mathematical rendering until we've validated the core experience.

## My overall assessment

Based on the source code review, my rough engineering estimates are:

| Area | Existing foundation |
|---|---:|
| Whiteboard infrastructure | 95% |
| AI canvas manipulation | 85% |
| AI visual context collection | 75% |
| Continuous contextual awareness | 30% |
| Live voice interaction | 0% |
| Coordinated conversational collaboration | 10% |
| Product interface and document management | 20% |

These are subjective assessments of implementation coverage, not measured development effort. I haven't runtime-tested the model integrations during this review.

Overall, I'd put us at **roughly 40–50% of the foundation for a functional MVP**, with the most distinctive parts of Slate still ahead of us.

The starter kit already gives the AI eyes and hands. Our primary job is to give it a voice, continuous awareness, and the ability to work alongside someone naturally.

**I would begin with live voice integration.** Once that works reliably, we can progressively connect it to the surprisingly capable whiteboard infrastructure we already have.
