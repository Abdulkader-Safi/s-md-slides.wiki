Save this as `deck.md`:

```markdown
---
s-md-slides: 1
title: Product update
canvas: 16:9
---

<!-- text id=t1 x=120 y=80 w=1680 h=200 size=72 weight=bold -->
# Product update

<!-- text id=t2 x=120 y=320 w=1680 h=640 size=40 enter=fade order=1 -->
- Shipped the editor
- Fixed 42 bugs

<!-- notes -->
Speaker notes go here. They never show on the slide.

---

<!-- shape id=s1 kind=rect x=120 y=120 w=800 h=400 fill=accent1 radius=24 -->
Next quarter
```

Then:

```sh
s-md-slides validate deck.md          # check it
s-md-slides serve deck.md --open      # preview it; edit and save to see changes
s-md-slides export deck.md --to html  # deck.html, a full presentation
s-md-slides export deck.md --to pdf   # deck.pdf
```

## How a deck works

- Front matter between `---` lines comes first. `canvas` is `16:9` (1920 x 1080), `4:5` (1080 x 1350) or any size such as `1200x800`.
- A line that is exactly `---` starts a new slide. Use `***` for a horizontal rule inside a slide.
- Each box is a one-line comment, `<!-- kind id=... x= y= w= h= ... -->`, followed by its content in normal markdown. Positions are in canvas units from the top left.
- The kinds are `text`, `image`, `shape`, `code`, `table`, `diagram` (Mermaid), `math`, `video`, `embed` and `group`.
- `enter=fade order=1` makes a box appear on the first click. `<!-- notes -->` starts the speaker notes.
- Plain markdown with no comments also works: each `---` section becomes a slide with one text box.

Every element and attribute is in [the format reference](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/docs/format.md).
