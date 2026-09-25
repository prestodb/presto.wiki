## Overview

[Release notes](https://prestodb.io/docs/current/release.html) describe user-impacting changes coming with a specific Presto version.

Every pull request should include its relevant release notes. When creating a pull request, the description section has been pre-populated with instructions to fill in the release notes. Place the release notes at the bottom of the PR description. An empty line separates two sections. Long lines can be wrapped with no leading asterisk (*). For example:

```
== RELEASE NOTES ==
General Changes
* item 1 ... 

Hive Connector Changes
* item 2 ... 
* item 3 ... 
  continue item 3 ... 
```

If release notes are not required for a pull request, add the `NO RELEASE NOTE` tag at the bottom of the PR description:

```
== NO RELEASE NOTE ==
```

When adding release notes or the no-release-note tag, wrap the section with a pair of triple backticks (```). This prevents the list items being markdown-formatted.

## Section naming

Section names should end with *Changes*. For example, *General Changes*, *SPI Changes*.

Section names for connectors should end with *Connector Changes*, for example *Hive Connector Changes*. This provides consistency because some connectors such as *Memory* would be ambiguous without saying *Connector*. 

## Order of sections

Add release notes grouped by sections in the following order of components

- General Changes
- Prestissimo (Native Execution) Changes
- Router Changes
- Security Changes
- JDBC Driver Changes
- Web UI Changes
- [name] Connector Changes
- Verifier Changes
- Resource Groups Changes
- SPI Changes
- Plugin Changes
- Documentation Changes


## Order of changes

Within each section, add release notes in the order of the following categories

- Fixes: line starts with *Fix ...*
- Optimizations: line starts with *Improve ...*
- Additions: line starts with *Add...*
- Replacements: line starts with *Replace...*
- Renames: line starts with *Rename...*
- Deletions: line starts with *Remove...*
- Dependency version updates: line starts with *Upgrade/Downgrade...*
- Deprecation: line starts with *Deprecate...*
- Updates: line starts with *Update...*


## Phrasing

* Use imperative present to describe change. When a change adds configuration, tell if it is a *configuration property* or a *session property*. Describe the functionality first and then the configuration entries:

  ```
  * Add support for grouped execution for queries with no joins or aggregations.
    This can be enabled with the ``grouped_execution_for_eligible_table_scans``
    session property or the
    ``experimental.grouped-execution-for-eligible-table-scans-enabled``
    configuration property.
  ```

* If the *configuration property* or the *session property* is the feature itself and not a part of a bigger feature, start with the property name and what it does.

  ```
  * Add session property ``optimize-top-n-row-number`` and configuration property
    ``optimizer.optimize-top-n-row-number`` to toggle the top N row number
    optimization.
  ```

* If a pull request was created in response to a CVE or other security announcement, link to the CVE in the release note entry. 

  ```
  Security Changes
  * Upgrade Okio to 3.6.0 in response to `CVE-2023-3635 <https://github.com/advisories/GHSA-w33c-445m-f8w7>`_. 
  ```

  However, if the upgrade is not in response to a CVE or other security announcement, a release note isn't needed:

  ```
  == NO RELEASE NOTE ==
  ```

* Whenever possible, link to either existing, or new in your PR, documentation in the release note entry for the PR. See **Formatting** on this page for examples of documentation links in .rst files. 

## Audience

A release note should be understandable to end users of Presto. The audience - who you are writing to in the release note - are not necessarily developers familiar with the Presto codebase, but are more often data engineers and other people who want to _quickly_ understand the change described by the release note. A release note entry should be both concise and understandable to lay people.


## Documentation-only and Test-only Pull Requests

Documentation-only PRs that correct errors of content or formatting, and test-only PRs that change only tests in the Presto CI, should be tagged as 

```
== NO RELEASE NOTE ==
```

Documentation-only PRs that add documentation of a function, connector, or other feature, should be tagged as `Documentation Changes`, as follows:

```
== RELEASE NOTES ==

Documentation Changes
* item 1 ... 
```

Release note entries of new documentation should link to the new documentation. See **Formatting** for cross-reference documentation examples. 

## Formatting

Use verbatim monospace blocks for types, SQL keywords and configuration properties:
```
``TINYINT``
``ORDER BY``
``query-manager.required-workers``
```

Use Sphinx RestructuredText hyperlinking capabilities to cross-reference documentation:
```
:func:`ngrams`
:ref:`qdigest <qdigest_type>`
:ref:`admin/properties:\`\`join-distribution-type\`\``
:ref:`presto_cpp/properties-session:\`\`native_index_lookup_join_split_output\`\``
:ref:`overview/concepts:worker`
:ref:`overview/concepts:data sources`
:doc:`/functions/qdigest`
:issue:`12345`
:pr:`12345`
`Dot Product definition <https://en.wikipedia.org/wiki/Dot_product>`_
`CVE-2023-3635 <https://github.com/advisories/GHSA-w33c-445m-f8w7>`_
```

Note that the link examples use backticks (**`**), and do not use (**'**). 

## The Release Notes PR

A pull request is used to gather and edit the release notes from each PR to create the release notes for each release of Presto. For more information, see [Working with the Presto release notes PR](Working-with-the-Presto-release-notes-PR).