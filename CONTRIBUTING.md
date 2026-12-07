# Contributing to amemiya_riya_zenn_data

Please read [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) before opening an issue or
pull request.

This repository holds the articles and books published on
[Zenn](https://zenn.dev), written with Zenn CLI. Articles are Markdown files in
`articles/`, and the text is Japanese.

## Setup

This repository uses [Bun](https://bun.sh).

```sh
bun install
```

## Fixing an article

Fork the repository, create a branch, edit the article, and open a pull
request.

Preview an article locally with:

```sh
npx zenn preview
```

Create a new article or book with:

```sh
make article
make book
```

Put the images of an article in a folder under `images/` named after the
article's slug, which is its file name without `.md`, and reference them with a
relative path.

## Checks

When a pull request is opened or updated,
`.github/workflows/run-textlint.yml` runs textlint on `articles/` and comments
the problems it finds on the pull request. Run it locally with:

```sh
bun run textlint ./articles
```

The textlint rules require the polite form for body text, the plain form for
lists, a maximum sentence length of 150 characters, spaces around inline code,
and no space between half-width and full-width characters.

Code under `src/` is checked and tested with:

```sh
bun run lint
bun test
bun run build
```

`bun run format` rewrites files with Biome.

## Issues

Report a wrong fact, typo, broken link, or broken code in an article with the
Content error form. Name the article and the place in it.

## Pull requests

Target `main` and fill in the pull request template.

## Security

Report vulnerabilities as described in [SECURITY.md](SECURITY.md). Do not open
a public issue for a security problem.
