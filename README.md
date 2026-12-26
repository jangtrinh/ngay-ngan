# Ngay Ngan

Ngay Ngan is a sans serif drawn for Vietnamese first. The name is Vietnamese, *ngay ngắn*: neat, everything in its place.

![Ngay Ngan, upright and italic, in nine weights](documentation/specimen.png)

Most typefaces add Vietnamese at the end, when the letters are finished and the marks have to fit in the room that is left. Here the marks came first. Line height, the room above the capitals and the space between letters were set for words like *Nguyễn*, *đường* and *ngẩng*.

- **Two marks on one letter.** Beside the circumflex, the grave stands on the left and the acute and the hook on the right. The tilde stands above.
- **The horn of ơ and ư** grows out of the letter as part of the stroke.
- **Kerning looks at the marks**, so *Tĩnh*, *Vĩnh* and *đĩa* do not collide.
- **Squared bowls and cut joints.** Arches leave the stem with a short diagonal cut, which keeps the joints open at small sizes.
- **Figures of one width** by default, so columns and prices line up. Proportional figures are in `pnum`.

## What is in it

- One axis, weight, from 100 to 900, upright and italic. The italic leans 10 degrees and keeps the widths of the upright.
- 687 characters: Vietnamese, and the Latin alphabets of Europe and Turkey (Google Fonts Latin Core).
- Fractions, superiors and inferiors, a slashed zero, forms for capitals, local forms for Romanian, Moldavian, Catalan and Turkish.

## Build the fonts

You need Python 3.11.

```
python3 -m venv env
. env/bin/activate
pip install -r requirements.txt
gftools builder sources/config.yaml
```

The fonts appear in `fonts/`.

When you change the sources, delete `sources/instance_ufos` before you build again. The builder reuses it, and the static fonts then keep the old drawings.

## Sources

The UFO files in `sources/` are the sources of this typeface. Every change is made in them: nine drawings for the upright, nine for the italic. Accented letters are built from a letter and its marks, and the marks sit on anchors.

## How it was made

Ngay Ngan was made with an AI tool. JANG set the goal, chose the direction, and judged and approved the letters. Claude Code, by Anthropic, wrote scripts that placed the points of every outline from measurements. No outline was traced or copied from another typeface, and no image generator was used. Those scripts made the first versions and are not part of this repository. The UFO files replace them.

## Known limits

- The lightest and the heaviest weights are for large sizes. Below 14 px on an ordinary screen, *ẵ* and *ẫ* are hard to tell apart. At 16 px, ₩ fills in at weights 800 and 900.
- The fonts have been tested on macOS. They have not been tested on Windows or in print yet.

## Changelog

**December 2026. Version 1.300**
- 0, 3, 5, 6, 8, 9 and B are a little wider and more open. The other figures and the signs for money take the same new width, so text set with figures runs slightly longer.
- The horn of ơ and ư is drawn again: narrower from weight 600 up, and bent the same way on ư as on ơ in the light weights.
- Superior, inferior and fraction figures follow the new figures.
- New: superior and inferior plus and minus (10⁻⁶, m·s⁻¹, Na⁺), also through the sups, subs and sinf features.

**December 2026. Version 1.200**
- First version built from UFO sources in this repository.
- Hook, tilde, circumflex, breve and the horn of ơ and ư are heavier, and grow with the weight of the letters.
- The acute and the grave stand higher and closer beside the circumflex, so that *đầu* and *tiền* stay whole in the bold weights.
- Lighter diagonals in K, R, k, x, y, X, 2, 4 and 7. New drawings of m, of & and of the curly quotes. Capitals and figures of the lightest and heaviest weights were drawn again.
- From weight 500 up: deeper notches in v, w, y, V and W, a thicker bar in H, lighter arms in Y.
- More room after ơ and ư in the bold weights (*người*, *mới*, *chưa*). *VO* and *OV* are spaced alike.

Versions 1.0 and 1.1 appeared in [design-os-brand](https://github.com/jangtrinh/design-os-brand).

## Credits

Design: JANG. Drawing code and checks: Claude Code, by Anthropic, under JANG's direction.

## Licence

This Font Software is licensed under the SIL Open Font License, Version 1.1. This license is in this repo, [OFL.txt](OFL.txt), and is also available with a FAQ at: <https://openfontlicense.org>.
