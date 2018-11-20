## Overview

[Release notes](https://prestodb.io/docs/current/release.html) describe user-impacting changes coming with a specific Presto version.

## Order of sections

- General
- Security
- JDBC
- Web UI
- Connectors
- Verifier
- Resource Groups
- SPI

## Order of changes

- Fixes: line starts with *Fix ...*
- Optimizations: line starts with *Improve ...*
- Additions: line starts with *Add...*

## Phrasing

Use imperative present to describe change. When a change adds configuration, tell if it is a *configuration property* or a *session property*. Describe the functionality first and then the configuration entries:

```
* Add session property ``optimize-top-n-row-number`` and configuration property
  ``optimizer.optimize-top-n-row-number`` to toggle the top N row number
  optimization.
```

## Formatting

Use verbatim monospace blocks for types, SQL keywords and configuration properties:
```
``TINYINT``
``ORDER BY``
``query-manager.required-workers``
```

Use Sphinx RestructuredText hyperlinking capabilities to cross-reference documentation:
```
:func:`ngrams``
:ref:`qdigest <qdigest_type>`
:doc:`/functions/qdigest`
```

