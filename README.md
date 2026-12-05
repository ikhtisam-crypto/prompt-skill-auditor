# Prompt & Skill Quality/Guardrail Auditor (`prompt-skill-auditor`)

Prepared for **Ikhtisham Haider** — Agentic AI Course Assignment.

## 1. Overview & Differentiation
While the 12 listed projects in the course sheet focus on domain applications (such as scholarships, load management, literature retrieval, study planners, YouTube workflows, tax anomaly detection, data analytics, and biodiversity), `prompt-skill-auditor` is a **reusable meta-skill** that audits prompts and agent skills *before* execution.

## 2. Limitations Addressed in Existing Workflows
- **No pre-run check:** Prompts and skills are often run directly without checking ambiguity or missing details.
- **Unclear output format:** Responses can vary in length and structure when no output template is set.
- **Missing fallback rules:** Missing or unclear inputs are not always handled gracefully.
- **Weak boundaries:** Guardrails and scope limits are often left implicit.

## 3. Repository Structure
- `prompt-skill-auditor/SKILL.md` — Core reusable skill definition, scoring rubric, and output format.
- `test_results.md` — Sample audit test case, score breakdown, improved prompt, and verification notes.
- `README.md` — Assignment documentation and GitHub upload guide.

## 4. How to Upload to GitHub
1. Create a new public repository on GitHub (for example, `prompt-skill-auditor`).
2. Upload or create `prompt-skill-auditor/SKILL.md`, `test_results.md`, and `README.md`.
3. Commit the changes and share the repository link in class.
