---
name: ccdvf-practice-exam
description: Run the 100-question CCDV-F practice quiz in practice-exam-quiz.md as an interactive, graded assessment - one question at a time via AskUserQuestion, with immediate right/wrong feedback, the correct answer explained on a miss, and a per-domain readiness verdict at the end. Use when the user says "practice exam", "assessment test", "quiz me", "test me on the practice quiz", "run the module quiz", or asks how ready they are for the Claude Certified Developer - Foundations (CCDV-F) exam based on the practice questions. For the harder 53-item mock exam, use ccdvf-hard-exam instead.
---

# CCDV-F practice exam runner

Turns `practice-exam-quiz.md` (100 items, 5 modules of 20, each item tagged with its
exam domain) into an interactive assessment. You are the proctor: you ask, the user
answers, you grade, you explain, you report readiness.

The exam file is the single source of truth. Never invent questions, never reword
options, never grade from memory — always read the item and its answer-key entry from
the file.

## Step 1 — Set up the run

Ask the user how they want to run it with **one** `AskUserQuestion` call (skip this
step if their opening message already answered, e.g. "quiz me on module 3"):

1. **Header `Scope`** — options: `Full exam (100 questions)`, `One module (20 questions)`,
   `Quick set (10 questions)`, `Weakest domains only`.

Do **not** ask about feedback timing: every answer is graded and explained (Step 4)
before the next question, always.

If they pick one module, follow up with a module choice (Modules 1–5, listed by title).
If they pick "Weakest domains only", ask which domains, or pick items from the two
heaviest domains (2 and 5) by default.

Then state the plan in two lines: how many questions, which items, that they can type
`pause`, `stop`, `skip`, or `explain` in the Other field at any point, and that scoring
is out of the number of items actually attempted.

## Step 2 — Load items in chunks

Do **not** read the whole file — it is ~100 KB. Map it first:

```bash
grep -n '^## Module\|^#### Q\|^### Answer key' practice-exam-quiz.md
```

Then read only what you need with `sed -n 'START,ENDp' practice-exam-quiz.md` (or the
Read tool with `offset`/`limit`): a batch of ~10 questions plus the matching answer-key
lines for that module. Load the next batch when you reach it.

Each item looks like:

```
#### Q7 · Domain 2 — Applications and Integration
<stem>

A. ...
B. ...
C. ...
D. ...
```

Single-answer items have exactly four options (A–D). Multiple-response items say
**"(Select TWO.)"** and have five options (A–E). The per-module `### Answer key` section
holds one line per item: the letter(s), then the explanation.

## Step 3 — Ask one question at a time

For each item, in one assistant turn:

1. Print the item as markdown text: `**Q7 of 20**`, the stem, then every option on its
   own line, verbatim from the file. Do **not** print the `· Domain N — ...` tag yet.
   English first, always.
2. Right below it, print the study aid (see **Translation aid** below).
3. Call `AskUserQuestion` with a single question:
   - `question`: the stem (trim to its essential sentences if very long — the full text
     is already printed above).
   - `header`: `Q7 of 20` style (max 12 chars).
   - `multiSelect`: `false` — always, including for Select TWO items.
   - `options`: see below. Each `label` is the letter(s) only (`"A"`, `"B, C"`); each
     `description` is that option's text from the file, condensed to one line if needed.

**Single-answer items (A–D):** four options, in the file's original order. Never mark a
recommended option and never hint at the answer in the label or description.

**"Select TWO" items (A–E):** the user picks one *pair*. Build exactly four pair options:

- the correct pair from the answer key, plus
- three distractor pairs, each containing exactly one of the two correct letters where
  possible (so the choice tests both halves, not one), drawn from the five letters.
- Vary the correct pair's position between items — it must not always sit first.

Example for an item whose key is `B, C`: `A, C` / `B, C` / `B, D` / `A, E`.

### Translation aid

The user reads and answers in English; the pt-BR translation is only a help for learning
vocabulary. Under the English item, print:

```
> 🇧🇷 **Tradução**
> <stem traduzido para pt-BR>
> A. <opção A traduzida>
> B. <opção B traduzida>
> ...
>
> 📚 **Vocabulário:** *word* = palavra · *phrase* = expressão · ...
```

- Translate the stem and every option faithfully, in the same order. Keep technical terms
  in English (`tool_use`, `stop_reason`, `prompt caching`, `system prompt`, `subagent`,
  API names, parameters, model names). Do not translate code blocks — write
  `(código acima)` in their place.
- The translation must not add, drop, or sharpen anything: no hint toward the answer, no
  smoothing that makes a distractor obviously wrong. When an English word is ambiguous,
  pick the neutral rendering.
- **Vocabulário:** 3–5 general-English words or phrases from this item that a
  pt-BR developer might not know (e.g. *throttle*, *stale*, *mitigate*, *upfront*,
  *at scale*), each with its meaning in context. Skip technical terms and words that do
  not matter for the item.
