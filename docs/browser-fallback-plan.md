# Emdy plugin: app first, then auto-paste URL, then browser fallback

## Current behavior

The plugin is a **Claude Code** plugin. Its behavior is defined in [commands/emdy.md](../commands/emdy.md) as instructions for the AI, which runs Bash (the only `allowed-tools`). Today it:

- With a file path: runs `open -a "Emdy" "<absolute_file_path>"`
- Without a path: writes markdown to `/tmp/emdy-preview.md`, then runs `open -a "Emdy" /tmp/emdy-preview.md`

There is no executable script; the AI follows the steps and executes the shell commands.

## Target behavior (plugin + app)

1. **Try Emdy app** with file/temp path as today.
2. **If app not found:** copy payload to clipboard, then open **custom URL** `emdy://open?fromClipboard=1`.
   - If the Emdy app is installed and registers `emdy://`, the app opens and **automatically** reads the clipboard and uses the content (no manual paste).
   - If no handler exists (app not installed), fall back to opening `https://emdyapp.netlify.app?fromClipboard=1` in the browser — the web app detects the param and reads the clipboard automatically.

Clipboard is read by the app **only** when it is opened via that URL with the param, so it remains opt-in and safe.

---

## Part 1: Proposed changes to the Emdy app (Tauri)

The Emdy app is a Tauri native app. Add support for a custom URL scheme and conditional clipboard read so that when the plugin opens `emdy://open?fromClipboard=1`, the app opens and auto-pastes.

### 1.1 Register custom URL scheme (deep linking)

- **Plugin:** Use the official **deep-link** plugin: `@tauri-apps/plugin-deep-link` (Tauri 2).
- **Install:** e.g. `npm run tauri add deep-link` (or add via Cargo in `src-tauri` as per plugin docs).
- **Config:** Register the `emdy` protocol in the plugin config (see [Tauri deep-link plugin](https://tauri.app/plugin/deep-linking)).
- **macOS:** Declare the URL scheme in the app's `Info.plist` (CFBundleURLSchemes / CFBundleURLTypes) so the OS routes `emdy://` to Emdy. The deep-link plugin docs describe the required keys.

### 1.2 Handle incoming URLs

- **At startup:** Use `getCurrent()` from the deep-link plugin to get any URL(s) that launched the app (e.g. `emdy://open?fromClipboard=1`).
- **While running:** Use `onOpenUrl()` to handle URLs when the app is already open.
- In both code paths: parse the URL and check for a query parameter (e.g. `fromClipboard=1` or `paste=1`). **Only if** that param is present, proceed to read the clipboard and insert the content into the current document (or a new one). If the param is absent, do **not** read the clipboard.

### 1.3 Read clipboard only when param is present

- **Plugin:** Use the official **clipboard** plugin: `tauri-plugin-clipboard-manager` (Rust) or the JS API `@tauri-apps/plugin-clipboard-manager`.
- **Install:** e.g. `cargo add tauri-plugin-clipboard-manager` in `src-tauri`, then register the plugin in the Tauri builder; use from frontend if preferred via the JS bindings.
- **Usage:** In the URL handler branch where `fromClipboard=1` is set, call the clipboard API (e.g. `readText()` / `read_text()`) and insert the result into the editor. Do not call the clipboard API in any other path from the deep link.

### 1.4 Summary (Emdy app)

| Area        | What to add                                                                              |
| ----------- | ---------------------------------------------------------------------------------------- |
| Deep link   | Register `emdy` scheme; handle URLs via `getCurrent()` and `onOpenUrl()`                 |
| URL parsing | Check for `fromClipboard=1` (or chosen param); only then read clipboard                  |
| Clipboard   | Use `tauri-plugin-clipboard-manager`; read and insert only in the "fromClipboard" branch |

No changes to the plugin repo are required for the app; the app is modified in its own repository.

---

## Part 2: Plugin implementation (emdy-plugin repo)

All plugin changes are in the **command instructions** in [commands/emdy.md](../commands/emdy.md). No new files or scripts.

### 2.1 Detection of "Emdy not present"

On macOS, `open -a "Emdy" <path>` exits with code **1** and prints `Unable to find application named 'Emdy'` when the app is not installed. Use that exit code to trigger the fallback.

### 2.2 Fallback: custom URL then browser

When `open -a "Emdy" ...` fails:

1. Copy the payload to the clipboard: `pbcopy` (stdin from file or from a safe `printf` of the content).
2. Open the custom URL: `open "emdy://open?fromClipboard=1"`.
   - If Emdy is installed and handles `emdy://`, the app will open and auto-paste.
   - If nothing opens (no handler), open the web fallback: `open "https://emdyapp.netlify.app?fromClipboard=1"` — the web app detects the param and reads the clipboard automatically.

Confirmation messages: "Opened in Emdy" (native app) or "Opened Emdy in your browser." (web fallback). No manual paste instructions needed in either case.

### 2.3 Command steps to document in [commands/emdy.md](../commands/emdy.md)

- **Step 1 (file path case):**  
  Run `open -a "Emdy" "<absolute_file_path>"`; on failure run:  
  `pbcopy < "<path>"` (or copy from that file), then `open "emdy://open?fromClipboard=1"`. If the app still didn't open (e.g. no handler), run `open "https://emdyapp.netlify.app?fromClipboard=1"` and confirm with "Opened Emdy in your browser."

- **Step 4 (no path / temp file case):**  
  After writing markdown to `/tmp/emdy-preview.md`, run `open -a "Emdy" /tmp/emdy-preview.md`; on failure run:  
  `pbcopy < /tmp/emdy-preview.md`, then `open "emdy://open?fromClipboard=1"`. If needed, fall back to `open "https://emdyapp.netlify.app?fromClipboard=1"` and confirm with "Opened Emdy in your browser."

- **Parameter name:** Use `fromClipboard=1` in the plan so plugin and app stay in sync; the app can use the same param in its URL handler.

### 2.4 Docs

- [README.md](../README.md): In **Requirements**, note that if the Emdy app is not installed, the plugin falls back to the browser at `emdyapp.netlify.app` with auto-paste via `fromClipboard=1`.

No changes to [.claude-plugin/plugin.json](../.claude-plugin/plugin.json) unless you want to mention the fallback in the short description.

---

## Flow (summary)

```mermaid
flowchart LR
  A[User runs /emdy] --> B{File path?}
  B -->|Yes| C[Resolve path]
  B -->|No| D[Get content, write to /tmp/emdy-preview.md]
  C --> E[open -a Emdy path]
  D --> E
  E --> F{Exit 0?}
  F -->|Yes| G[Confirm opened in Emdy]
  F -->|No| H[pbcopy content]
  H --> I[open emdy://open?fromClipboard=1]
  I --> J{App opened?}
  J -->|Yes| K[App reads clipboard, confirm opened in Emdy]
  J -->|No| L["open https://emdyapp.netlify.app?fromClipboard=1"]
  L --> M[Web app reads clipboard, confirm opened in browser]
```

Note: "App opened?" is observed by the user; the plugin always runs `open "emdy://open?fromClipboard=1"` and then optionally opens the browser URL. The app, when it receives the URL, reads the clipboard only when `fromClipboard=1` is present.
