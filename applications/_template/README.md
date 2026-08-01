# applications/_template/

The per-application folder pattern. Copy this whole folder to
`applications/<company>-<role>/` (lowercase, hyphenated) when you start a new
application, and fill in each file.

| File | Purpose |
|---|---|
| `job-description.md` | The posting itself, saved as text — postings disappear or get edited after you apply, so capture it verbatim at the time. |
| `fit-analysis.md` | Output of the resume-tailor workflow: role read, three-bucket skill map, surgical edits, fit notes. See `skills/resume-tailor/SKILL.md`. |
| `cover-letter.md` | The tailored letter or outreach note, written using `voice-samples/` as reference. |
| `status.md` | Where things stand — dates, stage, next action. Keep it current so a stale application is obvious at a glance. |

This folder is the one part of `applications/` that stays tracked in git —
everything else under `applications/` is ignored by default (see the repo's
`.gitignore`), since real application content is exactly what this template
is designed to keep out of a public fork.
