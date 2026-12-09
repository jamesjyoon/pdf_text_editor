# PDF Text Editor

A single-file PDF text editor that runs entirely in your browser. Download `pdf-text-editor.html` and double-click it — no install, no server, and your PDFs never leave your computer. All libraries are bundled inside the file, so it works offline.

`index.html` is an identical copy of `pdf-text-editor.html`, so the editor can be served with GitHub Pages. If you change one, copy it over the other.

## Features

- **Edit a whole page like a word processor** (default *Edit page* mode) — click any text and the whole page becomes editable paragraphs. Text re-wraps as you type, and paragraphs below move down or up when a paragraph grows or shrinks.
  - `Enter` adds a line and pushes everything below down.
  - `Alt+Shift+↑ / ↓` (or the ↑ ↓ buttons) moves a paragraph above or below its neighbour, like Microsoft Word.
  - `Backspace` at the start of a paragraph joins it to the one above; `Delete` at the end joins the next one.
  - Deleting a paragraph pulls the text below up into its place. *Restore original page* undoes all paragraph edits on a page.
- **Edit a single line** (*Edit line* mode) — click one line of text and type. Font style, size and color are matched automatically.
- **Add new text** anywhere on a page.
- **Whiteout** — drag a box to cover part of a page.
- **Formatting** — font (Helvetica, Times, Courier, or your own), size, color, bold, italic and word spacing.
- **Custom fonts** — load a `.ttf`/`.otf` font for Korean, Chinese, Japanese and other non-Latin text.
- Move, delete or restore edits; zoom; drag-and-drop to open.
- Shortcuts: `Ctrl/Cmd+S` save, `Ctrl/Cmd+O` open, `Del` delete selection, `Esc` deselect, `P` / `E` / `T` / `W` switch modes.

## Limitations

- Edited and whited-out text is **covered, not removed** — the original is still in the file and can be copied or searched. Don't use this for redaction.
- Only upright, horizontal text can be edited. Scanned (image-only) PDFs have no editable text.
- In page mode each paragraph gets a single style, so bold or italic words inside a paragraph become plain.
- Only text moves when paragraphs shift; pictures, lines and table borders stay where they are.
- Paragraph detection is automatic and works best on ordinary single- or multi-column text.
- No step-by-step undo; use ↺ (restore original), *Restore original page*, or delete.

## Built with

[PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (Apache-2.0), [pdf-lib](https://pdf-lib.js.org/) 1.17.1 (MIT) and [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 (MIT), inlined into the HTML file.
