# Disabled legacy workflows

The grading and template-purification workflows are intentionally outside
`.github/workflows` and cannot be triggered by GitHub Actions. They were
imported from the course material and have not been run in this repository.

- `run-checks.yml.disabled` runs student-controlled branch code in a job that
  also uses repository and organization credentials. Dispatch input values are
  interpolated into shell commands.
- `purify-template.yml.disabled` interpolates dispatch input into destructive
  `find` and `git` commands and was also configured to run on closed PRs.
- `submit-score.yml.disabled` interpolates dispatch input into shell and posts
  scores with a secret token to an external service.

Do not rename these back to `.github/workflows/*.yml` until they are
redesigned, the external destinations and credentials are verified, and
inputs are strictly validated. Keep student code execution in a separate
unprivileged job from credential-using steps.
