# A2Paint

A drawing program for the Apple II, in the style of MacPaint on the first Macintosh: tools, patterns, FatBits and a mouse, with the look of the Apple II DeskTop. For the Apple IIe with 128K, the IIc and the IIgs. From the maker of A2Works and A2Basic.

![The sample WINDMILL](docs/windmill.png)

Designed by José Ricci, Rotterdam, The Netherlands. Code written with Claude.

## Download

Every version is on the [Releases](../../releases) page, with what changed in it. Get the [latest one](../../releases/latest):

- `A2Paint-X.Y-disks.zip`: the disk images, the guide and the manual.
- `A2Paint-X.Y-Manual.pdf`: how to install and use A2Paint.

## What it does

- **Draw** with twenty tools: brush, pencil, spray can, paint bucket, lines, shapes that are empty or filled, polygons and an eraser. There are 38 patterns, which you can change, and the 32 brush shapes of MacPaint.
- **Select** with a lasso or a rectangle, and move, copy, turn over, rotate, invert or trace the edges. Undo takes back the last step.
- **Write** in 10 fonts, 3 sizes and with bold, italic, underline, outline and shadow.
- **Work with precision** with FatBits, a grid, mirrors, scroll bars and Show Page.
- **MacPaint files**: A2Paint opens and saves them, so pictures can travel between the Apple II and the Macintosh. It also opens and exports pictures in high and double high resolution.
- **Print** on an ImageWriter or an Epson-compatible printer.

![Shapes and patterns](docs/shapes.png)

| FatBits | Show Page | Text |
| --- | --- | --- |
| ![FatBits](docs/fatbits.png) | ![Show Page](docs/page.png) | ![Text](docs/text.png) |

## What you need

- An Apple IIe with 128K (extended 80-column card and double hi-res), an Apple IIc or an Apple IIgs.
- A mouse.
- An 800K drive, a hard disk, a card that holds disk images, or one 5.25-inch drive.

A2Paint uses RamWorks-compatible memory cards in the IIe and IIc, and the extra memory of the IIgs, for a complete page of 576 by 720 dots. With 128K, a picture is one screen of 560 by 192 or 280 by 192 dots.

| Disk image | Contents |
| --- | --- |
| `A2Paint-DeskTop-32MB.hdv` | Hard disk with Apple II DeskTop, A2Paint and sample pictures |
| `A2Paint-DeskTop-800K.po` | Apple II DeskTop, A2Paint and sample pictures |
| `A2Paint-800K.po` | Starts A2Paint directly, with sample pictures |
| `A2Paint-140K.po` | A2Paint, for 5.25-inch drives |

## Status

A2Paint has been tested in emulators of the IIe (enhanced and not enhanced), of the IIe with RamWorks, and of the IIgs, and with the mouse of an emulated IIc. It has not yet been tested on a real Apple II, or with a real printer. Work on copies of your pictures. Suggestions and error reports are welcome in [Issues](../../issues).

## More

- [GUIDE.md](GUIDE.md): short user guide.
- [CHANGELOG.md](CHANGELOG.md): what changed in every version.

## Terms of use

A2Paint is free for personal use. Commercial use is not allowed. See [LICENSE.txt](LICENSE.txt).

The disk images also contain software by others, which these terms do not cover:

- The graphical toolkit and, on the disks with DeskTop in their name, the DeskTop programs, from the [Apple II DeskTop](https://github.com/a2stuff/a2d) project.
- The fonts Fairfax, Magdalena, McMillen, Mischke and Monterey of Kreative Software, which come with that project.
- The fonts Athens, New York, Toronto and Venice of MousePaint, by Apple.
- ProDOS 8, which is based on Apple's ProDOS, and Apple's BASIC.SYSTEM.

Apple, Macintosh, MacPaint and ImageWriter are trademarks of their owners. A2Paint is not related to them.
