# Project and design brief

## The project

OCD_Ui is a public collection of components, footers and themes. People see each one
working, copy it, and learn how it was made, including the exact prompts.

- Each item gets its own page: live preview on a light and a dark background, download,
  code to copy, the prompts and what to attach, how it was made, licence and source.
- Code is MIT. Art and prompts are CC0.
- Only work that is ours or openly licensed is offered for reuse. The source of every
  picture is recorded, and pieces made with Gemini say so.
- A guide to making your own avatar comes later. No personal likeness, personal logo,
  phone number or email is part of the collection.
- Default stack: Astro on GitHub Pages, at https://github.com/JeyaVardhan-L/OCD_Ui.
  The domain is not decided.
- Gemini is only needed for new art, so footers are generated first.

## The reference

[Chande Bootcamp 2026](https://chandebootcamp.com/), design by Kaixa, built with Lumen
Studio ([Awwwards Site of the Day](https://www.awwwards.com/sites/chande-bootcamp-2026)).
It was studied from a 6 second screen recording and the live site on 2026-12-27.

We follow its layout, colour, type and motion. We do not use its name, logo, photographs,
3D lettering, butterflies, wording or code. The site footer should credit it as the
inspiration.

In one line: flat blocks of cream, near-black and green that meet edge to edge, very heavy
condensed capitals, one lime accent, and pages that shrink into a stack of cards when you
move between them.

## Colour

From the reference's own CSS variables:

| Token | Value | Used for |
|---|---|---|
| `--ink` | `#0f1513` | page backdrop, header gap |
| `--panel` | `#1b2625` | dark blocks, first nav tab |
| `--green` | `#245535` | second nav tab, green blocks, text on cream |
| `--lime` | `#68f12b` | menu button, progress, active states |
| `--cream` | `#f4f3eb` | light blocks and paper |

Also seen: `#f5f0e3` behind the name block, `#000` and `#121212` panels, `#dad0a7` sand for
small labels on dark. The tile field runs through lime, deep green `#0b6a28`, pale
`#d5ddb2` and black (sampled from the recording, so approximate).

## Type

| Role | Face | Setting |
|---|---|---|
| Headlines, nav, body | Phudu 500 to 700 (open licence) | capitals, headline line height 0.8, letter spacing -0.04em |
| Small labels | Geist Mono 500 (open licence) | 10.5 to 12px capitals, often in `[ BRACKETS ]` |

Numbering is part of the look: `01`, `02`, `002`, `(©26)`. Small text in the reference is
10.5 to 12px, which is too small to read comfortably. We start body text at 14px.

## Layout

- Header 80px high: cream name block with city and clock, a dark gap that fills with lime
  as you scroll, numbered nav tabs in two different darks, a square lime menu button.
- Home screen: four blocks. Picture top left, a strip of alternating cream and lime
  capsules under it, the headline bottom left on cream. On the right, a short text low in
  a black block, then the tile field.
- Gallery: a full-screen cream canvas with faint contour lines that you pan and scroll.
  Pictures with perforated stamp edges and soft shadows, at several sizes, fainter when
  further back.
- Long page: large capital statements on black with small pill shapes inside the lines,
  two-column blocks with mono text, bands of tiles between sections, a stack of tonal
  green to sand stripes near the end.
- Footer: a dense list of names, a very large mark, two wide buttons (lime square plus
  label), link columns under mono headings, the tile field in one corner.
- Phone: header keeps name, clock and menu button. Cards go two across. The menu is a full
  dark screen with large capital links and a two-cell row at the bottom.
- Corners are square. Only the page cards in a transition are rounded.

## Motion

- Page change, about 1 to 1.5 s: the current page shrinks into a card, the next section
  waits behind it as a stack with a label bar (`GALLERY 002`), then slides up and grows to
  full screen. The header leaves and returns.
- Tile field: square tiles whose colour bands step up and down by column.
- Capsule strip: scrolls sideways.
- Gallery: depth parallax, pictures fading in, a small creature flying past.

All of it stops or becomes a plain cut with reduced motion.

## How it maps to OCD_Ui

| Reference | Ours |
|---|---|
| 3D lettering in a meadow | an original footer of ours running live |
| Gallery and About tabs | Footers, Components, Themes |
| Team portrait cards | item cards, numbered |
| Stamp canvas of photos | showcase of items, with a plain filtered grid beside it |
| Event story page | how an item was made |
| Sponsor buttons | copy code, download |

The reference has no page like our item page, so we design it in the same language: square
blocks, a large live preview, code in Geist Mono with a copy button.

Recommended departures: no loading screen, and a grid view as well as the canvas, because
a library has to be quick to browse and usable by keyboard.

This brief wins over general style defaults where they differ, for example capital
headlines and looping motion.

## Still open

- Whether "themes" means downloadable colour and type sets or something else.
- The domain.
