Checks a deck and lists its problems.

```sh
s-md-slides validate deck.md
s-md-slides validate deck.md --json
```

Each problem prints on stderr as `file:line:column: severity code message`:

```
deck.md:4:19: error E-ATTR-VALUE x must be a number, not "abc".
deck.md:7:1: warning W-NO-ALT This image has no alt text. Describe it inside the brackets: ![What it shows](path).
```

Colors show in a terminal; set `NO_COLOR=1` to turn them off.

`--json` prints one object on stdout instead, for editors and scripts:

```json
{"file":"deck.md","diagnostics":[{"severity":"error","code":"E-ATTR-VALUE","message":"x must be a number, not \"abc\".","line":4,"column":19,"element":"t1","slide":0}]}
```

`slide` is 0-based and `element` is the id, when the problem belongs to one.

Codes starting with `E-` are errors and `W-` are warnings. The full list is at the end of [the format reference](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/docs/format.md#problems-the-engine-reports).

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | No errors (warnings are fine) |
| 1 | The deck has errors |
| 2 | Bad arguments |
| 3 | The file couldn't be read |

A broken deck never stops the check: every problem is reported in one run.
