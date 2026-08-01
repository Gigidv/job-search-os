# Repo instructions for Claude Code

This repo is a structured job-search workspace. Claude Code operates inside it under
one rule above all others:

## The one rule

**`experience/experience_bank.md` is the single source of truth.**

Every factual claim that ends up in a tailored resume, cover letter, or fit analysis
must trace back to a line in `experience_bank.md`. If a fact isn't in there, it does
not go into an application — it gets added to the bank first, by the person running
this repo, and only then can it be used.

This exists so the person can see at a glance what Claude is drawing on. No hidden
fact sheets, no facts living only inside a skill or a chat thread.

## Before doing anything else

1. Read `experience/experience_bank.md` (the real one, not the template — if it
   doesn't exist yet or is still the placeholder, stop and ask the user to fill it
   in first; see `experience/README.md`).
2. Read `docs/conventions.md` for naming, language, and formatting rules.
3. Read `voice-samples/README.md` and the samples inside it before drafting anything
   in the user's name. Voice samples are a *reference*, not a template — copy the
   moves, not the sentences.

## Honesty rules (non-negotiable)

- Never invent a number. A placeholder like `[$X]M` with a note to fill in is fine;
  a fabricated metric is not.
- Every keyword added to a resume must attach to something the user actually did.
  A keyword without a story gets exposed on the first screening call.
- Facts marked `⚠️ unverified` in the experience bank must be confirmed with the
  user before they appear prominently in an application.
- Don't mirror the job description. See "The mirror test" in
  `skills/resume-tailor/SKILL.md` — a tailored resume should read like it happens
  to fit, not like it was reverse-engineered from the posting.

## Where output goes

Tailored materials go in `applications/<company>-<role>/`, using the pattern in
`applications/_template/`. Never loose in the repo root. Move a folder to
`archive/` when the application closes.

## Voice

Two separate registers exist by design, and they are not interchangeable:

- **Public-content voice** (LinkedIn posts, essays, newsletters) — not part of this
  repo. If the user has a separate voice profile or skill for that, it does not
  apply here.
- **Application voice** (`voice-samples/`) — cover letters, outreach, application-
  form answers. More direct, more argumentative, less performed than public
  content. This is the voice this repo writes in. When the two would conflict,
  `voice-samples/` wins for anything in `applications/`.

## Privacy

`experience/experience_bank.md`, everything under `resumes/` except a README, and
everything under `applications/` except `_template/` are git-ignored (see
`.gitignore`). That's deliberate — this repo is a public template, and a fork
should never accidentally commit the user's real career data. Don't remove those
ignore rules without the user explicitly asking.
