# How to contribute

You'll need a copy of `pixi` and `git` in your machine. Then:

1. Clone this repo to disk.
2. `pixi run -e test-py314 test` to run the tests. Choose another supported Python version with `test-py310`, `test-py311`, `test-py312`, or `test-py313`.
3. `pixi run -e docs docs` to build the docs and `pixi run -e docs serve` to serve them in your browser.
4. Stage your changes, then run `pixi run -e test-py314 pre-commit run --all-files` for linting, formatting, and the other repository checks. The final hook checks for unstaged changes, including any fixes made by earlier hooks.
