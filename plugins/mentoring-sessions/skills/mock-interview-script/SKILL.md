---
name: mock-interview-script
description: Writes a timed mock interview script for a mentee to rehearse a real interview, tailored to their target role, seniority, market, interview stage (recruiter screen, hiring-manager, behavioural/competency, final or culture-fit) and the specific job description if given. Includes interviewer lines, questions with follow-up probes, what a strong answer looks like, red flags, a curveball, a salary question, time for the candidate's questions, and a scoring sheet for the debrief. Use when the user asks for a mock interview, mock-up interview script, practice interview, role-play, interview simulation or question list to rehearse with a client.
---

# Mock Interview Script

Read the `mentorship-playbook` skill first and build or load the Client Profile. Use the JD and any `interview-prep-brief` output if available.

## Inputs to settle (state an assumption if not given)
- **Stage:** recruiter screen (20–30 min) · hiring-manager (45–60 min) · behavioural/competency (45–60 min) · final/culture (30–45 min). Default: hiring-manager, 45 min.
- **Difficulty:** friendly · realistic (default) · tough (pressure, interruptions, probing)
- **Focus areas:** the client's weak spots from the profile (e.g. layoff story, salary talk, English fluency, leadership examples)

## Build the script

1. Pick 4–6 competencies the role really tests (from the JD, or from `references/question-bank.md` for the role family).
2. For each, write one main question plus 2–3 probes that push for STAR completeness: specific situation, the candidate's own actions, numbers, what they would do differently.
3. For each question add **"Strong answer includes"** (2–4 bullet look-fors tied to the role) and **"Red flags"** (1–3).
4. Always include: tell-me-about-yourself, motivation (why this company/role/now), one gap/weakness/failure question, one curveball tailored to the client's weak spot, salary/notice/work-authorisation logistics, and time for the candidate's questions.
5. Give timings that add up to the stage length.

## Output format

```
# Mock Interview — [Client] for [Role] at [Company]  ·  [Stage], [length], [difficulty]

## Mentor briefing (read before starting)
- Persona to play: (e.g. Head of Engineering at a Series B startup, direct, time-pressed)
- What this stage really tests:
- Client's focus areas today:
- Rules: stay in character; take notes per question; time answers; no coaching until the debrief.

## Script
### 0:00–0:03 Opening
Interviewer: "…"  (say verbatim)

### 0:03–0:08 Tell me about yourself
Interviewer: "…"
Probes: …
Strong answer includes: …
Red flags: …

### [timing] Competency: [name]
Q: …
Probes: …
Strong answer includes: …
Red flags: …

… (repeat)

### [timing] Curveball
### [timing] Logistics: salary, notice, location/authorisation
### [timing] Candidate's questions  (note quality: researched? role-specific?)
### [timing] Close
Interviewer: "…"

## Scoring sheet (for the debrief)
| # | Question / competency | Score 1–4 | STAR complete? | Notes |
Overall impression · Would advance? Yes / Maybe / No

## Delivery checklist
Eye contact/camera · pace · filler words · answer length (1.5–2.5 min) · "I" vs "we" · energy · closing questions
```

After the mock, hand off to `mock-interview-feedback` with the notes or transcript.

## Variations
- **Candidate prep sheet:** if asked, produce a client-facing version with the questions only (no look-fors) so the client can prepare answers in advance.
- **Rapid-fire drill:** 10 questions, 2 minutes each, for repetition practice.
- **Technical/case round:** for tech, product, data or sales roles, include one practical task (e.g. system design prompt, product case, pipeline review, sales role-play) with an evaluation guide; flag that domain depth should be checked by someone in that function if the mentor isn't.

## References
- `references/question-bank.md` — core questions, competency questions by role family, curveballs and good candidate questions
