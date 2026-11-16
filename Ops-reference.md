An op is one named edit, written as JSON with an `"op"` field. `s-md-slides apply` takes them from a file, and the library's `Deck::apply` takes the same ops as Rust values. Every op:

- changes only the lines of what it targets, and keeps the rest of the file byte for byte
- checks itself first: a bad op (unknown id, negative width, text containing a `---` line) changes nothing and returns an error code such as `E-NOT-FOUND`
- returns its inverse, so undo and redo come free

Slides are numbered from 0 in ops. Elements are found by `id`, on slides and masters.

## Elements

| Op | Fields | Example |
| --- | --- | --- |
| `set_geometry` | `id`, any of `x`, `y`, `w`, `h`, `rot` | `{"op":"set_geometry","id":"t1","x":200,"y":80,"rot":15}` |
| `set_attrs` | `id`, `set` (key to value), `remove` (keys) | `{"op":"set_attrs","id":"t1","set":{"color":"accent1","size":48},"remove":["locked"]}` |
| `set_body` | `id`, `text` | `{"op":"set_body","id":"t1","text":"# New title"}` |
| `add_element` | `slide`, `kind`, `attrs`, `body`, optional `index`; or `slide` and `raw` | `{"op":"add_element","slide":0,"kind":"text","attrs":{"x":120,"y":80,"w":800,"h":200},"body":"Hello"}` |
| `remove_element` | `id` | `{"op":"remove_element","id":"t1"}` |
| `duplicate_element` | `id`, optional `dx`, `dy` | `{"op":"duplicate_element","id":"t1","dx":20,"dy":20}` |
| `set_z` | `id`, `to`: `front`, `back`, `forward`, `backward` or an index | `{"op":"set_z","id":"t1","to":"front"}` |
| `group` | `ids` | `{"op":"group","ids":["a","b"]}` |
| `ungroup` | `id` | `{"op":"ungroup","id":"g1"}` |

In `set_attrs`, a value can be a string, a number, `true` for a bare flag such as `locked`, or a list for comma-separated values. `false` or `null` removes the key. Moving or resizing a group moves its members.

## Slides

| Op | Fields | Example |
| --- | --- | --- |
| `add_slide` | `index`, optional `layout` or `raw` | `{"op":"add_slide","index":1,"layout":"title-body"}` |
| `remove_slide` | `index` | `{"op":"remove_slide","index":2}` |
| `duplicate_slide` | `index` | `{"op":"duplicate_slide","index":0}` |
| `move_slide` | `from`, `to` | `{"op":"move_slide","from":3,"to":0}` |
| `set_notes` | `slide`, `text` (`null` removes the notes) | `{"op":"set_notes","slide":0,"text":"Say this"}` |
| `set_slide_attrs` | `slide`, `set`, `remove` | `{"op":"set_slide_attrs","slide":0,"set":{"bg":"#111","transition":"push"}}` |

## The deck

| Op | Fields | Example |
| --- | --- | --- |
| `set_front_matter` | `key`, `value` (`null` removes the key) | `{"op":"set_front_matter","key":"canvas","value":"4:5"}` |
| `add_definition` | `raw`: one master or layout block | `{"op":"add_definition","raw":"<!-- master id=plain -->"}` |
| `remove_definition` | `id` | `{"op":"remove_definition","id":"plain"}` |
| `batch` | `ops`: runs all or nothing, with one inverse | `{"op":"batch","ops":[...]}` |
| `replace` | `at`, `old`, `new`: raw text at a byte offset | Inverses are written this way |

## Error codes

| Code | Meaning |
| --- | --- |
| `E-NOT-FOUND` | No element, slide or definition with that id or index |
| `E-ATTR-VALUE` | A value of the wrong type, such as a negative width |
| `E-STRUCTURE` | The edit would change the deck around its target, for example text that adds a `---` line |
| `E-READ-ONLY` | The deck is from a newer format version or over a size limit |
| `E-LIMIT` | The edit would push the deck over a size limit |
