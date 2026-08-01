# experience/

This folder holds `experience_bank.md` — the single source of truth for every
fact this system is allowed to use in an application. See the top-level
README for why this exists.

## Setup

1. Copy `experience_bank.template.md` to `experience_bank.md` in this folder.
2. Replace every placeholder with your real roles, dates, numbers, and
   bullets. Write reusable bullets in more than one framing per role — that's
   what lets the tailoring workflow pull the right angle per posting.
3. Fill in the "Known gaps" and "Flags" sections honestly. They're not
   optional — they're what stops the system from quietly overclaiming.

`experience_bank.md` is git-ignored (see the repo's `.gitignore`) so your real
career data never gets committed to a fork of this template. Only
`experience_bank.template.md` and this README are tracked.

Update the bank whenever a new role starts, a number becomes known, a claim
gets verified or disproven, or you catch an inconsistency between resume
versions.
