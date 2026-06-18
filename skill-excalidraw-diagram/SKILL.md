---
name: excalidraw-diagram
description: Generate Excalidraw diagrams from text content. Supports output targets for Obsidian (.md), standard Excalidraw (.excalidraw), and animated Excalidraw, plus depth presets from short overview to dense guide or advanced workflow. Use when the user asks for an Excalidraw diagram, diagram, flowchart, mind map, visualization, standard excalidraw file, animated excalidraw file, or a detailed visual guide.
metadata:
  version: 1.3.0
---

# Excalidraw Diagram Generator

Create Excalidraw diagrams from text content, save them automatically, and choose the right output target and diagram depth for the user's destination.

## Decision Gate

Before generating a file, determine two things:

1. **Output target**: where the user wants to open the diagram.
2. **Diagram depth**: how complete or compact the diagram should be.

If the user has not specified either one and the request is not obviously tiny, ask one concise clarification question before generating:

```text
What target and depth do you want?
- Target: Obsidian, Excalidraw app, or Animated
- Depth: short overview, normal, dense, long guide, or advanced workflow
```

If the user does not answer or clearly wants you to proceed, use:

- **Target**: Obsidian when the user mentions Obsidian or Markdown, otherwise Standard Excalidraw for the Excalidraw app or excalidraw.com.
- **Depth**: Normal for short/simple content, Dense for source documents longer than about 1,000 words, and Advanced Workflow for procedural documents with many steps, roles, loops, gates, or quality criteria.

## Output Targets

Choose the output target from the user's wording:

| Trigger words | Output mode | File format | Purpose |
| --- | --- | --- | --- |
| `Obsidian`, `markdown`, `vault`, `Excalidraw plugin` | **Obsidian** | `.md` | Open directly with the Obsidian Excalidraw plugin |
| `Excalidraw app`, `excalidraw.com`, `standard excalidraw`, `.excalidraw` | **Standard** | `.excalidraw` | Open, edit, or share in the Excalidraw app or excalidraw.com |
| `animated excalidraw`, `animation`, `animate` | **Animated** | `.excalidraw` | Load into excalidraw-animate to create an animation |

Do not assume Obsidian as the default when the user says they want to use the Excalidraw app. In that case, create a Standard `.excalidraw` file.

## Diagram Depth Presets

Choose the level of completeness from the user's wording and the source material:

| Trigger words | Depth preset | Typical size | Canvas guidance | Use for |
| --- | --- | --- | --- | --- |
| `short`, `quick`, `overview`, `simple`, `summary` | **Short Overview** | 20-35 elements, 300-600 text characters | About `1000 x 700` | Fast orientation, a compact map, meeting recap |
| `normal`, no explicit depth on a medium request | **Normal** | 35-60 elements, 600-1,200 text characters | About `1200 x 900` | Balanced clarity and useful detail |
| `dense`, `complete`, `detailed`, `rich` | **Dense** | 60-90 elements, 1,200-2,200 text characters | About `1600 x 1400` | Long notes, guides, frameworks, multi-part content |
| `long guide`, `guide`, `manual`, `playbook`, `checklist` | **Long Guide** | 80-120 elements, 1,800-3,200 text characters | About `1800 x 1800` | Documents meant to teach a method or preserve a checklist |
| `advanced workflow`, `workflow avancé`, `system map`, `operational model`, `harness` | **Advanced Workflow** | 80-140 elements, 2,000-4,000 text characters | About `1800 x 2200` | Procedures with stages, roles, loops, gates, verdicts, exceptions, and quality thresholds |

Depth rules:

- Preserve the base quality rules for every preset.
- Do not compress a long source into a small overview unless the user asks for a short diagram.
- For Dense, Long Guide, and Advanced Workflow diagrams, prefer multiple labeled sections over one crowded flow.
- For guide-like documents, include anti-patterns, testing criteria, checklist items, and decision gates when present in the source.
- For workflow documents, include inputs, outputs, stages, feedback loops, quality gates, roles or specialized reviewers, and stop/go decisions.
- If the source is long and the user does not specify depth, ask. If asking would interrupt a clear request to proceed, choose Dense.

## Workflow

