Edits a deck from a JSON file of ops. Use it from scripts and agents: each op changes only the lines it targets, and the command prints the undo.

```sh
s-md-slides apply deck.md ops.json
s-md-slides apply deck.md ops.json --dry-run
```

`ops.json` holds one op or a list of them:

```json
[
  {"op": "set_geometry", "id": "t1", "x": 200, "y": 80},
  {"op": "set_body", "id": "t2", "text": "- Shipped the editor\n- Fixed 50 bugs"},
  {"op": "add_slide", "index": 2, "raw": "# Thank you"}
]
```

Every op in the file runs as one batch: if any of them fails, the deck is left untouched. On success the deck is saved and the inverse batch prints on stdout. Save it to undo later:

```sh
s-md-slides apply deck.md ops.json > undo.json
s-md-slides apply deck.md undo.json      # back to the original, byte for byte
```

`--dry-run` prints the undo without saving, which is a quick way to check that ops are valid.

The deck is written to a temporary file and then renamed into place, so a crash never leaves half a file.

Every op and its fields are in the [[Ops reference]].

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Applied (or valid, with `--dry-run`) |
| 1 | An op was refused; the error code and message print, and the deck is unchanged |
| 2 | The file is not an op or a list of ops |
| 3 | A file couldn't be read or written |
