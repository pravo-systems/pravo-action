# pravo-action

Runs [pravo](https://github.com/pravo-systems/pravo) in a GitHub Actions workflow: `plan`, `apply`, `drift` and `discover`, reported on GitHub.

```yaml
permissions:
  contents: read
  pull-requests: write
  issues: write
jobs:
  plan:
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pravo-systems/pravo-action@v1
        with:
          command: plan
          working-directory: app
```

- `plan` stores the plan, keeps one comment on the pull request up to date, and sets the outputs `plan-id`, `has-changes`, `change-kinds`, `exit-code` and `report`. A plan that a policy refuses is commented and fails the job. The comment is the report of `pravo plan --markdown`: a coloured row for each change, a graph of how the changes connect, a box for a refusal or an approval that the plan waits for, and the command that applies it. It ends with a link to the run that wrote it. The summary of the job shows the same report.
- `has-changes` is `true` for any plan that would change the state, and such a plan is stored and has a `plan-id`: a plan that only changes an output, moves a record or imports an object counts as much as one that changes a resource. A plan with nothing to do is `false`, stores nothing and has no `plan-id`. `change-kinds` says what changes, as a comma-separated list of `resources`, `outputs`, `moves`, `imports` and `policies`, so that a workflow can tell them apart: `contains(steps.plan.outputs.change-kinds, 'outputs')`. It is empty when `has-changes` is `false`, and when the installed pravo is older than the release that reports kinds.
- `apply` takes `plan-id`. The summary of the job shows what was applied, and for an apply that stopped which changes were made, which failed and which did not start (`pravo apply --markdown`). With a pravo from before that report, and for an apply that ends before it begins, the summary is one line that says what the exit code means.
- `drift` and `discover` keep one open issue up to date with what they find and close it when nothing is left. They pass unless `fail-on-findings` is `true`.
- `tags` takes one `NAME=VALUE` a line and passes each as `-t`. The comment and the issue are kept for each set of tags, so a job for each environment (`env=dev`, `env=prod`) of one directory reports on its own.

The action installs pravo with [setup-pravo](https://github.com/pravo-systems/setup-pravo). Set `version` to pin it, or `install: false` after your own install step. The pravo it runs must have `--markdown` (0.1.0 or newer).

The credentials of the providers and the state are the workflow's: set them in `env`, or log in to the cloud in an earlier step. A review on GitHub is not an approval that pravo counts; see "Run pravo from a workflow" in the pravo docs.

See `action.yml` for every input.
