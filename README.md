# gh-failfocus-v2

See the useful errors in a failed GitHub Actions run, one per failed step.

```text
$ gh failfocus-v2 https://github.com/owner/repo/actions/runs/123456789
Run: https://github.com/owner/repo/actions/runs/123456789
Findings: 2

1. tests / Run pytest
   Likely error: E   AssertionError: assert 403 == 401
   Why selected: specific exception or assertion
   Log: https://github.com/owner/repo/actions/runs/123456789/job/987654321
   Try locally: pytest tests/test_auth.py::test_expired_token

2. build / Compile
   Likely error: src/app.ts(5,2): error TS2322: Type string is not assignable to number
   Why selected: TypeScript compiler diagnostic
   Log: https://github.com/owner/repo/actions/runs/123456789/job/987654322
```

Version 2 runs as a separate GitHub CLI extension command: `gh failfocus-v2`.

## What changed in version 2

- Reports a finding for each failed step instead of choosing one line for the whole run.
- Accepts a numeric run ID or a GitHub Actions run URL, including GitHub Enterprise hosts.
- Explains why each line was selected and recognizes common package-manager failure codes.
- Limits local test command suggestions to evidence from the same step.
- Redacts common token, bearer, password, and secret-value patterns in output. This is best-effort filtering, not a guarantee that every secret is removed.
- Returns structured JSON with `version`, `runUrl`, `conclusion`, `findings`, and `candidateCount`.

No logs are sent to an AI service. The extension invokes `gh run view` locally to read metadata and failed-step logs.

## Requirements

- GitHub CLI (`gh`), signed in to the relevant GitHub host
- Node.js 20 or newer
- Bash for the extension launcher

## Install

When this folder is published as a repository named `gh-failfocus-v2`:

```sh
gh extension install OWNER/gh-failfocus-v2
```

For a local checkout:

```sh
gh extension install .
```

The root `gh-failfocus-v2` launcher must have its executable Git bit set. On Windows, after adding it to Git, run `git update-index --chmod=+x gh-failfocus-v2` before committing.

## Usage

```sh
gh failfocus-v2 123456789
gh failfocus-v2 123456789 -R owner/repo
gh failfocus-v2 https://github.com/owner/repo/actions/runs/123456789
gh failfocus-v2 123456789 --attempt 2 --json
```

Analyze a previously saved failed-step log without `gh`:

```sh
node src/cli.js --log-file failed.log
node src/cli.js --log-file failed.log --json
```

The extension does not change a run, repository, or local project files. A finding's log link points to the job when GitHub provides its URL; otherwise it points to the run. Suggested pytest, Vitest, and Jest commands may still require the same dependencies and setup as CI.

## Limits

The selection is a heuristic. A reported line may be a symptom rather than the root cause. GitHub CLI can sometimes omit step associations from its log output, and some workflow failures have no failed-step logs. In those cases the output may show an unknown step or no specific error. Review the full log before acting on a finding or sharing its output.

## Development

No package installation is needed:

```sh
node --test
node src/cli.js --help
```

MIT licensed.
