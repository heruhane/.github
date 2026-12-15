# Contributing to heruhane repositories

This page is a short summary of the [contributing standard](STANDARDS.md#contributing-standard), which is part of the [heruhane engineering standards](STANDARDS.md). `STANDARDS.md` has the full rules, and it is the only document you need to read. GitHub shows this page on any heruhane repository that has no `CONTRIBUTING.md` of its own.

In `heruhane/.github`, and in every repository that has adopted the contributing standard:

- **Every change reaches `main` through a pull request.** Nobody commits directly to `main`, including coding agents, and including small changes such as a typo.
- **Work on a branch** made from an up-to-date `main`, and named for what the change does.
- **Keep each pull request to one change**, and say in it what changes, why, and how it was checked.
- **Merge only once the checks pass.** A branch may be behind `main`, unless it conflicts with `main` or relies on something that changed there. If CI then fails on `main`, fix `main` before merging anything else, apart from a dependency update that merges automatically.

The [contributing standard](STANDARDS.md#contributing-standard) gives each rule in full. [Adopting the standards](STANDARDS.md#adopting-the-standards) says how a repository adopts it.
