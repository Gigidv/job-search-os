# Job Search OS

A structured, Claude-Code-native system for running a job search: one place
for verified facts, a repeatable way to tailor a resume to a specific
posting, and a folder pattern that keeps every application self-contained.
Fork it, fill in your own facts, and run it locally — nothing here talks to
any external service beyond whatever you point Claude Code's tools at
yourself.

## The problem

A job search generates a lot of loosely related documents fast: half a dozen
resume versions, a cover letter per application, notes on what a recruiter
said on a call, a running sense of which numbers are safe to use and which
are exaggerated. Left unmanaged, this produces three specific failure modes.

**Facts drift.** A number gets rounded up on one resume, copied into a cover
letter, and now two documents disagree with each other in a way a screening
call will surface. **Tailoring becomes manual and inconsistent.** Every
application starts from a blank read of the posting instead of a repeatable
process, so quality depends on how much energy is left for the fifteenth
application, not the first. **Applications bleed into each other.** Notes,
drafts, and job descriptions pile up loose in one folder until it's unclear
which draft belongs to which posting.

This repo is a structural fix for all three: one source of truth for facts,
a fixed workflow for tailoring, and one folder per application.

## Core design principles

**One source of truth.** `experience/experience_bank.md` is the only place
verified facts live. Every claim that ends up in a resume, cover letter, or
fit analysis has to trace back to a line in that file — if a fact isn't
there, it doesn't go into an application until it's added there first. This
is what keeps two documents from quietly disagreeing with each other, and it
means you can audit at a glance what any generated output is drawing on
instead of trusting that a model remembered correctly.

**Separate voice registers per output type.** Writing for a recruiter is not
the same task as writing a LinkedIn post, even for the same person. This
repo treats `voice-samples/` — real cover letters and outreach notes you've
actually sent — as the reference for anything written in your name for an
application, and keeps that explicitly separate from any public-content
voice guidance you might maintain elsewhere. When they'd conflict,
`voice-samples/` wins inside `applications/`.

**Per-application isolation.** Every live application gets its own folder
under `applications/<company>-<role>/`, holding the posting, the fit
analysis, the tailored letter, and its status. Nothing application-specific
sits loose in the repo root. When an application closes, the whole folder
moves to `archive/` — closed, not deleted, because a strong edit or a
recurring rejection pattern is worth keeping.

## Folder structure

```
job-search-os/
├── CLAUDE.md                        — repo-level instructions for Claude Code
├── docs/
│   └── conventions.md               — naming, language, voice, and ATS rules
├── experience/
│   ├── experience_bank.template.md  — schema + fictional filled example
│   └── experience_bank.md           — your real facts (git-ignored, you create this)
├── voice-samples/                   — cover letters/outreach you've actually sent, as voice reference
├── resumes/                         — your resume/CV files (git-ignored)
├── applications/
│   ├── _template/                   — the per-application folder pattern
│   └── <company>-<role>/            — one folder per live application (git-ignored)
├── archive/                         — closed applications, moved whole from applications/
└── skills/
    └── resume-tailor/
        └── SKILL.md                 — the tailoring workflow, as a Claude Code skill
```

## Quickstart

**1. Fork this repo** and clone it locally. Open it with Claude Code — it
will read `CLAUDE.md` and follow the rules there automatically.

**2. Fill in `experience/experience_bank.md`.** Copy
`experience/experience_bank.template.md` to `experience_bank.md` in the same
folder and replace every placeholder with your real roles, dates, numbers,
and reusable bullets. This step is the one that matters most — everything
else in the repo depends on this file being accurate and honest, including
what it admits it doesn't have (see the template's "Known gaps" section).

**3. Add voice samples.** Drop a few cover letters or outreach notes you've
actually sent into `voice-samples/`, following the naming convention in
`voice-samples/README.md`. Three or four samples is enough to start
extracting the moves that recur across them.

**4. Add your resume files** to `resumes/`, named per the convention in
`resumes/README.md`.

**5. Run the tailoring workflow.** Give Claude Code a job posting URL or
pasted description and ask it to tailor your resume — this triggers
`skills/resume-tailor/SKILL.md`, which reads your experience bank, extracts
the posting's real requirements, maps your experience into three buckets
(already visible / words missing / genuine gaps), and hands back surgical
edits plus a tailored summary. Copy the output into a new folder under
`applications/`, using `_template/` as the pattern.

## Design decisions and tradeoffs

**Markdown files and folders, not a database.** A structured data store
would prevent some classes of inconsistency automatically. Plain markdown
was chosen instead because the entire point of this system is that Claude
Code reads and writes it directly — a database would need its own tooling
layer, and the audit trail (see the next point) would get harder, not
easier, to read.

**The experience bank is a single large file, not one file per role.**
Splitting it would make individual roles easier to skim, but the tailoring
workflow needs to reason across all roles at once to pick the best bullet
for a given posting, and a single file is easier to keep internally
consistent — one Ctrl-F finds every mention of a given number.

**Honesty is enforced by instruction, not by code.** Nothing here mechanically
stops a model from inventing a metric. The honesty rules in `CLAUDE.md`,
`docs/conventions.md`, and the skill itself are the only guardrail, repeated
in three places on purpose — the cost of a fabricated number surfacing in an
interview is high enough to warrant restating the rule everywhere the model
might act on a claim, rather than trusting one central mention.

**`.gitignore` protects forkers from themselves, not just the original
author.** The real risk this template is built to avoid isn't that the
published repo leaks anything — it's a fresh scrub — it's that someone forks
it, fills in `experience_bank.md` and `applications/` with real data, and
then pushes a "just committing my progress" commit straight into a public
repo. The ignore rules mean that mistake requires deliberately overriding
`.gitignore`, not just forgetting it exists. Only the scaffolding —
`README.md` files, `.gitkeep`, and `applications/_template/` — stays
tracked; `experience/experience_bank.md`, `resumes/*`, `voice-samples/*`,
`applications/*` (other than `_template/`), and `archive/*` are all ignored
by default.

**Known limitation: this doesn't catch inconsistency automatically.** The
experience bank's "Flags & inconsistencies" section exists precisely because
nothing here mechanically detects when two resume versions disagree — that
detection currently depends on a human or a model actually reading both and
noticing. A future version could add a lint step that diffs claims across
`resumes/` against `experience_bank.md`, but that's out of scope for a
markdown-first system meant to stay readable without tooling.

## License

MIT — see [`LICENSE`](LICENSE). Use it, fork it, adapt it.