1. Detect or ask for the output target.
2. Detect or ask for the diagram depth.
3. Analyze the content: identify concepts, relationships, hierarchy, flow, gates, loops, exceptions, and checklists.
4. Choose the most suitable diagram type.
5. Choose the canvas size and density from the selected depth preset.
6. Generate valid Excalidraw JSON.
7. Add animation metadata when using Animated mode.
8. Write the file in the correct format.
9. Automatically save it to the current working directory.
10. Tell the user the exact path, chosen target, chosen depth, and how to open the file.

## Output Formats

### Mode 1: Obsidian Format

Use this exact Markdown structure. Do not change the frontmatter, warning text, headings, code fence, or `%%` separators.

```markdown
---
excalidraw-plugin: parsed
tags: [excalidraw]
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'

# Excalidraw Data

## Text Elements
%%
## Drawing
\`\`\`json
{FULL_JSON_DATA}
\`\`\`
%%
```

Key requirements:

- The frontmatter must include `tags: [excalidraw]`.
- The warning line must be included exactly.
- The JSON block must be wrapped in `%%` markers.
- Do not add any frontmatter setting other than `excalidraw-plugin: parsed` and `tags: [excalidraw]`.
- File extension: `.md`.

### Mode 2: Standard Excalidraw Format

Output a plain JSON file that can be opened on excalidraw.com:

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

Key requirements:

- Use `source: "https://excalidraw.com"`, not the Obsidian plugin source.
- Output plain JSON only, with no Markdown wrapper.
- File extension: `.excalidraw`.

### Mode 3: Animated Excalidraw Format

Use the same structure as Standard mode, but add `customData.animate` to each element to control animation order:

```json
{
  "id": "element-1",
  "type": "rectangle",
  "customData": {
    "animate": {
      "order": 1,
      "duration": 500
    }
  }
}
```

Animation rules:

- `order` controls the playback order. Lower numbers appear first.
- `duration` controls the drawing duration in milliseconds. Use `500` by default.
- Elements with the same `order` appear at the same time.
- Recommended sequence: title, main structure, connectors, detail labels.

Usage instructions for the user:

1. Generate the `.excalidraw` file.
2. Open <https://dai-shi.github.io/excalidraw-animate/>.
3. Load or drag the file into the page.
4. Preview the animation, then export SVG or WebM.

File extension: `.excalidraw`.

## Diagram Types & Selection Guide

Choose the visual structure that best improves comprehension and scanning.

| Type | Use when | How to build it |
| --- | --- | --- |
| **Flowchart** | Steps, workflows, procedures, task order | Connect each step with arrows that show direction |
| **Mind Map** | Divergent ideas, themes, categories, brainstorming | Place the core idea at the center and branch outward |
| **Hierarchy** | Organization charts, content levels, system decomposition | Build parent-child levels from top to bottom or left to right |
| **Relationship Map** | Dependencies, influence, interactions between entities | Use connectors and labels to show how entities relate |
| **Comparison** | Comparing two or more options, views, or strategies | Use columns, rows, or grouped blocks with clear comparison criteria |
| **Timeline** | Events, project plans, evolution over time | Use a time axis with key milestones and labels |
| **Matrix** | Two-axis classification, prioritization, positioning | Define X and Y dimensions and place items in quadrants |
| **Freeform** | Fragmented notes, early exploration, loose clustering | Place shapes freely while preserving spacing and readability |

## Design Rules

### Text & Formatting

- All text elements must use `fontFamily: 5` for the Excalifont handwritten font.
- Replace straight double quotes in displayed text with `『』`.
- Replace parentheses in displayed text with `「」`.
- Use these font-size limits:
  - Title: `20-28px`, never below `20px`.
  - Subtitle: `18-20px`.
  - Body text and labels: `16-18px`, never below `16px`.
  - Minor notes: `14px` only for low-priority supporting text.
  - Never use text below `14px`.
- Use `lineHeight: 1.25` for all text elements.
- Independent text elements are not automatically centered. Calculate their `x` coordinate manually:
  - Estimate Latin text width as `text.length * fontSize * 0.5`.
  - Estimate CJK text width as `text.length * fontSize * 1.0` if CJK text is present in the user's requested content.
  - Centering formula: `x = centerX - estimatedWidth / 2`.
  - Example: `Hello` with 5 characters and `fontSize: 20`, centered at `x = 300`, gives `estimatedWidth = 5 * 20 * 0.5 = 50`, so `x = 275`.

