# Proposed Tech Stack

## Direction

Use one web stack that can serve the MVP and a polished web version without a rewrite.

Priorities:

- Fast iteration.
- Good mobile web support.
- Simple deployment.
- Server-owned game state.
- Reliable AI calls with structured outputs.
- Easy path to shareable pages.

Native mobile is intentionally out of scope for now. The web app should be responsive enough that it feels good on a phone browser.

## Recommended Stack

### App Framework

Use Next.js with the App Router.

Reasons:

- Good full-stack web ergonomics.
- Easy server routes for AI calls.
- Good deployment options.
- Solid support for shareable pages.
- Lets the prototype start simple and grow into a polished app.

Best alternative: TanStack Start.

Use TanStack Start if we want a full-stack React framework with type-safe routing, strong TanStack Query alignment, and less Next-specific convention. It is a better alternative than plain Vite if we still want server routes, routing, data loading, and deployable full-stack ergonomics in one app.

Simpler alternative: Vite plus a Hono API server.

Use this if we want maximum control and do not care about full-stack framework features early. It is clean, but it creates more setup before the game loop is proven.

### Language

Use TypeScript throughout.

Reasons:

- Game state benefits from typed schemas.
- AI structured output needs validation.
- Reduces bugs when the simulation grows.

### UI

Use React, Tailwind CSS, and a small component system.

Recommended:

- Tailwind CSS for styling.
- shadcn/ui for sheets, dialogs, tabs, buttons, forms, and tooltips.
- lucide-react for icons.
- Framer Motion only where it directly improves feel.

The visual style should be custom enough that the game does not feel like a SaaS dashboard.

### State Management

Start with:

- Server state in the database.
- Client state with React hooks.
- TanStack Query if async state gets messy.

Avoid a heavy global client store until the interface needs it.

### Database

Use Postgres with Drizzle.

Drizzle is the database layer for both MVP and polished versions. Keep the schema explicit, typed, and close to the game state model.

Store:

- Runs.
- Town snapshots.
- NPCs.
- Rumors.
- Tick events.
- Share recaps.

For the earliest local prototype, an in-memory or file-backed state can work, but the first hosted version should use Postgres.

### AI Provider Layer

Create a small provider abstraction around model calls.

Initial needs:

- `generateTick`
- `generateRumorSeed`
- `generateDayRecap`
- `generateShareSummary`

Use structured JSON outputs and validate with Zod.

Keep prompts and schemas versioned in code so runs can record which prompt version produced them.

### Agent Harness

Use Mastra Workflows as the agent/workflow harness for the MVP tick loop.

This gives us a TypeScript-native place to orchestrate deterministic game logic, model calls, schemas, tracing, and prompt iteration without turning every NPC into an autonomous agent.

Recommended shape:

- `src/mastra/workflows/generate-town-tick.ts` orchestrates the tick.
- `lib/game/tick.ts` owns deterministic simulation helpers.
- `lib/game/state.ts` owns state transitions and clamps.
- `lib/ai/schemas.ts` defines Zod schemas for AI output.
- The Mastra workflow calls the model once per hour when possible.
- NPCs are data records, not autonomous long-running agents.
- The server validates AI output, clamps effects, and applies state changes.

This keeps the game fast, cheap, debuggable, and aligned with the core loop.

Use Mastra Workflows for:

- Explicit tick steps.
- Structured model output.
- Prompt iteration in Mastra Studio.
- Workflow tracing and observability.
- Provider swapping.
- Future model/provider experiments.

The tick should look like:

```text
generateTownTick

1. choose spreaders/listeners in deterministic code
2. ask the model for rumor mutations and proposed effects
3. validate output with Zod
4. clamp meter changes and belief updates
5. persist the tick
6. return a short recap to the UI
```

Do not start with:

- One LLM agent per NPC.
- LangGraph.
- CrewAI.
- Long-running autonomous agent loops.
- Tool-using NPCs.

Framework notes:

- Mastra is the preferred harness because its workflows match our known tick sequence and its TypeScript stack fits the app.
- Flue is interesting for autonomous, sandboxed agents with skills, tools, sessions, and deployment targets, but it is heavier than the MVP needs.
- Claude Agent SDK is strong for Claude-Code-like agents that read files, run commands, use tools, and manage sessions. It is not the default runtime for cozy NPC behavior.
- OpenAI Agents SDK is also better suited to explicit tool-using agents, handoffs, tracing needs, or admin/content-generation workflows than the first playable tick engine.

