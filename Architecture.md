# Architecture

One README, a few data files and two scripts. GitHub shows the README on the profile, and GitHub Pages turns the same file into [portfolio.dawidolko.pl](https://portfolio.dawidolko.pl/) with Jekyll.

## Folder structure

```text
README.md            the profile page
skribly.md           a page about the Skribly ecosystem
data/                projects.json and selected-work.json, the source of the project lists
scripts/             build-readme.mjs and build-art.py
img/                 pictures: header, diagrams, logos of projects, companies and tools
standard/            the shared standard of the other repositories, with its checker and tests
_config.yml, _layouts/, _includes/, _sass/, _data/   the Jekyll site
a11y/, support/      accessibility panel and support button of the site
.github/workflows/   projects.yml
```

## From data to the page

```mermaid
flowchart LR
  D[data/projects.json] --> S[scripts/build-readme.mjs]
  S --> R[README.md]
  R --> G[Profile on GitHub]
  R --> J[Jekyll on GitHub Pages] --> W[portfolio.dawidolko.pl]
```

![The Skribly ecosystem: three apps (Tracker, Agent 1.2.0 and agent-skills 0.5.0), the platform (ID, Hub, API and Feedback), the base (Core, UI, Docs and the Newsletter) and the five people who build it](https://raw.githubusercontent.com/dawidolko/dawidolko/main/img/readme/ecosystem-light.svg)

## Key decisions

- **HTML tables in the README.** Jekyll leaves Markdown inside `<details>` as plain text, so the project tables are written as HTML and look the same in both places.
- **Words drawn as outlines.** GitHub serves pictures without web fonts, so the text in the header and the diagrams is turned into paths.
- **Light and dark versions.** The README picks the picture that fits the reader's theme.
