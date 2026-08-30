---
name: pencil-design
description: Design and verify UIs with Pencil (pen.dev), .pen files, in any project. Use whenever the user mentions Pencil, a .pen file, pen.dev, a mockup, the Pencil canvas, designing a screen or component, generating code from a design, syncing design tokens, or checking a design against the real rendered code — even mentioned in passing, even without naming the tool ("check that this component matches the mockup", "resync the colors with the design"). The .pen file stays in the project it belongs to; only the method lives here.
metadata:
  version: "1.1.0"
---

# Pencil Design Skill

A `.pen` file lives next to the code of the project it illustrates, never in a shared "design" folder. Never read or grep a `.pen` file directly — it's a proprietary format, only reachable through the `mcp__pencil__*` tools.

## Always First

1. `get_app_state` — which `.pen` file is active, what's selected, which project you're in.
2. `read_skill()` — loads the current `execute` scripting reference and an index of deeper guides (schema, components, code generation, design systems, landing pages, mobile apps, slides, tables, Tailwind, web apps, scripts/shaders). Read `execute.md` and the `.pen` schema before the first `execute` call — the index marks both as required. Load a specific guide only when the task matches it (e.g. `read_skill({ path: "guide/code.md" })` for a code-generation task) — don't preload guides the task doesn't need.
3. If `read_skill` fails ("failed to connect to running Pencil app"), the Pencil desktop app isn't running. Say so and ask the user to launch it — never improvise a manipulation without that documentation.

## A Note on Tool Names

Other guides for "Pencil" describe a different tool surface — up to 9 tools (`batch_get`, `batch_design`, `export_html`, `get_editor_state`...). The MCP server connected here exposes a smaller one instead: a single scripting tool, `execute`, plus `get_app_state`, `get_style`, `browser`, and `read_skill`. **Never assume a tool name or grammar from another guide — confirm with `get_app_state` and `read_skill()` what's actually connected in this session first**, and treat everything below as a snapshot that `read_skill()` can override.

## Principles

- **The project decides where the file lives.** Never suggest moving a `.pen` file into a shared or centralized folder — each project keeps its design next to its code.
- **Live docs win.** If `read_skill()` ever contradicts an instruction below (a tool name, a parameter, a behavior), `read_skill()` wins — update this file rather than follow a stale version.
- **The canvas is collaborative.** The document can change while you work. If a node is missing or doesn't match what you remember, re-read it instead of recreating it, and never undo a change the user made in the meantime.
- **Keep the document root clean.** Only top-level screens, reusable component frames, and other major containers belong directly under the document root — never place text, icons, buttons, or decorative shapes there directly.
- **No autosave in Pencil.** Save (Cmd/Ctrl+S) and commit the `.pen` file often, like any other versioned project file — it's JSON, it diffs normally.
- **Think in Pencil's own layout model, not CSS/HTML.** Properties look similar but behave differently: no percentage sizes, no `margin`, no `alignItems: baseline/stretch`. When something doesn't map, find the Pencil-native way rather than forcing a CSS pattern.
- **Avoid generic AI aesthetics.** Don't wrap every element in its own card or box — use a container only when it has real structural purpose. Keep gradients, shadows, and corner rounding intentional rather than default.

## `execute` Quick Reference

`execute` runs a small JavaScript snippet against the document — see `read_skill({ path: "execute.md" })` for the full reference before first use. Core functions:

| Function | Use |
| --- | --- |
| `Insert` | Add a node to the end of a parent's children. |
| `Copy` | Duplicate a node; copying a `reusable: true` node creates a connected instance. Override copied descendants inline via `descendants`, not with separate `Update` calls (the copy gets new ids). |
| `Update` | Change properties of an existing node — never its children (use `Replace` for that). |
| `Replace` | Swap a node and its subtree for a new one — the way to override content inside a component instance. |
| `Move` / `Delete` | Reposition or remove a node. A descendant of a component instance can't be deleted — override its `enabled` property with `false` instead. |
| `Get` | Read a node, or walk a subtree with a visitor. `ctx.bounds` gives resolved layout; `ctx.problems` (`"partially clipped"` / `"fully clipped"`) flags overflow — use it instead of guessing or screenshotting to check layout. |
| `SetVariables` / `GetVariables` | Define or read design tokens (each value needs a `type` and `value`), referenced elsewhere with a `$name` prefix. |
| `Generate` | The only way to add artwork: AI image, stock photo, or SVG. Async for `ai`/`svg` — see the caveat below. |
| `FindEmptySpace` | Find free canvas space before placing a new top-level screen. |
| `TakeScreenshot` | Render one or more canvas nodes into the response, for visual QA of the design itself. |
| `Export` | Write nodes to disk as image/PDF, or as a `html-tailwind`/`html-css` file — for handoff, not for checking your own work. |
| `Print` | Echo a value back in the `execute` response, e.g. `Print(GetVariables())`. |

