The core crate exports a full HTML presentation, or one slide as HTML or SVG. It reads files only through an `AssetResolver` you provide.

## Give the engine your files

```rust
use s_md_slides::{Asset, AssetResolver};
use std::path::{Component, Path, PathBuf};

/// Serves files from the deck's folder, and nothing outside it.
struct Folder(PathBuf);

impl AssetResolver for Folder {
    fn resolve(&self, path: &str) -> Option<Asset> {
        let rel = Path::new(path);
        if !rel.components().all(|c| matches!(c, Component::Normal(_) | Component::CurDir)) {
            return None; // refuse absolute paths and ".."
        }
        let bytes = std::fs::read(self.0.join(rel)).ok()?;
        Some(Asset { bytes, mime: s_md_slides::export::mime_for(path).to_string() })
    }
}

fn main() {
    let folder = Folder(PathBuf::from("."));
    println!("{}", folder.resolve("../secret").is_none());
}
```

Paths in a deck are relative to the deck file. Return `None` for anything that is missing or not allowed; the export then shows a gray box and adds a `W-MISSING-ASSET` warning.

## A presentation

```rust
use s_md_slides::export::{Options, presentation_html};
use s_md_slides::{Asset, AssetResolver, Deck};

struct Folder;
impl AssetResolver for Folder {
    fn resolve(&self, _path: &str) -> Option<Asset> {
        None
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let deck = Deck::parse(&std::fs::read_to_string("deck.md")?).deck;
    let page = presentation_html(&deck, &Options { embed: true, resolver: Some(&Folder), ..Default::default() });
    for d in &page.diagnostics {
        eprintln!("{} {}", d.code, d.message);
    }
    std::fs::write("deck.html", page.text)?;
    Ok(())
}
```

This is the same file `s-md-slides export --to html` makes, with keyboard and touch controls, presenter view and click-by-click builds. It's one file. `embed: true` puts every asset inside the file as a data URI so it works offline. Without it, asset paths stay relative.

Raw HTML in decks goes through an allowlist sanitizer, and the page's content security policy only runs its own script, so a deck can't inject code.

## One slide

```rust
use s_md_slides::Deck;
use s_md_slides::export::{Frame, Options, slide_html, slide_svg};

fn main() {
    let deck = Deck::parse("# Hello\n\n---\n\n# World\n").deck;
    let opts = Options::default();
    let html = slide_html(&deck, 1, Frame::End, &opts).unwrap(); // slide 2, 0-based
    let svg = slide_svg(&deck, 1, Frame::Start, &opts).unwrap();
    println!("{} {}", html.text.len(), svg.text.len());
}
```

`Frame::Start` draws the slide before any animation, `Frame::End` after every step, and `Frame::At(ms)` at a point in its timeline. The SVG keeps text as HTML inside `foreignObject`, so it looks right in browsers. For SVG with text drawn as shapes, or for images and PDF, use [[Library: native export|Library native export]].
