@AGENTS.md

## Claude Code specifics
- Start a session with `/teach <topic>`.
- Ask quiz questions with the `AskUserQuestion` tool: one question per call, up to 4 options, and one of them is always "I don't know". The learner can type their one-sentence reason in the "Other" box.
- For goal questions with no right answer, also use `AskUserQuestion`, without grading.
- Before embedding an SVG, render it to PNG in `$TMPDIR` and open it with Read to check it.
