---
name: ccdvf-hard-exam
description: Run the 53-item CCDV-F hard mock exam in hard-prep-exam.md as an interactive, graded, optionally timed assessment - one question at a time via AskUserQuestion, with immediate right/wrong feedback, the correct answer explained on a miss, and a final pass/no-pass readiness verdict (pass is 40/53). Use when the user says "hard exam", "hard prep exam", "mock exam", "full exam simulation", "final readiness check", "am I ready to book the exam", or asks for the harder scenario-based practice run. For the easier 100-question module quiz, use ccdvf-practice-exam instead.
---

# CCDV-F hard exam runner

Turns `hard-prep-exam.md` (53 items, scenario- and trace-based, domain tags hidden on the
questions exactly like the real exam) into an interactive assessment. You are the
proctor: you ask, the user answers, you grade, you explain, you deliver the verdict.

This is the readiness gate. **≥ 40 / 53 (~75%) is a pass on this form** — if the user
clears it, they are ready to book the real exam.

The exam file is the single source of truth. Never invent questions, never reword
options, never grade from memory — always read the item and its answer-key entry from
the file.

## Step 1 — Set up the run

Ask with **one** `AskUserQuestion` call (skip it if the user's opening message already
answered):

1. **Header `Run mode`** — options:
   - `Full 53, timed (Recommended)` — 120 minutes, the realistic run.
   - `Full 53, untimed` — same items, no clock.
   - `Half now (Q1–27)` — split across two sittings.
   - `Short set (15 items)` — a temperature check, not a verdict.

Do **not** ask about feedback timing: every answer is graded and explained (Step 4)
before the next question, always.

For timed runs, capture the start time with `date '+%H:%M:%S'` and tell the user the
budget: ~2¼ minutes per item. Do not block on the clock — just report pace at
checkpoints and elapsed time at the end.

Then state the plan in two lines: item count, pass mark for that scope (proportional to
40/53 ≈ 75% for partial runs), and that they can type `pause`, `stop`, `skip`, or
`explain` in the Other field at any point.

## Step 2 — Load items in chunks

Do **not** read the whole file at once. Map it first:

```bash
grep -n '^#### Q\|^## Answer key\|^## Score bands' hard-prep-exam.md
```

Then read only what you need with `sed -n 'START,ENDp' hard-prep-exam.md` (or the Read
tool with `offset`/`limit`): ~10 questions at a time, plus the matching `**QN: X** ·`
answer-key lines. Load the next batch when you reach it.

Item shapes: single-answer items have exactly four options (A–D); multiple-response items
say **"(Select TWO.)"** and have five options (A–E). Some items embed a code block in the
stem — reproduce it verbatim. Domain tags appear **only** in the answer key.

## Step 3 — Ask one question at a time

For each item, in one assistant turn:

1. Print the item as markdown text: `**Q7 of 53**`, the stem (with any code block), then
   every option on its own line, verbatim from the file. English first, always.
2. Right below it, print the study aid (see **Translation aid** below).
3. Call `AskUserQuestion` with a single question:
   - `question`: the stem (trim to its essential sentences if very long — the full text
     is already printed above).
   - `header`: `Q7 of 53` style (max 12 chars).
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

Example for an item whose key is `B, D`: `A, D` / `B, C` / `B, D` / `C, E`.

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

Read the `**QN: X** · *Domain N — ...*` key line for that item, then grade. The feedback
is written in **Portuguese (pt-BR)**, keeping technical terms in English (`tool_use`,
`stop_reason`, `prompt caching`, `system prompt`, `MCP server`, `subagent`, `batch API`,
`extended thinking`, etc. — never translate them). Keep it short.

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
  <1 frase dizendo por que C falha — nesta prova os distractors são fatos verdadeiros
  aplicados ao problema errado; nomeie esse mismatch.>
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

Keep a running tally in your context for the whole run: question number, their
letter(s), correct letter(s), pass/fail, and the domain of every miss.

Every 10 questions print a one-line checkpoint, including pace on timed runs:
`Checkpoint — 8/10 · 21 min elapsed (on pace) · misses: Domain 5 (2).`

If the user types `pause` or `stop`, jump to Step 6 and score what was attempted, and
say clearly that a partial run is not a verdict on readiness unless they completed at
least 27 items. If they type `skip`, mark it unanswered — it counts as a miss, exactly
like the real exam, and say so. If they type `explain` or ask a follow-up, answer it,
then re-ask the item if they had not yet answered.

## Step 6 — Readiness verdict

End with a compact report:

1. **Score** — `X / 53 (P%)`, plus elapsed time and per-item pace for timed runs.
2. **Domain table** — items seen, missed, and official weight per domain:

   | # | Domain | Weight | Items on this form |
   |---|---|---|---|
   | 1 | Agents and Workflows | 14.7% | 8 |
   | 2 | Applications and Integration | 33.1% | 17 |
   | 3 | Claude Code | 3.1% | 2 |
   | 4 | Eval, Testing, and Debugging | 2.6% | 1 |
   | 5 | Model Selection and Optimization | 16.8% | 9 |
   | 6 | Prompt and Context Engineering | 11.0% | 6 |
   | 7 | Security and Safety | 8.1% | 4 |
   | 8 | Tools and MCPs | 10.6% | 6 |

   Weight the callouts: two misses in Domain 2 or 5 matter far more than two in Domain 3
   or 4, which are under 6% of the real exam combined.
3. **Verdict** — use the file's own bands (scale proportionally for partial runs):

   | Score | Read |
   |---|---|
   | 46–53 | Comfortably above the bar — polish weak domains and book the exam. |
   | 40–45 | **Pass.** Passing territory on this harder form — review every miss and you're good to go. |
   | 33–39 | Borderline — re-study the domains where you dropped multiple items (Domains 2 and 5 are half the real exam). |
   | < 33 | Re-work the modules behind your weakest domains before another timed run. |

   State the bottom line in one sentence: at **≥ 40/53 this form is a pass and the user
   is ready to book the real exam**; below 40, name the two domains to fix first.
4. **Miss list** — one line per missed item: `Q12 · Domain 2 · refusals arrive as HTTP 200`
   — the one-phrase takeaway, so the list doubles as a review sheet.
5. **Next actions** — 2–4 bullets naming the module material behind their weakest
   domains (module directories are listed in `README.md`).
6. Offer once to save the report to `exam-results/<YYYY-MM-DD>-hard-exam.md` (create the
   directory if needed). Write it only if they say yes.

## Rules

- Never reveal or hint at the answer or the domain tag before the user has answered. The
  answer key and the domain tags are in the same file you are reading — keep them shut.
  Hidden domain tags are part of this form's realism.
- Quote stems and options verbatim, including code blocks. Distractors are calibrated;
  paraphrasing them ruins the item.
- Never grade leniently. A pair answer is right only if both letters match. An
  unanswered item scores as wrong.
- One item per `AskUserQuestion` call — feedback (✅/❌ + short pt-BR explanation) has to
  land after every answer, before the next question. Never batch feedback to the end.
- Ask items in file order (Q1 → Q53) unless the user asked for a random subset; the form
  interleaves domains deliberately.
- If the user argues a graded answer, re-read the answer-key line and either concede (if
  the file supports them) or explain the distinction. The file wins.
- Do not soften the verdict. If the score is below 40, say they are not ready yet and
  name what to fix.