### Layout & Composition

- Use the selected depth preset to choose the canvas size. The old `0-1200 x 0-800` guidance applies only to Short Overview and smaller Normal diagrams.
- For Dense, Long Guide, and Advanced Workflow diagrams, use a larger canvas instead of shrinking the content. It is better to create a readable `1600-2200px` tall diagram than to force a long document into a compact summary.
- Use at least `120x60px` for rectangles or ellipses that contain text.
- Keep at least `20-30px` between elements to avoid overlaps.
- Leave `50-80px` of outer padding around the content.
- Use different colors and shapes to make information hierarchy clear.
- Use rectangles, circles, diamonds, arrows, and lines to organize the content.
- Do not use emoji in diagram text. Use simple shapes, arrows, or color coding for visual markers instead.
- Center the title relative to the full diagram width, not relative to the page origin.

### Density-Specific Composition

Short Overview:

- Show the main idea, 3-6 major concepts, and only the most important relationships.
- Prefer one clean flow, mind map, or hierarchy.
- Avoid secondary details, edge cases, and long labels.

Normal:

- Show the main structure plus important supporting details.
- Use 4-8 main blocks with short labels and a few detail callouts.
- Include one feedback loop or decision gate if central to the source.

Dense:

- Preserve the source's main sections and most second-level details.
- Use grouped lanes or stacked sections.
- Include checklists, warnings, and success criteria when present.
- Use enough canvas area for 60-90 elements without overlaps.

Long Guide:

- Treat the diagram as a visual guide that can be read independently.
- Include: purpose, when to use it, core process, structure, rules, mistakes, testing, and final checklist when present.
- Use section headers, grouped panels, and a final checklist band.
- Use concise but meaningful detail text; do not reduce everything to one-word labels.

Advanced Workflow:

- Treat the diagram as an operational system map.
- Include: input, production stages, reviewers or roles, validation gates, verdicts, feedback loops, failure paths, and output.
- Make loops explicit with dashed arrows and labels such as `revise`, `retry`, `escalate`, or `stop`.
- Use diamonds for decisions and rectangles for actions or artifacts.
- Include thresholds and acceptance criteria when the source mentions them.
- This preset may use 80-140 elements and a canvas around `1800 x 2200`.

### Color Palette

Text colors (`strokeColor` for text):

| Purpose | Hex | Description |
| --- | --- | --- |
| Title | `#1e40af` | Deep blue |
| Subtitle or connector label | `#3b82f6` | Bright blue |
| Body text | `#374151` | Dark gray; never lighter than `#757575` on white |
| Emphasis | `#f59e0b` | Gold |

Shape fill colors (`backgroundColor`, with `fillStyle: "solid"`):

| Hex | Meaning | Use for |
| --- | --- | --- |
| `#a5d8ff` | Light blue | Inputs, data sources, primary nodes |
| `#b2f2bb` | Light green | Success, output, completed states |
| `#ffd8a8` | Light orange | Warnings, pending work, external dependencies |
| `#d0bfff` | Light purple | Processing, middleware, special items |
| `#ffc9c9` | Light red | Errors, critical items, alerts |
| `#fff3bf` | Light yellow | Notes, decisions, plans |
| `#c3fae8` | Light cyan | Storage, data, cache |
| `#eebefa` | Light pink | Analysis, metrics, statistics |

Layer background colors for large grouping rectangles. Use `opacity: 30`.

| Hex | Meaning |
| --- | --- |
| `#dbe4ff` | Frontend or UI layer |
| `#e5dbff` | Logic or processing layer |
| `#d3f9d8` | Data or tooling layer |

Contrast rules:

- Text on a white background must not be lighter than `#757575`.
- On light fills, use a dark text variant. For example, use `#15803d` on a light green fill, not `#22c55e`.
- Avoid light gray text such as `#b0b0b0` or `#999` on white.

See [references/excalidraw-schema.md](references/excalidraw-schema.md) for element examples.

## JSON Structure

### Obsidian Mode

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://github.com/zsviczian/obsidian-excalidraw-plugin",
  "elements": [],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

### Standard and Animated Modes

```json
{
  "type": "excalidraw",
  "version": 2,
  "source": "https://excalidraw.com",
  "elements": [],
  "appState": {
    "gridSize": null,
    "viewBackgroundColor": "#ffffff"
  },
  "files": {}
}
```

