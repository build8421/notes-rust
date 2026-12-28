# Rust Tutorial Vault Instructions (`notes-rust`)

This directory is an Obsidian vault for taking structured Rust tutorial notes from pasted slides, videos, or concepts.

## Note-Taking Rules

- **No assets or saved images**: Do not copy pasted images or screenshots into `assets/`, `attachments/`, or anywhere in the vault, and do not embed image links in notes. Convert pasted slide images directly into clean Markdown notes.
- **Section-based sequential filenames**: Group related slides/topics from the same tutorial section into a single numbered, lowercase kebab-case Markdown file (e.g., `00-introduction.md`, `01-...`, `02-...`) with `##` subsections for each slide/subtopic, so notes stay organized and sort in order in Obsidian's File Explorer.
- **Simple, one-glance English**: Use plain, everyday words you can understand instantly—avoid heavy or formal phrasing.
- **Content structure**:
  - Follow the existing notes' format: check existing notes first to continue numbering cleanly and match the layout (start directly with `# ...`, no YAML frontmatter).
  - Preserve the exact core points from any pasted slide clearly as concise bullet points (avoid checklists or duplicate summaries).
  - Add brief, accurate Rust explanations or concise code examples to make the note useful for study and review, without bloating it or inventing unverified claims about the course/speaker.
- **Practice exercises**:
  - Format code exercises as `### Practice: <topic>` with `Broken code (<short reason>):` or `Fill the blanks:` followed by `Fix (<short reason>):` using the exact solution shown in the lesson—skip extra bullet explanations inside practice blocks (save those for `##` concept subsections).
  - Merge multiple step-by-step screenshots of the same exercise into one `### Practice:` block, and check for duplicate screenshots before adding anything.
  - Append new exercises to the active section without rewriting earlier exercises unless asked.
