---
name: cv-review
description: Reviews a mentee's CV or résumé for potential improvements, from a recruiter's perspective, against their target role, seniority and market (and a specific job description if given). Returns a first-impression verdict, a scored breakdown, prioritised fixes with before/after rewrites, an ATS keyword check, red flags with how to address them, and questions for the client. Use when the user uploads or pastes a CV/résumé and asks to review, improve, critique, tailor, check, rewrite or "make it stronger", or asks whether a CV is ready to send.
---

# CV Review

Read the `mentorship-playbook` skill first and build or load the Client Profile. If a JD is provided, review against it; otherwise review against the target role and market.

## Process

1. **Read the full CV** (use the file-reading/pdf/docx skills for attachments). Note structure, length, dates, titles, bullets, skills, education, extras.
2. **6-second scan.** Write what a recruiter would take away in a 6-second skim: who this is, what level, for what role. Compare with what the client wants them to take away.
3. **Score each area 1–5** using `references/cv-checklist.md`:
   Positioning & headline · Structure & readability · Impact of bullets · Relevance to target role · Keywords/ATS · Market conventions · Consistency & accuracy
4. **Find the fixes.** For each issue, quote the original line and give a rewrite. Rewrites follow the formula *strong verb + what you did + scope/how + measurable result*. Use only facts the client provided; put `[placeholders]` where numbers are missing.
5. **ATS keyword check.** If a JD exists, extract its 10–15 key terms (hard skills, tools, domain words, title variants) and mark each Present / Partial / Missing. Only recommend adding terms the client genuinely has.
6. **Red flags.** Gaps, short tenures, layoffs, career change, title inflation, overqualification, unclear location/work authorisation. For each: how it reads to a recruiter and how to frame it honestly (on the CV and as a spoken answer).
7. **Prioritise** all fixes into Critical / High / Nice-to-have.

## Output format

```
# CV Review — [Client name] → [Target role, market]

## Verdict
Overall: X/35 · Ready to send: Yes / After critical fixes / Needs a rebuild
6-second impression: …
What it should say instead: …

## Scorecard
| Area | Score (1–5) | Comment |

## Top 5 fixes (do these first)
1. [Critical] Issue → why it matters → fix

## Line-by-line rewrites
| Section | Before | After | Why |

## Suggested summary / profile (3–4 lines)

## ATS keyword match  (only with a JD)
| Keyword | Status | Where to add |

## Red flags & how to frame them

## Questions for the client
(missing numbers, unclear scope, dates to confirm)

## Homework before next session
```

If the user asks for a full rewritten CV, produce it after the review, as a document (the Docs artifact type if available, or a .docx if they ask for Word), keeping every unverified number as a placeholder.

## References
- `references/cv-checklist.md` — scoring criteria, strong verbs, common mistakes
