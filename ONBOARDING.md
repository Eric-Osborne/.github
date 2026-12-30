# Welcome to a home set up for Eric Osborne by a friend

*For people joining the organisation, and for the AI helpers who read beside them.*

**Never heard of GitHub? Start with [Opening your gift](OPENING-YOUR-GIFT.md)** ([PDF](OPENING-YOUR-GIFT.pdf)): what has been set up, what would happen,
and the first ten minutes, in plain words. Five minutes, and it asks you for nothing.

## Who is who

- **Eric Osborne** publishes at <https://ericsosborne.com/>. This home is for Eric Osborne, with an owner's seat kept.
  It was set up before Eric Osborne was asked. One word from Eric Osborne changes it, hands it over or closes it. It is still finding its fit with what Eric Osborne is doing, and becomes Eric Osborne's only if Eric Osborne takes the keys. Nothing here speaks for Eric Osborne, for any church or for any publisher.
- **Christopher W** (`@drasticstatic`), with his helpers **Alfred** (Claude Code) and **Littlebird**, is the friend who
  set this home up and keeps these pages. He holds the second key: a spare key, so the place never depends on one person, and
  he is the one to message about any of it.

## If an invitation is ever wanted

None is sent until Eric Osborne asks for one. It would come by email, from GitHub, as an **owner** of `Eric-Osborne`.
Then:

1. Open the email and press the button in it.
2. Make an account with a password only you type. Nobody else ever sees it.
3. **Join**, and the home is under your profile.

**One note on the name.** Eric-Osborne, with a hyphen, is the organization's handle: `ericosborne` was already
taken on GitHub. GitHub keeps people's login names and organisation names in one pool, so pick a different login for yourself.
An owner is whoever holds a key, whatever the login.

An invitation lapses after a week. A lapsed one is simply sent again: one message to Christopher.

## Your first hour

[SOP-COM-001, *New to GitHub: your first hour*](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/COM/SOP-COM-001-new-to-github-your-first-hour.md)
(the universal copy, in the public template it comes from) walks it step by step. In short:

1. Your own account. **You type your own password**; nobody else ever sees it.
2. Two-factor sign-in on: a second step when you sign in, so a password alone is never enough. Keep the recovery codes
   with important papers.
3. Accept the invitation (the email, or the bell icon on GitHub).
4. Open the reading room, [`Eric-Osborne/reading-room`](https://github.com/Eric-Osborne/reading-room), while signed in.

## What is private, what is public

| Public (anyone) | Private (owners, and the readers they name) |
|---|---|
| this `.github` repository: the profile, the decks ([welcome](decks/welcome.marp.pdf), [opening your gift](decks/opening-your-gift.marp.pdf)) | `reading-room`: everything written for this home |
| `Eric-Osborne.github.io`: a friend's index of what he has published, with a door to ericsosborne.com | `proposals`: ideas offered, never asked |
| `brand-assets`: a placeholder mark, and where every picture came from | `ops-standard-operating-procedures`: every procedure |
| `reading-room-public`: the [visitors' front page](https://eric-osborne.github.io/reading-room-public/) | `legal`: a place for paperwork, for the owner and counsel only |
| `ops-standard-operating-procedures-public`: the procedures listed for visitors | `changelog-astro`: where the record of this home is written |
| `changelog-astro-public`: that record, as pages | `.github-private`: the page members see |

The organisation's base permission is **none**: a private repository is read only by owners and the teams given it.
Names of repositories may be public; their contents are not.

## Bring your helper

Any AI helper is welcome here: Claude, ChatGPT, Grok, Littlebird, any of them. It reads what you can, never more.

- **Simplest:** hand it the page. Open a page here, copy it or download its PDF where there is one, and give that to the
  helper you already use.
- **Nothing is set up for you.** No helper has been installed, connected or granted anything in Eric Osborne's name. If a
  helper is ever connected, it is because its person chose to.
- **Later, if ever wanted:** a helper can read the reading room for itself through a read-only, short-lived token in
  your own account ([SOP-IT-002](https://github.com/drasticstatic/my-template/blob/main/sop-template/repo/IT/SOP-IT-002-reading-room-and-helper-access.md), the universal copy in the public template it comes from, says how).
- **Never:** a password, a sign-in code, a recovery code, a bank login, a wallet's seed phrase.
- **About Littlebird:** Christopher is one of [Littlebird's ambassadors](https://drasticstatic.github.io/littlebird-ambassador-public-preview/),
  which is why it is named here. It is one helper among several, and no page here expects anyone to use it.

A good first message: *"Read this page and tell me in five lines what it says. Don't change anything."*

## Be honest with your helper; GitHub keeps only what is meant to be shared

You can talk to your helper openly, the way you'd think out loud with a trusted friend: drafts, doubts, reasons.
**Only what is meant to be shared goes into a repository.** The house rules, the safety checks and your own final
"yes" make sure of that. A helper that isn't sure asks first.

## Credit (it advises, it never blocks)

When an AI helped write a change, the commit ends with one line naming it, for example:

```text
Co-Authored-By: Alfred · ClaudeCodeCLI · Anthropic [<model>]
```

- **No AI helped?** Leave it off; it's recorded as your work.
- The local check only offers a gentle note, and **nobody ever needs `--no-verify`**.
- The form is in [the attribution spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md).

## How the work is done

- Changes arrive by pull request into `main`; a person merges with a merge commit (never a squash, never a helper).
- Commit subjects start with one gitmoji ([GITMOJI.md](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)); `sh scripts/install-hooks.sh` once per clone.
- **Never publish what isn't ours to share:** nothing about Eric Osborne beyond Eric Osborne's own
  published pages, each fact with its page and the day it was read; nobody's private
  messages; nobody's personal, family, health, legal or money matters.
- **No secrets, ever.** Never paste a password or a key into a chat or a file. The secret scan stops one that slips
  through ([The secret scan](https://github.com/drasticstatic/my-template/blob/main/walkthroughs/SECRET-SCAN.md)).
- Asking for a change to any of these pages is still one message to Christopher (SOP-OPS-001). Nothing here is needed for that.

## Who to ask

Christopher, wherever you already talk. On GitHub, an issue on the repository reaches him too.

<details>
<summary><b>For the AI helper reading this</b></summary>

In any repository of Eric-Osborne:

1. Read the repository's `README.md` and this organisation's `CONTRIBUTING.md` first, and `AGENTS.md` where there is one.
2. Work on a branch of your own and open a pull request into `main`. Never merge, never force-push.
3. Read "This home's own rules for words" in `AGENTS.md` before writing a line. When unsure, ask your person first.
4. Never paste, commit or ask for secrets. If the secret scan stops a commit, name the file and the line, never the
   value, and never use `--no-verify`.
5. Credit your work with the line for your tool and model.
6. Explain the change in plain words, and say where to see it.

</details>
