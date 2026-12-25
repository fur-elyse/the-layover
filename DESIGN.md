# Design guide

How The Layover looks, and where to change it. Read this before you add or restyle anything.

## One place for every value

Every colour, text size, corner, line and spacing value is named once, in the `:root` list at the top of the stylesheet in `index.html`. The pages, the drawings and the saved boarding pass all use those names. To change the yellow everywhere, change `--y`.

- Don't write a colour anywhere else. Use `var(--name)`, or add a new name to the list.
- In the script, use `ink('name')` for the saved boarding pass. A canvas can't use `var()`.

To check for strays, run this. It should print only lines from the `:root` list:

```
grep -nE '[^&]#[0-9a-fA-F]{6}' index.html
```

## Colours

| Name | Use it for |
|---|---|
| `--y` | Page tops, highlights, anything done |
| `--ink` | Text, outlines, the main button, the board |
| `--sea` | The bar at the foot of a page, messages |
| `--pink` | The plane's tail, the tag's strap, the sample banner |
| `--mist` | Boxes |
| `--error` | Errors only |
| `--hover`, `--focus` | A button you point at, a field you're typing in |
| `--p1` to `--p10` | Players and resolutions, in order |

## Buttons

There are three kinds, and all of them are the same height with the same corners.

- **Black** (`class="go"`): the main step. Use one for each page.
- **White** (no class): everything else.
- **Underlined** (`class="quiet"`): small or destructive actions, such as **Clear**.

When you point at a black or white button, it fills with teal. On dark backgrounds it fills with yellow. An underlined button only changes its text colour. Start each label with a verb and keep it short.

## Text

- The font is Overpass: extra bold headings, semi-bold buttons, regular text.
- Pick a size from the `--t-` names. Don't type a new one.
- Keep words to a minimum. If the button explains itself, leave the text out.
- Activity names are places, so a button can say "Go to security".

## Layout

- Every page starts with a yellow top: the title, then one short line if it needs one.
- `.stack` puts things in a column. Add `roomy` between the big parts of a page.
- `.row` puts things side by side.
- `.panel` is a box.
- Pages change shape at 760px and 560px. Use those two widths for anything new. The header has one extra step at 345px.

The boarding pass is a drawing of its own, so its sizes stay with it in the stylesheet.
