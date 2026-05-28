# Whispers: Spirit and Core Loop

## One Sentence

Plant a phrase. Watch a town change.

## Product Thesis

Whispers should feel like a cozy, living social toy where language is the main game physics.

The player does not manage inventory, fight battles, or grind stats. They release tiny bits of meaning into a small town and watch people misunderstand, embellish, repeat, resist, and act on them.

The game should feel closer to tending a garden than commanding a simulation.

## Why AI Matters

The AI should not be a chatbot skin over a normal game. The game mechanic depends on AI because:

- NPCs interpret natural language.
- Rumors mutate semantically instead of moving through fixed templates.
- Different NPC personalities reshape the same phrase differently.
- Beliefs, moods, and relationships change what people say next.
- The player can type almost anything and still get a legible result.

The core magic is that a simple sentence becomes social weather.

## Desired Feeling

Whispers should be:

- Fast: the player gets a result within seconds.
- Cozy: low pressure, soft presentation, no heavy punishment by default.
- Legible: every consequence should be understandable.
- Surprising: NPCs should produce delightful, plausible twists.
- Shareable: a good run should create a funny or touching rumor chain worth posting.
- Easy: typing is optional, and one tap should be enough to make something happen.

The player should think: "I barely did anything, but the town did something interesting."

## Core Loop

1. The player chooses a phrase, seed, or prompt.
2. The player releases it to one NPC or location.
3. The player taps "Next hour."
4. NPCs spread and mutate the phrase based on personality, relationships, trust, and location.
5. The town reacts through events, mood changes, faction shifts, and visible rumor chains.
6. The player nudges the town again, or simply watches.

The first session should be understandable in under 30 seconds.

## Player Input Model

Typing should be supported, but not required.

Input options:

- Type a custom phrase.
- Pick a phrase type: rumor, compliment, warning, secret, question, superstition, invitation, apology.
- Use quick seeds like "Someone misses someone" or "A place feels cursed."
- Tap an NPC and choose "Whisper."
- Tap an active rumor and choose "Feed it", "Calm it", or "Redirect it."

The product should never depend on the player writing clever prompts.

## World Model

The first world should be small and intimate:

- 8 to 12 NPCs for prototype.
- 6 to 8 locations.
- 3 to 5 town meters.
- A handful of relationships.
- A small set of event types.

The town should not simulate everything. It should simulate the parts that make rumor spread feel alive:

- Who talks to whom.
- Who trusts whom.
- What each NPC currently believes.
- What each NPC cares about.
- How strongly a phrase is spreading.
- What visible effects emerged this hour.

## Tone

The tone should be gentle, odd, and a little storybook.

Good outcomes:

- The baker starts leaving moon-shaped bread outside at night.
- The choir serenades Town Hall because they think the mayor fears bells.
- Two lonely NPCs become friends because a compliment was misdelivered.
- Children invent a tiny holiday around soup.

Avoid early tone:

- Dark political manipulation.
- Heavy social punishment.
- Real-world misinformation parallels as the main fantasy.
- Complex resource optimization.

The game can eventually support darker or harder scenarios, but the first version should be a relaxing toy.

## Virality

Whispers should produce shareable artifacts:

- A rumor family tree.
- A "day recap" newspaper.
- A before-and-after town state.
- A screenshot-friendly mutation chain.
- A short generated "town legend" at the end of a run.

Examples:

```text
Original:
"The mayor is afraid of bells."

After 4 hours:
"The mayor banned chapel songs."
"The mayor hears ghosts in bronze."
"The choir must sing louder to protect the town."

Result:
The choir holds a midnight rehearsal outside Town Hall.
Mayor stress +12
Town weirdness +8
```

The share object should make the game understandable without explanation.

## Win Conditions

Whispers can support both toy mode and scenario mode.

For MVP, prioritize toy mode:

- No hard fail state.
- Short sessions.
- Soft goals.
- End-of-day recaps.

Later scenarios can add goals:

- Help two NPCs become friends.
- Make the town hold a festival.
- Calm a spreading fear.
- Make the weirdness meter reach 100.
- Help an NPC feel seen.

The key is that objectives should guide play without making the player feel tested.

## Design Principles

- One phrase should be enough to start play.
- The next visible result should arrive quickly.
- Every AI output should be short.
- Every tick should produce at least one concrete change.
- NPCs should talk to each other more than they talk to the player.
- The UI should show consequences, not raw AI transcripts.
- The player should be able to watch passively and still be entertained.

## What This Is Not

Whispers is not:

- A generic AI chatroom.
- A full city simulator.
- A Dwarf Fortress-style world model.
- A competitive strategy game.
- A text adventure where the player must guess the right command.
- A social deduction game requiring heavy attention.

The product is a small, cozy, AI-native web game built around fast semantic feedback.
