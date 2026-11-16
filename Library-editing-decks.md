Every change goes through an `Op`. It changes only the bytes of what it targets, refuses to run if it would break the deck, and returns its own inverse.

```rust
use s_md_slides::{Deck, Op};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let text = "<!-- text id=t1 x=100 y=100 w=800 h=200 -->\n# Hello\n";
    let mut deck = Deck::parse(text).deck;

    let undo = deck.apply(Op::SetGeometry {
        id: "t1".into(),
        x: Some(240.0),
        y: None,
        w: None,
        h: None,
        rot: None,
    })?;
    assert_eq!(deck.text(), "<!-- text id=t1 x=240 y=100 w=800 h=200 -->\n# Hello\n");

    let redo = deck.apply(undo)?;
    assert_eq!(deck.text(), text);
    deck.apply(redo)?;
    Ok(())
}
```

Save with `deck.text()`. Only the edited line changed, so the git diff is one line.

## Ops from JSON

Ops are serde types, in the same JSON that `s-md-slides apply` reads. That makes them easy to send from a UI, a script or an AI agent.

```rust
use s_md_slides::{Deck, Op};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut deck = Deck::parse("<!-- text id=t1 x=0 y=0 w=800 h=200 -->\nOld\n").deck;
    let op: Op = serde_json::from_str(r#"{"op":"set_body","id":"t1","text":"New"}"#)?;
    let undo = deck.apply(op)?;
    println!("{}", serde_json::to_string(&undo)?);
    Ok(())
}
```

Add `serde_json` to your project for this (`cargo add serde_json`).

## Batches

`apply_batch` runs several ops as one step: all of them or none, with one inverse.

```rust
use s_md_slides::{Deck, Op};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let mut deck = Deck::parse("<!-- text id=a x=0 y=0 w=10 h=10 -->\nA\n<!-- text id=b x=0 y=0 w=10 h=10 -->\nB\n").deck;
    let moves = ["a", "b"]
        .iter()
        .map(|id| Op::SetGeometry { id: id.to_string(), x: Some(50.0), y: None, w: None, h: None, rot: None })
        .collect();
    let undo = deck.apply_batch(moves)?;
    deck.apply(undo)?; // both moves undone at once
    Ok(())
}
```

## When an op fails

`apply` returns an `EngineError` with a `code` (such as `E-NOT-FOUND`, `E-ATTR-VALUE` or `E-STRUCTURE`), a `message`, and the `element` id when there is one. The deck is unchanged. The [[Ops reference]] lists every op and code.

## Speed

On a 200-slide deck with 2,000 elements, parsing takes about 5 ms and one op plus save about 2 ms (Apple M2 Pro).

Next: [[Library: HTML and SVG export|Library HTML and SVG export]].
