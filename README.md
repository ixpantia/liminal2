# liminal2 <img src="man/figures/logo.png" align="right" height="200" alt="liminal2 logo" />

[![pkgdown](https://github.com/ixpantia/liminal2/actions/workflows/pkgdown.yaml/badge.svg)](https://ixpantia.github.io/liminal2/)

<!-- Describe the new implementation here. -->


## Installation

This project uses [`rv`](https://a2-ai.github.io/rv-docs/) to manage
dependencies.

```sh
rv sync
R CMD INSTALL .
```

### Development

```sh
rv sync
make document
make test
make check
```

`make check` builds the tarball and runs `R CMD check` with `--no-manual`.

Live API calls (the integration tests and
`data-raw/model_comparison.R`) need a Panama key. Copy `.env.example` to
`.env`, fill in `PANAMA_API_KEY`, and keep the file local: `.env` is
gitignored and excluded from the build. An exported
`PANAMA_API_KEY` takes precedence over the file.

## License

MIT (c) 2026 ixpantia.
