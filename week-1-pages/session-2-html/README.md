# Session 2: Your first web page

Wednesday 9 December 2026. This is our first practical class.

By the end of tonight you will have written three web pages by hand and opened them in your browser.

## What you need open

- Visual Studio Code
- A browser (Chrome or Firefox)
- This folder, downloaded to your computer (see "How to use this repository" on the main page)

## What is in this folder

| Folder or file | What it is |
| --- | --- |
| `preview/` | A preview of the Student Scores Tracker we are building towards. Open `index.html` in your browser. |
| `01-hello-web/` | Exercise 1: your first page |
| `02-about-me/` | Exercise 2: a page about you |
| `03-scores-tracker/` | Exercises 3 and 4: the first pages of the Student Scores Tracker |
| `cheatsheet.md` | The HTML tags we use tonight, on one page |

Exercises 2 and 3 each have a `starter` folder and a `finished` folder. Work in `starter`. Only look at `finished` after you have tried.

## How to open a page

1. In VS Code, choose **File > Open Folder** and open this `session-2-html` folder.
2. Find the `.html` file in the list on the left and click it to edit it.
3. To see it in the browser, find the same file on your computer and double-click it. It opens in your browser.
4. After every change: save in VS Code (Ctrl+S, or Cmd+S on a Mac), then refresh the browser (F5, or Cmd+R on a Mac).

Save, then refresh. You will do this hundreds of times in this course.

## Exercise 1: Hello, web (10 minutes)

Open `01-hello-web/index.html`.

1. Open the file in your browser. What do you see?
2. Change the text inside `<h1>` to your own name. Save and refresh.
3. Add a second paragraph under the first one that says where you are joining from.
4. Change the text inside `<title>`. Where does it show up in the browser?

**You are done when:** your name is the big heading and the browser tab shows your new title.

## Exercise 2: A page about me (15 minutes)

Open `02-about-me/starter/index.html`. Follow the comments in the file. You will add:

1. A main heading with your name
2. A paragraph about what you do
3. A smaller heading, "Why I am taking this course", with a paragraph under it
4. A list of three things you want to build
5. A link to a website you like
6. An image

**You are done when:** your page has two headings, a list, a link you can click, and an image.

## Exercise 3: The students table (15 minutes)

Open `03-scores-tracker/starter/index.html`. This is the first real page of our project.

1. Add a main heading: Student Scores Tracker
2. Complete the table so it has five students, each with three scores
3. Add a heading row so each column has a name

**You are done when:** your table has one heading row and five student rows.

## Exercise 4: The add score form (stretch)

Open `03-scores-tracker/starter/add-score.html`.

1. Complete the form: a student name, an assessment name, a score and a button
2. Add a link on each page so you can move between the two pages

The form will not save anything yet. Making it work is what Weeks 2 to 4 are for.

## Practice for Thursday (not marked)

Take your "about me" page further:

1. Add a second page, `hobbies.html`, and link the two pages to each other
2. Add a table of your weekly schedule, with a column for the day and a column for what you do
3. Add a form that asks a visitor for their name and a message

Bring one question to Friday's class about something that did not work the way you expected.

## If something goes wrong

| What you see | What to check |
| --- | --- |
| The page did not change | Did you save the file? Did you refresh the browser? |
| The whole page is in big bold text | A heading is missing its closing tag, for example `</h1>` |
| The image does not show | Is the file name in `src` spelled exactly like the file, including capital letters? |
| The link does nothing | Does `href` have the full address, starting with `https://`? |
| You see the tags as text | Is the file saved with a name ending in `.html`? |

Mistakes are part of the work. Read what is on the screen, change one thing, save and refresh.
