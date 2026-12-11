# CSS cheat sheet

The CSS from Session 3, on one page.

## Connecting a stylesheet

Put this line inside the `<head>` of every page that should use the stylesheet:

```html
<link rel="stylesheet" href="styles.css">
```

## How a rule is put together

```css
h1 {
  color: darkblue;
  font-size: 36px;
}
```

| Part | In the example | What it does |
| --- | --- | --- |
| Selector | `h1` | Which elements the rule applies to |
| Property | `color`, `font-size` | What you want to change |
| Value | `darkblue`, `36px` | What you want to change it to |
| Declaration | `color: darkblue;` | One property and its value. It ends with `;` |

The declarations go between `{` and `}`.

## Selectors

| Selector | What it matches | Example |
| --- | --- | --- |
| A tag name | Every element with that tag | `p { ... }` |
| Several tag names | Every element with any of those tags | `th, td { ... }` |
| A class | Every element with that class | `.low { ... }` |

A class is a name you choose. In the HTML you write it without a dot:

```html
<td class="low">45</td>
```

In the CSS you write it with a dot:

```css
.low {
  color: red;
}
```

## Colours

| Way to write a colour | Example |
| --- | --- |
| A name | `red`, `darkblue`, `white`, `lightgray` |
| A hex code | `#14110f`, `#f3f8fe` |

```css
color: darkblue;              /* the colour of the text */
background-color: #f3f8fe;    /* the colour behind it */
```

## Text

| Property | What it changes | Example |
| --- | --- | --- |
| `font-family` | The typeface | `font-family: Arial, sans-serif;` |
| `font-size` | The size of the text | `font-size: 18px;` |
| `font-weight` | How bold the text is | `font-weight: bold;` |
| `text-align` | Left, right or centre | `text-align: center;` |

## Space and borders: the box model

Every element is a box with four layers, from the inside out:

| Layer | What it is | Example |
| --- | --- | --- |
| Content | The text or image | |
| Padding | Space inside the box, around the content | `padding: 10px;` |
| Border | A line around the box | `border: 1px solid black;` |
| Margin | Space outside the box, between it and its neighbours | `margin: 20px;` |

## Tables

```css
table {
  border-collapse: collapse;   /* one line between cells, not two */
}

th, td {
  border: 1px solid black;
  padding: 10px;
}

th {
  background-color: black;
  color: white;
}
```

## Comments

```css
/* A note for people reading the code. The browser ignores it. */
```

## Learn more

- MDN Web Docs, CSS basics: https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/CSS_basics
- MDN Web Docs, colour names: https://developer.mozilla.org/en-US/docs/Web/CSS/named-color
