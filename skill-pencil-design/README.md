# Pencil Design Skill

Design and verify UIs built with Pencil (pen.dev) using a local `SKILL.md`.

This skill turns Pencil `.pen` files into a disciplined design-to-code workflow: reuse existing components and tokens instead of recreating them, verify each section visually as you build, and close the loop by comparing the design against the real running page.

## What It Does

- Bootstraps every task by reading the live `execute` scripting grammar via `read_skill()` instead of assuming a fixed API — Pencil's MCP tool surface varies between setups, so this skill never hardcodes it.
- Enforces reuse-first rules: existing components, design tokens, and assets before creating new ones.
- Checks for layout overflow and verifies each section with a screenshot before moving on.
- Runs a design ↔ real-code parity loop using the Pencil `browser` tool (load a live page, screenshot it, compare, iterate).
- Documents a caching caveat: a page that hasn't reloaded can make a correct layout look broken — reload before trusting a stale-looking screenshot.
- Keeps each `.pen` file next to the project it belongs to — no shared or centralized design folder.

## Example Prompts

```text
Design a login screen in this project's .pen file.
```

```text
Check that the dashboard component matches the Pencil mockup.
```

```text
Sync the color tokens between the .pen file and globals.css.
```

## Repository Structure

```text
skill-pencil-design/
├── SKILL.md
└── README.md
```

## Notes

- Requires the Pencil desktop app running for `read_skill()` and `get_app_state` to resolve — if they fail with a connection error, start the app first.
- Other Pencil skills online may document a different, larger tool surface (`batch_get`, `batch_design`, `export_html`...). Always confirm what's actually connected with `get_app_state`/`read_skill()` before trusting another guide's tool names or grammar.
- No `references/` folder yet — one can be added once real, tested MCP sequences exist to document; this skill intentionally avoids inventing examples.

## License

MIT
