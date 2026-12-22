# Dubifutil: CSS logical properties and writing-mode mapping

Dubifutil is a one-table cheat sheet for CSS logical properties, where margin-inline: 1rem 2rem sets the inline-start margin, then inline-end.

## Two axes, four edges

The inline axis runs the way text flows within a line. The block axis runs the way lines and paragraphs stack. Each has a start and an end, and the browser resolves those to physical sides from `writing-mode`, `direction` and `text-orientation` on the element.

| Setting | inline-start | block-start |

| horizontal-tb, ltr | left | top |

| horizontal-tb, rtl | right | top |

| vertical-rl, ltr | top | right |

| vertical-lr, ltr | top | left |

## Property names

- Spacing: `margin-inline`, `margin-block`, `padding-inline`, `padding-block`, each with `-start` and `-end` longhands.

- Sizing: `inline-size` and `block-size`, plus `min-` and `max-` forms.

- Offsets: `inset-inline-start`, `inset-block-end`, and the `inset-inline` and `inset-block` shorthands.

- Borders: `border-inline-start`, `border-block`, and corner radii such as `border-start-start-radius`, named block side first, inline side second.

- Keywords: `text-align: start` and `end`; `float: inline-start`.

A shorthand with one value applies it to both ends; with two, the order is start then end. There is no four-value logical form of `margin` or `padding`; those shorthands stay physical.

## Worked example

```
.note {
  max-inline-size: 60ch;
  margin-inline: auto;
  padding-block: 0.75rem;
  padding-inline: 1.5rem 1rem;
  border-inline-start: 4px solid currentColor;
}

.note.tategaki {
  writing-mode: vertical-rl;
  max-block-size: none;
  block-size: auto;
}
```

In an English page, the accent bar sits on the left and the wider padding is beside it. Add `dir="rtl"` and both move to the right with no extra rule. Under `vertical-rl`, the bar moves to the top, the 1.5rem padding is at the top, and `60ch` now limits the height, because the inline size follows the line direction.

## Cascade interaction

A logical property and its physical counterpart that resolve to the same side compete in the normal cascade: the winner is decided by specificity and source order, not by which spelling was used.

```
.box { margin-left: 2rem; }
.box { margin-inline-start: 0; }  /* wins in ltr: later */
```

In a right-to-left context these no longer collide. The first still sets the left edge, while the second now sets the right, so a half-migrated stylesheet can look correct in one language and wrong in another.

## Limits to remember

- Mapping uses the element's own writing mode, not the parent's. A vertical child inside a horizontal parent resolves its margins on its own axes.

- `transform: translateX()`, `box-shadow` offsets and `background-position: left` remain physical; handle right-to-left variants with `:dir(rtl)` or an attribute selector.

- Media queries such as `min-width` describe the viewport physically. Container queries also accept `inline-size`.

- Set direction with the HTML `dir` attribute rather than the CSS property, so that text ordering stays right even when styles fail to load.

To verify a layout, toggle `dir` and `writing-mode` in the inspector and watch which edges move.
