# claude-diagrams-pdf

A Claude Code slash command that generates Mermaid diagrams as PNG images and compiles them into a polished PDF document.

## What it does

1. Writes Mermaid diagram definitions based on your description
2. Renders each diagram to PNG via `@mermaid-js/mermaid-cli`
3. Embeds PNGs in a Markdown document with titles and descriptions
4. Converts to PDF via `md-to-pdf` (A3 landscape for clean rendering)

## Requirements

- [Claude Code](https://claude.ai/code) CLI
- Node.js + npx (for `@mermaid-js/mermaid-cli` and `md-to-pdf`)

## Install

Copy `.claude/commands/diagrams-pdf.md` into your project's `.claude/commands/` directory:

```bash
mkdir -p .claude/commands
curl -o .claude/commands/diagrams-pdf.md \
  https://raw.githubusercontent.com/Pragadesh-45/claude-diagrams-pdf/main/.claude/commands/diagrams-pdf.md
```

Or clone and copy manually:

```bash
git clone https://github.com/Pragadesh-45/claude-diagrams-pdf.git
cp claude-diagrams-pdf/.claude/commands/diagrams-pdf.md your-project/.claude/commands/
```

## Usage

Inside Claude Code, run:

```
/diagrams-pdf create a user authentication flow for our QA team
/diagrams-pdf system architecture overview for onboarding docs
/diagrams-pdf API lifecycle diagrams for the payments service
```

## Output

| File | Description |
|------|-------------|
| `01-overview.png`, `02-flow.png`, … | Rendered diagram PNGs |
| `document.md` | Markdown source with embedded images |
| `document.pdf` | Final A3 landscape PDF |

Default output directory: `docs/diagrams/` (override by specifying in your prompt).

## Diagram type guide

| Use case | Mermaid type |
|----------|--------------|
| User journeys, activation flows | `flowchart LR` (horizontal — avoids page splits) |
| Step-by-step processes, admin flows | `flowchart TD` (vertical) |
| System architecture, component overview | `graph TB` with subgraphs |
| API request/response sequences | `sequenceDiagram` |
| State machines | `stateDiagram-v2` |

## Tips

- Render width `-w 2400` for complex diagrams, `-w 1600` for simple ones
- If a diagram splits across pages → switch from `TD` to `LR` layout
- Avoid special characters (`→`, `<>`) in node labels; use plain text
- Verify PNG file size after render — under 20 KB usually means a render failure

## License

MIT
