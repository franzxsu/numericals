# Bootleg WolframAlpha

> this is a simple application
> it uses html css js and python with flask for api
> what else do u need to know?

A calculator for numerical methods that shows every step. Side project for CSM316, written by hand from November 2023 to March 2024, without AI.

<p>
  <img src="docs/home.png" width="54%" alt="The start page: a search box and the methods, sorted into prelims, midterms and finals">
  <img src="docs/bisection.png" width="42%" alt="The bisection calculator with a table of all seven steps to the square root of 2">
</p>

## What works

| Method | |
| --- | --- |
| Bisection | works, with a table of all steps |
| Newton-Raphson | works, finds the derivative by itself |
| Matrices | adding and subtracting work in the API, but the page only writes the result to the browser's console |
| Everything else in the menu | not built yet |

## Run it

You need [Python 3](https://www.python.org/downloads/).

1. Download this repo and open a terminal in its folder.
2. Install what it needs:
   ```
   pip install flask flask-cors sympy
   ```
3. Start the API. It runs on port 5000, leave this terminal open:
   ```
   python -m backend.api.main
   ```
4. Open a second terminal in the same folder and start the website:
   ```
   python -m http.server 8000
   ```
5. Open http://localhost:8000 in your browser.

Type functions the way you'd write them, for example `x^2 - 2`.

The API runs what you type as Python code. That's fine on your own computer, but don't put it online like this.

## What is where

| Folder | |
| --- | --- |
| `frontend/` | the pages, plain HTML, CSS and JavaScript |
| `backend/api/receiver/` | takes the requests |
| `backend/api/services/prelims/` | bisection and Newton-Raphson |
| `backend/api/services/midterms/` | the matrix class |
