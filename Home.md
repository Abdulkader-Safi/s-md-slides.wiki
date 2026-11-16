s-md-slides keeps a slide deck in one markdown file. Every box sits exactly where you put it, and the file still reads well on GitHub, in Obsidian or in a terminal.

```markdown
---
s-md-slides: 1
title: Q3 review
canvas: 16:9
---

<!-- text id=t1 x=120 y=80 w=1680 h=200 size=72 weight=bold -->
# Revenue grew 18%

<!-- notes -->
Mention the new pricing first.
```

It ships in two forms:

- **The `s-md-slides` command**, to check decks, export them to HTML, PDF, PNG, JPEG or GIF, preview them live in the browser, and script edits.
- **Rust libraries** to build it into your own app: `s-md-slides` reads and edits decks and exports HTML; `s-md-slides-render` adds images and PDF.

## Using the command

1. [[Installation]]
2. [[Your first deck]]
3. Commands: [[validate|CLI validate]], [[export|CLI export]], [[serve|CLI serve]], [[apply|CLI apply]]
4. [[Ops reference]] for scripted edits

## Using the library

1. [[Library: getting started|Library getting started]]
2. [[Library: editing decks|Library editing decks]]
3. [[Library: HTML and SVG export|Library HTML and SVG export]]
4. [[Library: native export|Library native export]]

## Reference

- [The full format](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/docs/format.md): every element and attribute.
- [The agent skill](https://github.com/Abdulkader-Safi/s-md-slides/blob/main/engine/skills/s-md-slides/SKILL.md): teaches Claude and other coding agents to write decks.
- [API docs on docs.rs](https://docs.rs/s-md-slides).
