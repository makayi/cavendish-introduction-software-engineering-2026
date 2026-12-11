# Session 3: Making it look good

Friday 11 December 2026. HTML gave our pages structure. Tonight CSS gives them a look.

By the end of tonight you will have styled a page about you and the first page of the Student Scores Tracker.

## What you need open

- Visual Studio Code
- A browser (Chrome or Firefox), or the preview inside VS Code
- This folder, downloaded to your computer

If you downloaded the course materials before today, download them again to get this folder. On the course page on GitHub, click the green **Code** button, choose **Download ZIP**, and unzip it.

## What is in this folder

| Folder or file | What it is |
| --- | --- |
| `00-demos/` | The examples from the first half of the class: the same page without and with a stylesheet, and buttons and boxes with different looks |
| `01-first-styles/` | Exercise 1: connect a stylesheet and write your first rules |
| `02-style-about-me/` | Exercise 2: style a page about you |
| `03-style-the-tracker/` | Exercises 3 and 4: style the Student Scores Tracker |
| `cheatsheet.md` | The CSS we use tonight, on one page |

Each exercise has a `starter` folder and a `finished` folder. Work in `starter`. Only look at `finished` after you have tried.

## The loop

1. Change the `.css` file in VS Code.
2. Save (Ctrl+S, or Cmd+S on a Mac).
3. Refresh the browser (F5, or Cmd+R on a Mac).

It is the same loop as Wednesday. The only difference is which file you are changing.

## Exercise 1: Your first styles (10 minutes)

Open the `01-first-styles/starter` folder. It has two files: `index.html` and `styles.css`.

1. Open `index.html` in your browser. It is plain: black text on white.
2. In `index.html`, find the comment inside `<head>` and add this line under it:
   `<link rel="stylesheet" href="styles.css">`
3. Save and refresh. The heading changes colour. The page and the stylesheet are now connected.
4. In `styles.css`, change the colour of the heading to a colour you like.
5. Add a rule that makes the paragraphs bigger: `font-size: 20px;`

**You are done when:** your heading has your colour and your paragraphs are bigger.

## Exercise 2: Style a page about you (15 minutes)

Open `02-style-about-me/starter`. You can use the `index.html` in that folder, or copy in your own page from Wednesday.

Follow the comments in `styles.css`. You will:

1. Give the whole page a font, a background colour and some space around the edge
2. Style the main heading
3. Style the smaller headings
4. Change the colour of the link
5. Use a class to make one paragraph stand out

**You are done when:** your page has your own colours and font, and one paragraph that stands out from the rest.

## Exercise 3: Style the students table (15 minutes)

Open `03-style-the-tracker/starter`. This is the tracker page from Wednesday, with a stylesheet already connected.

Follow the comments in `styles.css`. You will:

1. Give the page a font and a background colour
2. Draw lines around the cells of the table
3. Add space inside each cell
4. Make the heading row stand out
5. Use the `low` class to show scores below 50 in red

**You are done when:** your table has lines, space inside the cells, a heading row that stands out and low scores in red.

## Exercise 4: Style the form (stretch)

In the same folder, open `add-score.html`. It uses the same `styles.css`.

1. Make the labels bold
2. Give the input boxes some space inside them
3. Style the button: a background colour, a text colour and some space inside

One stylesheet now styles two pages. That is why we keep CSS in its own file.

## Practice for the weekend (not marked)

1. Change the colours of your tracker until you like them. Try a colour picker: search for "colour picker" in your browser.
2. Add a third page, `about.html`, to the tracker and link the same `styles.css` to it.
3. Make the row for the top student stand out, using a class of your own.

This is the start of Assignment 1. The more you do now, the less you have left.

## If something goes wrong

| What you see | What to check |
| --- | --- |
| Nothing changed at all | Is the `<link>` line inside `<head>`? Is the file name in `href` spelled exactly like the file? |
| One rule is not working | Is there a `;` at the end of every line inside the `{ }`? Did you close the `}`? |
| Everything after one rule stopped working | A `}` is missing above it |
| A class is not working | In CSS a class starts with a dot: `.low`. In HTML it has no dot: `class="low"` |
| The colour did not change | Check the spelling: it is `color`, the American way |
| The page did not update | Did you save the `.css` file? Did you refresh the browser? |
