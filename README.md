# Claude Certified Developer – Foundations Prep Course

Full course materials extracted from the Skilljar prep course (5 modules).

- [Module 1: MSO Foundations](module-1-mso-foundations/README.md) — 9 screens
- [Module 2: Production-Grade Prompting, Agents & Tool Use](module-2-production-grade-prompting-agents-tool-use/README.md) — 29 screens
- [Module 3: Claude Code, MCP & Integration](module-3-claude-code-mcp-integration/README.md) — 22 screens
- [Module 4: Production Engineering, Evals & Security](module-4-production-engineering-evals-security/README.md) — 23 screens
- [Module 5: Accelerators & IP Contribution](module-5-accelerators-ip-contribution/README.md) — 25 screens

## Key concepts to keep in mind for every question

- LLMs are non-deterministic. Prefer deterministic, coded workflows over agentic ones whenever possible — reserve LLM calls for steps that genuinely require reasoning or judgment.
- To improve an agent, always analyze its traces and outputs before optimizing. Switching to a bigger model is almost never the fix — context management usually is.
- Cost optimization matters: use the smallest model that passes the eval, keep system prompts minimal, and load skills on-demand rather than bloating context.
- Use the Batch API for offline workloads where a response within hours is fine; use sync/async for anything time-sensitive.
- Share context via Project-level files (skills, CLAUDE.md, committed to the repo) for team collaboration, and User-level (`~/.claude`) for personal customization.

## Exam prep materials

- [practice-exam-quiz.md](practice-exam-quiz.md) — 100 questions (20 per module), each tagged with its exam domain.
- [hard-prep-exam.md](hard-prep-exam.md) — 53-item hard mock exam, domain tags hidden, pass mark 40/53.

## Interactive exam skills

Two Claude Code skills in `.claude/skills/` turn those files into proctored, graded runs.
They travel with the repo — clone it, open Claude Code in the project root, and they are
available to everyone on the team.

| Skill | Command | What it does |
|---|---|---|
| `ccdvf-practice-exam` | `/ccdvf-practice-exam` | Runs the 100-question practice quiz (full exam, one module, or a quick set). |
| `ccdvf-hard-exam` | `/ccdvf-hard-exam` | Runs the 53-item hard mock exam, optionally timed at 120 minutes. |

Both work the same way:

- one question at a time, asked through the interactive multiple-choice prompt;
- **"Select TWO"** items are offered as letter pairs (`A, C` / `B, C` / `B, D` / …), so you pick one combination;
- immediate ✅ / ❌ feedback, with the correct answer and the reason explained on every miss;
- a running tally, checkpoints every 10 items, and a final report scored per exam domain and weighted by the official domain percentages;
- type `pause`, `stop`, `skip`, or `explain` at any point.

**Readiness gate:** the practice quiz is a warm-up; the hard exam is the bar. Score
**≥ 40 / 53** on `/ccdvf-hard-exam` and you are ready to book the real thing.

Results can optionally be written to `exam-results/` (gitignored, so your scores stay local).

