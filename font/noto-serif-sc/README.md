# Noto Serif SC (title subset)

`MusicTitles-SemiBold.woff2` is **Noto Serif SC SemiBold** cut down to the
characters in `chars.txt`: the 42 concert titles, composer names and headings on
`/music`. Licensed under the SIL Open Font License 1.1 (see `OFL.txt`).

`src/components/Concerts/catalog.test.mjs` fails when a title needs a character
that is not in `chars.txt`. Add it there, then regenerate from the full font
(`NotoSerifSC-SemiBold.ttf` in the **chanxilu** repo, `mobile/assets/fonts/`):

```bash
uvx --from fonttools --with brotli pyftsubset NotoSerifSC-SemiBold.ttf \
  --text-file=chars.txt --layout-features=vert,vrt2,ccmp,locl \
  --flavor=woff2 --output-file=MusicTitles-SemiBold.woff2
```
