---
id: DEC-29
title: "The standards are written in plain English, for a reader at CEFR level C1"
date: 2026-12-01
topics: process
holding: "STANDARDS.md is written in plain English, for a reader who has learned English to CEFR level C1. The rewrite changed no rule, tool or number, and kept every heading and the words in bold that begin each rule. Later changes to the document are written in the same way."
amended_by:
superseded_by:
amends: DEC-4
supersedes:
applies:
codified_in: STANDARDS.md, Adopting the standards
---

## 29. The standards are written in plain English, for a reader at CEFR level C1

*Decided 1 December 2026, in standards version 2026-12-01.2.*

**Decided.** [`STANDARDS.md`](../STANDARDS.md) is rewritten in plain English. It is written for a reader who has learned English to level C1 of the Common European Framework of Reference for Languages (CEFR). No rule, tool or number changes.

The document had grown to about 9,600 words. The owner was concerned that it was becoming too long and too complicated for projects to follow. Its words were already mostly plain. The difficulty was in its sentences. Leaving out the tables and the version history, about 15% of them were longer than 25 words, and many of those joined three or four conditions together. A reader had to keep all of them in mind to know what a rule asks. That is hard for anyone, and harder for someone reading in a second language. The [accessibility standard](../STANDARDS.md#accessibility-standard) already asks for plain language in documentation, in its rule "Write to be read". This decision applies that rule to the standards themselves.

**What changed.**

- **Long sentences are split.** About 4% of sentences are now longer than 25 words. A few long sentences are kept, where splitting one would have settled a question that the original left open.
- **A rule with several parts is a list.** Examples are the changes a person should read, in the review standard, and the parts of a release, in the release standard.
- **Idioms are replaced with plain words.** For example, "drift apart unnoticed" is now "become different without anyone noticing". "The moment it is public" is now "as soon as it is public".
- **The "Checked by" lines have no brackets.** Each still names what checks the standard, and then says in sentences what it checks, as in "The reviewer checks the rest". Each is still one line at the end of its standard.
- **Two terms are explained**: a version pin, and prose.

**What did not change.**

- **The rules.** Every rule, tool, file name, command and number is the same. "Should" is used exactly where it was, because it marks a default.
- **The headings.** Other documents link to them.
- **The words in bold that begin each rule.** Until this version an exception cited a rule by these words ([DEC-28](DEC-28.md)), and exceptions recorded that way stay valid. So they work as the rule's name. A few of them use an idiom, such as "Let CI make the final call" and "Don't live with flaky tests". They are kept as names, and the sentences after each one say what the rule asks.
- **Sentences that were already short and plain.**
- **The earlier entries in the version history**, which are left as they were written, as [DEC-27](DEC-27.md) left them. [DEC-32](DEC-32.md) moves them to their own file. The decisions are not rewritten either.

**The rewrite does not make the document shorter.** By itself it made the document about 4% longer, from about 9,600 words to about 10,000. A short sentence often has to repeat a subject that a long sentence gives once. The length comes from the number of rules. Removing a rule would change what a repository must do. That is a different decision, and this one does not make it. The other decisions of this version change the size again. [DEC-30](DEC-30.md) and [DEC-31](DEC-31.md) add text. [DEC-32](DEC-32.md) sets a size limit for the document, and moves the version history to its own file to meet it.

Two alternatives were considered:

- **A second, simplified text of the whole document, beside the full one.** It would be easier to read. But two full texts can become different, with nothing to say which is right. [DEC-26](DEC-26.md) rejected keeping the full contributing rules in two documents for the same reason.
- **Changing the opening words in bold that use an idiom.** They would be plainer, but every exception that cites one would then name a rule that no longer exists under that name. This can be done later, because [DEC-30](DEC-30.md) gives each rule a code.

**How the rewrite was checked.** A script compared the two versions, standard by standard. The headings, the words in bold, the code, the link targets and the numbers are the same, apart from what the other decisions of this version add, and "should" appears in the same rules. Two reviewers that had not seen the rewrite being made then compared every rule in both versions. They found no rule added, removed, strengthened or weakened. They found about thirty places where the new wording changed a shade of meaning or made a reference less clear, and those were corrected, often by going back to the original sentence. The one table cell that changed, for React, was checked against [DEC-7](DEC-7.md).

**How this amends [DEC-4](DEC-4.md).** The list of what a pull request to the standards does, in [Adopting the standards](../STANDARDS.md#adopting-the-standards), gains one item: the pull request writes its changes in plain English.

**Obligations.**

- **Write later changes in the same plain English.** Keep most sentences to 25 words or fewer, put a rule with several parts in a list, and use plain words in place of idioms. The reviewer of the pull request checks this. No tool does.
