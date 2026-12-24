---
name: explain-change
description: Teach Brandon a feature or pull request in this repo, quiz him on it one question at a time, then save what he got wrong to LEARNING.md. Use when he asks to be walked through, taught, tested or quizzed on a change, feature or PR.
argument-hint: "[feature name or PR number]"
---

# Explain a change

Target: $ARGUMENTS

The goal is that Brandon can explain this code himself in an interview. Don't change app code while using this skill.

## 1. Find the change

- No target: list the features in `LEARNING.md`, mention any with unticked items under "Things to revisit", ask which
  one he wants, and wait.
- Feature name: read its entry in `LEARNING.md`, then the code it points to.
- PR number: read it with `gh api repos/{owner}/{repo}/pulls/<n>` and `gh api repos/{owner}/{repo}/pulls/<n>/files`.
  If it isn't merged, fetch the code with `git fetch origin pull/<n>/head` and read it with `git show FETCH_HEAD:<path>`,
  without switching branch.

Always read the current code before explaining. If `LEARNING.md` disagrees with it, trust the code and tell him.

## 2. Walk him through it

- Start with one or two plain sentences: what it does and why it exists.
- Say what's new and what is his own code that was moved. Don't re-teach his own code; explain what changed about it.
- Then go through the code in the order it runs, one small part at a time, with `file:line` references. Use one small
  worked example with real values throughout.
- Explain any technical word the first time it appears.
- Stop after each part and wait for him to say carry on or ask something.

## 3. Quiz him

Ask before starting. Then ask 5 questions, unless he wants a different number.

- **One question per message. Then stop and wait for his answer.** Never show the next question or the answer early.
- Ask open questions in normal chat, not multiple choice.
- Start with any unticked "Things to revisit" items for this feature. Then mix: what it does, why it's built that way,
  tracing a small example, what breaks if a line changes, and a comparison with another approach. Use the interview
  questions in `LEARNING.md`, but not only those.
- Work out the right answer from the code before marking his.
- Mark honestly: right, partly right or wrong. Say what was missing in a sentence or two. Don't call a vague answer right.
- If he's stuck, give one hint and let him try again. Needing the hint counts as partly right.
- "I don't know" counts as wrong. Explain it, then move on.

## 4. Save what he got wrong

Do this when the quiz ends, including if he stops early. Edit only "Things to revisit" in `LEARNING.md`:

- Remove the "Nothing yet" line if it's there.
- Add one item for each wrong or partly right answer. If that question is already listed, update it instead:

  ```
  - [ ] **<feature>** (<YYYY-MM-DD>): <question>
    - Mixed up: <what was wrong or missing in his answer>
    - Remember: <the right answer in one or two sentences>
    - Look at: `<file>`, `<function>`
  ```

- Tick (`- [x]`) any older item he got right without a hint this time. Don't delete items.
- If he got everything right, add nothing.

Finish with his score, the one thing most worth re-reading, and what you saved. Then ask whether to commit
`LEARNING.md` on a `claude/` branch: in a cloud session the notes are lost if they aren't pushed.
