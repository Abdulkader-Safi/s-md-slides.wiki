```sh
cargo add s-md-slides s-md-slides-render
```

`s-md-slides-render` draws slides natively, with no browser. Text is laid out with bundled Noto fonts (Latin and Arabic), so output looks the same on every machine. It runs on macOS, Linux and Windows, not in WebAssembly.

```rust
use s_md_slides::{Asset, AssetResolver, Deck};
use s_md_slides_render::{Fonts, Frame, NoProgress, gif, jpeg, pdf, png};

struct Folder;
impl AssetResolver for Folder {
    fn resolve(&self, path: &str) -> Option<Asset> {
        let bytes = std::fs::read(path).ok()?;
        Some(Asset { bytes, mime: s_md_slides::export::mime_for(path).to_string() })
    }
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let deck = Deck::parse(&std::fs::read_to_string("deck.md")?).deck;
    let fonts = Fonts::bundled();

    let image = png(&deck, 0, Frame::End, 2.0, &Folder, &fonts)?; // 3840 x 2160 for 16:9
    std::fs::write("slide-1.png", image.bytes)?;

    let photo = jpeg(&deck, 0, Frame::End, 1.0, 90, &Folder, &fonts)?;
    std::fs::write("slide-1.jpg", photo.bytes)?;

    let anim = gif(&deck, 0, 15, 1.0, true, &Folder, &fonts, &mut NoProgress)?; // 15 fps, looped
    std::fs::write("slide-1.gif", anim.bytes)?;

    let doc = pdf(&deck, &Folder, &fonts, &mut NoProgress)?;
    for d in &doc.diagnostics {
        eprintln!("{} {}", d.code, d.message);
    }
    std::fs::write("deck.pdf", doc.bytes)?;
    Ok(())
}
```

Each call returns the bytes plus any problems found on the way (a missing image, an unknown font). Slide numbers are 0-based.

## Fonts

`Fonts::bundled()` uses only the bundled Noto fonts, so results are the same everywhere. `Fonts::with_system()` also finds installed fonts, which a deck can name with `font=` or in its theme. `add_dir` loads fonts from a folder.

## Progress and cancel

GIF and PDF take a `Progress`. Any closure `FnMut(done, total) -> Control` works, and returning `Control::Cancel` stops the export with an `E-CANCELLED` error.

```rust
use s_md_slides::{Asset, AssetResolver, Deck};
use s_md_slides_render::{Control, Fonts, pdf};

struct NoFiles;
impl AssetResolver for NoFiles {
    fn resolve(&self, _: &str) -> Option<Asset> {
        None
    }
}

fn main() {
    let deck = Deck::parse("# One\n\n---\n\n# Two\n").deck;
    let mut report = |done: u32, total: u32| {
        eprintln!("page {done} of {total}");
        Control::Continue
    };
    let doc = pdf(&deck, &NoFiles, &Fonts::bundled(), &mut report).unwrap();
    println!("{} bytes", doc.bytes.len());
}
```

## What it draws

- PDF text is real text: selectable, searchable and copyable, Arabic included.
- Mermaid diagrams and LaTeX math are drawn natively.
- Videos and embeds show their `poster` image.
- Images load only through your resolver. Nothing is fetched from the network.
