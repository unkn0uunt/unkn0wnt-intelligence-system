# Interactions

Pending review of UI-001: ten high-craft transitions. Record each pattern with trigger, states, keyboard/touch behavior, reduced-motion alternative and acceptance tests.

## UI-004 — Interaction guidance
Provide immediate acknowledgment of input; avoid artificial delays. Keep drag feedback aligned with the pointer, preserve focus and allow cancellation. Use forgiving menu navigation and avoid hover-only controls. Test rapid input, touch, keyboard and reduced motion. Treat the Doherty threshold as a responsiveness heuristic, not a universal latency guarantee.

### UI-004 — Doherty threshold
Acknowledge input promptly; approximately 400 ms is a historical responsiveness heuristic, not a universal target or permission to delay feedback. Measure real interaction latency.

## UI-001 — Ten high-craft interactions
Maintainer supplied narration; the following implementation guidance is UIS's interpretation, not tested code. All patterns are optional unless functional requirements demand them.

| Pattern | Implementation guidance | Acceptance checks |
|---|---|---|
| Toggle squash | Stretch thumb along travel, then restore circular shape; animate transform, preserve switch semantics. | Rapid toggles settle to actual state; keyboard and reduced motion work. |
| Hold to confirm | Show progress while held; cancel and reset on early release, pointer cancellation or Escape. Provide accessible explicit confirmation alternative. | No deletion before completion; prevent duplicate submission; server authorization still required. |
| Magnetic button | Bound pointer-relative translation; label may move slightly farther; keep hit target stationary. | Reset on exit; disable for touch/reduced motion; focus remains visible. |
| Tab pill glide | Animate indicator leading edge then trailing edge; preserve tab semantics and selected state. | Rapid tab changes retarget smoothly; keyboard navigation works. |
| Skeleton handoff | Reveal loaded content through a restrained mask or crossfade aligned with placeholder. | No layout shift or artificial loading delay; errors remain visible. |
| Button to progress | Morph visual surface into progress indicator while preserving accessible status; restore on success or error. | Use real progress or indeterminate state; prevent duplicate requests; announce outcome. |
| Origin-aware menu | Anchor menu and transform origin to trigger; handle viewport collisions. | Focus, Escape, dismissal and keyboard navigation work. |
| Search expand | Expand icon into field; shift neighboring layout only deliberately; focus input on activation. | No clipping at narrow widths; accessible label and predictable dismissal. |
| Velocity tilt | Derive bounded rotation from filtered drag velocity; settle when released. | No jitter, runaway rotation or interference with dragging; static fallback. |
| Liquid heart | Use restrained elastic shape deformation and settling for favorite feedback. | Actual favorite state remains clear; handle failed requests and rapid toggles. |

Use CSS transforms/transitions or an existing motion library as appropriate; no new dependency by default. Test touch, keyboard, reduced motion, interruption and failure states before shipping.
