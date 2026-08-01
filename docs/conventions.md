# Conventions

Naming, language, and formatting rules for this repo. These are enforced by
`CLAUDE.md` and referenced by `skills/resume-tailor/SKILL.md` — this file is
where the detail lives so the others can stay short.

## Honesty

Never invent a number. `[$X]M` with a note to fill in is fine; a fabricated
metric is not. Every keyword added to a resume must attach to something the
user actually did — a keyword without a story gets exposed on the first
screening call.

Facts marked `⚠️ unverified` in the experience bank must be confirmed with the
user before appearing prominently in an application.

## The mirror test

A tailored resume should read like it happens to fit, not like it was
reverse-engineered from the posting. ATS software matches on terms; a human
screener notices phrasing. Keep the job description's language for single
load-bearing terms — the job title, category terms like "go-to-market" or
"KPIs", named tools, named regulations. Rewrite anything distinctive to that
specific posting: its compound lists, its characteristic phrasings, any
verbatim phrase longer than about three words. One matching phrase looks like
coincidence; four looks like a script.

Keep any "core skills" line to roughly 10 items, ordered by what the user is
actually strongest at rather than the order the posting lists things in.
Every item must attach to a role in the experience bank.

## Conditional facts

Some true, verified facts shouldn't appear on every version — team sizes,
budget figures, anything that only matters when the posting asks for it. Add
them when the JD asks for management or budget ownership; leave them out
otherwise. Don't quietly add conditional facts to every version by default —
that's how a resume drifts from what's actually being claimed where.

## Voice

Cover letters and outreach are written using `voice-samples/` as reference.
This is application voice — typically more direct and more argumentative than
a public-content voice (LinkedIn, essays, newsletters), if the user maintains
one separately. When the two would conflict, `voice-samples/` wins for
anything in `applications/`.

## Geography and scope

Define your own scope here before running this system for real — which
locations, remote policies, or company stages are in bounds. Write the rule
down explicitly (e.g. "on-site EU only" or "remote-first, US time zones") so
Claude doesn't have to infer it per application, and update it when a
rejection or a changed preference changes the answer.

## Language

If applying across more than one language, define the switching rule here:
which language for which market, and what changes with it (contact details,
address format, honorifics). Keep the rule in one place rather than
re-deciding it per application.

## Experience-years counting

If early roles (internships, unrelated fields, career changes) shouldn't
count toward a headline "N years" claim, say so explicitly here and name the
role the count starts from. This avoids the count silently drifting between
applications.

## ATS formatting

If the primary resume design uses multi-column layouts, sidebars, tables, or
graphics, it will likely parse badly through applicant tracking systems. For
any ATS submission, produce a single-column plain-text-equivalent version —
don't submit the designed PDF to a system that's going to mangle it.

## File naming

Resumes: `Resume-<Angle>-<Lang>-<YYYY-MM>.pdf`, e.g.
`Resume-Growth-EN-2026-07.pdf`. The name should say what the version is *for*,
not just identify a file.

Voice samples: `Cover-Letter-<Role>-<Company>.md` for full letters,
`Outreach-<Role>-<Company>.md` for short notes. See `voice-samples/README.md`.

Application folders: `applications/<company>-<role>/`, lowercase, hyphenated.

## Where output goes

Tailored materials go in `applications/<company>-<role>/`, never loose in the
repo root. Move the whole folder to `archive/` when the application closes.
