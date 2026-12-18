---
name: linkedin-review
description: "Reviews a mentee's LinkedIn profile from a recruiter's and sourcer's perspective and suggests improvements to make them findable and compelling for their target role and market: headline, About, experience, skills, Open to Work settings, photo/banner, recommendations, activity, and consistency with the CV. Returns a scored review, rewritten headline and About options, search keywords, and a checklist. Use when the user shares a LinkedIn profile (PDF export, screenshot, pasted text or URL) and asks to review, optimise, improve or rewrite it, or asks how to get found by recruiters."
---

# LinkedIn Review

Read the `mentorship-playbook` skill first and load the Client Profile. Compare with the CV if one is available.

## Getting the profile
Prefer a PDF export ("Save to PDF" from the profile), screenshots or pasted text. LinkedIn pages usually can't be fetched directly; if only a URL is given, try a browser if available, otherwise ask for the PDF export.

## Review areas (score 1–5 each)

1. **Headline (220 chars)** — Target title + specialism + proof/keywords, not just the current job title. Recruiters search by title: include the exact title variants and abbreviations people search for (e.g. "Talent Acquisition Lead | Tech Recruiter | EMEA & LATAM").
2. **About** — First 2–3 lines visible before "see more" must hook: who they are, for what role, top proof. Then 3–5 achievements, how they work, what they're looking for, call to action. First person, 150–300 words, keyword-rich but human.
3. **Experience** — Titles match CV and are searchable (add a clarifying standard title if the internal one is odd); 3–5 achievement bullets for recent roles; media/links where useful.
4. **Skills** — Top 3 pinned skills match the target role; 30–50 relevant skills; outdated ones removed.
5. **Searchability settings** — Open to Work (recruiters-only vs public banner, trade-offs), job titles, locations, remote/hybrid, start date; location set to where they want to be hired; custom URL.
6. **Visual & social proof** — Professional photo, relevant banner, recommendations (ideally 2+ recent, from managers/clients), Featured section.
7. **Activity** — Recent posts/comments relevant to their field (optional but helps for senior and visible roles).
8. **Consistency** — Titles, dates and companies match the CV; no contradictions.

## Output format

```
# LinkedIn Review — [Client] → [Target role, market]

## Verdict
Score: X/40 · How a recruiter searching for [target role] would see this: …

## Scorecard
| Area | Score | Comment |

## Headline — 3 options
1. …
2. …
3. …

## About — rewritten draft
(first 2 lines bolded mentally as the hook; placeholders where facts are missing)

## Experience fixes
| Role | Before | After |

## Keywords recruiters will search
Title variants (full and abbreviated) · hard skills · tools · domain terms · locations

## Settings & quick wins checklist
- [ ] …

## CV ↔ LinkedIn mismatches

## Homework
```

Never invent achievements; use `[placeholders]` and list questions for the client.
