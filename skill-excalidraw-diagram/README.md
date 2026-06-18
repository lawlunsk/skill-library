# Excalidraw Diagram Skill

Generate Excalidraw diagrams from text content using a local `SKILL.md`.

This skill turns notes, guides, workflows, or structured documents into readable Excalidraw diagrams. It supports multiple output targets and diagram depths, from quick overviews to dense visual guides and advanced workflow maps.

## What It Does

- Creates Excalidraw diagrams from text input.
- Supports Obsidian Excalidraw Markdown files.
- Supports standard `.excalidraw` files for the Excalidraw app or excalidraw.com.
- Supports animated Excalidraw files with animation order metadata.
- Offers depth presets: short overview, normal, dense, long guide, and advanced workflow.
- Encourages readable layouts, consistent typography, clear spacing, and valid Excalidraw JSON.

## Output Targets

| Target | Extension | Use case |
| --- | --- | --- |
| Obsidian | `.md` | Open with the Obsidian Excalidraw plugin |
| Standard Excalidraw | `.excalidraw` | Open in the Excalidraw app or excalidraw.com |
| Animated Excalidraw | `.excalidraw` | Load into excalidraw-animate |

## Depth Presets

| Preset | Best for |
| --- | --- |
| Short Overview | Compact summaries and quick orientation |
| Normal | Balanced diagrams for medium-sized content |
| Dense | Detailed maps of long notes or frameworks |
| Long Guide | Visual manuals, playbooks, and checklists |
| Advanced Workflow | Operational systems with stages, roles, gates, loops, and outputs |

## Example Prompts

```text
Create a standard Excalidraw dense diagram from this document.
```

```text
Use the Excalidraw diagram skill to make an advanced workflow map for the Excalidraw app.
```

```text
Generate an Obsidian Excalidraw long guide from these notes.
```

## Repository Structure

```text
skill-excalidraw-diagram/
├── SKILL.md
├── README.md
└── references/
    └── excalidraw-schema.md
```

## Notes

- The skill asks for target and depth when they are ambiguous.
- It defaults to standard `.excalidraw` when the user wants the Excalidraw app.
- It uses Obsidian `.md` only when the user asks for Obsidian, Markdown, or vault usage.
- For long documents, prefer `dense`, `long guide`, or `advanced workflow` rather than forcing a short summary.

## License

MIT
