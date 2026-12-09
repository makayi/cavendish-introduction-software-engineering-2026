# HTML cheat sheet

The tags from Session 2, on one page.

## The skeleton of every page

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>The name shown on the browser tab</title>
  </head>
  <body>
    Everything the visitor sees goes here.
  </body>
</html>
```

## How a tag is put together

```html
<a href="https://example.com">Visit the site</a>
```

| Part | In the example | What it does |
| --- | --- | --- |
| Opening tag | `<a ...>` | Starts the element |
| Attribute | `href="https://example.com"` | Extra information about the element |
| Content | `Visit the site` | What the visitor sees |
| Closing tag | `</a>` | Ends the element. Note the `/` |

## Text

| Tag | What it is | Example |
| --- | --- | --- |
| `<h1>` to `<h6>` | Headings, from most to least important | `<h1>Student Scores Tracker</h1>` |
| `<p>` | A paragraph | `<p>Welcome to my page.</p>` |
| `<strong>` | Important text, shown in bold | `<strong>Due Monday</strong>` |
| `<em>` | Emphasised text, shown in italics | `<em>optional</em>` |
| `<br>` | A line break. It has no closing tag | `Line one<br>Line two` |

Use one `<h1>` per page.

## Links and images

```html
<a href="https://developer.mozilla.org">MDN Web Docs</a>
<a href="add-score.html">Add a score</a>
<img src="photo.jpg" alt="A photo of me at graduation">
```

- `href` is where the link goes. It can be a full address or another file in the same folder.
- `src` is the image file. `alt` describes the image for people who cannot see it.
- `<img>` has no closing tag.

## Lists

```html
<ul>
  <li>A bullet point</li>
  <li>Another bullet point</li>
</ul>

<ol>
  <li>Step one</li>
  <li>Step two</li>
</ol>
```

`<ul>` is a bulleted list, `<ol>` is a numbered list, and each item is an `<li>`.

## Tables

```html
<table>
  <thead>
    <tr>
      <th>Student</th>
      <th>Test 1</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Chanda Mwila</td>
      <td>72</td>
    </tr>
  </tbody>
</table>
```

| Tag | What it is |
| --- | --- |
| `<table>` | The whole table |
| `<thead>` | The heading rows |
| `<tbody>` | The data rows |
| `<tr>` | One row |
| `<th>` | A heading cell |
| `<td>` | A data cell |

## Forms

```html
<form>
  <label for="student">Student name</label>
  <input type="text" id="student" name="student">

  <label for="score">Score</label>
  <input type="number" id="score" name="score" min="0" max="100">

  <button type="submit">Save score</button>
</form>
```

- A `<label>` tells the visitor what to type. Its `for` matches the `id` of its input.
- `type` changes what the input accepts: `text`, `number`, `date`, `email`.

## Parts of a page

| Tag | What goes in it |
| --- | --- |
| `<header>` | The top of the page: the site name and navigation |
| `<nav>` | Links to other pages |
| `<main>` | The main content. One per page |
| `<footer>` | The bottom of the page |

## Comments

```html
<!-- A note for people reading the code. The browser ignores it. -->
```

## Learn more

- MDN Web Docs, HTML basics: https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/HTML_basics
- freeCodeCamp, Responsive Web Design: https://www.freecodecamp.org/learn/2022/responsive-web-design/
