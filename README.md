<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Vishal. Laravel and PostgreSQL. A field of 2,000 dots with 90 highlighted: the rows one query read before and after I added an index.">
</picture>

I'm building backend skills in Laravel and PostgreSQL, one pull request at a time. The work lives in **[clinic-lab](https://github.com/vishal-curitics/clinic-lab)**, a practice app modelled on a multi-tenant clinic: members, providers and encounters, filled with generated data.

### The dots above

They are one query from clinic-lab: a month of encounters for a single tenant. PostgreSQL was reading 2,000 rows to return 90. A partial index on tenant and service date let it read only those 90.

| | Before | After |
|:--|--:|--:|
| Rows read | 2,000 | 90 |
| Buffers hit | 148 | 69 |
| Execution time | 0.396 ms | 0.128 ms |

<sub>Single runs on a 10,000-row local table. The full query plans are in <a href="https://github.com/vishal-curitics/clinic-lab/blob/main/docs/docs/day-3-explain.md">my notes</a>.</sub>

### Progress so far

- **[Day 1](https://github.com/vishal-curitics/clinic-lab/pull/1): collections and enums.** LINQ queries rewritten as Laravel collections, plus a typed member status with unit tests.
- **[Day 2](https://github.com/vishal-curitics/clinic-lab/pull/2): routing and the service container.** Route constraints, model binding, and middleware that gives each request an ID.
- **[Day 3](https://github.com/vishal-curitics/clinic-lab/pull/3): schema and indexing.** Tenant-scoped tables, a set-based SQL seeder, and the index above.

### Working with

PHP 8 · Laravel · PostgreSQL · PHPUnit · Larastan · Pint
