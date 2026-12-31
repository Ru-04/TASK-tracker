# Task Tracker

## Overview

A small to-do list that shows how much of the list is done. It is plain HTML, CSS and JavaScript with no build step.

## Features

- Add a task
- Mark it done, which moves it to the completed list
- Progress ring with the completion percentage

## Technology stack

HTML, CSS and vanilla JavaScript.

## How it works

`script.js` keeps two counters (total and completed) and updates the DOM directly. Marking a task done removes it from the pending list, adds it to the completed list and redraws the progress ring. Task text is inserted with `textContent`, so anything you type is shown as text and never run as HTML.

## Project structure

```text
index.html    markup
style.css     layout and progress ring
script.js     add, complete and progress logic
```

## Installation and running

```bash
git clone https://github.com/Ru-04/TASK-tracker.git
cd TASK-tracker
```

Open `index.html` in a browser, or serve the folder with VS Code Live Server.

## Testing

There is no test suite in the repository. A DOM-based check added two tasks (one containing HTML markup) and completed one: the markup stayed as plain text, both lists updated and progress read 50%.

## Limitations

- Tasks are lost when the page is reloaded.
- Tasks cannot be edited, deleted or moved back to pending.

## Future improvements

- Save tasks in `localStorage`.
- Add edit and delete.

## Author

GitHub: https://github.com/Ru-04
