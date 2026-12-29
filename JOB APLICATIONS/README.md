# Job Applications Workflow

This folder holds a tailored copy of the CV for each job application, built from the evergreen baseline at `../cv.tex`.

## Structure

```
JOB APLICATIONS/
  README.md
  <company>-<role-slug>/
    cv_<company>.tex
    notes.md
```

Each subfolder = one application. Name it `<company>-<role-slug>/` (e.g. `azamara-cruises-sr-swe/`).

## How to apply to a new role

1. Copy `../cv.tex` into a new subfolder here, renamed `cv_<company>.tex`.
2. Read the job description and identify the top 3-5 keywords/priorities (e.g. "booking platforms," "payment systems," "guest-facing").
3. Tailor **phrasing and emphasis only**:
   - Rework the Summary to lead with the most relevant experience for that JD.
   - Reorder/relabel Skills categories if a specific category (e.g. "Payment Systems") deserves top billing for this role.
   - Reframe existing bullets in the Experience/Projects sections toward the JD's language — same facts, different emphasis.
   - Trim (don't delete) less-relevant projects/bullets if the CV is getting long.
4. **Never fabricate** new facts, metrics, or experience that isn't already true and in the baseline CV. If something is missing, that's a real gap — don't paper over it.
5. Write a short `notes.md` in the subfolder: what JD keywords mattered, what was changed vs. the baseline `cv.tex`, and any honest gaps.
6. Compile with `pdflatex cv_<company>.tex` (run twice, for hyperref references) locally or via Overleaf — no LaTeX engine is installed in this dev environment.

## Relationship to `../cv.tex`

`cv.tex` at the repo root is the evergreen baseline — update it when you gain new experience, skills, or projects. Each subfolder here is a derivative, tailored snapshot for one specific application; it does not need to stay in sync with later baseline changes unless you're reapplying.
