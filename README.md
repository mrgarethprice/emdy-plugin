# Emdy Plugin for Claude Code

Open markdown files in [Emdy](https://emdy.app) directly from Claude Code.

## Usage

```
/emdy [file-path]
```

- **With a path** — opens that file in Emdy. Relative paths are resolved from `$HOME`.
- **Without a path** — opens the most recently written `.md` file from the current session.

## Examples

```
/emdy                          # opens the last .md file written this session
/emdy README.md                # opens README.md relative to home
/emdy Code/myproject/notes.md  # opens a specific file
```

## Requirements

- macOS
- [Emdy](https://emdy.app) installed

## Installation

```
/plugin install emdy@claude-plugin-directory
```
