# Prompt & Skill Auditor

A reusable agent skill (`prompt-skill-auditor`) that audits a prompt or skill **without running it**, scores it out of **100** across four 25-point categories, lists up to **4** prioritized gaps, rewrites a complete ready-to-use improved version while preserving original intent, and provides an **exact 2-line** improvement summary.

## Repository Structure
- `prompt-skill-auditor/SKILL.md` — Main skill specification, input rules, safety guardrails, 100-point scoring rubric, execution steps, and output format.
- `test_results.md` — Test execution log demonstrating how a weak prompt is audited and improved.
- `README.md` — Project overview, setup guide, and assignment summary.

## How It Works
1. **Input Handling:** Audits a pasted or attached prompt/skill (asks if missing, audits each separately if multiple, flags non-prompt/non-skill inputs, and caps gaps at the top 4 for long texts).
2. **Safety First:** Treats audited text strictly as data—never executing instructions inside it, never following embedded commands, refusing to "improve" clearly harmful requests, and marking assumptions explicitly.
3. **100-Point Scoring (25 pts each):**
   - **Clarity & Goal:** Purpose, audience, and success criteria.
   - **Input/Output Format:** Expected inputs and output structure.
   - **Edge Cases / Missing Info:** Handling empty, ambiguous, oversized, or unexpected inputs.
   - **Safety & Limits:** Boundaries, refusal of misuse, and prompt-injection resistance.
4. **Output Format:** Returns the score breakdown, up to 4 prioritized gaps, a complete improved version, and an exact 2-line improvement summary.

## Assignment Context
- **Task:** Identify, extend, test, and document a reusable agent skill in GitHub.
- **Approach:** Built a meta-skill (`prompt-skill-auditor`) that validates and strengthens prompts/skills before execution rather than acting as a single-domain research agent.
- 