## Critical Rules

1. **Reuse before recreating.** Mark reusable pieces `reusable: true`. Insert an instance with `Copy(componentId, parent, { descendants: {...} })` rather than building a similar component from scratch.
2. **Variables over hardcoded values.** Read existing tokens with `GetVariables()` before applying any color, radius, spacing, or typography value; define new ones with `SetVariables`; reference them as `$name`.
3. **Prevent overflow.** After each section, walk it with `Get(sectionId, (n, c) => c.problems && Print(n.name, c.problems))` and fix anything flagged — resize the container, don't hand-guess dimensions.
4. **Verify visually, section by section.** End the `execute` call that finishes a section with `TakeScreenshot([sectionId])`. Screenshots are costly — take one per completed section, not per edit.
5. **Reuse existing assets.** Search for an existing logo/icon instance before calling `Generate` — and never hand-build artwork from paths; it always looks crude.

## Async Generation Caveat

`Generate` with `type: "ai"` or `"svg"` is asynchronous: it returns immediately, and the result lands after the `execute` call has already completed. The target frame keeps `placeholder: true` while the generation is in progress and an early screenshot will show it empty — that's expected, not a bug. Continue with other work and check the flag occasionally (`Print(Get(nodeId, { depth: 0 }).placeholder)`), with a generous interval between checks. Only screenshot once the flag clears; if the frame is still empty at that point, the generation failed and calling `Generate` again on that node is the one legitimate retry case.

## Design-to-Code Verification Loop

`TakeScreenshot` checks the canvas design itself. To confirm that *shipped code* still matches it:

1. `mcp__pencil__browser` with `action: "load-page"` on the project's dev server URL.
2. `action: "return-screenshot"` (or `screenshot-to-canvas` to place it next to the design) and compare against the Pencil design.
3. List concrete discrepancies — spacing, alignment, overflow, mobile line length — never a vague "looks fine."
4. Fix the most visible issue, recapture, loop. Cap at 5 iterations. Don't report between iterations — only at the end, with what changed.
5. If a recent code change doesn't show up in a capture, redo `load-page` before concluding there's a bug — a page that hasn't reloaded can make a correct layout look broken.

## Design → Code and Code → Design

- **Quick static handoff**: `Export(nodeIds, "html-tailwind" | "html-css", outputPath)` writes a ready HTML file straight from the canvas.
- **Framework-aware code** (React, Vue, Svelte, Next.js, an existing component library): read the design tree with `Get`, then generate code by hand in the project's actual stack — state the framework, styling approach, and component/icon library wanted, since Pencil doesn't guess the project's stack. Load `read_skill({ path: "guide/code.md" })` first for the current guidance.
- **Importing existing code**: the `.pen` file must sit in the same folder as the targeted code so the agent can see both. Ask explicitly to recreate the component from its file path.
- **Continuous cycle**: import → tweak visually in Pencil → push back to code → verification screenshot → iterate.

## Design Tokens

Two-way sync between Pencil variables and the project's CSS (e.g. `globals.css`, a Tailwind `@theme` block):

- **CSS → Pencil**: read the project's existing tokens, then `SetVariables({ name: { type: "color" | "number" | "string", value } })`. Read first with `GetVariables()` so existing tokens aren't silently overwritten.
- **Pencil → CSS**: read tokens with `GetVariables()` and write them into the project's CSS in matching form.
- **Theming**: pass an array of `{ value, theme }` entries for a themed value (e.g. light/dark) — new theme axes register automatically, no separate step needed.

## Style Archetypes

When there's no existing brand or style direction, `get_style()` lists ready-made visual archetypes (fonts, colors, imagery); `get_style({ name })` loads one, prompting for any required parameters first. Call `get_style()` on its own first — the available set can change, don't assume a fixed list.

## Out of Scope (deliberately)

- **No shared design-system folder across projects.** Each project has its own; sharing one breaks each project's independence.
- **No pre-written example MCP sequences.** A `references/examples.md` can grow from real, documented usage — never from an invented, untested sequence.
- **No Figma sync here.** Figma → Pencil import happens by hand in the app; this skill starts once the `.pen` file is in place.
