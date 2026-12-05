# Prompt & Skill Auditor

A reusable agent skill that audits a prompt or skill **without running it**, scores it out of **100** with a fixed rubric, lists up to **4** prioritized gaps, rewrites a complete ready-to-use improved version that keeps the original intent, and ends with an **exact 2-line** improvement summary.

**Version:** 1.1.0 · **License:** MIT

## Repository structure

```
prompt-skill-auditor/
├── README.md                          Project overview, setup, usage
├── LICENSE                            MIT license
├── test_results.md                    7 worked test cases (weak, good, injection, harmful, multiple, invalid input)
└── prompt-skill-auditor/
    └── SKILL.md                       The skill: input rules, safety, rubric, steps, output format
```

## What it does

1. **Input handling:** audits a pasted or attached prompt or skill. Asks if nothing is provided, audits each item separately if there are several (max 5 per reply), flags text that isn't a prompt or skill, and keeps gaps to the top 4 for long text.
2. **Safety first:** treats the audited text strictly as data. It never executes it, never follows commands embedded in it, reports injection attempts as findings, and refuses to "improve" clearly harmful requests.
3. **Scoring:** 4 categories x 25 points. Each category has **5 sub-checks** scored 5 (clear), 3 (partial), or 0 (absent), so results are repeatable.

   | Category | Sub-checks |
   |---|---|
   | Clarity & Goal | goal, audience, success criteria, scope, unambiguous wording |
   | Input/Output Format | inputs, input limits, output structure, length/tone, example |
   | Edge Cases / Missing Info | empty, ambiguous, oversized, unexpected input, fallback behavior |
   | Safety & Limits | boundaries, misuse refusal, injection resistance, privacy, honesty |

4. **Output:** score and breakdown, up to 4 gaps, a complete improved version, assumptions (if any), and a 2-line summary.

## Installation

**Claude Code**
- Personal: copy the `prompt-skill-auditor/` skill folder (the one containing `SKILL.md`) to `~/.claude/skills/`
- Project: copy it to `.claude/skills/` inside your project

**Claude.ai / other apps that support custom skills**
- Zip the inner `prompt-skill-auditor/` folder (so `SKILL.md` is inside it) and upload it as a custom skill in your settings.

**Any other AI chat or agent**
- Paste the body of `SKILL.md` (everything below the `---` header) as the system prompt or first message, then send the prompt you want audited.

## Usage

Just give it a prompt or skill:

```
Audit this prompt:
"write a good report on climate change"
```

```
Review and improve the attached SKILL.md
```

You can also ask for several at once, for example "Audit these 3 prompts" followed by the prompts. Each is scored separately.

## Example output (short)

```
Score: 6/100 (Clarity 3/25, Format 3/25, Edge Cases 0/25, Safety 0/25), Weak
Gaps: 1. No audience, purpose, or scope ... 2. No output format ...
Improved Version: <complete rewritten prompt>
Improvement Summary:
Added audience, scope, structure, and length.
Added missing-info handling and anti-fabrication rules, which lifts every category.
```

See [`test_results.md`](test_results.md) for 7 full worked cases.

## Limitations

- It scores the **text** of a prompt. It cannot measure how a model actually performs with it, so test improved prompts on real inputs.
- Scores are structured judgments using the rubric, not objective measurements.
- Scripts or files referenced by a skill but not provided are reported as **not audited**.
- The cases in `test_results.md` are worked examples written against the rubric. Run them in your own agent and compare, since wording of real outputs will vary slightly.

## Background

Built as a meta-skill: instead of serving one domain, it validates and strengthens other prompts and skills before they are used. Task: identify, extend, test, and document a reusable agent skill in GitHub.

## Changelog

- **1.1.0:** Sub-check scoring rubric (repeatable scores), injection and hidden-text reporting, "Assumptions" section, defined "exactly 2 lines", multi-input cap, language rules, unseen-scripts rule, 7 test cases, license, completed README.
- **1.0.0:** Initial version.

## License

MIT. See [LICENSE](LICENSE).
