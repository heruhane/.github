---
id: DEC-40
title: "The version history is in CHANGELOG.md, and the standards are not published as releases"
date: 2026-12-09
topics: process
holding: "The version history of the standards is in CHANGELOG.md, with one heading for each version and the newest first. A pull request to the standards adds its entry there. The standards are not published as GitHub releases, and their versions are not tagged, for the time being."
amended_by:
superseded_by:
amends: DEC-32
supersedes:
applies:
codified_in: STANDARDS.md, Changing the standards; Version history
---

## 40. The version history is in CHANGELOG.md, and the standards are not published as releases

*Decided 9 December 2026, in standards version 2026-12-09.5.*

**Decided.** The version history moves from a table in `README.md` to a file of its own, [`CHANGELOG.md`](../CHANGELOG.md). Each version has a heading, and its entry is the text below it. The standards are not published as GitHub releases, and their versions are not tagged, for the time being. No rule in a standard changes, and no tool is added.

**Why.** [DEC-32](DEC-32.md) moved the history out of `STANDARDS.md`, to keep that document within its size limit, and set it out as a table in `README.md`. Since then the entries have grown. An entry now names every rule that a version adds, changes or retires, and the longest run to several hundred words. A table cell holds that badly:

- **A cell is one line of text.** It cannot hold a list or a second paragraph, so a long entry is one block.
- **A row has no link of its own.** A heading has, so a decision or a pull request can point at one version's entry.
- **The README is the repository's front page.** Most of it had become the history, which a first-time reader does not need.

`CHANGELOG.md` is also the name that readers and tools expect for this kind of record.

**Why a file, and not GitHub releases.** The owner weighed publishing each version as a release, with the history in its notes. A release gives each version a page, a feed and a notification. But the history is read during adoption: a repository that moves to a newer version reads every entry since its own, and reads again each exception to a rule that an entry names. For that use a file is better:

- **A file is in every clone,** and in every repository that pins this one. Release notes are only on GitHub, and need the network to read.
- **A file changes only through a pull request,** with a diff and a history. Release notes can be edited afterwards by anyone who can write to the repository, with no record of the edit.
- **A file is published by the merge itself.** A release is a second step, which a person can forget or a workflow has to do.
- **Links in an entry are relative,** to sections of the standards and to decisions. They do not resolve in release notes.

So the file is the record. Releases, and tags for each version, can be added later on top of it, with their notes copied from the entry. The owner chose not to add either for the time being.

**What moved.** Every entry is as it was written. Only its container changed, from a row to a heading. Relative links in the entries work unchanged, because `CHANGELOG.md` is in the same folder as `README.md`. The heading "Version history of the standards" stays in `README.md`, with a link, and the heading "Version history" stays in `STANDARDS.md`, so that links to either still arrive somewhere useful.

**How this amends [DEC-32](DEC-32.md), in one respect.** DEC-32 put the history in `README.md`, and recorded that the owner preferred the repository to gain no new document for it. The owner has since chosen the new document. The size limit in DEC-32, as [DEC-35](DEC-35.md) raised it, is unchanged.

Three alternatives were considered:

- **Keeping the table in `README.md`.** Nothing to move. But the entries keep outgrowing it.
- **GitHub releases as the record.** Weighed above.
- **Tags alone, with no releases.** A tag gives each version a name that a repository can pin, and costs little. It is left for later with releases, so that the two are decided together.

This has two costs:

- **Links to a row's place in `README.md` now lead to a pointer,** and the reader follows one more link.
- **An earlier version of `STANDARDS.md` links to the table in the `README.md` of its own commit.** That still works, because a repository that pins an earlier version has that version's README too.

**What checks this.** The reviewer checks that a pull request to the standards adds its entry at the top of `CHANGELOG.md`. Nothing else does.

**Whether any repository already follows it.** This is about this repository's own files. A repository that has adopted the standards changes nothing, apart from where it reads the history.

**Obligations.**

- **Add each version's entry at the top of `CHANGELOG.md`,** under a heading that is the version, and leave the earlier entries as they were written.
- **Name in the entry** the code of each rule that the version adds, changes or retires.
- **Publish no release and make no tag for a version** until a decision says how.
