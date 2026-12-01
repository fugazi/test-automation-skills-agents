---
name: qa-functional-testing
description: 'Run functional and exploratory tests in a live browser with playwright-cli. Use for any functional verification, test-case execution, flow exploration on staging or QA, checkout or form flow, or bug evidence capture (screenshots, console, network) with a manual login. Not for authoring @playwright/test suites or for performance or accessibility audits. Keywords: functional testing, exploratory testing, test case execution, bug evidence.'
---

# QA Functional Testing

Primary method for functional testing in a browser. `playwright-cli` returns only
the output of each command, and files go to disk instead of into the conversation.
If `playwright-cli` cannot do the job, fall back to chrome-devtools-mcp.

If a `playwright-cli` skill is also loaded (this repository's or the one that
ships with the CLI), the rules here take precedence for functional test runs.
That skill documents `state-save`, `cookie-get` and printing snapshots, which
are forbidden here.

## Prerequisites

- `playwright-cli --version` >= 0.1.24. Install it with one of:
  - macOS (Homebrew): `brew install playwright-cli` (pulls in Homebrew's `node`).
  - Windows (also Linux or macOS): `npm install -g @playwright/cli`.
- Browser installed: `playwright-cli install-browser chromium`.
- `<evidence-root>` is a folder outside the repository, agreed with the team
  (for example `~/Downloads`).
- Commands below use bash syntax (macOS, Linux, Git Bash on Windows). Pass
  `--profile` with a space, not `=`, so bash expands `~`. In PowerShell use
  `$HOME/.playwright/profiles/<client>`.

## Non-negotiable rules

### Safety

1. Never ask for or type a username, password, token, cookie, OTP or MFA code.
   The user signs in manually, so always launch headed with the client's
   persistent profile (step 2).
2. Never read session secrets into the conversation: no `cookie-list`,
   `cookie-get`, `localstorage-list`, `localstorage-get`, `sessionstorage-list`,
   `sessionstorage-get`, `request-headers` or `response-headers`, and no `eval`
   that reads `document.cookie`, `localStorage` or `sessionStorage`. Redirect
   `request <n>` to a file (it prints Cookie and Authorization), and redact
   tokens in `requests` URLs before quoting them.
3. Start `tracing-start` and `video-start` only after the login is verified. A
   trace recorded during login keeps the credentials POST in its network log.
4. The persistent profile is the only session store: never use `state-save`,
   `state-load`, `.auth/*.json` or `attach --extension`, and never run
   `delete-data` unless the user asks (it wipes the profile and its session).
5. Staging or QA only, no write actions on production. After every `open`,
   `goto`, redirect and new tab, check `location.host` against the hosts
   approved in the plan; if it is not on that list, stop and ask.
6. Stop and ask the user before any step that creates a record or cannot be
   undone: adding to a cart or quote on a real account when not already
   approved, accepting Terms & Conditions, any Submit / Save that creates a
   record, and the final order submit (the user clicks Place Order themselves).
7. Test data comes from the test case or the project's test data. Never invent
   personal data (phone, address, email), and take option choices from the test
   case, not from "first option on screen". If a required value is missing,
   stop and ask.

### Run hygiene

8. Use `-s=<session>` on every command, same name for the whole run.
9. Keep output on disk. Never print a full snapshot or page HTML (10K to 35K
   tokens); use `find` or `eval --raw` (under 1K), or `snapshot --filename` and
   grep the file. Screenshots always go to a file with `--filename`; never read
   them back unless the image itself has to be inspected.
10. Run every command from the evidence folder. The CLI writes a
    `.playwright-cli/` folder into the current directory; keep it out of the
    repository and of any shared working folder.
11. Real refs only: get them from `find` or `snapshot`. Never invent a ref.

## Procedure

### 1. Plan

Propose and wait for approval:

- URL and environment.
- Allowed hosts: the app's staging/QA host plus any provider the flow hands off
  to (identity provider, payment sandbox).
- Scope and acceptance criteria.
- Test data, with no secrets.
- Device or viewport, if the case is mobile.
- Evidence to capture.
- Irreversible or record-creating steps, and where the run will stop.

### 2. Session and login

    mkdir -p <evidence-root>/<PROJECT>/<Evidence or Ticket>/{evidence,tmp}
    cd <evidence-root>/<PROJECT>/<Evidence or Ticket>
    S="-s=<session>"
    playwright-cli $S open <URL> --headed --persistent \
      --profile ~/.playwright/profiles/<client>

For a mobile case add `--device "iPhone 15"` to `open`. Device names are
Playwright's and case-sensitive (`"iphone 15"` fails with `Unknown device`).

If the page needs authentication, open the login page and ask the user to sign in.
Wait for their "login ready", then verify host and page:

    playwright-cli $S eval "() => ({host: location.host, url: location.pathname, title: document.title})" --raw

The profile keeps the session between runs; if a page redirects to login, ask again.

### 3. Navigation and inspection

    playwright-cli $S goto <URL>
    playwright-cli $S eval "() => location.host" --raw        # must be an allowed host
    playwright-cli $S find "Checkout" --max-results 3
    playwright-cli $S find --regex "log ?in|account" --max-results 5
    playwright-cli $S snapshot --filename=tmp/page.md      # then grep the file
    playwright-cli $S eval "() => ({h1: document.querySelector('h1')?.innerText})" --raw

Prefer one `eval` that returns a small object with everything the step needs
(URL, heading, values, button states) over several separate commands. Keep
`eval` bodies short; put longer logic in a file and use `run-code --filename`
(step 4). For large results use `eval --filename=tmp/<name>.json` or
`find --filename=tmp/<name>.md` and grep the file.

Popups and dialogs (payment pages, 3-D Secure, confirm boxes):

    playwright-cli $S tab-list
    playwright-cli $S tab-select <index>
    playwright-cli $S dialog-accept          # or dialog-dismiss

### 4. Actions

    playwright-cli $S click <ref>
    playwright-cli $S fill <ref> "value"
    playwright-cli $S select <ref> "option"
    playwright-cli $S check <ref>
    playwright-cli $S press Enter
    playwright-cli $S upload ./fixtures/file.pdf
    playwright-cli $S resize 393 852

Multi-step wizards and configurators: write the steps in a file and run them in
one call. The file holds a single function expression that receives `page`;
`import`, `require` and Node modules are not available.

    // tmp/steps.js
    async page => {
      await page.getByRole('radio', { name: 'Standard' }).check();
      await page.getByRole('button', { name: 'Next' }).click();
      return { url: page.url() };
    }

    playwright-cli $S run-code --filename=tmp/steps.js --raw

Field notes on wizards and configurators:

- A "next" button can be disabled through `aria-disabled="true"` instead of
  `disabled`; check both before clicking.
- Radio groups may have no accessible name; address them by index or by the
  option's own name.
- A step can take a few seconds to enable; wait and re-read before failing.
- A step may use checkboxes instead of radios, and may reveal a second group
  after the first choice.
- A submit button can stay disabled until every required choice is made
  (for example a shipping method); read the form state before assuming a bug.

### 5. Verification

    playwright-cli $S eval "() => ({url: location.pathname})" --raw
    playwright-cli $S eval "() => document.querySelector('[data-testid=total]')?.innerText" --raw
    playwright-cli $S find "Order confirmed"

Compare every step against its acceptance criterion. No error on screen is not a PASS.
For visual deviations report expected (Figma) and actual (computed style from `eval`).

### 6. Evidence

List the evidence folder first and continue from the highest number; never overwrite.

    playwright-cli $S screenshot --filename=evidence/<ID>-Evidence_<N>.png
    playwright-cli $S screenshot --filename=evidence/<ID>-Evidence_<N>.png --full-page
    playwright-cli $S screenshot --filename=evidence/<ID>-Evidence_<N>.png --hires   # device pixels, for visual bugs
    playwright-cli $S console error
    playwright-cli $S requests --filter "/api/" > tmp/requests.txt   # can be thousands of tokens; --all adds earlier pages
    playwright-cli $S request <n> > tmp/request-<n>.txt              # holds Cookie/Authorization: never print it
    sed '/Request headers/q' tmp/request-<n>.txt                      # safe part: method, URL, status, timing
    playwright-cli $S response-body <n> > tmp/response-<n>.txt       # then grep the error message

Tracing and video, only after the login is verified (rule 3):

    playwright-cli $S tracing-start
    playwright-cli $S tracing-stop                  # writes to .playwright-cli/traces/
    cp -r .playwright-cli/traces evidence/<ID>-trace
    playwright-cli $S video-start evidence/<ID>.webm
    playwright-cli $S video-show-actions            # annotate each action in the video
    playwright-cli $S video-chapter "Step 3 - Payment"
    playwright-cli $S video-stop

Traces include request headers with session cookies: share them only inside the
team, and never open the `.network` file in the conversation.

On a failure capture a full-page screenshot, `console error`, and the relevant
request (safe part plus response body); report URL, steps, expected vs actual;
ask whether to continue.

Bug report template (English):

    Title:
    Severity:   Critical | High | Medium | Low
    URL:
    Steps:
    Expected:
    Actual:
    Console:
    Network:
    Evidence:

Severity scale:

- Critical: blocks the main flow, or loses or corrupts data, with no workaround.
- High: main flow broken or wrong data shown, with a workaround.
- Medium: secondary feature broken, or confusing behavior.
- Low: cosmetic or copy issue.

### 7. Playwright Test handoff (when asked)

    playwright-cli $S generate-locator <ref>
    playwright-cli $S recording-start
    playwright-cli $S recording-stop

Deliver the spec draft in the evidence folder without committing it. Prefer
accessible roles and labels; avoid brittle CSS and XPath.

### 8. Close

    playwright-cli $S close

Report anything left behind on the environment (cart items, draft quotes, test records).

## Troubleshooting

- `open` fails or hangs because the profile is in use: run `playwright-cli list`
  and close the old session with `playwright-cli -s=<old> close`. If it is stale,
  `playwright-cli close-all`; as a last resort `playwright-cli kill-all`, which
  kills every session on the machine.
- `Unknown device "..."`: use Playwright's exact, case-sensitive device name,
  for example `"iPhone 15"`.
- `tmp/...: No such file or directory` on a `>` redirect: the shell does not
  create folders; create `tmp/` as in step 2.
- `bad interpreter: /opt/homebrew/opt/node/bin/node` (Homebrew install): run
  `brew install node`.

## Definition of done

- Every criterion reported as PASS, FAIL or NOT RUN with the reason.
- Evidence on disk for every FAIL, numbered without gaps or overwrites.
- Trace and video, if recorded, saved inside `evidence/`.
- Bugs include severity, steps, expected vs actual, and evidence.
- Leftovers on the environment listed.
- Session closed.
