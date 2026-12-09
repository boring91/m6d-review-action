# Rules

## Review findings

- Check each finding against the code before acting. Reviewers are sometimes wrong.
- Fix a finding only when you can say which real user hits it and how, in normal use. Skip edge cases like crashes between steps, double failures, absurd inputs, rare timing bugs, and minor issues that clear on retry.
- Pick the smallest fix. Use something that already exists before adding a lock, retry loop, queue, table, or abstraction.
- When you skip a finding, say why. In a local review, put the reason in your report. On a pull request, reply in the review thread.
