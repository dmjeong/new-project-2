# AGENTS.md

## Project Purpose

This repository is a working folder for AI automation consulting proposal materials. Codex should use the files in this repository as durable context, not rely only on a single prompt.

## Folder Roles

| Path | Role |
| --- | --- |
| `brand/` | Visual direction, tone, color, typography, layout references, and brand constraints. |
| `context/` | Business context, client situation, proposal goals, and deck structure. |
| `assets/` | Source materials such as logos, screenshots, references, data, and exported images. |
| `output/` | Final or near-final deliverables, QA reports, PDFs, PPTX files, and summaries. |

## Required Reading

Before creating or revising proposal content, read these files:

- `brand/DESIGN.md` for visual and writing direction.
- `context/business-context.md` for business background and offer details.
- `context/deck-brief.md` for the slide flow and success criteria.

If any required context is missing, make conservative assumptions, label them clearly, and include a short list of what the user should confirm next.

## Working Principles

- Optimize for useful business output, not decorative filler.
- Keep proposal language simple, concrete, and executive-friendly.
- Prefer specific claims, examples, and measurable outcomes over generic AI buzzwords.
- When using external facts, verify current information and cite sources in the deliverable notes or a companion QA file.
- Keep generated files organized under `output/`.
- Keep raw or user-provided source material under `assets/`.
- Do not overwrite existing deliverables unless the user asks for a replacement.

## Presentation Rules

When creating a presentation:

- Use the Presentations skill/workflow when available.
- Build a complete, reviewable deck, not only an outline.
- Make every slide support one clear point.
- Use restrained, professional layouts suitable for B2B consulting.
- Include enough speaker context in notes or a companion summary for the user to understand the logic.
- Render or open the deck for QA when possible, then report any visual issues.

## Stop Criteria

After creating the initial context files, stop and ask for confirmation before generating a final PPTX unless the user explicitly asks for the deck immediately.

After creating a PPTX, provide:

- Output file path.
- Short slide-by-slide summary.
- QA result.
- Remaining assumptions or user inputs needed.
