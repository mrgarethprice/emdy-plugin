---
description: Open a markdown file in the Emdy app
argument-hint: [file-path]
allowed-tools: [Bash]
---

Open a markdown (.md) file in the Emdy app using `open -a "Emdy"`.

## Steps

1. If `$ARGUMENTS` is provided, treat it as the file path and open it directly.
2. Otherwise, look through this conversation's history to identify the most recently **written or created** `.md` file (look for Write tool calls with a `.md` file_path).
3. Run:
   ```
   open -a "Emdy" "<absolute_file_path>"
   ```
4. Confirm to the user with a single brief line, e.g. "Opened `filename.md` in Emdy."

If no `.md` file can be found in the session, ask the user which file to open.
