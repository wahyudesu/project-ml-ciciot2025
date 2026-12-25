# Taste
- When reorganizing/restructuring a project's docs folder, keep existing meta/documentation files (AGENTS.md, index.md, QNA.md, TODO.md) in place — restructure around them rather than deleting or moving them. Confidence: 0.5
- For broad restructuring/refactoring work, wants a written plan first (to review and approve) before files are touched. Confidence: 0.55
- Plans and TODO breakdowns should be organized as separate, parallel workstreams (research/experiments, writing, references, presentation) that can run concurrently — not as one linear, sequential step-by-step pipeline; show dependencies only where one track truly needs another's output. Confidence: 0.75
- Wants plan documents stored inside the project repo itself (e.g. `PLAN.md` at the project root), not in the agent's global plans directory (`~/.commandcode/plans/`). Confidence: 0.7
- Wants agent-facing context files (AGENTS.md, index.md) kept short, accurate pointers to what actually exists in the repo — no duplicated content — so each session costs minimal context. Confidence: 0.55
- Treats markdown notes as a reference/context layer that the AI reads when writing content into the Word document — not as a source to be exported or generated into .docx. Confidence: 0.6
- Keeps front matter (cover) and bibliography out of AI-reference notes folders — those parts are handled directly in the book/.docx. Confidence: 0.5
- When populating an existing Word/.docx template, prefers editing it through the WordCraft MCP tooling and keeping the template's formatting (styles, fonts, tables, section breaks) untouched — swap only the text content. Confidence: 0.55
