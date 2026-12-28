# Motion

Candidate topics: easing, timing, interruption, choreography and motion restraint. See ENGINEERING.md for Emil Kowalski's upstream skills. Validate examples before promotion.

## UI-004 — Motion principles (reviewed guidance)
Use anticipation to signal meaningful changes; easing and timing to communicate arrival, departure and travel; stagger only when sequence matters; squash/stretch, exaggeration, arcs and follow-through sparingly to convey physicality. Keep secondary action subordinate. Make transitions interruptible and reversible; respect spatial origin and frequency of use. Rubber banding is optional boundary feedback, never a substitute for clear state. Prefer transform/opacity where appropriate; avoid blocking input. Reduced motion must retain meaning without movement. Test rapid repeated actions, keyboard and touch, and low-powered devices.

### UI-004 — Exact motion terminology supplied by maintainer
- Exaggeration: amplify meaningful feedback, not routine decoration.
- Origin awareness: transitions originate from the triggering element.
- Staggering: sequence related elements only when it aids comprehension.
- Squash and stretch: suggest elasticity while preserving legibility.
- Rubber banding: signal boundaries with restrained elastic feedback.
- Anticipation: cue a meaningful upcoming change.
- Slow in, slow out: ease acceleration and deceleration as appropriate.
- Follow-through: allow subordinate movement to settle naturally.
- Arcs: use curved paths where spatial continuity benefits.
- Timing: match duration to distance, complexity and task urgency.
- Interruptible motion: allow new input to cancel or retarget transitions.
- Secondary action: support rather than compete with primary action.
- Solid drawing: adapt the animation principle of coherent volume, balance and perspective to UI objects; avoid inconsistent depth or geometry.
- Frequency of use: reduce motion overhead for repeated tasks.

## UI-001 — Applied motion patterns
See INTERACTIONS.md for ten patterns and acceptance checks. Connect toggle squash and liquid heart to squash/stretch and follow-through; tab pill glide to staggered edge timing; menu and search to origin awareness; velocity tilt to bounded secondary action. Keep all motion interruptible, proportionate to frequency of use, and optional under reduced motion.

## UI-003 — Page-scale motion
See EXPERIENCE.md for seven website craft patterns. Coordinate section and route transitions, parallax and scroll reveals with UI-004 principles; support interruption and reduced motion. Never block navigation or essential content for decorative effects.
