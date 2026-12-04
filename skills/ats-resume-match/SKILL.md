---
name: "ats-resume-match"
description: "Score a resume against a job description the way an ATS screener does, list matched skills and gaps, and suggest honest tailoring edits."
---

# ATS resume match

Use when the user gives a job description (text, file or link) and a resume (docx, pdf or text) and wants a match score, gaps, or a tailored resume.

This approximates recruiter ATS tools. It is not identical to any vendor's algorithm, so present the score as an estimate.

## 1. Read both documents
- Resume: extract plain text (`pandoc file.docx -t plain --wrap=none`, or `pdftotext -layout file.pdf -`). Split it into sections: headline, summary, skills, each job (title, company, dates, bullets), projects, education.
- Job description: if it's a link that can't be fetched, ask the user to paste the text.

## 2. Build the requirement list from the JD
- **Mandatory skills:** everything under must-have / required / basic qualifications, plus the posting's own skill tags. Split compound items into separate skills ("Flask/Connexion/FastAPI" is one skill satisfied by any of the three; "pytest, mocking" are two).
- **Nice-to-have skills:** preferred / bonus / nice to have.
- **Hard filters:** years of experience, location and work mode, degree, notice period, sponsorship.
- Keep the JD's exact wording for each skill; ATS tools match literal terms ("Python 3.x" is not matched by "Python" alone).

## 3. Classify each skill against the resume
For each skill, search the resume case-insensitively for the term, its version-specific form and obvious synonyms (e.g. REST API ~ RESTful; k8s ~ Kubernetes; GitLab CI ~ GitLab CI/CD).
- **Full match (1.0):** appears in at least one job's bullets or that job's tech-stack line.
- **Partial match (0.5):** appears only in the summary, headline or skills list, not in any job. Flag it: "named but not shown in work history".
- **Not found (0):** absent.
Be strict about literal terms but don't penalise clear synonyms.

## 4. Score
```
mandatory = sum(match) / count(mandatory)          # 0..1
nice      = sum(match) / count(nice)  (1.0 if none) # 0..1
experience: 1.0 if years >= required minimum, 0.5 if within 1 year below, else 0
location:   1.0 if location/work mode fits, else 0

score = 100 * (0.65*mandatory + 0.15*nice + 0.12*experience + 0.08*location)
```
Bands: 75+ strong match; 55-74 possible match; 40-54 weak match; under 40 unlikely.
If a hard filter fails (e.g. sponsorship needed but not offered), say so first whatever the score.

Years of experience: compute from the earliest professional start date to the latest end date (Present = today), excluding internships.

## 5. Report (keep this format)
```
<score>%  <Job title> · <band>
Recommendation: <one line>

Strengths
- Has X of Y mandatory skills.
- About N years of experience; the job asks for M.
- <location / work-mode fit>

Matched skills: <list>
Partially matched (only in summary/skills): <list>

Gaps
- Not found in the CV: <mandatory skills missing>
- Named only in summary/skills, not in any job: <list> -> show where they were used hands-on.
- Nice-to-have missing: <list>

CV mandatory checklist
- Skills in work history: pass/fail with the list
- Exact JD terms used (e.g. version numbers): pass/fail
- Years of experience: pass/fail
- Location / work mode: pass/fail
```

## 6. Tailoring suggestions (honest only)
- Move skills the user really used from the skills list into a job bullet that shows them in use, with the JD's exact wording.
- For each gap, ask the user whether they have real experience with it (where, what they did). Add only what they confirm. Never invent tools, numbers, titles or responsibilities; an ATS pass followed by an interview that exposes a false claim is worse than a lower score.
- Put a short tech-stack line under each job so tools count as work history.
- Mirror the JD's terms in the headline and summary where true.
- If editing a resume file: keep the original layout and page count, keep each job section on one page, and re-score after editing to show the before and after.

## 7. Finish
Give the score, the top three gaps, and the questions to ask the user. If you produced a tailored resume, re-run steps 3-5 on it and report the new estimated score.