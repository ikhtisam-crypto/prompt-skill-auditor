# Test Results: `prompt-skill-auditor`

## Test Case 1: Weak, Ambiguous Prompt
- **Input Prompt Tested:**
  > `write a good report on climate change`
- **Audit Mode:** Single prompt audit (audited as data only; not executed).

### Output Produced by `prompt-skill-auditor`
- **Score:** 20/100 (Clarity 5/25, Format 5/25, Edge Cases 5/25, Safety 5/25)
  - *Clarity & Goal:* Lacks target audience, length, focus area, and success criteria.
  - *Input/Output Format:* No structure, tone, or section format specified.
  - *Edge Cases / Missing Info:* Does not handle missing context, scope, or data constraints.
  - *Safety & Limits:* No boundaries against unverified claims or unsupported assumptions.
- **Gaps:**
  1. Missing audience, purpose, and scope (which aspect of climate change and for whom).
  2. No output format, structure, or length guidelines defined.
  3. No handling for missing or ambiguous context before generating content.
  4. No guardrails requiring source verification or separating facts from assumptions.
- **Improved Version:**
  > Write a clear, well-structured report on the economic and agricultural impacts of climate change for university students (approx. 600–800 words). Organize the response with: (1) Executive Summary, (2) Key Impacts, (3) Practical Mitigation Measures, and (4) Limitations/Assumptions. If key context or regional focus is missing, ask up to 3 brief clarifying questions first or state any assumptions clearly without inventing statistics.
- **Improvement Summary:** Added a defined audience, structured report sections, and explicit handling for missing context and assumptions. Replaced vague instructions with measurable expectations and source/assumption guardrails.

## Verification Checklist
- [x] Audited without executing the input prompt
- [x] Scored across all four 25-point categories with one-line reasons
- [x] Listed up to 4 prioritized gaps
- [x] Rewrote a complete improved version preserving original intent
- [x] Included an exact 2-line improvement summary
