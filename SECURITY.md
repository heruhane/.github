# Security policy

This page is a short summary of the [security standard](STANDARDS.md#security-standard), which is part of the [heruhane engineering standards](STANDARDS.md). `STANDARDS.md` has the full text, and it is the only document you need to read. GitHub shows this page on any heruhane repository that has no `SECURITY.md` of its own.

## Reporting a vulnerability

- **Report it privately**, not in a public issue, discussion or pull request.
- **Use [private vulnerability reporting](https://github.com/heruhane/.github/security/advisories/new) on `heruhane/.github`**, even if the problem is in another heruhane repository or on a heruhane website.

[Reporting a vulnerability](STANDARDS.md#reporting-a-vulnerability) in the security standard says what to put in a report and what to expect.

## How heruhane protects its work

In every repository that has adopted the security standard:

- **Accounts are protected** with phishing-resistant two-factor authentication (`HST-SEC-1`).
- **Two people can recover everything** (`HST-SEC-2`).
- **Secrets stay out of the repository** (`HST-SEC-3`).
- **Data from outside a program is validated** before anything relies on it (`HST-SEC-4`).
