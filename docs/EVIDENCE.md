# Git Evidence

This file is updated after the Git exercises so the exact commit hashes remain auditable.

## Repository snapshot

```text
Repository: https://github.com/thien2603/food-decision-solution-w07
Main release commit: 4655d19 - Merge pull request #8 from nghiep2405/codex/w07-git-project
Feature branches include:
- codex/w07-git-project
- feature/update-title-a
- feature/update-title-b
- fix/revert-navigation
- feature/update-project-links
- feature/pages-deployment-config
- feature/update-project-report
- feature/finalize-release-evidence
```

## Merge conflict

```text
Starting commit: b68045d
Branch A commit: 4ceaa6c - W07 update home title from branch A
Branch B commit: 3e0db0d - W07 update home title from branch B

Conflict produced by:
git merge --no-ff feature/update-title-b

Git reported:
CONFLICT (content): Merge conflict in site/index.html
Automatic merge failed; fix conflicts and then commit the result.

Resolution:
The final heading keeps "Hôm nay ăn gì ở Sài Gòn?" and the merge is completed
without deleting either parent commit.

Resolution commit: c9c81de - W07 resolve home title merge conflict
```

## Revert

```text
Faulty commit:
f81bf43266b9b9ec45a71ba7614873d32148931e
W07 introduce invalid navigation link for revert exercise

Command:
git revert f81bf43266b9b9ec45a71ba7614873d32148931e

Revert commit:
ff8ca6c02da45bb884df73a490ba0192ad746c7c
Revert "W07 introduce invalid navigation link for revert exercise"

Result:
The invalid missing-home.html link was replaced by the original index.html link.
Both commits remain in the history.
```

## Interface evidence

- `docs/images/home-desktop.png` - desktop home page.
- `docs/images/budget-responsive.png` - responsive budget calculator.

## Pull Request reviews

The available account submitted three meaningful `COMMENTED` review records:

- PR #1: <https://github.com/thien2603/food-decision-solution-w07/pull/1#pullrequestreview-6103802777>
- PR #2: <https://github.com/thien2603/food-decision-solution-w07/pull/2#pullrequestreview-6103802882>
- PR #3: <https://github.com/thien2603/food-decision-solution-w07/pull/3#pullrequestreview-6103802920>

These are documented as same-account self-reviews, not independent team approvals.

## Release

```text
Release tag: v1.0.0
Tagged commit: 4655d19a924b1bc3f9998588073129134725a372
GitHub Pages workflow: .github/workflows/deploy-pages.yml
Published URL: https://thien2603.github.io/food-decision-solution-w07/
```

