# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal collection of Markdown cheat sheets ("Read The Fucking Manual"), one file per technology (`typescript.md`, `go.md`, `docker.md`...). There is no code, build, test suite or tooling: the only "product" is the `.md` files.

## Conventions

- **README index:** `README.md` lists every doc file in alphabetical order (`- [Display Name](file.md)`). When adding, renaming or deleting a doc, update that list in the same commit so no link breaks.
- **Doc structure:** each file starts with a `# Title`, then a table of contents of anchor links (`- [Section](#section)`) that matches the order of the `##` sections. Sections with subsections repeat a short linked list of their `###` headings at the top.
- **Headings must be unique** within a file (e.g. `### Class Definition`, not a repeated `### Definition`), so anchors stay stable. After editing headings, check that every `](#anchor)` still matches a heading.
- **Code blocks** always have a language (`typescript`, `go`, `bash`, `json`/`jsonc` when they contain comments, `html`) and are indented with **2 spaces, no hard tabs**, including Go.
- Examples should be valid code; comments in them show the result or the error (`// will output [0 0 45]`, `// error as ...`). `=>` is used in prose and comments to mean "gives / means".
- The user's editor runs markdownlint (MD010 hard tabs, MD024 duplicate headings, MD038 code spans, MD051 link fragments): keep files free of those warnings.

## Git

- Work and commit directly on `main`, then push to `origin` (`github.com:Borny/rtfm`).
- Commit messages are short, plain English, past tense (`Added go`, `Removed the chatGPT file`, `Formatted the typescript file and completed the todos`), with no gitmoji or conventional-commit prefixes.
- Commit only the files related to the task: the user often has unrelated doc edits in progress in the working tree.
