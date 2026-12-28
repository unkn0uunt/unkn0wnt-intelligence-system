# Interactions

Pending review of UI-001: ten high-craft transitions. Record each pattern with trigger, states, keyboard/touch behavior, reduced-motion alternative and acceptance tests.

## UI-004 — Interaction guidance
Provide immediate acknowledgment of input; avoid artificial delays. Keep drag feedback aligned with the pointer, preserve focus and allow cancellation. Use forgiving menu navigation and avoid hover-only controls. Test rapid input, touch, keyboard and reduced motion. Treat the Doherty threshold as a responsiveness heuristic, not a universal latency guarantee.

### UI-004 — Doherty threshold
Acknowledge input promptly; approximately 400 ms is a historical responsiveness heuristic, not a universal target or permission to delay feedback. Measure real interaction latency.
