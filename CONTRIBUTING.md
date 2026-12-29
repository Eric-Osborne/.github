# Contributing

> **Joined the organisation?** Start with [`ONBOARDING.md`](./ONBOARDING.md): two-factor sign-in, bringing your AI helper, and how the work is done.

This is the default contributing guide for every repository under `Eric-Osborne` that has no `CONTRIBUTING.md` of its own.

## Before you contribute

This home was set up for Eric Osborne by a friend, Christopher (drasticstatic on GitHub), beside his own public site and before Eric Osborne was asked. One word from Eric Osborne changes it, hands it over or closes it. It is still finding its fit with what Eric Osborne is doing, and becomes Eric Osborne's only if Eric Osborne takes the keys. Nothing here speaks for Eric Osborne, for any church or for any publisher. Please:

- Never write about Eric Osborne beyond Eric Osborne's own published pages, and name the page. Never retell, review or quote from the book.
- Never make a claim about results, money, health, faith or law, and never add guidance on any substance.
- Never put anyone's personal details, private messages, or family, health, legal or money matters into git here, by
  rule.
- Never put a password, a sign-in code or a key anywhere. Nobody here will ask for one.
- When you're unsure whether wording is right, open an issue and ask first. Only Eric Osborne says anything in Eric Osborne's name.

## How to contribute

1. A small fix (a typo, a broken link) can go straight to a pull request into `main`.
2. For anything larger, open an issue first so it can be talked through.
3. A person with the role merges, **with a merge commit, never a squash**, so every author's credit survives. Helpers
   (AI assistants) open pull requests; they never merge.
4. Public rooms (`*-public`) are written by their syncs only. Change the private source instead.

## Commit messages: Gitmoji

Every commit subject starts with **one gitmoji in its colon form**, then a type, an optional scope, and the subject:

```text
:sparkles: feat(room): the welcome deck is linked from the front page
:bug: fix(sop): SOP-IT-002 points at the right team
:memo: docs(readme): the reading room explained in plain words
```

The twelve the fleet uses, and why the colon form, are in
[GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md). It is warn-only: a commit that doesn't
follow it still lands, with a one-line hint. Run `sh scripts/install-hooks.sh` once per clone for that hint and for the
secret scan. If an AI helped, credit it with one `Co-Authored-By:` line
([the spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)).

## Reporting problems

Security issues go through [`SECURITY.md`](./SECURITY.md), not a public issue. Anything else is welcome as an issue.