## Element Template

Each element requires the fields below. Do not add extra fields such as `frameId`, `index`, `versionNonce`, or `rawText`, because they may cause issues on excalidraw.com. Use `boundElements: null`, not `[]`. Use `updated: 1`, not timestamps.

```json
{
  "id": "unique-id",
  "type": "rectangle",
  "x": 100,
  "y": 100,
  "width": 200,
  "height": 50,
  "angle": 0,
  "strokeColor": "#1e1e1e",
  "backgroundColor": "transparent",
  "fillStyle": "solid",
  "strokeWidth": 2,
  "strokeStyle": "solid",
  "roughness": 1,
  "opacity": 100,
  "groupIds": [],
  "roundness": { "type": 3 },
  "seed": 123456789,
  "version": 1,
  "isDeleted": false,
  "boundElements": null,
  "updated": 1,
  "link": null,
  "locked": false
}
```

`strokeStyle` values:

- `"solid"` for the default continuous line.
- `"dashed"` for optional paths, asynchronous flows, weak relationships, or alternatives.
- `"dotted"` for soft associations or annotations.

Text elements also require:

```json
{
  "text": "Display text",
  "fontSize": 20,
  "fontFamily": 5,
  "textAlign": "center",
  "verticalAlign": "middle",
  "containerId": null,
  "originalText": "Display text",
  "autoResize": true,
  "lineHeight": 1.25
}
```

Animated mode also requires `customData`:

```json
{
  "customData": {
    "animate": {
      "order": 1,
      "duration": 500
    }
  }
}
```

## Additional Technical Requirements

### Text Elements Section

- In Obsidian Markdown output, the `## Text Elements` section must stay empty.
- Use only the `%%` separator after that heading.
- The Obsidian Excalidraw plugin will populate text elements from the JSON data.
- Do not manually list all text content in this section.

### Coordinates & Layout

- The coordinate system starts at the top-left corner: `(0, 0)`.
- Keep elements within the selected depth preset's intended canvas area.
- Use a compact canvas only for Short Overview and simple Normal diagrams.
- For Dense, Long Guide, and Advanced Workflow outputs, expand the canvas vertically and horizontally as needed to preserve readable spacing.
- Each element must have a unique `id`, such as `title`, `box-1`, or `arrow-2`.

### Required Fields for All Elements

Important: do not include `frameId`, `index`, `versionNonce`, or `rawText`. Use `boundElements: null`, not `[]`. Use `updated: 1`, not timestamps.

```json
{
  "id": "unique-identifier",
  "type": "rectangle|text|arrow|ellipse|diamond|line",
  "x": 100,
  "y": 100,
  "width": 200,
  "height": 50,
  "angle": 0,
  "strokeColor": "#color-hex",
  "backgroundColor": "transparent|#color-hex",
  "fillStyle": "solid",
  "strokeWidth": 2,
  "strokeStyle": "solid|dashed|dotted",
  "roughness": 1,
  "opacity": 100,
  "groupIds": [],
  "roundness": { "type": 3 },
  "seed": 123456789,
  "version": 1,
  "isDeleted": false,
  "boundElements": null,
  "updated": 1,
  "link": null,
  "locked": false
}
```

### Text-Specific Properties

Text elements (`type: "text"`) require these additional properties. Do not include `rawText`.

```json
{
  "text": "Display text",
  "fontSize": 20,
  "fontFamily": 5,
  "textAlign": "center",
  "verticalAlign": "middle",
  "containerId": null,
  "originalText": "Display text",
  "autoResize": true,
  "lineHeight": 1.25
}
```

### appState

```json
"appState": {
  "gridSize": null,
  "viewBackgroundColor": "#ffffff"
}
```

### files

```json
"files": {}
```

## Common Mistakes to Avoid

- **Text offset**: the `x` value of an independent text element is its left edge, not its center. Use the centering formula.
- **Overlapping elements**: similar `y` coordinates often stack elements accidentally. Check spacing before placing new elements.
- **Insufficient canvas padding**: content should not touch the canvas edge. Leave `50-80px` around the diagram.
- **Uncentered title**: center the title across the actual diagram width, not at a fixed `x = 0` position.
- **Overflowing arrow labels**: long labels can exceed short arrows. Keep labels short or make arrows longer.
- **Poor contrast**: light text on white is hard to read. Keep text at least as dark as `#757575`.
- **Tiny text**: text under `14px` is unreadable at normal zoom. Body text should be at least `16px`.

