# Pencil Design Skill

Design and verify UIs built with Pencil (pen.dev) using a local `SKILL.md`.

This skill turns Pencil `.pen` files into a disciplined design-to-code workflow: reuse existing components and tokens instead of recreating them, verify each section visually as you build, and close the loop by comparing the design against the real running page.

## What It Does

- Bootstraps every task by reading the live `execute` scripting reference via `read_skill()` instead of assuming a fixed API — Pencil's MCP tool surface varies between setups, so this skill never hardcodes it.
- Documents the real `execute` API (`Insert`/`Copy`/`Update`/`Replace`/`Get`/`SetVariables`/`Generate`/`TakeScreenshot`/`Export`/`FindEmptySpace`) as a quick reference, kept subordinate to whatever `read_skill()` returns live.
- Enforces reuse-first rules: existing components (via `Copy` + `descendants` overrides), design tokens (`GetVariables`/`SetVariables`), and assets before creating new ones.
- Detects layout overflow with `Get`'s `ctx.problems` flag and verifies each section with a `TakeScreenshot` before moving on.
- Explains the async-generation caveat: `Generate` for AI/SVG artwork returns before the result lands, so an early screenshot showing an empty frame is expected, not a bug — check the node's `placeholder` flag instead of re-generating too early.
- Runs a design ↔ real-code parity loop using the Pencil `browser` tool (load a live page, screenshot it, compare, iterate) — distinct from `TakeScreenshot`, which only renders the canvas itself.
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