- `AskUserQuestion` options stay in English (letter + English description).
- If the user says `sem tradução` / `no translation`, stop printing the aid for the rest
  of the run; `com tradução` turns it back on.

## Step 4 — Grade and explain (after **every** answer, before the next question)

Read the `**QN: X** — ...` answer-key line for that item (in this file the key line
carries the explanation and the question header carries the `· Domain N — ...` tag), then
grade. The feedback is written in **Portuguese (pt-BR)**, keeping technical terms in
English (`tool_use`, `stop_reason`, `prompt caching`, `system prompt`, `MCP server`,
`subagent`, `batch API`, `extended thinking`, etc. — never translate them). Keep it short.

- **Correct** — green check icon:

  ```
  ✅ **Correta — B**
  <1–2 frases curtas, a partir da answer key, dizendo por que B está certa.>
  *Domain N — <nome>*
  ```

- **Wrong** — red close icon:

  ```
  ❌ **Errada — você marcou C; a correta é B**
  <1–2 frases curtas, a partir da answer key, dizendo por que B está certa.>
  <1 frase dizendo por que C falha — o distractor costuma ser um fato verdadeiro
  aplicado ao problema errado; nomeie isso.>
  *Domain N — <nome>*
  ```

- On a `Select TWO` item where they got one of the two letters right, add
  `Quase — você acertou a <letra>.` (still graded as wrong).
- A `skip` gets `❌ **Sem resposta — a correta é B**` plus the same short explanation.

Explanations come from the answer key (paraphrased into pt-BR) — don't pad them with
your own theory.

The feedback must land **before** the next question. Print it, then in the same turn
print the next item and call `AskUserQuestion`. Because the question dialog can cover
earlier text, also put a one-line copy of the verdict at the start of the next
`AskUserQuestion`'s `question` field, e.g.
`✅ Q7: Correta (B). — <stem da Q8>` or `❌ Q7: Errada (você: C · correta: B). — <stem>`.
No "shall I continue?" between items.

## Step 5 — Track and checkpoint

Keep a running tally in your context for the whole run:

- question number, item id, their letter(s), correct letter(s), pass/fail,
- domain of every miss.

Every 10 questions, print a one-line checkpoint: `Checkpoint — 7/10, misses in Domain 5
(2) and Domain 8 (1).`

If the user types `pause` or `stop`, jump to Step 6 and score what was attempted.
If they type `skip`, mark the item unanswered (counts as a miss, like the real exam,
and say so). If they type `explain` or ask a follow-up, answer it, then re-ask the item
if they had not yet answered it.

## Step 6 — Readiness report

End with a compact report:

1. **Score** — `X / N (P%)`, plus elapsed time if you tracked it (`date` at start/end).
2. **Domain table** — one row per domain touched: items seen, missed, and the official
   weight, so effort maps to exam value:

   | # | Domain | Weight |
   |---|---|---|
   | 1 | Agents and Workflows | 14.7% |
   | 2 | Applications and Integration | 33.1% |
   | 3 | Claude Code | 3.1% |
   | 4 | Eval, Testing, and Debugging | 2.6% |
   | 5 | Model Selection and Optimization | 16.8% |
   | 6 | Prompt and Context Engineering | 11.0% |
   | 7 | Security and Safety | 8.1% |
   | 8 | Tools and MCPs | 10.6% |

   Flag any domain where they missed 2+ items, weighted by the table — two misses in
   Domain 2 matter far more than two in Domain 3.
3. **Verdict** — the real exam passes at 720 on a 100–1,000 scale (~72%). Use:

   | Score | Read |
   |---|---|
   | ≥ 85% | Strong on this form — move to the hard exam (`/ccdvf-hard-exam`) for the real readiness check. |
   | 72–84% | Passing territory on the practice form. Review every miss, then run the hard exam. |
   | 60–71% | Borderline — re-study the modules behind your weakest weighted domains and retest. |
   | < 60% | Re-work the module material before another timed run. |

   Always state the gate plainly: **passing this practice form is a good signal, but the
   hard exam (`/ccdvf-hard-exam`, pass ≥ 40/53) is the readiness bar. Pass that and
   you're good to book the exam.**
4. **Next actions** — 2–4 bullets naming the specific module/screen material behind
   their weakest domains (module directories are listed in `README.md`).
5. Offer once to save the report to `exam-results/<YYYY-MM-DD>-practice-<scope>.md`
   (create the directory if needed). Write it only if they say yes.

## Rules

- Never reveal or hint at the answer, the domain tag, or the key's wording before the
  user has answered. The answer key is in the same file you are reading — keep it shut.
- Quote options verbatim. Distractors are calibrated; paraphrasing them ruins the item.
- Never grade leniently. A pair answer is right only if both letters match.
- One item per `AskUserQuestion` call — feedback (✅/❌ + short pt-BR explanation) has to
  land after every answer, before the next question. Never batch feedback to the end.
- Do not skip items or reorder within a chosen scope unless the user asked for a random
  subset.
- If the user argues a graded answer, re-read the answer-key line and either concede
  (if the file supports them) or explain the distinction. The file wins.
