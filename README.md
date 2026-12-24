# TestParity GitHub Action

Run TestParity in an existing workflow after checkout and after setting up your project's test runner. The action uses Node.js 22+ and PHP 8.4+ to run the CLI. It downloads the pinned TestParity PHAR and verifies its release checksum, unless you pass an installed executable with `cli`.

```yaml
name: TestParity
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  coverage:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: shivammathur/setup-php@v2
        with:
          php-version: '8.4'
      # Install your project's test dependencies here.
      - uses: testparity/actions@v1
```

The action runs the test command from `parity.yaml` to generate per-test coverage. Use `mode: check` if your workflow already generates coverage. Failed parity checks still produce a report and fail the workflow. PR commenting is on by default for same-repository PRs and updates a single comment. To turn it off, set `post-on-pr: 'false'`.

## Hosted reports

Copy the upload URL from TestParity project settings to the `TESTPARITY_UPLOAD_URL` GitHub Actions variable and store the project token as the `TESTPARITY_UPLOAD_TOKEN` secret. Replace the action step with:

```yaml
- uses: testparity/actions@v1
  id: testparity
  with:
    hosted-url: ${{ vars.TESTPARITY_UPLOAD_URL }}
    hosted-token: ${{ secrets.TESTPARITY_UPLOAD_TOKEN }}
```

Pushes upload under the branch name. PR uploads use `pull/<number>` and record the commit actually checked out by the workflow. PR comments link directly to the uploaded run, and the link is available as `steps.testparity.outputs.report-url`. Links are public only for projects with public reports enabled. If the token is omitted, the check and PR comment still work without hosted publishing.

### Compare the gap against the PR target

1. Generate full-suite Clover XML in both the target branch and PR workflows.
2. Add `suite-coverage: coverage.xml` and point `cli` at an executable that emits hosted gap fields in JSON. This capability is in [CLI PR #6](https://github.com/testparity/cli/pull/6) and is absent from the default v1.5.0 PHAR, which uses the suite input for executable-line evidence only.
3. Run both workflows against the same hosted project on a platform release with action comparison support. The target branch must upload the exact base commit shown on the PR. The comment reports the mean percentage-point change and file counts by direction across comparable files. A missing base or missing gap data is shown explicitly.

## Inputs

### Gate regressions without enforcing existing gaps

Generate a fresh base-commit report with this action using `fail-on-findings: 'false'` and `post-on-pr: 'false'`. Upload its `report-directory/report.json` as an artifact, download it in the PR coverage job, and pass its path as `baseline-report`. Use a separate unprivileged job checked out at the exact PR base SHA with the same configuration, CLI, runtime and coverage generation. Never run PR code in a job with write permissions or secrets, and never use `pull_request_target` to generate coverage.

```yaml
- uses: testparity/actions@v1
  with:
    fail-on-findings: 'false'
    baseline-report: .parity/baseline/report.json
    post-on-pr: 'false'
```

Supplying a baseline enables the regression gate even when `fail-on-findings` is false. It rejects decreased `matched-coverage` percentages, newly failing rules (including missing tests), lost coverage evidence/rules, and newly failing report-level checks. Existing unchanged failures and improvements pass. New sources must have no failed checks. Missing mappings for sources still present on disk fail; deleted sources are allowed. Structure renames require a fresh baseline while the original source still exists. Invalid or duplicate report entries fail closed. Generate a fresh baseline for every PR; an old artifact is not a substitute for coverage at the current base commit.

With a CLI that emits version-1 `lineCoverage` evidence, the gate also rejects lost associated coverage on unchanged executable lines and uncovered new executable lines, even when the overall percentage improves. Existing uncovered lines remain allowed. Physical source-line hashes align unchanged lines across insertions and deletions without including source code in the report. Changed statements must be covered; deleted statements need no coverage. Ambiguous repeated statements fail unless every possible alignment proves the uncovered line was already an uncovered executable line. Changed files requiring more than 4,000,000 alignment cells fail explicitly rather than skipping comparison.

The default v1.5.0 PHAR emits line-level JSON evidence for supported coverage readers. Native PHPUnit XML can omit unhit statements: supply full-suite Clover using `suite-coverage` in both jobs to establish the complete executable-line set. The default CLI receives this input for JSON evidence as well as Markdown. For compatibility, custom `cli` executables receive it for JSON only when hosted publishing is enabled; custom baseline-only integrations must supply complete executable-line evidence themselves, or use the default CLI.

Legacy baseline/current reports continue to use the percentage gate, explicitly labeled in Markdown and the comparison artifact; equal percentages cannot establish line-level coverage in this mode. Once the baseline has line evidence, removing it from the current report fails. Incomplete or malformed line evidence fails closed. Use the same CLI with complete executable-line coverage in both jobs to enable line-level comparison. Reports are supplied by the caller and their provenance is the workflow's responsibility; review coverage configuration changes. The action does not execute baseline content.

The Markdown report includes the gate outcome, and `baseline-comparison.json` is saved alongside the normal reports. `report.json` retains the CLI's findings. Use `if: ${{ !cancelled() }}` on artifact staging/upload steps to retain reports after a regression fails the final action step.

| Input | Default | Purpose |
| --- | --- | --- |
| `mode` | `test` | Generate per-test coverage before checking, or use `check` for existing artifacts. |
| `config` | `parity.yaml` | Project configuration file. |
| `working-directory` | `.` | Directory used for tests and checks. |
| `cli` | v1.5.0 PHAR | An installed executable or path relative to the working directory. |
| `suite-coverage` | | Full-suite Clover XML file path. |
| `fail-on-findings` | `true` | Set to `false` to report rule violations without failing CI. Errors generating a report still fail CI. |
| `show-tests` | `false` | Forward `--show-tests` to the CLI. The JSON and Markdown reports list counts only, so it currently has no effect on them. |
| `baseline-report` | | Base commit JSON report path relative to the working directory. Enables a regression gate independent of advisory mode. |
| `post-on-pr` | `true` | Set to `false` to skip the comment. |
| `comment-key` | `default` | Set a different key per project if several action steps post on the same PR. |
| `hosted-url` | | HTTPS project upload endpoint. |
| `hosted-token` | | Project CI token from GitHub Actions secrets. |

Fork and Dependabot PRs run the check without uploading or commenting. Use the `pull_request` event. See [GitHub's workflow permissions documentation](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#permissions).

Use the `report-directory` output to upload `report.md` and `report.json` as workflow artifacts. For workflows that keep pull-request write permission in a separate job, set `post-on-pr: 'false'` and pass the uploaded Markdown artifact to `testparity/actions/.github/workflows/parity-comment.yml@v1.1.0`. Set a distinct `comment-key` for each report on the same PR.

[![advertisement](https://ads.servead.net/i/cab76d2b-ad2e-43ac-812c-852108bcc785.svg)](https://ads.servead.net/c/cab76d2b-ad2e-43ac-812c-852108bcc785)
