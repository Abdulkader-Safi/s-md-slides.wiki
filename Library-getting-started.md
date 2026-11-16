```sh
cargo add s-md-slides
```

The core crate parses a deck, edits it and exports HTML and SVG. It never touches files or the network: you pass text in and get text out. That keeps it small enough to compile to WebAssembly (`wasm32-unknown-unknown`, under 1 MB).

## Parse a deck

```rust
use s_md_slides::{Deck, Severity};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let text = std::fs::read_to_string("deck.md")?;
    let parsed = Deck::parse(&text);

    for d in &parsed.diagnostics {
        let level = if d.severity == Severity::Error { "error" } else { "warning" };
        println!("{}:{} {level} {} {}", d.line, d.column, d.code, d.message);
    }

    let deck = parsed.deck;
    let canvas = deck.canvas();
    println!("{} slides on a {}x{} canvas", deck.slides.len(), canvas.width, canvas.height);
    for slide in &deck.slides {
        for e in &slide.elements {
            println!("slide {}: {} {} at {},{}", slide.index + 1, e.kind.name(), e.id, e.x, e.y);
        }
    }
    Ok(())
}
```

`Deck::parse` never fails. A broken deck still loads as far as it can, and every problem comes back with a code, a line and a column.

## What you get

- `deck.front`: front matter (`title`, `canvas`, `dir`, `theme` and any unknown keys).
- `deck.slides`: each with its `elements`, `notes`, `layout`, `bg` and transition.
- `deck.masters` and `deck.layouts`.
- Each `Element` has its `id`, `kind`, `x`, `y`, `w`, `h`, `rot`, its raw `attrs`, parsed `style`, `content` and `anim`, and its markdown `body`.
- `deck.text()`: the current file text. An unchanged deck returns the input byte for byte.

## Questions you can ask

```rust
use s_md_slides::Deck;

fn main() {
    let deck = Deck::parse("<!-- shape id=box kind=rect x=0 y=0 w=400 h=300 -->\n<!-- notes -->\nThe box\n").deck;

    let under_cursor = deck.elements_at(0, 100.0, 100.0); // ids, top first
    let hits = deck.search("box"); // matches in bodies and notes
    let files = deck.assets(); // every image, video and background path
    let style = deck.resolved_style("box"); // theme colors and fonts applied

    let timeline = deck.timeline(0).unwrap();
    let states = timeline.state_at(500.0); // where each element is 500 ms in
    println!("{under_cursor:?} {} {} {} {}", hits.len(), files.len(), style.is_some(), states.len());
}
```

The types are also generated for TypeScript, in [`engine/bindings/`](https://github.com/Abdulkader-Safi/s-md-slides/tree/main/engine/bindings).

Next: [[Library: editing decks|Library editing decks]].
