# Getting Started

## Get the repository

```bash
git clone https://github.com/dawidolko/dawidolko.git
cd dawidolko
```

There is nothing to install for reading or editing the README.

## Rebuild the project list

The tables under "All projects" are written by a script from [`data/projects.json`](https://github.com/dawidolko/dawidolko/blob/main/data/projects.json). It needs Node.js.

```bash
node scripts/build-readme.mjs
```

`GITHUB_TOKEN` is optional. The script reads the number of stars, which only sets the order of the rows.

## Redraw the pictures

[`scripts/build-art.py`](https://github.com/dawidolko/dawidolko/blob/main/scripts/build-art.py) draws the header, the diagrams and the footer into `img/readme/`, in light and dark versions. It needs Python with `fonttools` and `brotli`, and a folder with the Bricolage Grotesque and Inter fonts.

## Check another repository

```bash
node standard/standard.mjs check <repository>
```

The rules are described in [`standard/README.md`](https://github.com/dawidolko/dawidolko/blob/main/standard/README.md).
