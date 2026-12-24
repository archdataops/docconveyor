# DocForge

AI-powered multi-format document conversion, review and publishing.

## Overview

DocForge is designed to convert heterogeneous document sources
into structured Markdown using automated processing,
LLM-assisted refinement and human review.

## Planned features

- DOCX, PDF, RST, HTML and web page ingestion
- Document structure extraction
- Markdown conversion
- DeepSeek-powered content refinement
- Human-in-the-loop review
- Markdown export and automated publishing

## Architecture

```mermaid
flowchart LR
    A[Document Sources] --> B[Extraction]
    B --> C[Markdown Conversion]
    C --> D[LLM Processing]
    D --> E[Human Review]
    E --> F[Publishing]
```

## Project status

Architecture and planning stage.

## Documentation

- [Project plan and architecture](docs/docforge-project-plan.md)

## Author

[ArchDataOps](https://github.com/archdataops)
