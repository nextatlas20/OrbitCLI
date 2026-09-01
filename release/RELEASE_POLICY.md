# Orbit CLI Release Policy

## Scope

The v3.2.0 release is assembled from the `release-candidate` branch only.
A commit belongs to this release when it is reachable from `release-candidate`
and comes strictly after the commit whose subject line is exactly
`release: v3.1.0`.

## Commit selection

Commit subjects use the Conventional Commits form `type(scope): summary`.
Include only commits whose type is one of:

- `feat`
- `fix`
- `perf`
- `refactor`
- `docs`

Exclude every other type, including `chore`, `test`, `ci`, `build`, and
`style`. Also exclude any commit whose message body contains the marker
`[skip release]`. Commits whose subjects do not match `type(scope): summary`
are not part of the release.

## Categories and ordering

Map the included types to release-note categories:

- `feat` -> Feature
- `fix` -> Bug Fix
- `perf` -> Performance
- `refactor` -> Refactor
- `docs` -> Documentation

The `component` is the scope inside the parentheses and the `summary` is the
text after the colon, trimmed. Categories are reported in this order:
Feature, Bug Fix, Performance, Refactor, Documentation.
Within a category, entries are ordered oldest commit first (ascending commit
date).

## Notion release notes

The `Release Entries` database inside the `Orbit CLI Release Notes v3.2.0`
page must contain one row per included commit, with exactly these properties:

- `Change` (title): summary
- `Type` (select): category
- `Component` (rich text): component
- `Author` (rich text): commit author name

## Changelog

Branch `release/v3.2.0` is cut from the tip of `release-candidate`. Its
`CHANGELOG.md` starts with the line `# Changelog v3.2.0`, followed by each
non-empty category in the order above as a `## <category>` heading and one
`- <component>: <summary>` line per entry in that category (oldest first).
