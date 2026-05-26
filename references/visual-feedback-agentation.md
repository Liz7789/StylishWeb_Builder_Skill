# Agentation Visual Feedback

Use this reference when the user wants browser-based visual feedback edits, or when the target project already has the Agentation toolbar installed.

## What It Adds

Agentation creates a feedback loop between the running website and Codex:

- The user selects elements in the browser.
- The user leaves visual comments about spacing, color, typography, layout, responsive behavior, or interaction details.
- Codex reads those comments through the Agentation MCP server.
- Codex maps comments back to components and CSS before editing.

## Components

- MCP server: `agentation`, configured as `npx -y agentation-mcp server`.
- Project package: `agentation`, installed in the target website with `npm install agentation`.

## Workflow

1. Confirm the Agentation MCP server is available.
2. Check whether the target website already mounts the Agentation toolbar.
3. If missing, install `agentation` and mount it only in development mode.
4. Start the website dev server.
5. Ask the user to open the local site and add visual comments through the toolbar.
6. Read feedback through MCP.
7. Inspect the owning component, CSS, tokens, and layout before editing.
8. Apply focused changes.
9. Re-run the page and verify with screenshots when possible.

## Implementation Rules

- Never intentionally ship Agentation in production bundles.
- Use framework-native development gates:
  - Vite/React: `import.meta.env.DEV`
  - Next.js: dynamic/client-only dev component plus `process.env.NODE_ENV !== "production"`
  - Remix/React Router: client-only dev wrapper
- Do not treat visual comments as final implementation instructions; they are review input.
- Preserve existing spacing scale, typography tokens, color tokens, and component patterns unless feedback explicitly asks to change them.
- If comments conflict, ask the user which direction wins before making broad changes.
- Remove or disable toolbar mounting before production verification.

## Good Uses

- "This title feels too low on mobile."
- "Make this CTA align with the image edge."
- "This card spacing feels cramped."
- "The nav overlaps the hero on iPhone."
- "This project screenshot should crop from the top."

## Poor Uses

- Backend bugs.
- API design.
- SEO copywriting without visual context.
- Replacing the design system wholesale.
- Shipping permanent review tooling.
