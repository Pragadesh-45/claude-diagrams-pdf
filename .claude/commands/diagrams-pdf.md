# diagrams-pdf

Generate mermaid diagrams as PNG images and compile them into a polished PDF document.

## Usage

```
/diagrams-pdf <describe what diagrams you want and for whom>
```

**Examples:**
```
/diagrams-pdf create a user authentication flow for our QA team
/diagrams-pdf system architecture overview for onboarding docs
/diagrams-pdf API lifecycle diagrams for the payments service
```

## What this command does

1. Writes mermaid diagram definitions based on your description
2. Renders each to PNG via `@mermaid-js/mermaid-cli`:
   ```bash
   npx @mermaid-js/mermaid-cli -i diagram.mmd -o diagram.png -t default -b white -w 2400
   ```
3. Creates a markdown document embedding all PNG images with titles and descriptions
4. Converts to PDF via `md-to-pdf` with A3 landscape for clean rendering:
   ```bash
   npx md-to-pdf --pdf-options '{"format":"A3","landscape":true,"margin":{"top":"15mm","bottom":"15mm","left":"15mm","right":"15mm"}}' document.md
   ```

## Diagram type guidelines

| Use case | Mermaid type |
|---|---|
| User journeys, activation flows | `flowchart LR` (horizontal — avoids page splits) |
| Step-by-step processes, admin flows | `flowchart TD` (vertical) |
| System architecture, component overview | `graph TB` with subgraphs |
| API request/response sequences | `sequenceDiagram` |
| State machines | `stateDiagram-v2` |

## Output

- Diagrams saved as numbered PNGs: `01-overview.png`, `02-flow.png`, etc.
- Markdown source: `document.md`
- Final PDF: `document.pdf`
- Default output dir: `docs/diagrams/` (override by specifying in your prompt)

## Tips for Claude

- Render width `-w 2400` for complex diagrams, `-w 1600` for simple ones
- If a diagram splits across pages in PDF → switch from TD to LR layout
- Verify PNG file size after render — under 20KB means render likely failed
- Avoid special characters (`→`, `<>`) in node labels; use plain text
- Always show the output PDF path at the end so the user can verify
