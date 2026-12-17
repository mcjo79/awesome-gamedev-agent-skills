---
name: game-design-architect
description: Design and document video games (non-coding) - Game Design Document (GDD), core loop, level design, economy and balancing, game feel, UI/UX, camera, audio, art direction, narrative, and playtest protocol. Use whenever the user discusses game design, GDDs, mechanics, gameplay loops, level design, worldbuilding, interactive narrative, balancing, scope, or playtesting.
---

# Game Design Architect

A comprehensive, engine-agnostic framework to design, structure, and iterate on a video game without writing code. It combines core design disciplines (level design, game feel, UI/UX, camera, audio, art direction, scope) with foundational documentation pillars (GDD/core loop, economy/balancing, narrative, playtesting).

## When to Use

- Define a game concept, design pillars, or pitch
- Write or structure a Game Design Document (GDD)
- Design the core gameplay loop, mechanics, or genre-specific conventions
- Plan a level (level design), difficulty curve, or pacing
- Balance an economy, progression curve, or risk/reward system
- Spec game feel, UI/UX, camera, sound design, or an art direction brief
- Build a world, narrative arcs, branching paths, or dialogues
- Prepare a playtest protocol or cut scope (vertical slice, game jam)

## Design Workflow

1. **Frame the Promise and Scope**
   - State the player promise in one sentence (fantasy, target emotion, primary verb).
   - Set up to 3 design pillars to resolve future trade-offs.
   - Define production constraints (team size, timeline, platform) and separate *vertical slice* scope from cut features.

2. **Structure the Core Loop and GDD**
   - Break down the loop across three timescales: minute-to-minute (action -> feedback -> reward), hour-to-hour (goal -> tension -> progression), and session-to-session (meta-progression -> reason to return).
   - Document mechanics by action verb, win/fail conditions, and edge cases.
   - Apply genre conventions and avoid classic pitfalls (platformer, roguelike, RPG, puzzle, etc.) intentionally rather than blindly.

3. **Design Economy and Balancing**
   - Map every resource by its **sources** (how players earn it) and **sinks** (how players spend it).
   - Define progression curves (unlock pacing, power growth, difficulty) and risk/reward levers.
   - Check that no dominant strategy invalidates other mechanics.

4. **Plan Level Design**
   - Lock player metrics (speed, jump height, reach, collision size) before blocking out geometry.
   - Work in *blockout / greybox*: alternate tension and release (pacing), and apply *teach then test* (introduce, practice safely, test under pressure, combine).
   - Verify key, ability, and checkpoint order to eliminate *soft-locks*.

5. **Specify Game Feel, UI/UX, Camera, and Audio**
   - **Game feel:** describe weight, inertia, anticipation frames, *hitstop*, particles, and micro-feedback that make every action readable and satisfying.
   - **UI/UX:** prioritize information hierarchy (critical, useful, optional), HUD readability, and accessibility across input methods (keyboard/mouse, controller, touch).
   - **Camera:** define what the player must always see, blind-spot mitigation, and framing rules.
   - **Audio:** assign each sound a gameplay role (alert, tension, confirmation, tactile feedback) and define mixing priority (e.g., voice vs. SFX vs. music).

6. **Frame the Art Direction Brief**
   - Establish a visual brief before production: readable silhouettes, value contrast (foreground vs. background), constrained palette, and clarity rules.

7. **Integrate Narrative and Worldbuilding**
   - Tie narrative to mechanics (environmental storytelling, props, level pacing) rather than dumping text.
   - Structure story arcs, factions, character traits, and branching choices with legible consequences.

8. **Prepare the Playtest Protocol**
   - Write an observation grid focused on actual player behavior (without guiding the tester).
   - Track three signals: **blockers/comprehension** (missed rules or signifiers), **friction** (controls, camera, UI), and **boredom/tension spikes** (pacing).
   - Turn each observation into a prioritized, testable change hypothesis.

## Common Pitfalls to Avoid

- **Mixing design and code:** do not propose software architecture or engine snippets when the request is strictly about game design.
- **Wall-of-text documentation:** prefer tables, loop diagrams, and testable rules over theoretical paragraphs.
- **Scope creep:** always define a Minimum Viable Product (MVP) before layering secondary systems.
- **Creator bias in playtests:** never explain controls or rules while observing, as it masks readability issues.