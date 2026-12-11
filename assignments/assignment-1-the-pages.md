# Assignment 1: The pages

| | |
| --- | --- |
| **Set** | Wednesday 9 December 2026 |
| **Due** | Before class on Wednesday 16 December 2026, 18:00 CAT |
| **Weight** | 10% of your final mark |
| **Technology** | HTML and CSS |
| **Hand in** | A pull request in your own GitHub repository, with its link sent through the submissions form |

## What you are building

The pages of the Student Scores Tracker: the screens a teacher would use to see students and their scores, and to add a new score.

The pages do not need to work yet. A button that does nothing is fine. In this assignment you build what the app looks like. In Assignments 3 and 4 you make it work.

You can start Part A and Part B now: we covered HTML on Wednesday 9 December and CSS on Friday 11 December. The hand-in steps use Git and GitHub, which we cover in class on Monday 14 December.

## Part A: The structure (HTML)

Build three pages.

### 1. `index.html`: the list of students

- A main heading with the name of the app
- A table of at least five students, with a heading row and at least three scores for each student
- A link to each of the other two pages

### 2. `add-score.html`: the form to add a score

- A form with these fields, each with a label:
  - Student name
  - Assessment (for example: Test 1)
  - Score, a number from 0 to 100
  - Date
- A button to save the score
- A link to each of the other two pages

### 3. `about.html`: about the app

- A short description of what the app does and who it is for
- A list of at least three features you would like the app to have one day
- A short paragraph about you, the developer
- A link to each of the other two pages

### On every page

- The full page skeleton: `<!DOCTYPE html>`, `<html>`, `<head>` with a `<title>`, and `<body>`
- A `<header>`, a `<nav>` with the links, a `<main>` and a `<footer>`
- One `<h1>`

## Part B: The style (CSS)

- One file, `styles.css`, linked from all three pages
- Your own colours and fonts for the page, the headings and the links
- A styled table: spacing inside the cells, and a heading row that stands out
- A styled form: the fields lined up and the button easy to spot
- The three pages look like they belong to the same app

It does not need to look like the preview from class. Make it your own.

## How to hand it in

We practise these steps together in class on Monday 14 December. You do not need to do them before then.

1. Create a private repository on GitHub called `scores-tracker`.
2. Add your lecturer, `makayi`, as a collaborator.
3. Create a branch called `assignment-1` and do your work there, in small commits.
4. Open a pull request from `assignment-1` into `main`. In the description, say what you built and anything you could not finish.
5. Send the link to your pull request through the [submissions form](https://docs.google.com/forms/d/e/1FAIpQLScN2iQ1TaOM7E8mDHjrMa9-jDOg7-_Y55ZfKSDKTYR_sNySZg/viewform).

## How it is marked

| What I look for | Marks |
| --- | --- |
| It works and does what was asked: three pages, the table, the form, the links and the stylesheet | 50 |
| The code is clear enough for someone else to read: indented, sensible file names, the right tag for the job | 20 |
| Your commits and pull request tell the story of the work | 20 |
| You can explain what you wrote | 10 |
| **Total** | **100** |

## Using AI

In Weeks 1 and 2, use AI as a tutor: ask it to explain, not to write. You must understand, and be able to explain, any code you hand in. I may ask you to walk me through a part of your pages.

## If you get stuck

- Look at the `finished` folders in `week-1-pages/session-2-html` and `week-1-pages/session-3-css`
- Use the `cheatsheet.md` in each of those folders
- Search MDN Web Docs: https://developer.mozilla.org
- Bring your question to class
