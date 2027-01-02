# @cerberauth/gha-reportx

Shared [reportx](https://github.com/cerberauth/reportx) CLI flag and PR-comment
helpers for CerberAuth's reportx-based GitHub Action wrappers
([jwtop-action](https://github.com/cerberauth/jwtop-action) today, others
later), so the PR-comment summary and `--output`/`--report-url` flag wiring
aren't reimplemented per repository.

## Installation

The package is published to GitHub Packages, not npmjs.com. Add an `.npmrc` to
the action's repository:

```ini
@cerberauth:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

then install it with a token that can read packages (in CI,
`NODE_AUTH_TOKEN: ${{ github.token }}` with `packages: read` permission):

```sh
npm install @cerberauth/gha-reportx
```

This package has `@actions/core` and `@actions/github` as peer dependencies —
install whichever versions your action already depends on.

## API

### Flags (`src/flags.ts`)

Helpers for reportx's own CLI flags (`--output`, `--output-format`,
`--report-url`, `--report-format`, `--report-header`, `--show-all-findings`,
`--no-color`, `--quiet`), so actions can expose first-class inputs for them
without hand-crafting a raw `args` input.

- `hasFlag(args: string[], flag: string): boolean` — whether `flag` (as `--flag`
  or `--flag=value`) is already present in `args`.
- `parseFormatFlag(args: string[]): string | undefined` — reads a `--format`
  flag's value out of `args`.
- `parseOutputFlags(args: string[]): { path?: string; format?: string }` — reads
  `--output` and `--output-format` out of `args`.
- `tempReportPath(format: string): string` — a temp file path (under
  `RUNNER_TEMP`, falling back to the OS temp dir) with the extension reportx
  uses for the given `--output-format` value.
- `appendReportxFlags(commandArgs: string[]): void` — reads the standard
  reportx-related action inputs (`output-format`, `output-path`, `report-url`,
  `report-format`, `report-headers`, `show-all-findings`, `no-color`, `quiet`)
  via `@actions/core`'s `getInput` and appends the matching CLI flags to
  `commandArgs`, unless already present.

### Comments (`src/comment.ts`)

Helpers for turning a reportx JSON report (see
[format/json.go](https://github.com/cerberauth/reportx/blob/main/format/json.go)
and [finding.go](https://github.com/cerberauth/reportx/blob/main/finding.go) for
the schema) into a PR comment.

- `isPullRequestEvent(): boolean` — whether the current workflow run was
  triggered by a `pull_request` or `pull_request_target` event with a pull
  request in the payload.
- `workflowRunUrl(): string` — a link to the current workflow run, used as a
  fallback when the full findings summary doesn't fit in a PR comment.
- `buildCommentBody(reportJson: string, options: { toolName: string; docsUrl: string; scanId?: string }): string`
  — builds a comment body in two parts, mirroring how tools like
  [super-linter](https://github.com/super-linter/super-linter) format their own
  summary comment: a visible summary table, or a congrats message when there are
  none, followed by a hidden `<details>` block carrying every field reportx
  reports for each finding (description, remediation, CWE, OWASP Top 10, CVSS,
  references, ...). The table has one row per finding (endpoint, severity,
  vulnerability, docs link), grouped by endpoint and sorted by severity, then
  confidence, within each endpoint; the details block uses the same grouping. A
  report carrying `confidence` also gets a column for it. Severities get a
  colored marker (🔴 Critical, 🟠 High, 🟡 Medium, 🔵 Low, ⚪ Info), since
  GitHub comments can't color text. Each finding links to its own docs page
  (`references[0]`, which reportx also uses as the SARIF rule `helpUri`), or to
  `docsUrl` when it has none. Like super-linter's comment, the footer shows the
  scanner version, the scan target and how many checks ran (from the report's
  `metadata` and `coverage`). When the comment would exceed GitHub's size limit,
  the details block is dropped in favour of a link to the workflow run; if even
  the summary table is too large, it falls back to a per-severity count table
  plus that link. Pipes and line breaks in finding titles and URLs are escaped
  so they can't break the table. `toolName` and `docsUrl` are used in the
  heading, footer, and to scope the marker used to find/update this comment on
  future runs (so different tools commenting on the same PR don't clobber each
  other's comments). Pass `scanId` when a single workflow run performs several
  scans with the same tool on the same PR (e.g. one per matrix target) — it's
  folded into the marker and heading so each scan gets and keeps its own comment
  instead of overwriting the others; any string unique per scan works, e.g. the
  scanned target's URL or the job/matrix label. Only `active` findings are
  listed; mitigated findings, accepted risks and false positives are counted in
  a note instead. A finding with evidence shows the request proving it, and the
  one it was compared to, without headers nor bodies.

- `postScanComment(token: string, body: string): Promise<void>` — creates or
  updates the PR comment carrying `body` (identified by the marker on its first
  line, as produced by `buildCommentBody`). No-ops outside of pull requests.
  Logs a warning instead of throwing on failure (e.g. a token without
  `pull-requests: write` on pull requests from forks), since commenting is a
  best-effort convenience on top of the scan. Every page of existing comments is
  searched, so busy pull requests don't end up with duplicates.

### Example

```ts
import { getInput } from '@actions/core'
import {
  appendReportxFlags,
  buildCommentBody,
  isPullRequestEvent,
  postScanComment
} from '@cerberauth/gha-reportx'
import { readFileSync } from 'fs'

const args = ['scan']
appendReportxFlags(args)

// ... run the tool with `args`, writing a reportx JSON report to some path ...

if (isPullRequestEvent()) {
  const reportJson = readFileSync('report.json', 'utf8')
  const body = buildCommentBody(reportJson, {
    toolName: 'my-tool',
    docsUrl: 'https://www.cerberauth.com/docs/my-tool/'
    // Only needed when a single workflow run scans several targets (e.g. a
    // matrix build), so each gets its own comment: scanId: getInput('target')
  })
  await postScanComment(getInput('github-token'), body)
}
```

See [examples/post-demo-comments.mjs](examples/post-demo-comments.mjs) for a
runnable version of the above, wired up in
[`.github/workflows/example-pr-comment.yml`](.github/workflows/example-pr-comment.yml)
to post both a with-findings and a no-findings comment on this repo's own pull
requests.

## License

This repository is licensed under the MIT License @
[CerberAuth](https://www.cerberauth.com/).
