# Rules

## Review findings

- Check each finding against the code before acting. Reviewers are sometimes wrong.
- Weigh how likely the problem is in real use and how much it harms the user. Fix it when the two together justify the work. Fix a rare problem when the harm is serious. Fix a minor problem when many users will hit it. Skip a problem that is both unlikely and minor. Harm is minor when it is cosmetic, goes away on its own or on a retry, or is easy to undo.
- Always fix a finding when the code breaks a rule written in the repository, such as one in `AGENTS.md` or `REVIEW.md`. Likelihood does not matter.
- Pick the smallest fix. Use something that already exists before adding a lock, retry loop, queue, table, or abstraction.
- When you skip a finding, say why. In a local review, put the reason in your report. On a pull request, reply in the review thread.
