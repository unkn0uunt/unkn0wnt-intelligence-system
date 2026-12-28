# Performance and accessibility

Foundation requirements: preserve keyboard access, visible focus, semantic controls and reduced-motion preferences. Test responsive layouts and avoid introducing unnecessary dependencies. Record actual performance measurements before claiming improvements.

## UI-004 — Verification
Reserve layout space for asynchronous content; measure interaction latency and layout shift. Do not delay actual feedback to meet animation timings. Verify reduced-motion alternatives, readable contrast, keyboard access and uninterrupted task completion.

## UI-003 — Website craft safeguards
Reserve media dimensions, optimize responsive images and video, lazy-load below-fold assets where appropriate, and avoid expensive scroll handlers. Measure LCP, INP and CLS on representative mobile devices. Provide static reduced-motion fallbacks and avoid autoplay audio or scroll hijacking. Verify navigation, focus and content availability when animation fails.
