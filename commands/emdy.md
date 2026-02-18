---
description: View a Claude response as markdown in Emdy
argument-hint: [file-path]
allowed-tools: [Bash]
---

View content in the Emdy app. The primary use case is taking a long Claude response and rendering it as markdown in Emdy.

## Steps

1. If `$ARGUMENTS` is a file path, open it directly:
   ```
   open -a "Emdy" "<absolute_file_path>"
   ```
   Confirm with e.g. "Opened `filename.md` in Emdy."

2. Otherwise, find the best content to show:
   - If the user's message references a specific response or topic, use that.
   - Otherwise, use the **most recent substantial assistant response** in the conversation.

3. Convert the content to clean markdown if it isn't already:
   - Prose → wrap in paragraphs, use `##` headings where appropriate
   - Code → fenced code blocks with language tags
   - Lists, tables, steps → standard markdown syntax
   - Already markdown → use as-is

4. Write the markdown to a temp file and open it:
   ```
   printf '%s' "<markdown content>" > /tmp/emdy-preview.md && open -a "Emdy" /tmp/emdy-preview.md
   ```

5. Confirm with a single brief line, e.g. "Opened in Emdy."
