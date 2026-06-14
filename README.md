# html2text

Convert HTML content to readable plain text.

Strips HTML tags while preserving basic structure, producing terminal-friendly
text. Works well on email content. Reads from a file or stdin and writes to
stdout.

## Usage

```bash
html2text email.html             # Convert an HTML file
cat email.html | html2text       # Convert HTML from stdin
protonmail read 42 | html2text   # Pipe another tool's HTML output through it
```

## Install

```bash
uv tool install --editable .
```

## License

Copyright (C) 2026 Paul Payne. Licensed under the GNU AGPLv3 — see [LICENSE](LICENSE).
