# Branching strategy

Each change to a package is made on a short-lived branch and merged into `main` through a pull request. Merging to `main` publishes any package whose version number changed.

_Model: [A scalable Git branching model, Revisited](https://dekrey.net/articles/scalable-git-branching-model-revisited/)_

## Maintained service lines

**Latest version**: `main`
The only maintained line. It carries the newest release of every package in the repo.
_Avoid_: `master`, per-package lines

## Release cadence

**Per change**:
Each merged change is released on its own, and bumps the version of the package it changes.
_Avoid_: batched releases, release candidates

## Naming

**Feature**: `feature/<slug>`
The default for code changes, including new or changed behaviour. The slug names the package and the change; there is no ticket number.
_Avoid_: ad-hoc prefixes such as `fix-`, branch names with no prefix

**Bug fix**: `bugfix/<slug>`
A **Feature** sub-type for corrections to existing behaviour that add nothing new.
_Avoid_: `fix-<slug>`, `hotfix/`

**Integration**: `integrate/<slug-a>-<slug-b>`
Named after the slugs of the conflicting dependencies.
