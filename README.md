# Emdy Plugin for Claude Code

View Claude responses as markdown in [Emdy](https://emdy.app) directly from Claude Code.

## Usage

```
/emdy [file-path]
```

- **With a path** — opens that file in Emdy directly.
- **Without a path** — takes the most recent substantial Claude response, converts it to clean markdown, writes it to a temp file, and opens it in Emdy. No clipboard or manual paste needed.

## Examples

```
/emdy                          # renders the last Claude response in Emdy
/emdy README.md                # opens a specific file
/emdy Code/myproject/notes.md  # opens a file relative to home
```

## Requirements

- macOS
- [Emdy](https://emdy.app) installed

## Installation

```
claude ext install emdy
```
