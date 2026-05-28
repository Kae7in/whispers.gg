# Codex Handoff

## Project

Whispers is a web-first AI NPC game for `whispers.gg`.

Tagline:

```text
Plant a phrase. Watch a town change.
```

The game is about planting tiny phrases into a cozy town and watching NPCs spread, mutate, misunderstand, and act on them.

## Current Product Decision

The selected concept is the Rumor Garden / Gossip Garden direction, now branded as Whispers.

This won because it has the fastest feedback loop and requires the least player input:

```text
Pick or type a phrase -> release it -> tap Next hour -> watch social ripples
```

The player should get a visible result within seconds.

## What To Build First

Build an end-to-end working prototype before a polished static UI.

The first prototype should prove this:

```text
Plant phrase -> NPCs mutate and spread it -> town reacts -> player wants to tap Next hour again
```

Ugly but playable is better than beautiful but fake.

## Intended Feel

The product should feel:

- Cozy.
- Fast.
- Light.
- Toy-like.
- Strange in a gentle way.
- Easy to understand.
- Easy to share.

The player should not feel like they need to be good at prompting. Typing should be optional via quick seeds.

## Avoid

Do not drift into:

- Generic AI chat with villagers.
- A full city simulator.
- A heavy political manipulation game.
- A complex strategy game.
- A Dwarf Fortress-style simulation.
- A text adventure where the player must guess commands.
- A prompt-engineering sandbox.

The game is about semantic social ripples, not open-ended conversation.

## MVP Shape

Initial scope:

- 1 small town.
- 6 locations.
- 8 to 12 NPCs.
- 4 meters: Trust, Drama, Joy, Weirdness.
- 1 phrase input plus quick seeds.
- 1 primary button: Next hour.
- A feed of overheard gossip.
- A rumor tree.
- Short hour recaps.

Each tick should produce:

- 2 to 5 spread events.
- 1 to 3 town effects.
- Short UI text only.

## UI Direction

Mobile web first:

- Header with day/hour and meters.
- Simple town map.
- Active rumor card.
- Sticky actions: Plant phrase, Next hour.
- Bottom sheets for planting, NPC details, and rumor tree.

Desktop can add side panels, but mobile must not be an afterthought.

## Tech Decisions

Current stack recommendation:

- Next.js by default.
- TanStack Start as the preferred alternative to Next.js.
- TypeScript.
- Tailwind CSS.
- shadcn/ui.
- lucide-react.
- Drizzle.
- Postgres.
- Zod.
- Mastra Workflows for AI tick orchestration.
- Thin AI provider module.

Explicit choices:

- Use Drizzle, not Prisma.
- Use shadcn/ui, not direct Radix as the product-level UI choice.
- Use Mastra Workflows as the agent/workflow harness for the tick loop.
- Keep native mobile out of scope for now.

## AI Architecture

The model should not own the game state.

The server should:

- Own the run state.
- Choose candidate spreaders/listeners.
- Run a Mastra workflow once per tick when possible.
- Validate structured output with Zod.
- Apply deterministic caps and guardrails.

Recommended tick shape:

```text
Mastra workflow: generateTownTick

1. deterministic code: choose spreaders/listeners
2. model step: mutate rumors and propose effects
3. deterministic code: validate, clamp, apply state
4. deterministic code: persist tick and return recap
```

NPCs should remain data records. Do not model each NPC as a live autonomous agent in the MVP.

Use AI for:

- Rumor mutation.
- NPC reaction flavor.
- Short event text.
- Day/share recaps.

Do not use AI for:

- Persistence.
- Low-level state authority.
- Rendering UI.
- Unlimited NPC-by-NPC chatter.
- A swarm of long-running NPC agents.

## Shareability

Design for artifacts people want to post:

- Rumor family tree.
- Hour recap.
- End-of-day newspaper.
- Before/after town state.
- Funny mutation chain.

The share artifact should explain the game on its own.

## Current Docs

Read these next:

- `01-spirit-and-core-loop.md`
- `02-prototype-mvp.md`
- `03-tech-stack.md`
