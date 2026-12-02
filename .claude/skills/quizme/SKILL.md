---
name: quizme
description: Quiz the user on their course notes with spaced repetition. Asks one question at a time, grades answers, and tracks progress in the Quiz Bank directory so questions answered correctly come back less often. Use when the user types /quizme, optionally with a course or topic and a count (e.g. "/quizme concurrency 10").
---

# /quizme: Spaced-Repetition Quiz

Quiz the user on their vault notes. Correct answers move to longer review intervals; wrong answers come back soon. Progress lives in `Quiz Bank/`, outside the course folders.

## Arguments

`/quizme [course or topic] [count] [new|review|weak]`

- Course/topic: match against top-level course directories (e.g. "concurrency" -> `Concurrency, Parallelism, and Rust`). If omitted and there is more than one bank, ask which course. Default count: 10.
- `review`: only due questions. `new`: only unseen questions. `weak`: only questions in box 1 or 2. Default: due first, then new.

## Files

For each course, `Quiz Bank/<Course Name>/bank.json`. Create the directory and file on first use. Structure:

```json
{
  "course": "Concurrency, Parallelism, and Rust",
  "questions": [
    {
      "id": "short-kebab-slug",
      "topic": "Memory Consistency",
      "type": "Concept | Trace | Code | Compile?",
      "question": "...",
      "answer": "...",
      "source": "relative path of the note it came from",
      "box": 1,
      "due": "YYYY-MM-DD",
      "streak": 0,
      "history": [{"date": "YYYY-MM-DD", "result": "correct | partial | wrong"}]
    }
  ]
}
```

Also keep `Quiz Bank/<Course Name>/Progress.md` (regenerate after each session): counts per box, number due today, per-topic accuracy, and a "Weak spots" list (questions in box 1 or 2 with recent wrong answers). Plain markdown, no emojis. Do not duplicate the full question text there; use the ids.

## Leitner Schedule

| Box | Next review after a correct answer |
|---|---|
| 1 | 1 day |
| 2 | 3 days |
| 3 | 7 days |
| 4 | 14 days |
| 5 | 30 days |
| 6 (mastered) | 60 days |

- **correct**: box + 1 (max 6), `streak` + 1, `due` = today + that box's interval.
- **partial** (right idea, missing a key piece): stay in the same box, `due` = tomorrow.
- **wrong**: box = 1, `streak` = 0, `due` = tomorrow.
- A question "already known" is one in box 4 or higher. Do not ask those until due.

## Procedure

1. Get today's date from the system (use `date +%F`), do not guess.
2. Read the course's `bank.json` (empty bank if missing).
3. Build the session list: all questions with `due <= today` (oldest due first, lowest box first), then fill with new questions up to the count.
4. **New questions**: first use unseen questions from `<Course>/Study Guide.md` (parse `**Qx.y [Type]**` items and their answer callouts into the bank). When those run out, or the user asks about a specific topic, write new questions from the course notes. Follow the rules below. Never re-ask something already in the bank; check ids and near-duplicates.
5. Ask **one question at a time** in plain chat text. Wait for the user's answer. Do not show the answer or hint beforehand. Do not use the AskUserQuestion tool for quiz questions.
6. Grade the answer against the stored answer and the notes: say correct / partial / wrong, then give the correct answer, and for partial or wrong, explain the missing piece in 1 to 3 sentences with a link to the note (`[[...]]`). Be honest: do not mark vague answers correct. The user may overrule ("I knew that" or "mark it wrong"); respect their rating.
7. Update the question's fields in memory. Write `bank.json` back after **every** question so progress survives an interrupted session.
8. After the last question, show a short summary: score, questions that moved up, questions that dropped to box 1, how many are due tomorrow and in the next week. Regenerate `Progress.md`. Offer to continue.
9. If the user says "stop" or "quit" at any time, write the bank and give the summary.

## Writing New Questions

- Source only from the user's main-body class notes. Skip anything marked "beyond lecture", Deep Dive, or Edge Cases files, unless the user asks.
- Use the course's own terminology (see CLAUDE.md "Strict Course Terminology").
- Prefer "why" and "what happens when" questions, traces, and does-it-compile code questions over rote definitions. Mix types.
- Each question must be answerable in a few sentences, and have a self-contained answer key you could grade against.
- Add a `source` note path so the user can review the material.
- Assign a unique kebab-case `id`; new questions start at `box: 1`, `due` = today, empty history.

## Rules

- Never stage, commit, or run any git command. Quiz Bank edits are left as working-tree changes. If asked to commit, follow the CLAUDE.md ask-first rule.
- Do not edit course notes, `Study Guide.md`, or any `Index.md` as part of a quiz. If a note is wrong or ambiguous, tell the user at the end and let them decide.
- Keep the tone short and direct; no emojis. Do not reveal upcoming questions.
- If there are no due questions and no unseen ones, say so, show when the next question is due, and offer to generate new questions for a chosen topic.