## Implementation Notes

When generating an Excalidraw diagram, always perform these steps automatically.

### 1. Choose or Confirm Target and Depth

- Determine the output target: Obsidian, Standard Excalidraw, or Animated.
- Determine the depth preset: Short Overview, Normal, Dense, Long Guide, or Advanced Workflow.
- If either choice is unclear and the source is not tiny, ask a concise question before generating.
- If the user asks for the Excalidraw app, use Standard `.excalidraw`.
- If the user asks for Obsidian or vault usage, use Obsidian `.md`.

### 2. Choose the Diagram Type

- Use the Diagram Types & Selection Guide above.
- Match the diagram structure to the user's content and intent.
- Prefer clarity over decoration.
- For Dense, Long Guide, or Advanced Workflow depth, combine diagram types when useful. For example, a main flow can coexist with side checklists, decision diamonds, or grouped reference panels.

### 3. Generate a Meaningful Filename

Choose the extension from the output target and include the diagram type or depth when useful:

| Target | Filename format | Example |
| --- | --- | --- |
| Obsidian | `[topic].[type].md` | `business-model.relationship.md` |
| Standard | `[topic].[type].excalidraw` | `business-model.relationship.excalidraw` |
| Animated | `[topic].[type].animate.excalidraw` | `business-model.relationship.animate.excalidraw` |

For dense or advanced diagrams, include the depth in the filename:

| Depth | Example |
| --- | --- |
| Dense | `skill-creation.dense-guide.excalidraw` |
| Long Guide | `skill-creation.long-guide.md` |
| Advanced Workflow | `writing-harness.advanced-workflow.excalidraw` |

Use concise, descriptive English filenames unless the user explicitly requests another language.

### 4. Save the File Automatically

- Save location: current working directory.
- Full path: `{current_directory}/[filename]`.
- Do not hard-code machine-specific directories.

### 5. Preserve the Markdown Structure

For Obsidian mode, the Markdown output must use this exact wrapper:

```markdown
---
excalidraw-plugin: parsed
tags: [excalidraw]
---
==⚠  Switch to EXCALIDRAW VIEW in the MORE OPTIONS menu of this document. ⚠== You can decompress Drawing data with the command palette: 'Decompress current Excalidraw file'. For more info check in plugin settings under 'Saving'

# Excalidraw Data

## Text Elements
%%
## Drawing
\`\`\`json
{FULL_JSON_DATA}
\`\`\`
%%
```

### 6. Validate JSON Requirements

- Include the full Excalidraw JSON structure.
- Use `fontFamily: 5` for every text element.
- Replace displayed `"` characters with `『』`.
- Replace displayed parentheses with `「」`.
- Ensure the JSON is syntactically valid.
- Give every element a unique `id`.
- Include `appState` and `files: {}`.
- Confirm that the chosen depth is reflected in the output. A Dense, Long Guide, or Advanced Workflow diagram should not look like a short summary.

### 7. Report Back to the User

Tell the user:

- The diagram has been generated.
- The exact save path.
- The selected output target.
- The selected depth preset.
- How to open it in the target tool.
- Which diagram type was chosen and why.
- Whether the diagram can be adjusted further.

## Example Output Messages

### Obsidian Mode

```text
Excalidraw diagram generated.

Saved at: business-model.relationship.md

How to open it:
1. Open the file in Obsidian.
2. Open the MORE OPTIONS menu.
3. Choose Switch to EXCALIDRAW VIEW.
```

### Standard Mode

```text
Excalidraw diagram generated.

Saved at: business-model.relationship.excalidraw

How to open it:
1. Open https://excalidraw.com.
2. Use the top-left menu, then Open, and select this file.
3. You can also drag the file directly onto excalidraw.com.
```

### Animated Mode

```text
Animated Excalidraw diagram generated.

Saved at: business-model.relationship.animate.excalidraw

Animation order: title (1), main structure (2-4), connectors (5-7), detail labels (8-10)

How to create the animation:
1. Open https://dai-shi.github.io/excalidraw-animate/.
2. Load this file.
3. Preview the animation.
4. Export SVG or WebM.
```
