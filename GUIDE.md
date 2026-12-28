# A2Paint 1.3: User Guide

Designed by José Ricci. Rotterdam, The Netherlands, December 27, 2026.
Code written with Claude.

This is a short guide. The complete manual, `A2Paint-1.3-Manual.pdf`, comes with
the disk images. OA is the Open Apple key (Command on a IIgs).

## Installation

Choose the disk image that suits your machine. They are in ProDOS block order.

| Image | When to use it |
|---|---|
| `A2Paint-DeskTop-32MB.hdv` | Emulators, and devices that work as a hard disk |
| `A2Paint-DeskTop-800K.po` | 3.5-inch drives, with Apple II DeskTop |
| `A2Paint-800K.po` | 3.5-inch drives, to start straight in A2Paint |
| `A2Paint-140K.po` | 5.25-inch drives |

- **Emulator:** choose an Apple IIe with 128K or an Apple IIgs, with a mouse, attach the image and start from it.
- **Real computer:** copy the image to a device that reads disk images, or write it to a disk with a tool such as ADTPro.
- **A hard disk you already have:** copy the file A2PAINT.SYSTEM and the folder A2PAINT to the same folder.

A2Paint uses the memory of the /RAM disk. It warns you before it starts if /RAM holds files.

## First steps

1. Hold the button of the mouse down and move it: the brush draws with the pattern in the large square at the bottom left.
2. Click on another pattern, then on the filled oval, and drag in the window. Hold OA for a circle.
3. Click on the paint bucket, and then inside a closed shape.
4. OA-Z takes back the last step. OA-S saves the picture.

To see a finished picture, press OA-O and open the folder SAMPLES.

## Tools

| Left column | Right column |
|---|---|
| Lasso: selects only the drawing | Rectangle: selects everything inside |
| Hand: moves the paper | Text |
| Paint bucket | Spray can |
| Brush | Pencil: erases if it starts on black |
| Line | Eraser |
| Empty rectangle, rounded rectangle, oval, free shape, polygon | The same, filled with the pattern |

- Scroll bars, the hand or the arrow keys: move over the paper.
- Shift or OA: straight lines, squares and circles. On a IIc, use OA.
- Option (Solid Apple) and drag a selection: moves a copy.
- Polygon: click on the corners, and twice at the end.
- The dotted line under the tools: filled shapes without an outline.
- Click twice on the selection rectangle (selects the window), the hand (Show Page), the pencil (FatBits), the brush (Brush Shape), the eraser (erases the window) or a pattern (Edit Pattern).

## Keys

| Key | What it does | Key | What it does |
|---|---|---|---|
| OA-N, O, W | New, Open, Close | OA-Z | Undo |
| OA-S | Save | OA-X, C, V | Cut, Copy, Paste |
| OA-P | Print | OA-A | Select All |
| OA-Q | Quit | OA-I | Invert |
| OA-F | FatBits | OA-E | Trace Edges |
| OA-G | Grid | OA-B, U | Bold, Underline |
| Arrows | Move over the paper | OA-1, 2, 3 | Size of the text |
| Escape | Menus with the keyboard | OA-? | Help |

## Files

| Kind | Open | Write |
|---|---|---|
| MacPaint (576 by 720), also in MacBinary | Yes | Save for paper of 512 or 576 dots, Export |
| Double high resolution (560 by 192, 16K) | Yes | Save for paper of 560 dots, Export |
| High resolution (280 by 192, 8K) | Yes | Save for paper of 280 dots, Export |

New shows a list with the sizes of the paper. The sizes of 512 by 342 and
larger need extra memory; with 128K, choose 560 by 192 or 280 by 192.

When A2Paint opens a picture from a Macintosh, it asks for the right proportions
or every dot. The dots of the Apple II are twice as high as those of the
Macintosh, so the right proportions keep every second row. To keep the original
complete, choose every dot, or save with another name.
