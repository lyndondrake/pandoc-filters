# Pandoc Lua Filters

General-purpose [pandoc](https://pandoc.org/) Lua filters for academic writing.

## ld-author-index.lua

Generates an author index from citeproc citations. Extracts author and editor names from the bibliography data, tracks which footnotes cite each person, and generates an index.

### Output formats

| Format | Mechanism | Page numbers |
|--------|-----------|-------------|
| Word (.docx) | XE index entry fields + INDEX field | Real page numbers (update fields in Word with Ctrl+A, F9) |
| Typst | `#index[]` + `#make-index()` via [in-dexter](https://typst.app/universe/package/in-dexter/) | Real page numbers (typst compile) |
| HTML and other | Definition list | Footnote numbers (static) |

### Usage

Place this heading in your document where the index should appear:

```markdown
# Author Index {#author-index}
```

Then render with the filter after citeproc:

```bash
# Word output (real page numbers)
pandoc document.md --citeproc --lua-filter=ld-author-index.lua -o document.docx

# Typst output (real page numbers)
pandoc document.md --citeproc --lua-filter=ld-author-index.lua -o document.pdf -t typst

# HTML output (footnote numbers)
pandoc document.md --citeproc --lua-filter=ld-author-index.lua -o document.html
```

The filter must run **after** citeproc. When using multiple filters, list them in order:

```bash
pandoc document.md --citeproc --lua-filter=other-filter.lua --lua-filter=ld-author-index.lua -o output.docx
```

### Quarto

```yaml
---
citeproc: false
filters:
  - quarto
  - citeproc
  - ld-author-index.lua
---
```

Setting `citeproc: false` and listing `citeproc` explicitly in the filter chain ensures correct ordering.

### Typst requirements

For typst output with real page numbers, the document needs the [in-dexter](https://typst.app/universe/package/in-dexter/) package. Add to your typst template or header:

```typst
#import "@preview/in-dexter:0.7.2": *
```

### What gets indexed

The filter indexes **authors and editors** from every cited bibliography entry. Names are extracted from the bibliography file (CSL YAML or CSL JSON) referenced in the document's front matter. Both `family`/`given` structured names and `literal` names (e.g., "Josephus") are supported.

### How it works

1. **First pass**: Loads the bibliography file and parses author/editor names for each entry.
2. **Second pass**: Walks all `Cite` elements in the document. For each citation, looks up the entry's authors, records the footnote number, and (for Word/typst) injects invisible index markers.
3. **Third pass**: At the `#author-index` heading, inserts the index content — either a field code (Word/typst) or a static definition list (HTML).

## License

CC-BY-SA-3.0. See [LICENSE](LICENSE).

## See also

This filter is also included in the [sbl-csl](https://github.com/lyndondrake/sbl-csl) repository for use with the SBL (Society of Biblical Literature) citation system.
