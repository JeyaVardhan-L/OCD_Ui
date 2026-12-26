# OCD_Ui

A collection of components, footers and themes, each shown with how it was made and the
prompts that made it. The website is not built yet; its plan and design are in
[DESIGN.md](DESIGN.md).

## Licence

Code is under the MIT licence ([LICENSE](LICENSE)). Art and prompts are CC0, free to use
without credit ([LICENSE-ART.md](LICENSE-ART.md)).

## Items

None yet. The first footers are being made from the prompts in
[prompts/batch-1.md](prompts/batch-1.md).

## Layout

```text
items/<slug>/
  item.json    title, type, reuse, source, files, cut-out values
  README.md    how it was made and the prompts
  loop.mp4     web files
  poster.jpg
  sound.m4a
  originals/   big source files, kept out of git
prompts/       templates, lessons and the next batch of ideas
inbox/         new results, before they are filed (kept out of git)
held/          anything that cannot be published (kept out of git)
```

## Adding an item

Put the results in `inbox/`, check them (clean white, nothing appearing partway, a clean
loop, file size), record where every starting picture came from, then make `items/<slug>/`
with the files above and list it here. If a starting picture is not yours or openly
licensed, the item goes in `held/`.

## Later

A separate section on how to make your own avatar. It is not part of the collection yet.
