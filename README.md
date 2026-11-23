<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://dogmatiq.io/res/img/dynamic/repo/dyad/banner/dark.svg">
  <img alt="Dogmatiq dyad" src="https://dogmatiq.io/res/img/dynamic/repo/dyad/banner/light.svg" height="44">
</picture>

A Go module for making deep copies of arbitrary values.

[![API reference](https://dogmatiq.io/res/img/dynamic/repo/dyad/badge/docs.svg)](https://pkg.go.dev/github.com/dogmatiq/dyad)
[![Latest version](https://dogmatiq.io/res/img/dynamic/repo/dyad/badge/semver.svg)](https://github.com/dogmatiq/dyad/releases)
[![Build status](https://dogmatiq.io/res/img/dynamic/repo/dyad/badge/build.svg)](https://github.com/dogmatiq/dyad/actions/workflows/ci.yml)
[![Code coverage](https://dogmatiq.io/res/img/dynamic/repo/dyad/badge/coverage.svg)](https://codecov.io/github/dogmatiq/dyad)

</div>

Dyad makes clones of Go values. It attempts to make all types clonable, or
fallback to predictable (and configurable) behavior when non-clonable types
(such as channels) are encountered.
