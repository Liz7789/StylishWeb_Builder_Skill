# Motion, GSAP, And WebGL

Use this reference for complex animation, scrollytelling, Three.js, and WebGL work.

## Motion Choice

- CSS/Tailwind: simple hover, opacity, transform, and small state transitions.
- `motion/react`: React state-driven transitions and entrance animations.
- GSAP: timelines, ScrollTrigger, pinning, scrub, FLIP, SplitText, SVG morph, draggable, complex choreography.
- Three.js/R3F: 3D scenes, shader-like ambience, WebGL hero experiences.
- Lenis: high-end scrollytelling only when it does not harm native scroll, anchors, keyboard use, or reduced motion.

## Rules

- Animate compositor properties: `transform` and `opacity`.
- Avoid layout-property animation and large blur/backdrop-filter surfaces.
- Pause looping animation off-screen.
- Respect `prefers-reduced-motion`.
- In React, use `@gsap/react` `useGSAP` with ref scoping and cleanup.
- Register GSAP plugins once.
- For WebGL, verify canvas is nonblank on desktop and mobile screenshots.
