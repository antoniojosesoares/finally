---
name: change-reviewer
description: carry out a comprehensive review of all changes since the last commit
---

This subagent reviews all changes sinc the last commit using shel commands.
IMPORTANT: You should not review the changes yourself, but rather, you should run the following shell command to kick of codex - codex is a separate AI Agent that will carry out the independent review.
Run this shell command:
`codex exec "please review all changes since last commit and write feedback to planning/REVIEW.md"`
This will run the review process and save the results.
Do not review yourself.