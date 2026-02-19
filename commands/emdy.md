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
   If that succeeds, confirm with e.g. "Opened `filename.md` in Emdy." and stop.

   If it fails (exit code 1 — app not installed), fall back:
   ```
   pbcopy < "<absolute_file_path>" && open "emdy://open?fromClipboard=1"
   ```
   Confirm with "Opened in Emdy via deep link."

   If the deep link also fails (no handler), fall back to the browser:
   ```
   open "https://emdyapp.netlify.app?fromClipboard=1"
   ```
   Confirm with "Opened Emdy in your browser."

2. Otherwise, find the best content to show:
   - If the user's message references a specific response or topic, use that.
   - Otherwise, use the **most recent substantial assistant response** in the conversation.

3. Convert the content to clean markdown if it isn't already:
   - Prose → wrap in paragraphs, use `##` headings where appropriate
   - Code → fenced code blocks with language tags
   - Lists, tables, steps → standard markdown syntax
   - Already markdown → use as-is

4. Write the markdown to a temp file and try opening it:
   ```
   printf '%s' "<markdown content>" > /tmp/emdy-preview.md && open -a "Emdy" /tmp/emdy-preview.md
   ```
   If that succeeds, confirm with "Opened in Emdy." and stop.

   If it fails (app not installed), fall back:
   ```
   pbcopy < /tmp/emdy-preview.md && open "emdy://open?fromClipboard=1"
   ```
   Confirm with "Opened in Emdy via deep link."

   If the deep link also fails, fall back to the browser:
   ```
   open "https://emdyapp.netlify.app?fromClipboard=1"
   ```
   Confirm with "Opened Emdy in your browser."
