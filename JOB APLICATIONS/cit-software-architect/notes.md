# CI&T — Software Architect (Colombia, Remote + occasional Bogota office visits)

Client: global medical technology company, LatAm regional IT architecture team.

## Role priorities (from real JD, 2026-12-19)
1. Translate business requirements into end-to-end technical architecture
2. Enterprise Architecture alignment, governance boards, formal design approval
3. Integration patterns: REST/OpenAPI, event-driven messaging, microservices
4. Strong Azure at design level (networking, Entra ID, RBAC, compute, containers, platform services); working knowledge of AWS
5. IaC (Terraform), Kubernetes, container registries, CI/CD (GitLab, Bitbucket) — enough to review/oversee, not necessarily hands-on build
6. NFR documentation: security, availability, performance, scalability, observability, cost
7. ADRs, C4/UML/ArchiMate, solution design docs
8. Technical oversight of delivery teams incl. third-party vendors
9. Fluent English + Spanish
10. Bachelor's in CS/Software/Systems or equivalent experience; 5+ yrs software/cloud/architecture, 2+ yrs as Solution Architect or similar in enterprise environments

## Changes vs. previous draft / baseline `cv.tex`
- Rewrote Summary to foreground end-to-end solution design (business requirements → architecture → integration decisions), ADR documentation, and technical oversight — matching the JD's actual responsibilities list, not just generic "architect" positioning.
- Split Skills into JD-aligned categories: "Architecture & Documentation" (ADRs explicit) and a new "Integration" category (REST APIs, API Contracts, Event-Driven Architecture, Messaging) pulled out of Backend, since integration patterns are a named JD requirement.
- Reworded Reserve Study Institute bullets to use the JD's own vocabulary: "end-to-end solution architecture," "architecture decisions and trade-offs via ADRs," "non-functional requirements," "technical oversight so implementation stays consistent with approved architecture," "integration patterns."
- Reworded Unión Agencia de Seguros bullets: "defining the integration contract and batch-validation architecture" (was "integration" generic) and "Architected" instead of "Built" for the reconciliation platform, since Daniel owned its design.

## Honest gaps — NOT fabricated, flagged for the interview instead
- **Azure specifics (Entra ID, RBAC, networking, platform services at design level):** Daniel confirmed general Azure experience at Unión Agencia de Seguros, but not these specific services. The CV states Azure experience broadly (Cloud & IaC skill line, one Experience bullet) without naming Entra ID/RBAC/networking, since those specifics were never confirmed. If Daniel has actually configured these, tell me and I'll make the bullet concrete and specific.
- **Kubernetes:** not evidenced anywhere in the CV (Docker is, Kubernetes is not) — real gap, not added.
- **GitLab/Bitbucket CI/CD:** CV shows GitHub Actions only — real gap, not added. (GitHub Actions is adjacent/transferable, mentioned as-is.)
- **Formal "Solution Architect" title for 2+ years:** Daniel's "Senior Software Lead Architect" title started March 2026 (~9 months as of Dec 2026). The 6+ years figure covers software engineering/cloud/architecture broadly, which matches the JD's "5+ years in software engineering, cloud and architecture" line — but the JD's secondary ask of "at least 2 years designing solutions as a Solution Architect or similar" is not literally met by tenure. The CV does not claim 2+ years in an architect title; it leans on the substance of the work (architecture ownership, ADRs, governance-style review) rather than the job title's duration. Worth addressing directly if asked in the interview.
- **Bachelor's degree:** Mechatronics Engineering, Universidad Militar Nueva Granada, expected 2027, currently enrolled (not yet completed). The JD allows "or equivalent experience," which the CV's experience section is meant to support — not changed/hidden, shown as-is in Education.
- **Enterprise Architecture governance boards / formal design-approval process:** not evidenced in any role so far (Daniel's work has been technical ownership, not governance-board submission) — real gap, not claimed.

## Outstanding
- Compile with `pdflatex cv_cit.tex` (twice) or Overleaf — no LaTeX engine in this dev environment.
- Decide how to address the gaps above in the recruiter/interview conversation — e.g. framing them as fast-ramp areas given the adjacent experience already on the CV.
