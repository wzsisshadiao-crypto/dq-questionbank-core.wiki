# CLI Commands

DQ QuestionBank Core ships as the `dq` command.

## Global flags

```
dq --version    Show version and exit
dq --help       Show help for any command
```

## `dq validate`

Validate a JSON question document against the canonical schema and semantic rules.

```bash
dq validate questions.json
# Valid: 42 question(s), schema 1.0.

dq validate questions.json --json
# [{"path": "questions[3].stem", "code": "empty_stem", ...}]
```

Exit codes: `0` valid, `1` has errors, `2` file not found or unreadable.

## `dq import`

Import any supported format into canonical JSON.

```bash
dq import exam.docx -o questions.json
dq import questions.md -o questions.json --input-format markdown
dq import questions.tex -o questions.json --assets-dir images
```

`--input-format` overrides auto-detection. Default output format is JSON.

## `dq convert`

Convert between any two supported formats.

```bash
dq convert questions.json --output-format markdown -o questions.md
dq convert questions.md --output-format latex -o questions.tex --input-format markdown
dq convert questions.json --output-format docx -o exam.docx --assets-base ./images
```

Options:

| Flag | Purpose |
|---|---|
| `-o`, `--output` | Output file path (required) |
| `--input-format` | Override auto-detection |
| `--output-format` | Target format (required unless using `import`) |
| `--assets-dir` | Directory for extracted assets (import) |
| `--assets-base` | Root path for relative asset URIs (export) |

## `dq formats`

List all available import and export formats:

```bash
dq formats
# Import formats: docx, json, latex, markdown
# Export formats: docx, json, latex, markdown
```

## `dq serve`

Launch the local browser playground:

```bash
dq serve --host 127.0.0.1 --port 8765
```

The playground is local-only. It rejects non-loopback addresses.
