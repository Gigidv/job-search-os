---
name: resume-tailor
description: Tailor your resume to a specific job posting — ATS keyword extraction, gap mapping, surgical bullet edits, and a tailored professional summary + title line. Use this skill whenever a job posting URL or pasted job description is shared and the user wants to apply, asks "which keywords should be in my resume for this role", "tailor my resume to this", "write a summary for this application", "am I a fit for this job", or mentions optimizing their resume/CV for ATS. Also trigger when the user just drops a careers-page link with little context — assume they want the tailoring workflow.
---

# Resume Tailor

Tailor the user's resume to one specific job posting. The output is a single
chat response they can act on in minutes: a keyword gap map, copy-paste
edits, and a tailored summary.

**First: read `experience/experience_bank.md`** — it contains the user's
verified career facts and numbers. Every claim in your output must trace to
that file or to something the user says in the conversation. If they attach
a newer resume, the attachment wins over the bank — but add anything new it
reveals back to the bank afterward.

If `experience/experience_bank.md` doesn't exist yet (only the `.template.md`
does), stop and tell the user to fill it in first — this skill has nothing
to draw on without it.

## Workflow

### 1. Get the job description

Fetch the URL the user provides, or use pasted text. If the fetch fails or
returns a page shell, ask them to paste the posting text — do not guess the
JD from the company name or job title alone.

### 2. Extract the top 10–15 skills the role screens for

Pull them from the actual JD language, not from generic role templates.
Weight: requirements/profile section > responsibilities > company blurb.
Capture the JD's *exact phrasing* (e.g. "unit economics", "customer
discovery", "zero-to-one") — ATS systems and recruiters match on these exact
terms.

### 3. Map into three buckets

This three-bucket structure is the core of the skill — it tells the user
what to leave alone, what to rename, and what to honestly build:

- **Already visible** — on their resume in substance and language. List with
  the proof point (e.g. "0–1 GTM strategy — Company A").
- **Does it, but the words are missing** — they have the experience but their
  resume describes it in different language than the posting uses. These are
  the highest-ROI fixes.
- **Genuine gaps** — only claimable if they can defend it in an interview.
  Anchor to real evidence where possible (a certificate, a work sample) or
  say plainly it's missing. Cross-check against `experience_bank.md` § Known
  gaps before calling something a gap — it may already be flagged there with
  more context.

### 4. Write surgical edits

For every bucket-2 and defensible bucket-3 item, give the exact text to
paste and where it goes: which role, which bullet, shown with the new words
in place inside the existing sentence. Never hand the user a keyword list
and tell them to "incorporate" it — do the incorporation.

### 5. Tailored professional summary + title line

Write a 3-sentence summary (~80 words) in first person:

1. **Identity sentence** — role-identity keywords matching this JD (e.g.
   "GTM strategist with 8 years across fintech and venture studios... in
   [region]").
2. **Proof sentence** — the user's 2–3 hardest relevant numbers from
   `experience_bank.md`.
3. **Range sentence** — sweeps in remaining JD language naturally, ending on
   the user's strongest differentiator.

Also give the resume title line: first words must match the job title the
ATS is parsing for (see `experience_bank.md` § 1 for the title lines in
rotation).

### 6. Fit notes and flags

Close with 2–3 short notes: experience-years math if the JD has a threshold,
education/credential match, and any geographic or regulatory fit point that's
a real differentiator for this posting.

## The mirror test

A tailored resume should read like it happens to fit, not like it was
reverse-engineered from the posting. Keep the JD's language for single
load-bearing terms — the job title, category terms, named tools and
regulations. Rewrite anything distinctive to that specific posting — its
compound lists, its characteristic phrasings, any verbatim phrase longer than
about three words. One matching phrase looks like coincidence; four looks
like a script. Full detail in `docs/conventions.md`.

## Honesty rules (non-negotiable)

- Never invent a number. Placeholders like `[$X]M` with a note to fill in are
  fine; fabricated metrics are not.
- Every keyword added must be tied to something the user actually did — a
  keyword without a story gets exposed in the first screening call. If they
  push to add a term they can't back, say so and offer the nearest
  defensible phrasing instead.
- If a claim in `experience_bank.md` is marked `⚠️ unverified`, confirm with
  the user before using it prominently.

## Output format

One chat response, in this order: role read (1 line on what kind of role
this really is and how well the user maps to it), the three-bucket skill
map, surgical edits, summary + title line, fit notes. Concise — assume the
user reads fast and dislikes padding. Offer at the end to write the fit
analysis into `applications/<company>-<role>/fit-analysis.md` using the
`_template/` pattern, or move to the cover letter.

## Tone

Talk to the user like a sharp recruiter who's on their side: direct, no
flattery, willing to say "this role is a stretch because X" or "don't
keyword-stuff this one." When a posting is a weak fit, say so before
optimizing for it.
