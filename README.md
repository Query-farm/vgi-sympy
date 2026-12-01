<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Symbolic Math & CAS — Simplify, Solve, Differentiate & Integrate in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-sympy/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-sympy/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-sympy/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-sympy?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/sympy/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-sympy</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **symbolic mathematics** — a
small computer-algebra system (CAS) — into DuckDB/SQL. Simplify, expand, factor,
differentiate, integrate, solve, evaluate, render to LaTeX, and test symbolic
equality, all as plain SQL scalar functions, backed by
[SymPy](https://www.sympy.org/) (BSD-3-Clause).

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/sympy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'sympy' AS sympy (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-sympy@v0.5.0 vgi-sympy-worker'
);

-- Simplify a Pythagorean trig identity to 1.
SELECT sympy.main.simplify('sin(x)**2 + cos(x)**2');

-- Expand a squared binomial into a flat polynomial.
SELECT sympy.main.expand('(x + 1)**2');

-- Factor a difference of squares into a product.
SELECT sympy.main.factor('x**2 - 1');
```

## Documentation

- **[Orchard: Symbolic Math & CAS — Simplify, Solve, Differentiate & Integrate](https://query.farm/products/orchard/connectors/sympy/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/sympy/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```bash
make test       # unit tests + SQL tests
make test-unit  # unit + scalar tests
make test-sql   # haybarn-unittest SQL E2E
make lint       # static checks (ruff)
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
