# Experience Bank — [Your Name]

**Single source of truth for all job-search output.**
Every claim in a tailored resume, cover letter, or fit analysis must trace to a
line in this file. If a fact isn't here, it doesn't go in an application — add
it here first.

Copy this file to `experience_bank.md` in this same folder (git-ignored, so
your real data never gets committed) and replace every section with your own
facts. The filled-in example below each heading shows the *shape* — invented
names, invented numbers — not real advice about what to include.

Last updated: [date] (bump this whenever you edit the file)

---

## 1. Contact & positioning

| | Region A | Region B |
|---|---|---|
| Phone | [+1 555 010 0100] | [+44 20 7000 0000] |
| Location line | [City, Country — since 20XX] | [City, Country — willing to relocate] |

Email: [jane.doe@example.com]

**Positioning statement.** One or two sentences on the throughline across your
roles — the thing a recruiter should understand about you in five seconds.

*Example: "The Operator." Takes ambiguous zero-to-one problems and turns them
into shipped, measured systems.*

**Experience years:** state the number and where you start counting from, and
say explicitly what's excluded (e.g. unrelated early roles) and why.

**Title lines in use** (pick by role — first words must match what the ATS is
parsing for):

- `[Title A] | [Subtitle]` — use for [role family]
- `[Title B] | [Subtitle]` — use for [role family]

---

## 2. Headline numbers (verified — safe to use)

| Claim | Number | Source |
|---|---|---|
| [Company A] user growth | [10K → 250K] | [resume version / doc] |
| [Company A] team led | [5 people] | [source] |
| [Company B] raise supported | [$3M seed, led by Acme Ventures] | [source] |

**Write out any figure that's a point-in-time mark as "at the time"** if the
company's valuation or standing has since changed.

### Conditional facts — add per application, not by default

True and verified, but not on every resume version by default. Add when the
posting asks for the specific thing; leave off otherwise.

| Fact | Add when the posting mentions… |
|---|---|
| Led a team of 5 at [Company A] | people management, team leadership, hiring |
| $[X] budget owned at [Company A] | budget ownership, P&L, resource allocation |

---

## 3. Roles — reverse chronological

Copy this block per role. Write reusable bullets in more than one framing
(e.g. growth-angle, leadership-angle, comms-angle) so the tailoring workflow
can pull whichever framing a posting rewards.

### [Company Name] — [Title]
**[City, Country] · [Mon YYYY – Mon YYYY or Present]**

Reusable bullets:
- [Core bullet — what you owned and the outcome, in plain language.]
- *[Angle] framing:* [Same fact, reframed for a different audience.]
- *[Angle] framing:* [Same fact, reframed again.]

> Use a callout like this for roles that are deliberately low-detail — a
> credibility line rather than a numbers line. State the handling rule
> explicitly (e.g. "no metrics here, by design") so future edits don't
> quietly add numbers that shouldn't be there.

---

### Earlier roles

Compress older or less-relevant roles to one line each, or drop them
entirely depending on which resume angle you're building.

- **[Company] — [Title]** ([City, Years]) — one line.

---

## 4. Education & credentials

- **[Degree/Certificate, Institution, Year]** — one line on what it anchors
  (e.g. "anchor for any financial-modeling claim").
- **[Degree, Institution, Years]** — [GPA or honors if relevant]

---

## 5. Core strengths (by angle)

Group your skills by the "angle" you tailor toward — e.g. one list for a
growth-marketing framing, one for an operations framing, one for a comms
framing. Reuse the exact phrasing job descriptions in that space tend to use.

**[Angle A]:** [Skill] · [Skill] · [Skill] · [Skill]

**[Angle B]:** [Skill] · [Skill] · [Skill] · [Skill]

---

## 6. Tools

- **[Category, e.g. Analytics]:** [Tool, Tool, Tool]
- **[Category, e.g. Collaboration]:** [Tool, Tool, Tool]

---

## 7. Domain knowledge

A short paragraph on the space you operate in and what makes your coverage of
it distinctive — the thing a generalist wouldn't know to say.

### Published writing — linkable

| Piece | Where | Date | URL |
|---|---|---|---|
| "[Title]" | [Publication] | [Date] | `[url]` |

---

## 8. Known gaps — do not paper over

List things that are genuinely missing, so the tailoring workflow never
quietly implies you have them. Being explicit here is what keeps the honesty
rule enforceable.

1. [Gap — e.g. "No visible analytical work product beyond the certificate."]
2. [Gap — e.g. "Budget size at Company X is unknown."]

---

## 9. Flags & inconsistencies found in source documents

If your existing resumes disagree with each other (dates, team sizes, job
titles), list the discrepancy here rather than silently picking one — resolve
it in the source files, not by guessing in an application.

**Open:**
1. [Inconsistency and where it appears.]

---

## 10. Resume versions

| File | Angle | Language | Notes |
|---|---|---|---|
| `Resume-[Angle]-[Lang]-[YYYY-MM].pdf` | [What this version emphasizes] | [EN/etc] | [Notes] |

---

## 11. Standing keyword bank

Terms that recur across the type of posting you target most often — useful
as a checklist when doing the gap-mapping pass in
`skills/resume-tailor/SKILL.md`.

[keyword] · [keyword] · [keyword] · [keyword] · [keyword] · [keyword]
