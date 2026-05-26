# Implementation Patterns

Use this reference when starting or refactoring implementation.

## Default Structure

```text
src/
├── components/
│   ├── ui/
│   └── sections/
├── styles/
├── App.tsx
└── main.tsx
```

## Rules

- Read the existing project before choosing a stack or adding dependencies.
- Reuse current component primitives, tokens, routing, icon library, and build scripts.
- Use `cn` for class logic.
- Prefer accessible primitives for focus/keyboard behavior.
- Keep media containers dimensionally stable with `aspect-ratio`, fixed height, or grid constraints.
- Use `h-dvh`/`min-h-dvh`, not `h-screen`.
- Fixed UI must account for safe areas.
- Keep cards for repeated items, modals, and framed tools; do not nest cards in cards.
