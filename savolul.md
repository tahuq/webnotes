# Savolul: box-sizing sheet for content-box and border-box width

Savolul is a cheat sheet for the CSS box-sizing property, whose initial value is content-box and which is not inherited.

## Two values

| Value | What width measures | Rendered border-box width |

| content-box | the content area only | width + horizontal padding + horizontal borders |

| border-box | content, padding and border together | width |

Height follows the same pattern with the top and bottom edges. Margin is outside both models and is never counted inside `width`.

## Same declarations, different boxes

```
.card {
  width: 300px;
  padding: 20px;
  border: 5px solid;
}

/* content-box:
   content = 300
   border box = 300 + 40 + 10 = 350

   border-box:
   border box = 300
   content = 300 - 40 - 10 = 250 */
```

If the parent is exactly 300px wide, the first version overflows by 50px and the second fits.

## Project-wide reset

```
html {
  box-sizing: border-box;
}
*, *::before, *::after {
  box-sizing: inherit;
}
```

Routing the value through `inherit` lets a third-party widget opt back out by setting `content-box` on its root, and its descendants follow. A flat `* { box-sizing: border-box; }` is shorter but forces each subtree to be overridden element by element. Pseudo-elements need their own selectors because `*` does not match them.

## Properties affected

- `width` and `height`

- `min-width`, `max-width`, `min-height`, `max-height`

- `flex-basis` when it is a length or percentage

So under `border-box`, `max-width: 40rem` caps the outer edge of the border, and the readable text column is narrower than 40rem by the padding and border.

## The floor at zero

A content area cannot be negative. With `width: 30px; padding: 0 25px; box-sizing: border-box;` the padding alone needs 50px. The content width becomes 0 and the box renders 50px wide, larger than the declared value. Borders would push it wider still.

## Percentages

Percentage padding resolves against the containing block's inline size, including `padding-top` and `padding-bottom` in horizontal writing. A child with `width: 100%` and `padding: 5%` therefore spans 110% of its parent under `content-box`, and exactly 100% under `border-box`.

## Checking from script

```
const el = document.querySelector('.card');
el.offsetWidth; // border box: 350 or 300
el.clientWidth; // padding box: 340 or 290
getComputedStyle(el).boxSizing;
```

The numbers assume no scrollbar and no transforms. `offsetWidth` and `clientWidth` are rounded to integers; use `getBoundingClientRect()` when fractions matter, remembering that it reflects transforms.

## Surprises in form controls

Browser default stylesheets already give some controls, such as `select` and checkboxes, border-box sizing, while text inputs and `textarea` normally start as content-box. That is why an input and a select with the same declared width and padding can end up visibly different. Applying the reset above lines them up.
