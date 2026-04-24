# Matthew — Vulgata Parsed

An interactive reader for the **Gospel of Matthew** in the Latin Vulgate (*Biblia Sacra Vulgata*), with phrase segmentation, word glosses, and a literal English translation for every verse — all 28 chapters, 1,070 verses.

## Features

- **Side-by-side layout** — Latin original on the left, parsing and translation on the right.
- **Phrase segmentation** — each verse is divided into clauses/phrases (` | ` separators) so the Latin word order is easier to follow.
- **Word glosses** — non-obvious words are glossed with meaning, case/number/tense, and grammatical role.
- **Literal English translation** — Douay-Rheims-style rendering that tracks the Latin closely.
- **Chapter navigation** — jump to any chapter; supports `#ch5`-style URL anchors.
- **Toggles** — hide/show segmentation, glosses, or English at will.
- **Search** — client-side search highlights within the current chapter.
- **Self-contained** — one HTML file, no network dependencies, works offline.
- **Responsive** — two-column layout on desktop, single-column on mobile.

## Usage

Open `index.html` in any modern browser. That's it.

## Source of the Latin Text

The Latin Vulgate text was scraped from [catholicbible.online](https://catholicbible.online/vulgate) (Clementine Vulgate edition). Raw per-chapter text files are included in `source_text/`.

## Parsing

Chapter 1 was hand-parsed as a reference sample; chapters 2–28 were produced by LLM-assisted parsing using the Chapter 1 format as a template. Parsing quality was spot-checked but may contain errors; corrections are welcome.

## License

Text of the Vulgate is public domain. Parsing and code in this repo are released under the MIT License.
