# Contributing

Shared guidelines for repositories in the
[Region of Waterloo Swim Club](https://github.com/rowswimming) organization.

We're volunteers with day jobs. These guidelines exist so that work is easy to pick up, easy
to review, and doesn't depend on any one person being available. A repository can override
anything here with its own `CONTRIBUTING.md`.

## The one rule that isn't negotiable

**Never commit personal information.** Our systems touch data about swimmers — many of them
minors — as well as parents, coaches and officials. That means no real names, email
addresses, phone numbers, addresses, dates of birth, registration IDs or member exports in:

- code, configuration, or test fixtures
- example data, screenshots, or documentation
- issue descriptions, comments, or pull request bodies

Use made-up data in examples. If you need realistic test data, make it synthetic or replace
the identifying fields before it goes anywhere near a repository. The same goes for passwords,
API keys and service account files — those belong in a secret manager, never in git.

Once something is committed it is in the history even after you delete it, so it's worth a
second look before pushing. If it happens anyway, see [SECURITY.md](SECURITY.md) — it's a
fixable mistake, not a disaster, as long as it's reported quickly.

## How work flows

1. **Open an issue first.** Describe the problem or the idea. This is where discussion
   happens, and it means the work is visible to everyone else.
2. **Branch off `main`.** Name it after the issue, e.g. `12-fix-registration-export`.
3. **Make the change.** Small changes are easier to review and safer to merge than large ones.
4. **Read the change before it becomes a pull request.** A pull request is a claim that its
   author stands behind the change, so nobody opens one carrying work the author hasn't
   actually read. Run `git diff main...` and read it. This is where debug output, stray
   files, and data or credentials that were never meant to be committed get caught.

   If an **AI coding agent** made the change, the author hasn't seen it yet — so the agent
   stops here, summarises what changed and why, and waits. The author reviews locally, then
   opens the pull request or asks the agent to.
5. **Open a pull request** that says `Closes #12` and explains *why* the change is being made.
   The what is usually visible in the diff; the why usually isn't.
6. **Review.** Ideally, someone other than the author looks at a change. The more heavily
   used the thing being changed, the more important that becomes — a tweak to a script one
   person runs is not the same as a change to registration. For a small club, review is as
   much about spreading knowledge as about catching mistakes.
7. **Merge.** Squash is preferred, so `main` reads as one commit per change.

Working directly on `main` is discouraged, mostly because it skips the review step and makes
changes harder to undo.

## Reviewing

Review is a normal, expected part of the process — not a judgement of the person. Be specific
about what would need to change, and say when something is a preference rather than a problem.

If you're the only person who understands a piece of code, a review is the cheapest way to
stop that being true.

## Practical notes

- **Say why in the commit message.** Six months later, the reason is the part nobody
  remembers.
- **Update the README** in the same change when behaviour a user would notice changes.
- **Tests where they earn their keep.** Anything with real logic, or anything that has broken
  before, deserves one. Not everything needs one.
- **Don't leave secrets in issue attachments** — spreadsheet exports and screenshots are the
  usual culprits.

## Not sure about something?

Open an issue and ask. A question that turns out to be obvious is much cheaper than a change
that has to be undone.
