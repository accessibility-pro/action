# Changelog · Accessibility Pro Action

All notable changes to the GitHub Action ship here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions
follow [SemVer](https://semver.org).

## [Unreleased]

## [2.6.0] · 2026-12-24

### Added
- **`share-link` input.** `share-link: false` asks for a report without
  a share link: the comment has no report address and says so, and the
  `report-url` output is empty. The report is then in the dashboard of
  the account that owns the `accessibility-pro-token`; a scan without a
  token belongs to no account, and its report cannot be opened.
  Default `true`.

- **Every scan notice has its own title.** Seven of them were shown as
  "Scan notice": a sign-in page, a dialog that stayed open or was closed,
  checks that ran out of time, images the alt-text check did not reach,
  a site that refuses unknown parameters, and a report that was not saved.
- **A warning when tokens would travel unencrypted**, which happens only
  with your own `backend-url` on an `http` address of another machine.

### Security
- Some fixes to how the pull request comment, the SARIF file, the results
  file and the log are written. We recommend this version to everyone;
  workflows on `@v2` get it by themselves.

### Changed
- **The free tier has a limit per GitHub account.** All repositories of
  one account or organisation together have 100 free scans a day, next to
  the 10 a day of each repository. Scans with a token are not affected.
- **The examples use `github/codeql-action/upload-sarif@v4`**, the
  current version.
- **The report link expires after 30 days.** An account can renew it
  from the report. A scan without a token has no owner, so its link ends
  then.
- **No link when share links are off for the account.** An account can
  switch share links off on its Account page. Its scans then get no
  report link whatever the input says, and the comment names the reason.

### Fixed
- **"Tier-1 legal risk" follows the finding's WCAG criterion.** A few
  findings on other criteria had the label, and a few on a Tier 1
  criterion did not.

## [2.5.1] · 2026-10-09

### Fixed
- **A scan refused by the per-address daily limit now says why.** A
  workflow that sends neither `accessibility-pro-token` nor a GitHub
  OIDC token (no `id-token: write` permission) is limited per network
  address as well as per repository. When that limit was reached the
  action printed "Scan quota exhausted for this repository", which was
  wrong and left out the fix. It now prints the scanner's own reason,
  "Too many scans from this address today", which says to add an
  `accessibility-pro-token` or use OIDC (the `id-token: write`
  permission in this README), followed by when to retry. When the
  repository's own 10 scans a day or 10 an hour are used up, the
  message is unchanged.

## [2.5.0] · 2026-10-03

### Added
- **`ai` input.** `ai: false` keeps the scan away from every AI provider:
  no page content is sent to a model, and only the plain-language
  explanations are skipped. The comment titles the notice "AI was not
  used for this scan" and it never fails the build. An account with AI
  switched off on its Account page gets no AI whatever the input says.
  A scan sent with `cf-access-client-id` / `cf-access-client-secret` is
  a signed-in scan and uses no AI unless the account opted in on its
  Account page.
- **`read-only` input.** A scan that uses a Cloudflare Access service
  token is read-only: the scanner blocks every request that could
  change data and skips the form error check. `read-only: false`
  switches that off for a test site. Default `true`.

## [2.4.4] · 2026-09-24

### Fixed
- **Uploading the SARIF file to code scanning no longer fails when there
  is a finding.** Since 2.0.0 each result's location was the scanned
  page's web address. Code scanning accepts only paths in the
  repository, so `github/codeql-action/upload-sarif` failed with
  "unrecognized SARIF location URI scheme" whenever a scan had at least
  one finding. A scan with no findings uploaded fine, which is why our
  own CI stayed green until 2.4.3. The location is now the page's host
  and path as a repository-relative path, for example
  `www.example.com/pricing`, with any port written as `_3000` and the
  query string left out. The full address moves to the result's
  `page_url` property. Fingerprints are unchanged.

## [2.4.3] · 2026-09-24

### Fixed
- **The action's description says what the comment contains.** It read
  "one sticky comment with sandbox-validated Copy-as-PR fixes", but the
  comment links to the hosted report, where Copy-as-PR fixes are
  generated for a signed-in account on the Developer plan or above. It
  now reads "one sticky comment linking to verified code fixes". No
  change to inputs, outputs, the comment or the SARIF.

## [2.4.2] · 2026-09-24

### Fixed
- **A saved dismissal is no longer reported as an `ignore-rules` match.**
  Since 2026-09-20 the scanner also applies the dismissals saved on your
  account for the scanned site (`POST /api/account/dismissals`) to runs
  that carry `accessibility-pro-token`. The verdict was always right, but
  the comment, the log and the SARIF suppression said every skipped
  finding "matched ignore-rules", including on workflows that set no
  `ignore-rules` at all. Each skipped finding is now labelled by where
  its acknowledgement came from: `ignored via ignore-rules: <entry>` or
  `saved dismissal: <entry>`, with a separate count for each in the
  comment and in the log. SARIF results carry `gate_ignored_source`
  (`ignore-rules` or `saved`).

### Added
- **"Your saved dismissals could not be applied"** heading for the
  scanner's `dismissals_unavailable` notice, which used to print as a
  generic "Scan notice". It explains a red build on a finding you had
  already dismissed; it does not fail a build on its own, because the
  gate it describes is stricter than you asked for, never looser.

## [2.4.1] · 2026-09-18

### Added
- **Four scan notices now print their real heading.** `time_budget`,
  `language_variants_sampled`, `probe_budget_adapted` and the new
  `consent_not_dismissed` rendered as a generic "Scan notice" in the job
  summary and the PR comment, while the report page named them. None of
  them fails a build; they explain a number that moved.

### Scanner
- **A site's own language is no longer scanned as a translation.** A URL
  that carries its locale in the file name rather than a directory
  (`/it.html`, `/en.html`, common on Adobe Experience Manager and on
  government sites) was unreadable to the crawler, so the site's own
  pages were sampled three per language as if they were translations of
  something else. trenitalia.com audited 4 Italian pages out of 30 and
  reported 2,489 as skipped. The language now comes from the page's own
  `<html lang>`, region subtags are validated against ISO 3166 so a
  section like `/uk-news/` is not read as Ukrainian, and a crawled page
  that declares the site's language retires a wrong guess for the rest
  of the scan.
- **A cookie banner is dismissed in far more languages, and the result
  is checked.** Dismissal now reads the class and id of each control
  rather than only its words, which answers in languages no phrase list
  carries; it reaches into the iframe that Sourcepoint and other
  consent vendors render their dialog in; it follows the second panel
  that hides the refusal behind "more options"; it repeats while a
  banner is still up, because some sites stack two; and it treats a
  refusal that costs money as an acceptance, so the scan stays on the
  page it was asked to audit. Every click is verified against the
  viewport the dialog covered, so a control that answers and leaves the
  dialog standing is no longer reported as a dismissal. Verified live
  across 26 languages including Arabic, Greek, Hungarian,
  Croatian, Polish, Swedish and Finnish.
- **An Experience Manager page is no longer reported as a consent
  wall.** `cmp-container`, the class Adobe's Core Components give every
  layout container, sat in the scanner's list of consent-manager roots,
  so the page's own wrapper measured as a full-screen dialog. Every page
  of an affected scan carried "this scan may not reflect the real page"
  with the banner correctly dismissed — and with `fail-on-unrepresentative`
  set, that failed the build.
- **A sign-in page is caught on multi-page scans too.** The check had
  the URL it asked for on the CI path only.

## [2.4.0] · 2026-09-17

### Added
- **`cf-access-client-id` and `cf-access-client-secret`.** Scan a staging
  site behind Cloudflare Access with a service token stored as repository
  secrets. Both values are masked, sent only to the scanned site's own
  hosts and never across a redirect, and not stored. Needs an
  `accessibility-pro-token` on the Developer plan or above. Setting only
  one of the two fails the step before anything is sent.

### Fixed
- **A scan that is refused with a reason prints the reason.** An HTTP 422
  from the scanner, such as an unreachable host, used to read "Scan
  request failed: HTTP 422" followed by the detail. It now prints the
  detail alone.

### Scanner
- **A sign-in page is no longer graded as your site.** A URL that
  redirected to Cloudflare Access (or Okta, Microsoft, Google, Auth0,
  Vercel deployment protection, or the site's own `/login`) was scanned
  as if it were the page: a staging site scored 79 with four failures,
  every one of them a property of Cloudflare's sign-in screen. The
  scanner now stops before grading, stores and counts nothing, and every
  version of the action fails the step with "Blocked by sign-in" and what
  to do about it.

## [2.3.1] · 2026-09-17

### Fixed
- **A rejected token says why.** The step failed with only "The supplied
  accessibility-pro-token was rejected". It now prints the scanner's
  reason (not recognised, revoked or malformed) and the link to create a
  new token.

### Scanner
These reached every version of the action the day they deployed.
- **`accessibility-pro-token` can now be created.** The README and the
  input said a token attributes scans to your plan, but the account page
  issued none, and the scanner only accepted an hour-long session JWT.
  Create one under API tokens at
  https://www.accessibilitypro.app/account#api-tokens and store it as a
  repository secret.
- **A token that does not verify fails the step.** The scanner used to
  drop it and scan on the anonymous free tier with a green build. It now
  refuses the scan with HTTP 401, so a mistyped, expired or revoked
  secret shows up at once instead of quietly costing you your plan.

## [2.3.0] · 2026-09-17

### Added
- **`ignore-rules`.** Findings you have reviewed and do not want gating
  the build, one per line: a rule id as the report and SARIF print it
  (`ibm-input_checkboxes_grouped`), optionally followed by `@` and a
  fragment of the URL or selector it applies to
  (`color-contrast@/pricing`). The scanner applies the list before its
  gate, so the verdict still comes from one place. Ignored findings stay
  in the report and the score, carry an "ignored via ignore-rules" chip
  in the comment, are not annotated, and are written to SARIF as
  suppressed results rather than dropped. An entry that matches nothing
  is named in the comment and warned in the log, so a typo cannot pass a
  build silently. Requested in accessibility-pro/action#2: until now the
  only way past a reviewed finding was dropping a whole engine.

### Scanner
The verdict comes from the hosted scanner, so these reached every
version of the action the day they deployed; they are listed here
because a `fail-on: wcag` build sees them.
- **Checkboxes are grouped by their form, not by the page.** IBM's
  `input_checkboxes_grouped` collected same-named checkboxes across the
  whole page, so two forms with one `consent` box each failed as an
  ungrouped pair. The live-DOM verifier now scopes the name to the form
  owner, the way a browser does; a checkbox alone in its form, or whose
  siblings share a `fieldset`, is contradicted and moved to manual
  review (accessibility-pro/action#2).
- **`aria_article_label_unique` is best practice.** `article` is not a
  landmark and no success criterion asks articles for unique names. It
  is reported as an advisory note and never fails the gate
  (accessibility-pro/action#2).
- **Heavy pages under load keep their results.** Each live-page filter
  stage has a ceiling and a scan's pages are capped process-wide, so two
  heavy scans running side by side no longer stall a page to its timeout
  and lose its engine results. Ad and measurement hosts are blocked at
  the browser, a page whose renderer crashes is analysed once more, and
  a site that rejects unknown query strings is fetched without the
  cache-buster.
- **Fewer wrong findings on overlays and shadow DOM.** A marketing
  popup that hides the page with `aria-hidden` no longer produces a page
  of false findings, and elements inside shadow roots are located for
  verification instead of shipping unverified.

## [2.2.1] · 2026-09-13

### Security
- **Credentials in the scanned URL are no longer published.** An
  auth-gated preview URL passed through a secret (`https://user:pass@…`,
  or a `?x-vercel-protection-bypass=…` token) was echoed verbatim into
  the PR comment, the job summary, SARIF, annotations and the results
  file, none of which the runner's log masking covers. On the scanned
  host, a URL's userinfo, query and fragment now read `***`
  (`https://***@staging.example.com/app?***`); the path is kept so the
  page is still recognisable. A URL carrying credentials, and its
  password, are also masked in the run log. Rule help links on other
  hosts are unchanged, and the backend still receives the real URL.
- **The sticky comment is only ever this action's own.** The comment
  marker is public, so anyone able to comment on a pull request could
  plant it first; the action then wrote its verdict into their comment
  on every run, and they could edit it between pushes. A marker comment
  is now reused only when its author is the token's own identity
  (`github-actions[bot]` for the workflow token, or the user behind a
  personal access token). With a GitHub App installation token the
  action cannot tell which comments are its own, so it posts a new
  comment on each run instead of updating one.

## [2.2.0] · 2026-09-10

### Changed
- **Report links now carry a share token.** Accessibility Pro reports
  became private to the account that ran them; until now the scan id was
  itself the key, and this action prints those ids into pull-request
  comments, so a leaked link was a published report. The backend mints a
  share token when it persists a CI scan, and `report-url`, the PR
  comment and the run log all use `…/report/<id>?s=<token>`.

  Nothing to change in your workflow. If you store `report-url`
  somewhere, store the whole thing: the id alone no longer opens the
  report.
- **A scan whose row failed to persist is no longer linked.** There was
  never anything behind that URL; it just used to 404 instead of being
  omitted.

### Fixed
- **The comment counted in-house analyzers as engines.**
  `summary.engines_used` lists every source that produced a finding,
  which includes Accessibility Pro's own analyzers (wcag-checks,
  mobile-accessibility, focus-graph and others) alongside the five
  third-party engines. The header read its length as "8 engines" while
  the hosted report says "5 of 5 engines". It now reads the way the
  report does: `5 of 5 engines + 3 in-house analyzers`.

### Documentation
- `engines-used` is described as what it is: every source that produced
  a finding, meaning the engines that ran plus any in-house analyzers.
  Its value is unchanged.

## [2.1.2] · 2026-09-05

### Fixed
- **The action announced the wrong version of itself.** `2.1.1` printed
  `v2.1.0` on every run and, more consequentially, stamped `2.1.0` as
  the SARIF tool version, so GitHub code scanning filed findings under a
  release that never contained the code that produced them. The constant
  is hand-kept; nothing compared it to the changelog. Now something
  does: the end-to-end suite fails when the declared version, the run
  banner and the SARIF tool version disagree with the newest changelog
  entry.

## [2.1.1] · 2026-09-05

A correctness pass over what the run reports. No input or output
changes, and the build verdict is untouched: the scanner still owns it.

### Fixed
- **Annotations followed a hard-coded critical/high list**, so a run
  configured with `fail-on: wcag` failed the build with an empty
  annotations panel: Level A findings that gate are frequently medium.
  The annotated set is now whatever this run's gate can fail, read from
  the gate itself, and framework-managed findings are never annotated
  because they cannot fail the build they would sit beside.
- **The comment's counts could exceed the verdict beside them.** They
  came from `summary.severity_counts`, which counts every headline row,
  while the gate is evaluated on `violations`, which excludes the
  framework-managed findings the backend deliberately skips. The comment
  now prefers the gate's own numbers and falls back to the summary for
  older backends.
- **Copy-as-PR was offered to runs that can never use it.** Fixes are
  generated for scans attributed to an account; an anonymous scan has no
  account that could open the tab. The link now appears only on an
  attributed scan, and an anonymous one is told what to add instead of
  being sent to a tab that will not serve it.
- **The free-tier permissions note overstated the risk.** Without
  `id-token: write`, quota is bucketed on the repository name the
  workflow reports, which nothing verifies; it is not shared across
  every repository behind a runner IP. Adding the permission makes the
  bucket provable rather than merely private.

### Documentation
- `plan-tier` and `ci-scans-remaining`, added in 2.1.0, are in the
  outputs table.
- The `accessibility-pro-token` description says what a token actually
  buys: attribution, which is what lets you open the report signed in
  and generate Copy-as-PR fixes.

## [2.1.0] · 2026-09-02

### Added
- A token now buys something concrete. Authenticated scans are
  attributed to your account, appear in your dashboard next to your
  interactive scans, and draw on your plan's **CI allowance** - a
  budget separate from your monthly interactive scans (Solo 1,000,
  Team 5,000, Business 20,000 per month).
- The remaining allowance is printed on every run and shown in the PR
  comment, with a warning at 90%, so a team sees it coming rather than
  meeting it on the build that fails.
- New outputs: `plan-tier` and `ci-scans-remaining`. Both are empty for
  anonymous runs rather than zero, because there is no account to
  report against and a zero would read as "nothing left".
- An exhausted allowance answers HTTP 402 with the plan, the counts and
  the reset, kept distinct from the free tier's 429 rate limit.

### Fixed
- The README claimed a token made scans "count against your plan quota"
  and generated Copy-as-PR fixes. Neither was true: the endpoint read no
  identity at all, and Copy-as-PR is a separate authenticated route in
  the hosted report. Both statements are now accurate.

## [2.0.0] · 2026-09-01

A rebuild that closes four months of drift between the action and the
scanner it drives. Upgrading from `@v1` to `@v2` needs no input changes
for most repositories; see "Changed" for the three behaviours that move
on purpose.

### Fixed

- **The action and the hosted report could disagree about the same
  scan.** v1 recomputed its own verdict from `severity_counts` while the
  backend computed one in `evaluate_ci_gate`, which excludes
  framework-managed findings (component-library portals, consent
  widgets, reCAPTCHA and Turnstile frames, streaming-SSR artifacts) and
  rules that are not success criteria. A build could fail on findings
  the report called a pass, and no amount of reading the report
  explained why. The action now sends thresholds and the scanner returns
  the verdict, so there is one gate.
- **Scans longer than five minutes failed as accessibility failures.**
  v1 used `fetch`, whose undici `headersTimeout` defaults to 300s and
  cannot be raised without a dependency. A five-engine scan of a heavy
  SPA legitimately exceeds that; the throw was unreported and Node
  exited 1, which reads as "the gate failed". The client is now built on
  `node:https`, which imposes no header deadline, with an explicit
  `timeout-minutes` budget (default 15) and a retry for transient
  gateway and network failures. Infrastructure failures are now labelled
  as such instead of looking like findings.
- **The "needs review" disclosure never appeared.** v1 re-fetched the
  scan from `GET /api/scans/{id}` and read `scan.manual_review`, which
  that endpoint does not expose at the top level; the count was
  therefore always zero. The comment is now rendered from the scan
  response itself, so nothing the scanner reports can be lost in
  transit. This also removes a race in which the comment was silently
  skipped when persistence had not completed.
- **Scan warnings never reached anyone.** A bot-detection challenge, a
  consent wall, an HTTP block, a skipped false-positive filter chain, or
  a timed-out confidence pass were all invisible in CI. A Cloudflare
  interstitial could score cleanly and pass a build. Warnings are now
  shown in the comment and the job summary, and by default they fail the
  build.
- Em dashes are scrubbed from finding text. The hosted report scrubs at
  its read boundary; the CI scan response does not pass through it, so
  PR comments were the one surface still showing raw engine text.
- Finding text is escaped for markdown. A selector or title containing
  a pipe or an angle bracket used to break out of its table cell.
- Warnings shaped with `type` rather than `kind` are recognised. The
  filter-chain warning uses the former, so the one warning that says
  "these findings were never filtered" was the one being dropped.

### Added

- **Sticky comments.** One comment per pull request, updated in place on
  every push. `comment: new` restores one comment per run; `comment:
  off` disables it.
- **`fail-on: wcag`.** Fails on any Level A or AA success-criterion
  failure regardless of severity, which is what a compliance deadline
  actually calls for.
- **`thresholds`.** Per-severity allowances as JSON, for paying down a
  backlog without a red build every day.
- **`fail-on-unrepresentative`** (default `true`). A scan that never saw
  the real page is reported as a failure, not a pass.
- **SARIF output** via `sarif-file`, ready for
  `github/codeql-action/upload-sarif`. Fingerprints match the backend's
  baseline keys, so code scanning tracks findings across runs instead of
  reporting every scan as new.
- **`results-file`** writes the raw scan payload for your own tooling.
- **Multiple URLs.** `url` accepts one per line. Counts are summed;
  `score`, `scan-id` and `report-url` describe the worst page. A page
  that cannot be scanned is named in the failure and never counted as a
  pass, but the pages that did scan are still reported rather than
  discarded along with the quota they cost.
- **GitHub OIDC.** The action mints a signed token so free-tier quota is
  attributed to your repository rather than to a runner IP shared with
  every other repository behind the same NAT address. Needs
  `permissions: id-token: write`; the legacy header remains as a
  fallback.
- **`engines`** to run a subset of the five engines.
- **Workflow annotations** for build-failing findings, and `annotations`
  to turn them off.
- Richer findings in the comment: evidence level, confidence, Tier-1
  legal-risk marker, occurrence count, estimated fix time, the element's
  tag and accessible name, and measured contrast against the required
  ratio. AI-written rationale is labelled separately from an engine's
  own description.
- Disclosure lines for gate-excluded framework-managed findings and for
  repeat occurrences trimmed by the per-page cap.
- New outputs: `passed`, `violations-medium`, `violations-low`,
  `total-issues`, `manual-review-count`, `warnings-count`,
  `engines-used`, `sarif-file`, `results-file`.
- New inputs: `github-token`, `timeout-minutes`, `retries`,
  `top-issues`, `oidc-audience`.
- Input validation with actionable messages. A typo in `wcag-level` or
  `thresholds` now fails immediately instead of being sent to the
  backend.
- GitHub Enterprise Server support: the GitHub API base is read from
  `GITHUB_API_URL` rather than hard-coded.
- An end-to-end test suite (`node test/e2e.mjs`) and a CI workflow. The
  suite runs the action against a mock backend and mock GitHub API and
  asserts on exit codes, outputs, job-summary markdown and the posted
  comment body.

### Changed

- **The action is now a JavaScript action (`node24`) rather than a
  composite action.** v1 ran `actions/setup-node@v4` inside your job,
  which changed the Node version every later step in that job saw. It no
  longer touches your toolchain, and it starts faster.
- **Comments are sticky by default** (was: a new comment per run).
- **An unrepresentative scan fails by default** (was: reported as a
  pass).
- Builds that failed only on framework-managed findings now pass, which
  is what the report always said.
- Rate-limit, rejected-token, blocked-URL and backend-timeout responses
  produce a specific message naming the remedy, rather than a status
  code.
- A failure to post the comment never fails the build.

### Deprecated

- `comment-on-pr`. Use `comment: off`. The old spelling still works and
  logs a notice.

## [1.0.1] · 2026-05-12

### Changed
- README, CHANGELOG, and supporting documentation rewritten in UK
  English with no em-dashes or en-dashes in user-facing copy.
- Marketplace branding colour updated from `purple` to `green` to
  match the signal-green brand mark on accessibilitypro.app.

## [1.0.0] · 2026-05-05

First public Marketplace release.

### Added
- `action.yml` composite action with 7 inputs and 5 outputs.
- `scripts/scan.mjs`: POSTs `/api/ci/scan` and exports scan metadata
  as action outputs (`scan-id`, `score`, `violations-critical`,
  `violations-high`, `report-url`).
- `scripts/comment.mjs`: posts an impact-ranked top-5 PR comment
  with deep links to Copy-as-PR fixes.
- `fail-on` enforcement (`error` / `warning` / `none`).
- GitHub step-summary markdown rendering with severity table and
  report deep link.
- Free-tier rate limits on the anonymous CI scan path. Tokens bypass
  via plan quota.
- Optional `accessibility-pro-token` input that unlocks Team or
  Business quota and surfaces validated Copy-as-PR diffs in PR
  comments.
- Configurable backend and report-domain inputs for self-hosted
  deployments.
- Sandbox-validated patch generation: every Copy-as-PR diff is
  applied to the captured DOM and re-scanned before emit; failed
  patches fall back to a "Needs manual review" snippet rather than
  emitting an unverified diff.
