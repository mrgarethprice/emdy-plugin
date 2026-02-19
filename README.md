# Emdy Plugin for Claude Code

View Claude responses as markdown in [Emdy](https://emdyapp.netlify.app) directly from Claude Code.

## Usage

```
/emdy [file-path]
```

- **With a path** — opens that file in Emdy directly.
- **Without a path** — takes the most recent substantial Claude response, converts it to clean markdown, writes it to a temp file, and opens it in Emdy.

## Fallback behavior

If the Emdy app is not installed, the plugin copies the content to your clipboard and opens `emdy://open?fromClipboard=1`. When the Emdy app is registered for that URL scheme, it launches and automatically reads the clipboard — no manual paste needed.

If no handler exists for `emdy://` either, the plugin opens [Emdy](https://emdyapp.netlify.app?fromClipboard=1) in your default browser with `fromClipboard=1` — the web app reads the clipboard automatically.

## Examples

```
/emdy                          # renders the last Claude response in Emdy
/emdy README.md                # opens a specific file
/emdy Code/myproject/notes.md  # opens a file relative to home
```

## Requirements

- macOS
- [Emdy](https://emdyapp.netlify.app) installed (or use the browser fallback)

## Installation

```
claude ext install emdy
```
