# .github

Organization-wide defaults for [Region of Waterloo Swim Club](https://github.com/rowswimming).

GitHub automatically applies the files below to any repository in the organization that
doesn't provide its own. A repo that needs something different just adds its own copy — these
are defaults, not rules imposed from above.

| File | What it does |
|---|---|
| [`profile/README.md`](profile/README.md) | The organization page shown at github.com/rowswimming |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How work flows through our repos: issue → branch → pull request |
| [`SECURITY.md`](SECURITY.md) | How to report a vulnerability or exposed personal data |
| [`PULL_REQUEST_TEMPLATE.md`](PULL_REQUEST_TEMPLATE.md) | Default pull request description |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | Bug and idea issue forms |

## Changing anything here

These files apply to every repository, so changes go through a pull request and get a review
from someone else — the same as any other change. If something here is wrong, unclear, or
just annoying in practice, open an issue and say so.

## Not here (yet)

Deliberately left out of the first version, so we can adopt them one at a time if and when
they're useful rather than all at once:

- **Automated repository settings.** [SwimBlocks](https://github.com/swimblocks/.github) keeps
  a `settings.yml` and a script that applies it across every repo. That's a good pattern, but
  it makes decisions for all repos at once and is worth discussing on its own.
- **CODEOWNERS.** Automatic review assignment. Useful once it's clear who owns what.
- **Shared CI workflows.** Worth doing when two repos want the same pipeline.
- **Guidance for AI coding agents.** Several of us use them; a shared position on how they
  should work in these repos deserves its own conversation.
