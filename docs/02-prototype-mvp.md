# Prototype MVP

## Goal

Build the smallest end-to-end version that proves the loop:

```text
Plant phrase -> NPCs mutate and spread it -> town reacts -> player wants to tap Next hour again
```

The prototype can be visually simple. It must be playable, responsive, and surprising.

## Target Experience

A first-time player should be able to:

1. Open the web app.
2. See a small town with named NPCs.
3. Plant a phrase using typing or a suggested seed.
4. Tap "Next hour."
5. Watch the phrase spread through 2 to 4 NPCs.
6. See at least one town consequence.
7. Open a rumor tree or recap.

The first reward should happen within 10 seconds.

## MVP Scope

### Town

- 1 town.
- 6 locations:
  - Market
  - Bakery
  - Chapel
  - Well
  - Town Hall
  - Garden
- 10 NPCs.
- 4 town meters:
  - Trust
  - Drama
  - Joy
  - Weirdness

### NPC Data

Each NPC should have:

- Name.
- Role.
- Current location.
- Mood.
- Personality traits.
- Relationships.
- Current beliefs.
- Gossip tendency.

Example:

```json
{
  "name": "Mira",
  "role": "Florist",
  "mood": "curious",
  "traits": ["warm", "imaginative", "easily delighted"],
  "trusts": ["Theo", "Lina"],
  "avoids": ["Mayor Orin"],
  "gossipTendency": "high"
}
```

### Rumors

Each rumor should track:

- Original phrase.
- Current variants.
- Believers.
- Confidence per believer.
- Mutation history.
- Emotional tone.
- Related locations or factions.

### Tick

One tap of "Next hour" should:

1. Pick active spreaders.
2. Pick listeners based on location and relationships.
3. Ask the AI to generate short rumor mutations and reactions.
4. Apply deterministic guardrails and state changes.
5. Update the feed, rumor tree, NPC beliefs, and meters.

The player should not wait on multiple visible loading steps. If possible, generate a whole hour in one server call.

## Core Screens

### Main Town

Mobile-first layout:

- Header: Whispers, day, hour.
- Meter row: Trust, Drama, Joy, Weirdness.
- Town map: simple illustrated or geometric location layout.
- Active rumor card.
- Primary actions: "Plant phrase" and "Next hour."
- Overheard feed.

Desktop can expand this into columns:

- Left: meters and NPC list.
- Center: town map.
- Right: selected rumor or NPC.
- Bottom: overheard feed.

### Plant Phrase

Use a bottom sheet or modal:

- Whisper target.
- Phrase type.
- Custom phrase input.
- Quick seeds.
- Release button.

Quick seeds should make the game playable without typing:

- "Someone misses someone."
- "A place feels cursed."
- "A hidden talent is noticed."
- "A festival should exist."
- "Someone heard music at night."

### Hour Recap

After "Next hour":

- Original phrase.
- 2 to 5 spread events.
- 1 to 3 town effects.
- Buttons: "Watch town", "Next hour", "Open rumor tree."

### Rumor Tree

Show:

- Original phrase.
- Child variants.
- Believers.
- Confidence.
- Actions: Feed it, Calm it, Redirect it.

For MVP, these actions can be simple modifiers rather than full systems.

## AI Usage

Use AI for:

- Rumor mutation.
- NPC reaction summaries.
- Short event text.
- End-of-day recap.

Do not use AI for:

- Core persistence.
- Validating state transitions.
- Choosing every low-level move.
- Rendering the UI.

The server should own the game state and apply rules. The model should propose colorful semantic changes inside a constrained schema.

## Suggested AI Call Shape

Input:

- Current town state summary.
- Active rumor.
- Candidate spreaders and listeners.
- Constraints:
  - Keep outputs short.
  - Return JSON only.
  - Produce 2 to 5 spread events.
  - Produce 1 to 3 effects.
  - Avoid modern references.
  - Keep tone cozy and strange, not cruel.

Output:

```json
{
  "spreads": [
    {
      "from": "Mira",
      "to": "Theo",
      "heard": "The mayor hates bells.",
      "confidence": 0.62,
      "tone": "concerned"
    }
  ],
  "effects": [
    {
      "type": "meter",
      "meter": "Weirdness",
      "delta": 4,
      "reason": "Children begin listening for bells in empty jars."
    }
  ],
  "feed": [
    "Mira told Theo that the mayor hates bells."
  ]
}
```

## Deterministic Guardrails

The app should enforce:

- Max meter changes per tick.
- Max new rumor variants per tick.
- Max belief count per NPC.
- No direct destructive outcomes in cozy mode.
- No endless chains in one tick.
- No long AI text in the UI.

This keeps the game stable and cheap.

## First Prototype Milestones

### Milestone 1: Playable Local Loop

- Static town state.
- Plant phrase modal.
- Next hour button.
- Mock or real AI mutation call.
- Feed and meter updates.

### Milestone 2: Real State

- Persist a run in a database.
- Save NPC beliefs and rumor tree.
- Reload a run.
- Add end-of-day recap.

### Milestone 3: Shareability

- Generate a shareable recap card.
- Public read-only run page.
- Copy link for rumor tree.

### Milestone 4: Feel Pass

- Better map.
- Softer motion.
- Cozy color palette.
- Sound toggle if desired.
- Mobile polish.

## Out of Scope for MVP

- Native mobile apps.
- Multiplayer.
- User accounts.
- Payments.
- Complex faction simulation.
- Real-time NPC chat.
- Voice.
- 3D.
- Large open world.
- Procedural town generation.

## Success Criteria

The MVP is worth continuing if:

- Players tap "Next hour" at least 5 times in a first session.
- Players try at least 2 phrases or seeds.
- Players understand why the town changed.
- At least one output per run feels surprising or funny.
- The share recap makes sense to someone who has not played.

## Biggest Risks

- AI output is too verbose.
- Results feel random instead of causally linked.
- The town feels like text only, not a place.
- The player feels pressure to be a good prompt writer.
- Costs grow if every tiny action triggers too many model calls.

The antidote is a small state model, strict output schema, short text, and fast visible consequences.
