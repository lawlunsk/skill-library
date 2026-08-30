---
name: pencil-design
description: Design and verify UIs with Pencil (pen.dev), .pen files, in any project. Use whenever the user mentions Pencil, a .pen file, pen.dev, a mockup, the Pencil canvas, designing a screen or component, generating code from a design, syncing design tokens, or checking a design against the real rendered code — even mentioned in passing, even without naming the tool ("check that this component matches the mockup", "resync the colors with the design"). The .pen file stays in the project it belongs to; only the method lives here.
metadata:
  version: "1.0.0"
---

# Pencil Design Skill

A `.pen` file lives next to the code of the project it illustrates, never in a shared "design" folder. Never read or grep a `.pen` file directly — it's a proprietary format, only reachable through the `mcp__pencil__*` tools.

## Always First

1. `get_app_state` — which `.pen` file is active, what's selected, which project you're in.
2. `read_skill()` — loads the current documentation for the `execute` tool's scripting grammar (and any file it references, e.g. `read_skill({ path: "execute.md" })`). **Never guess or hardcode a JS syntax for `execute`** — it comes from a tool that evolves, and this skill deliberately does not freeze it.
3. If `read_skill` fails ("failed to connect to running Pencil app"), the Pencil desktop app isn't running. Say so and ask the user to launch it — never improvise a manipulation without that documentation.

## A Note on Tool Names

Other guides for "Pencil" describe a different tool surface — up to 9 tools (`batch_get`, `batch_design`, `export_html`, `get_editor_state`...) with a documented `Insert`/`Update`/`Copy` grammar. The MCP server connected here may expose a different, smaller surface (`execute`, `get_app_state`, `get_style`, `browser`, `read_skill`). **Never assume a tool name or grammar from another guide — always confirm with `get_app_state` and `read_skill()` what's actually connected in this session first.**

## Principles

- **The project decides where the file lives.** Never suggest moving a `.pen` file into a shared or centralized folder — each project keeps its design next to its code.
- **Live docs win.** If `read_skill()` ever contradicts an instruction below (a tool name, a parameter, a behavior), `read_skill()` wins — update this file rather than follow a stale version.
- **No autosave in Pencil.** Save (Cmd/Ctrl+S) and commit the `.pen` file often, like any other versioned project file — it's JSON, it diffs normally.
- **A flagged discrepancy beats an assumed-fresh render.** See the cache caveat below.

## Critical Rules

1. **Reuse before recreating.** Before inserting a component (button, card, input, nav...), check whether it already exists in the document via `execute`/`get_app_state` (once the grammar is known from `read_skill`). Only build from scratch when nothing matches.
2. **Variables over hardcoded values.** Look up the document's tokens (colors, radius, spacing, typography) before applying a value — never set a raw color or size when a variable already covers it.
3. **Prevent overflow.** After each section (not just at the end), check that no text or element overflows its container or the artboard — especially at mobile widths.
4. **Verify visually, section by section.** Screenshot the section just built before moving to the next one. Never build the whole screen and check only once at the end.
5. **Reuse existing assets.** For logos and icons, look for an existing instance elsewhere in the document and copy it rather than regenerating one.

## Design-to-Code Verification Loop

The most common need: confirming that rendered code matches the design, or the reverse.

1. `mcp__pencil__browser` with `action: "load-page"` on the project's dev server URL.
2. `action: "return-screenshot"` (or `screenshot-to-canvas` to place it next to the design) and compare against the Pencil design.
3. List concrete discrepancies — spacing, alignment, overflow, mobile line length — never a vague "looks fine."
4. Fix the most visible issue, recapture, loop. Cap at 5 iterations. Don't report between iterations — only at the end, with what changed.
5. **Cache caveat (empirically observed, not officially documented)**: if a recent code change doesn't show up in a capture, redo `load-page` before concluding there's a bug — a page that hasn't reloaded has previously made a correct layout look broken.

## Design → Code and Code → Design

- **Code generation**: state the framework (React, Vue, Svelte, HTML/CSS...), styling approach (Tailwind, CSS Modules...), and component/icon library wanted in the request — Pencil doesn't guess the project's stack.
- **Importing existing code**: the `.pen` file must sit in the same folder as the targeted code so the agent can see both. Ask explicitly to recreate the component from its file path.
- **Continuous cycle**: import → tweak visually in Pencil → push back to code → verification screenshot → iterate.

## Design Tokens

Two-way sync between Pencil variables and the project's CSS (e.g. `globals.css`, a Tailwind `@theme` block): import existing CSS tokens as Pencil variables, or export Pencil-defined variables back to CSS. Goes through `execute` once its grammar is known via `read_skill`.

## Out of Scope (deliberately)

- **No shared design-system folder across projects.** Each project has its own; sharing one breaks each project's independence.
- **No pre-written example MCP sequences.** A `references/examples.md` can grow from real, documented usage — never from an invented, untested sequence.
- **No Figma sync here.** Figma → Pencil import happens by hand in the app; this skill starts once the `.pen` file is in place.
