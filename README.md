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

[Apple IIe]: https://en.wikipedia.org/wiki/Apple_IIe
[Oregon Trail]: https://en.wikipedia.org/wiki/The_Oregon_Trail_(1985_video_game)
[MasterType]: https://en.wikipedia.org/wiki/MasterType
[Brøderbund]: https://en.wikipedia.org/wiki/Broderbund
[TUI]: https://en.wikipedia.org/wiki/Text-based_user_interface

## The Typeface

_Apple II Re-imagined_ is a monospaced, pixelated typeface with 10 pixel bitmap
strikes and available hinting.  The typeface currently consists of 383 glyphs
including:

- 95 basic Latin,
- 53 Latin-1 supplement,
- 128 box drawing glyphs,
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

[ ] Finish making the combining diacritical marks
[ ] Mathematical operators
[ ] More ligature substitutions
    - Emojis: (e.g. `;)` becomes `😉`)
    - Programming: (e.g. `!=` becomes `≠`)
    - Mathematics: (e.g. `^2` becomes `²`)
[ ] Full superscript/subscript support
[ ] Support emoji variation selector (U+FE0F) and color layers
    - e.g. `black_heart_suit` (U+2665) + Variation Selector (U+FE0F) = `♥️`
    - May be outside of FontForge's current capability except through color layers

## License

[OFL-1.1-no-RFN](https://spdx.org/licenses/OFL-1.1-no-RFN.html)
