# Security Policy

## Reporting a problem

Report security issues **privately**, not in a public issue.

Use GitHub's [private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
on the affected repository — the **Security** tab, then *Report a vulnerability*. If that
isn't available to you, contact a club technical volunteer directly.

Please don't open a public issue describing the problem, because the issue itself then tells
everyone how to exploit it.

## Exposed personal information

Our repositories relate to systems holding information about swimmers — **many of whom are
minors** — as well as parents, coaches and officials.

If you find any of the following in a repository, report it the same private way:

- real names, email addresses, phone numbers, addresses or dates of birth
- registration or membership identifiers
- exported member, meet entry, or officials lists
- credentials of any kind: passwords, API keys, tokens, service account files, session cookies

**Report it rather than quietly deleting it.** Deleting a file does not remove it from git
history, and it does not un-share anything that was already published. Someone needs to
decide whether the history has to be rewritten and whether any credential must be rotated —
and that decision is much easier when made early.

Reporting an accidental commit will not get anyone in trouble. It is a normal mistake, and
catching it quickly is the whole point.

## What to expect

We're volunteers, so response times depend on who is available. Reports involving exposed
personal data or live credentials get looked at first.
