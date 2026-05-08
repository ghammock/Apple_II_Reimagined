# Apple II Re-imagined

A typeface reminiscent of the Apple II created from SVG glyphs and FontForge.

## Introduction

I wanted to build a retro/nostalgia project and reminisced about the [Apple IIe]
computers that we had in our middle school keyboarding class (which were way
out-of-date, even then).  We played [Oregon Trail] once we finished daily
typing lessons using [MasterType] or the lesser known "Type!" (both by
[Brøderbund] software).

I don't know if this will ever be a "complete" typeface, since I mainly needed
the Latin glyphs and box-drawing elements for a [TUI].

If you end up using it for anything, let me know.  I'd like to see where it ends
up.

[Apple IIe]: https://en.wikipedia.org/wiki/Apple_IIe
[Oregon Trail]: https://en.wikipedia.org/wiki/The_Oregon_Trail_(1985_video_game)
[MasterType]: https://en.wikipedia.org/wiki/MasterType
[Brøderbund]: https://en.wikipedia.org/wiki/Broderbund
[TUI]: https://en.wikipedia.org/wiki/Text-based_user_interface

## The Typeface

_Apple II Re-imagined_ is a monospaced, pixelated typeface with 10 pixel bitmap
strikes and available hinting.  It has a 1000 unit em-spacing (800 ascent /
200 descent).  The typeface currently consists of 383 glyphs including:

- 95 basic Latin (`U+0020`–`U+007E`),
- 53 Latin-1 supplement,
- 128 box drawing glyphs (`U+2500`–`U+257F`),
- 22 block elements,
- 13 symbols for legacy computing,
- 17 emoticons, and
- arrows and punctuation

Ligatures are available for select combinations:

- `->` becomes `→`
- `<-` becomes `←`
- `<3` becomes `♥`
- `</3` becomes `💔`
- `:)` becomes `☺`
- `:(` becomes `☹`

## Examples

The figure below shows a simple glyph chart of the ASCII printables:

![The glyph chart of the ASCII printable characters in the typeface](docs/images/glyph_chart.png)

A sample Python snippet using the Apple II Reimagined typeface:

![A Screenshot showing the typeface used in a Python snippet](docs/images/apple_ii_reimagined-python-screenshot.png)

## Readability

I recognize that this font isn't great for readability at small point sizes.
Remember the original Apple Monitor II with an Apple IIe had a (sort of) "dot
pitch" of about 2 pixels per mm.

The monitor II was a 4:3 monitor with a screen size of 12 inches—meaning that
it was approximately 244 mm wide by 183 mm high.  The (text-mode) graphics, with
the 80 character card, was 80 characters x 24 lines.  This meant that each
character fit into a rectangle roughly 3 mm wide by 7.6 mm tall (ignoring
screen margins).  Assuming the bitmap glyph size was 10 pixels tall by 7 pixels
wide, we get:

> 10 pixels / 7.6 mm = 1.32 pixels/mm (tall)
>
> 7 pixels / 3 mm = 2.33 pixels/mm (wide)

Since 1 typographic point ("pt") is roughly 0.353 mm, for a 7.6 mm
line height, this corresponds to an effective font size of about 22 pt.

The font will look visibly smoother at sizes less than 22 pt, but it suffers
from readability due to small opening sizes and not having enough original
resolution for non-uniform bowls and curves (such as in typefaces with "heavy"
baseline glyphs.)

## Installing the Font

On most(?) systems, you can install the font by simply double-clicking on the
`Apple_II_Reimagined.otf` file where your system's font-handler will install it
(for example "Font Book" for MacOS)

## Software Used

- [InkScape](https://inkscape.org/)
- [FontForge](https://fontforge.org/en-US/)

## Testing

An HTML page is provided to allow for viewing in a local browser.  The page
loads the font using the `@font-face` CSS directive and JavaScript is used to
render content inside `<pre>` tags that simulate TUIs, CLIs, etc.

## TODOs

- [ ] Finish making the combining diacritical marks
- [ ] Mathematical operators
- [ ] More ligature substitutions
      - Emojis: (e.g. `;)` becomes `😉`)
      - Programming: (e.g. `!=` becomes `≠`)
      - Mathematics: (e.g. `^2` becomes `²`)
- [ ] Full superscript/subscript support
- [ ] Support emoji variation selector (U+FE0F) and color layers
      - e.g. `black_heart_suit` (U+2665) + Variation Selector (U+FE0F) = `♥️`
      - May be outside of FontForge's current capability except through color layers

## License

[OFL-1.1-no-RFN](https://spdx.org/licenses/OFL-1.1-no-RFN.html)