### Model Choice

Use a fast, inexpensive model for tick generation.

The game needs:

- Low latency.
- Good short creative writing.
- Strong JSON adherence.
- Cheap repeated calls.

The architecture should make model swapping easy. Do not bake one provider directly into React components.

### Background Jobs

Do not start with background jobs.

For MVP, generate each hour synchronously from a button click. If latency becomes an issue, add:

- A queued tick job.
- Optimistic UI.
- Polling or server-sent events.

### Authentication

Skip accounts in the first prototype.

Use anonymous runs:

- Local browser run id.
- Public share id for recaps.
- Optional account system later if players want saved towns.

### Hosting

Good MVP options:

- Vercel for the Next.js app.
- Vercel, Netlify, or Cloudflare for TanStack Start.
- Neon, Supabase, or Railway Postgres.

If AI calls need longer server execution, use a provider and hosting setup that supports the required timeout. The tick should be designed to complete quickly either way.

### Analytics

Add lightweight analytics early.

Track:

- New run started.
- Phrase planted.
- Quick seed used.
- Next hour clicked.
- Run shared.
- Session length.
- Number of ticks per run.

Avoid tracking raw custom phrases until there is a clear privacy policy. If needed for debugging, sample carefully and redact obvious personal data.

### Moderation and Safety

Because users can type custom phrases, add basic safeguards:

- Client hinting for cozy tone.
- Server-side moderation or filtering where appropriate.
- Prompt constraints against cruelty, sexual content involving minors, graphic violence, and real-world targeted harassment.
- A fallback mutation if the model refuses or returns invalid output.

Keep the default game world fictional and non-modern to reduce harmful real-world use.

## Suggested Repository Shape

```text
whispers/
  docs/
  app/
    page.tsx
    run/[id]/page.tsx
    share/[id]/page.tsx
    api/
      runs/
      tick/
      share/
  components/
    town-map.tsx
    plant-phrase-sheet.tsx
    rumor-card.tsx
    rumor-tree.tsx
    npc-card.tsx
    hour-recap.tsx
  lib/
    ai/
      client.ts
      prompts/
      schemas.ts
    game/
      tick.ts
      state.ts
      meters.ts
      fixtures.ts
    db/
      schema.ts
      client.ts
  public/
  package.json
```

If using a monorepo later, the game simulation can move to `packages/game`.

## Data Model Sketch

### Run

- id
- createdAt
- day
- hour
- mode
- townState
- promptVersion

### NPC

- id
- runId
- name
- role
- location
- mood
- traits
- relationships
- beliefs

### Rumor

- id
- runId
- original
- variants
- active
- createdAt

### TickEvent

- id
- runId
- hour
- type
- payload
- createdAt

For early speed, `townState` can be JSON. Normalize later when querying needs become clearer.

## Web-First Mobile Approach

Design mobile web first:

- One-column layout.
- Bottom sheets for details.
- Large tap targets.
- Sticky primary actions.
- Short text blocks.
- Avoid hover-only interactions.

Desktop can add side panels, but mobile should not be a reduced afterthought.

Native mobile later could reuse:

- Game state schemas.
- AI prompt layer.
- Tick simulation logic.
- API routes.

## Development Sequence

1. Build a static, local-only UI with fixture data.
2. Add a real tick generator behind a server route.
3. Add schema validation and deterministic state updates.
4. Add persistence.
5. Add share recaps.
6. Polish visual feel and mobile layout.

Do not spend early time on account systems, procedural towns, or complex maps.

## Cost Control

The tick should be one model call, not one call per NPC.

Use:

- Small town summaries.
- Strict output caps.
- Short response text.
- Cached seed suggestions.
- Cheap model for ticks.
- Optional stronger model only for share recaps or special end-of-run summaries.

## Recommendation

Start with:

- Next.js
- TypeScript
- Tailwind CSS
- shadcn/ui
- Zod
- Drizzle
- Postgres
- Mastra Workflows for AI tick orchestration
- A thin AI provider module

This stack is fast enough for a weekend prototype and strong enough for a polished web launch.
