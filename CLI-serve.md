Previews a deck in the browser and reloads it every time you save.

```sh
s-md-slides serve deck.md
s-md-slides serve deck.md --open
s-md-slides serve deck.md --port 8080
```

Then open http://127.0.0.1:4321. The page is the same presentation `export --to html` makes, with presenter view and keyboard controls. Edit the deck in any editor and the browser reloads when you save.

| Option | Default | Meaning |
| --- | --- | --- |
| `--host <addr>` | `127.0.0.1` | Address to listen on |
| `--port <n>` | `4321` | Port |
| `--open` | off | Open your default browser |

## Safety

- `serve` never writes to your files.
- It only serves files inside the deck's folder.
- By default only your own machine can reach it. `--host 0.0.0.0` makes it reachable from your network, for example to present from a phone; anyone on that network can then see the deck folder.

Problems in the deck print in the terminal, and errors also show in the browser above the slides. Stop with Ctrl-C.
