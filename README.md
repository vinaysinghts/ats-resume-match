# ats-resume-match

An AI skill that scores a resume against a job description the way recruiter ATS screeners do, then lists matched skills, gaps and **honest** tailoring suggestions.

## What it does
- Splits the job description into mandatory skills, nice-to-haves and hard filters (experience, location, notice period, sponsorship).
- Checks each skill against your resume, giving **full credit only when the skill appears in a job's bullets or tech stack**, and half credit when it appears only in the summary or skills list. Many ATS tools work this way.
- Gives an estimated score, a match band, a gap list and a mandatory checklist.
- Suggests edits, but only for experience you confirm. It never invents skills.

The score is an estimate. Real ATS products each use their own weighting.

## Install
**Claude Code:** copy `skills/ats-resume-match/` into `.claude/skills/` in your project, or into `~/.claude/skills/` for all projects.

**Claude (web or desktop):** zip the `ats-resume-match` folder and add it as a custom skill.

**Other assistants:** paste the contents of `SKILL.md` into the chat, followed by your resume and the job description.

## Use
Ask, for example:
> Score my resume against this job description. *(attach resume, paste the JD)*

## Scoring
```
score = 100 × (0.65 × mandatory + 0.15 × nice-to-have + 0.12 × experience + 0.08 × location)
```
Bands: 75+ strong, 55–74 possible, 40–54 weak, below 40 unlikely.

## Contributing
Issues and pull requests welcome, especially calibration against real ATS results.

## License
MIT
