# Novosibirsk

Novosibirsk is a small document editor written in USSR on a Petersburg
canvas. It was `siberia.su --pad` until Siberia was split into the
spreadsheet ([Siberia](../siberia/README.md)) and this. Start it from the
repository root with a GLFW-enabled build:

    ussr src/novosibirsk/novosibirsk.su              # empty document
    ussr src/novosibirsk/novosibirsk.su notes.fodt   # open or start one

On a current Moscow ISO, open Novosibirsk from the Rush prompt in
Mbltishi with `run(_): "novosibirsk"`. To open a document, use
`run(_): "novosibirsk" "/home/notes.fodt"`. Moscow ships a compiled
version that uses its Petersburg GUI.

## Files

Documents are OpenDocument text in its flat, single-XML form (`.fodt`),
which LibreOffice, Calligra and other ODF programs open and save directly,
or plain `.txt`. Zip-packed `.odt` (and `.docx`) are refused with a
message; save them as flat ODF in LibreOffice first. A name without an
extension gets `.fodt`.

## Editing

Type to write; any script works (input arrives through Petersburg's
`"char"` event). Arrows, Home/End (of the wrapped line), Ctrl+Home/End,
Page Up/Down, Enter, Backspace, Delete; Tab inserts four spaces; a click
places the cursor. Drag across text to select it, or extend the selection
with Shift+click or Shift+arrow keys. **Ctrl+C** copies, **Ctrl+X** cuts,
**Ctrl+V** pastes from the desktop clipboard, and **Delete** removes the
selection. The **F** toolbar button lists the TrueType families
installed on the system (Windows `Fonts` folders, `/usr/share/fonts`,
`~/.fonts`, macOS font folders); **-**/**+** step the size through 8..72 pt;
**B** and **I** (Ctrl+B, Ctrl+I) pick the bold and italic faces. Font, size and style
apply to the whole document and are saved as its default paragraph style.
The menu row is above compact File and Text toolbars, which start side by
side. **TOOLS** shows or hides either toolbar; hover over a button for its
name, or drag a dotted grip horizontally to reorder and vertically to move a
toolbar to another row.
Use **Align Left**, **Align Right**, or **Align Center** on the Text toolbar
to align every paragraph touched by the selection. With no selection, the
buttons align the paragraph at the cursor. Alignment is saved in `.fodt`
files. Plain `.txt` files store only the text.

Ctrl+N new, Ctrl+O open, Ctrl+S save, Ctrl+Shift+S save as, Ctrl+Q quit,
F1 help. New and Open ask before unsaved changes are lost.

## Printing

Choose **File → Print Preview** or click the printer button to preview the current document with wrapping, fonts, and paragraph alignment.
Choose A4 (the default), A3, A5, Letter, or Legal. Use **Previous page**
and **Next page** to inspect the output. **Print to PDF** is selected by
default. Click **Print** to choose where to save the PDF.

CUPS printers appear when available on Linux and macOS. Windows lists
installed printers and uses the registered PDF viewer's Print To action
after saving the PDF. Moscow offers PDF output.

## Implementation

All of Novosibirsk is USSR code in `novosibirsk.su`: the document and its
cursor, line wrapping, the `.fodt` reader and writer, the system font
scan and the pad's window. It defines `SB_PAD` and includes
`../siberia/siberia.su` for the shared parts (helpers, XML, the file
dialog, the event handlers), so its state and functions keep Siberia's
`sb_` prefix. The engine works without a window and is what
`tests/novosibirsk_test.su` checks; `tests/gui/siberia_test.su` drives
both windows. Outline text comes from Petersburg's
`loadfont`/`canvasfonttext`, a small TrueType reader in `src/ttf.h`.
