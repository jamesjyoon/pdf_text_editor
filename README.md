# PDF Editor

A single-file PDF text editor that runs entirely in your browser. Download `pdf-text-editor.html` and double-click it — no install, no server, and your PDFs never leave your computer. All libraries are bundled inside the file, so it works offline.

`index.html` is an identical copy of `pdf-text-editor.html`, so the editor can be served with GitHub Pages. If you change one, copy it over the other.

## Features

- **Edit a whole page like a word processor** (default *Edit page* mode) — click any text and the whole page becomes editable paragraphs. Text re-wraps as you type, and everything below moves down or up when a paragraph grows or shrinks.
  - `Enter` starts a new paragraph; `Shift+Enter` adds a line break inside the paragraph.
  - `Backspace` at the start of a paragraph joins it to the one above; `Delete` at the end joins the next one. Together with `Enter`, this lets you fix any paragraph the editor split or joined wrongly.
  - `Alt+Shift+↑ / ↓` (or the ↑ ↓ buttons) moves a paragraph or picture above or below its neighbour, like Microsoft Word.
  - Deleting a paragraph or picture pulls the content below up into its place. *Restore original page* undoes all paragraph edits on a page.
- **Mixed formatting is kept** — bold, italic, colored and differently sized words inside a paragraph keep their style. Select words to change their font, size, color, bold (`Ctrl+B`) or italic (`Ctrl+I`); with nothing selected, changes apply to the whole paragraph.
- **Pictures and drawings move with the text** — images, lines, boxes and other shapes shift along with the paragraphs around them. Underlines and highlight boxes inside a paragraph travel with that paragraph. You can also drag a picture, move it with ↑ ↓, or delete it.
- **Original text is really removed** on pages edited with *Edit page*, not just covered, so it can't be copied or found by search in the saved file. Rotated or vertical text that can't be edited is kept in place.
- **Undo / redo** — `Ctrl+Z` and `Ctrl+Y` (or `Ctrl+Shift+Z`) for every change: typing, moving, styling, deleting, restoring.
- **Edit a single line** (*Edit line* mode) — click a line and the whole line becomes editable, keeping its bold/italic/colored words. The old line is deleted from the saved PDF, not just covered.
- **Choose which pages to edit** — when a PDF has several pages, a picker shows them all: click one or more (Shift+click for a range), type `1-3, 5`, or open every page. *Pages…* changes the selection later. Saving then offers the whole document with your edits, or a PDF of just those pages.
- **Compress** (*Compress…*): make the file smaller, for all pages or only some.
  - **Size:** best quality, medium, small, or *no larger than* a size you type (KB or MB); the best quality that fits is used.
  - **Color:** color, black and white with shades of gray, or pure black and white (like a fax).
  - Text, links and form fields are kept: only pictures are shrunk. Pure black and white, and *Try pages as pictures* when a size can't be reached otherwise, turn each page into a picture with searchable text behind it.
- **Add new text** anywhere on a page, and **whiteout** any area.
- **Highlight** (key `H`): drag over text; the color box sets the color.
- **Draw** (key `D`) freehand with a pen; the color box sets its color and the size box its width.
- **Insert pictures** (*🖼 Image…*, PNG or JPG) and **sign** (*✍ Sign…*): draw your signature with a mouse, finger or pen, then click where it goes. The last signature is kept in your browser for reuse. Pictures can be moved, resized (proportions kept) and deleted.
- **Organize pages** (*Organize…*): rotate, reorder, delete, insert blank pages, and **merge** pages from other PDFs. Form fields keep working.
- **Find** text (`Ctrl+F`): Enter goes to the next match, Shift+Enter to the previous one.
- **Fill in forms** such as USCIS forms (*☑ Fill form* mode, key `C`): the form's own fields are shown in blue — click a checkbox to tick or clear it, click a text field to type in it, or pick from a list. Values are written into the form the way Acrobat or Firefox would (including its XFA data and page barcodes), also on forms protected with a password that allows filling; such forms open straight in this mode. For printed or scanned boxes, pick ✓, ✗ or ■ and click inside the box.
- **Word spacing**, **line spacing** (× font size; the dropdown next to it applies it to *this paragraph*, *this page* or the *whole document*; Shift/Ctrl+click adds more paragraphs — text below moves to make room), and **custom fonts** — load a `.ttf`/`.otf` font for Korean, Chinese, Japanese and other non-Latin text.
- Move, delete or restore edits; zoom; drag-and-drop to open.
- Shortcuts: `Ctrl/Cmd+S` save, `Ctrl/Cmd+O` open, `Ctrl+Z` / `Ctrl+Y` undo/redo, `Del` delete selection, `Esc` deselect, `P` / `E` / `T` / `W` switch modes.

## Limitations

- Compressing helps most with scans and pictures. A PDF that is mostly text is already small. JPEG 2000, CMYK and fax-encoded pictures are left as they are, unless pages are turned into pictures. PDFs protected with a permissions password can't be compressed.
- Edited text is saved with the PDF's own font (listed as *(original)* in the font menu) when that font contains every letter of a word. Embedded fonts often hold only the letters the document already used, so a word with a new letter falls back to the closest standard font (Helvetica, Times or Courier). On screen, the editor shows a similar system font.
- Rotated or vertical text is kept but can't be edited. Scanned PDFs are editable only if they have an OCR text layer; the scanned words you replace are painted over with the page's background color.
- PDFs protected with a permissions (owner) password are encrypted and can only be viewed (except ticking their own form checkboxes when the file allows form filling); save an unprotected copy (with the author's permission) to edit it.
- Text inside embedded forms (XObjects) edited in *Edit line* mode is covered rather than deleted.
- Very complex drawings (thousands of shapes, such as detailed maps) stay where they are instead of moving with the text.

## Support

If this editor is useful to you, you can [buy me a coffee](https://buymeacoffee.com/thejamesyox) ☕

## Built with

[PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174 (Apache-2.0), [pdf-lib](https://pdf-lib.js.org/) 1.17.1 (MIT) and [@pdf-lib/fontkit](https://github.com/Hopding/fontkit) 1.1.1 (MIT), inlined into the HTML file.
