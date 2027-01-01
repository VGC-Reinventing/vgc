# VGC Engineering Practices

Hard-won rules for working on this project. Each one exists because breaking it
cost real time or shipped a real defect — the incident is cited so the rule can
be re-evaluated rather than followed blindly.

Scope: `FrontEnd/` (Vite + React + TS, deployed to Vercel; which address serves what is written under "Which address serves what") and
`XANO/` (XanoScript backend, workspace `161992`, instance
`x8ki-letl-twmt.n7.xano.io`).

---

## 1. Verification

### Use the repo's own scripts. Never a hand-rolled equivalent.

In `FrontEnd/`:

```bash
npm run build     # tsc -b && vite build   <- the real gate
npm test          # vitest, 10 tests, ~130ms
npm run typecheck # tsc -b --noEmit
```

**Do not use `npx tsc --noEmit`.** It is *not* equivalent to `tsc -b`: build mode
with project references catches errors bare `--noEmit` misses.

> **Incident (2026-07-25):** a mistyped generic helper in `src/api/admin.ts`
> passed `npx tsc --noEmit`, broke `tsc -b`, failed the Vercel deploy, and had
> already been pushed to `main`.

Enforced by `FrontEnd/.githooks/pre-push` (runs build + tests). Enable per clone:

```bash
git config core.hooksPath .githooks
```

**Vercel is git-connected: every push to `main` triggers a production build.**
Verified from the deployment history — pushes carry `githubDeployment: 1` and a
`frontend-git-main-…` branch alias. A failed build is *not* promoted, so a broken
commit on `main` leaves production serving the last good deploy.

That means the build is already checked on every push, by Vercel, whether or not
GitHub Actions exists. The broken commit of 2026-07-25 produced three
`state: ERROR` deployments and never reached `baroda.app`.

Two consequences:

1. **Do not run `vercel --prod` after pushing.** The push already deploys.
   Doing both creates two production deployments per commit — which is exactly
   what happened throughout 2026-07-25 (visible in the history as pairs, one
   with full github metadata and one with `actor: claude-code…`). Deploy via
   push; use the CLI only to deploy something that is deliberately *not*
   committed.

   **But confirm the push actually produced one.** On 2026-07-27 a push to
   `main` (`4c5d35a`) landed on GitHub and no deployment was ever created —
   the hook simply did not fire, and production sat on the previous commit
   with nothing reporting a failure. So the check after a push is not "did the
   build pass" but "does a deployment for *this SHA* exist":

   ```bash
   npx vercel ls --yes | head -3          # newest deployment + age
   ```

   If there is none after a few minutes, `npx vercel --prod --yes` from
   `FrontEnd/` deploys the committed tree — that is the exception to the rule
   above, not a contradiction of it. Verify by fetching something from the new
   build off `baroda.app`, not by reading the CLI's output.

   **Grep for a string only the new build can contain.** On 2026-12-18 a check
   for "How it works" matched the *previous* bundle (the phrase already existed
   elsewhere) and reported the deploy live before it was. Pick a phrase you just
   wrote ("avoids that wait"), and confirm the bundle name changed:

   ```bash
   f=$(curl -s https://new.baroda.app/browse | grep -o 'assets/index-[^"]*\.js' | head -1)   # baroda.app: ask /home
   curl -s "https://new.baroda.app/$f" | grep -c "<phrase only this commit adds>"
   ```

   The main chunk is `assets/index-*.js`; lazily loaded screens live in other
   chunks, so a miss there is not proof the deploy failed — check `vercel ls`.
2. **There is deliberately no GitHub Actions CI.** It would be redundant with
   Vercel's push build, and it was removed rather than left parked. One gap is
   accepted as a consequence: Vercel runs `npm run build` but **not** `npm test`,
   so vitest runs only in the local pre-push hook. If this project ever gains a
   second contributor or machine, that is the trigger to reconsider — until then
   the hook is the test gate, so keep it enabled (`git config core.hooksPath
   .githooks`).

### Which address serves what (changed 2026-12-30, SRS 21.77)

| hostname | Vercel project | code | published by |
|---|---|---|---|
| `baroda.app` | `vgc-private` (no git connection) | `FrontEnd` branch `blocks` | `npm run publish:blocks` |
| `new.baroda.app` | `frontend` (built from `main`) | `FrontEnd` branch `version-1-rupees` | `GO_LIVE=1 git push origin HEAD:main` |
| `old.baroda.app` | `vgc-old` (no git connection) | branch `original`, only on the owner's computer | by hand |

**`publish:blocks` now publishes to the official address, for everyone.** A push to `main` reaches only the earlier VGC at `new.baroda.app`; where this file says that a push to `main` reaches `baroda.app`, it was written before the change.

- `baroda.app/` is a redirect to `/welcome`, a plain page without the app's bundle. The words of the public pages are in `FrontEnd/site/pages-vgc.mjs`; after a change run `node site/build.mjs --vgc` before the build. `/welcome` is a fixed letter; the list of communities is `/join`, made by `front.mjs` and kept for five minutes (SRS 2.289). To see which build is live, ask `/home`: `curl -s https://baroda.app/home | grep -o 'index-[A-Za-z0-9_-]*\.js'`.
- The public pages of `baroda.app`: words in `FrontEnd/site/pages-vgc.mjs`, then `node site/build.mjs --vgc`, commit `site/vgc/`. `src/blocks/place.mjs` puts them into the build and writes its `vercel.json` (redirects, headers, what search engines may see). A new public page has to be named there, or it is `noindex`.
- Emails of the VGC take their address from `XANO/function/blocks_site.xs`.
- **The way back** (a minute, no data involved): move the two domains back, `POST /v1/projects/{from}/domains/{domain}/move?teamId=…` with `{"projectId": "{to}"}`, through `vercel api`. Moving `baroda.app` takes `www.` and both `vadodara.app` names along. Then put `new.baroda.app` back into `blocks_site.xs`, and take the host rules out of `vercel.json` of `main`.
- **Rehearse a change of address before doing it.** The installed app keeps an old build and an old service worker per address. On 2026-12-30 both live builds were rebuilt (same file names), served locally, opened, and then swapped underneath the open browser. `public/sw-take-over-once.js` needs a new `TOOK_OVER` name whenever an address gets a different app.
- A picture at double density shows embedded pages (`embed.html`) at half their width. That is Playwright's emulation, not the site: `innerWidth` in the frame is the true one divided by the density. Check with a real Chrome (`--force-device-scale-factor=2 --screenshot`).

### `baroda.app` is the only front door of the VGC. Its other names 308 to it.

Four hostnames point at the Vercel project of the VGC (`vgc-private`). Exactly one returns content:

| hostname | behaviour |
|---|---|
| `baroda.app` | serves the app — the canonical origin |
| `www.baroda.app` | 308 → `baroda.app` |
| `vadodara.app` | 308 → `baroda.app` |
| `www.vadodara.app` | 308 → `baroda.app` |

`vadodara.app` was bought 2026-07-26 as an alias, not a second brand. The
redirects are **Vercel project-domain redirects** (edge-level, set per domain via
`PATCH /v9/projects/{id}/domains/{domain}` with `redirect` + `redirectStatusCode`)
— *not* rules in `vercel.json`. So they apply to every deployment, need no
rebuild, and grepping the repo for them finds nothing. Check them with:

```bash
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" https://vadodara.app/
```

**Why one origin and not several:** the auth token lives in `localStorage`
(`src/store/auth.ts`), which is per-origin. Two hostnames both serving 200 means
two separate sessions, two separate PWA installs with separate caches, and
duplicate content for crawlers. A member logged in on one would appear logged out
on the other. Any future domain gets a 308, not a second front door.

Path is preserved through the redirect, so emailed deep links survive it — but
generate them against `baroda.app` anyway rather than relying on the hop.

### Never grep command output for success strings only.

```bash
vercel --prod --yes | grep -E "Aliased|ready"   # WRONG
```

On failure this matches nothing, prints nothing, and reads as success. Check exit
codes, or print the tail of the output. Same incident as above: this is *why* the
failed deploy went unnoticed.

**Grepping for a success string is just as wrong as grepping for silence**, and
`npm run build` will catch you out specifically:

```bash
npm run build | grep -E "built in"     # WRONG — matches on a FAILING build
```

Vite prints `✓ built in 1.70s` when the bundle is written, then runs the PWA
plugin, which can fail *afterwards*. The success line is already on stdout by
then, and `grep` in a pipeline reports its own exit status, not the build's.

> **Incident (2026-07-26):** the app bundle crossed workbox's 2 MiB precache
> limit and `vite build` started exiting non-zero. Two consecutive "verified"
> builds reported `✓ built in` and were treated as passing; the failure only
> surfaced when the pre-push hook refused the push.

```bash
npm run build > /tmp/build.log 2>&1; echo "EXIT: $?"   # RIGHT
```

### Never `git push` in the same command as a deploy.

Order is: **verify → commit → push → deploy**, checking each step. Pushing
concurrently with a deploy means nothing gates the push.

### A check that cannot fail is not a check.

Before trusting a pass, prove the check can fail — feed it a known-bad input and
confirm it reports the failure.

> **Incident (2026-07-25):** the mobile-layout sweep reported "0 defects across
> 75 routes" **four** separate times while measuring nothing:
> 1. `page.evaluate(fn, a, b)` passed two args to a one-arg function; the audit
>    threw and a `catch` swallowed it.
> 2. An injected simulation stylesheet silently failed to apply, so PWA
>    safe-area mode measured the unpadded layout.
> 3. The dev server had been killed during cleanup, so every route redirected
>    and still reported clean.
> 4. Xano's rate limit starved screens into rendering skeleton placeholders,
>    which sweep clean and prove nothing.
>
> It only became trustworthy after a control run with the fix stripped out
> confirmed it flagged defects on nearly every route.

Practical form: assert the subject actually materialised (not merely that no
error was thrown), fail loudly when a measurement precondition is unmet, and pace
requests so starvation cannot masquerade as a pass.

**A security control needs the control run most of all**, because it fails
silently in the safe direction: a sanitiser that has been quietly turned into a
pass-through still renders every page correctly.

> **Incident (2026-07-29):** adding HTML sanitising, the seven attack tests
> passed on the first run. Replacing `sanitizeHtml` with `(h) => h ?? ''` and
> re-running proved they *could* fail — all seven did, and the seven
> "legitimate content survives" tests passed either way, which is exactly why
> they cannot be the only tests present.

Pair every "we block X" test with a "we still allow Y" test, and keep both:
the first run of the same suite caught the tightened `ALLOWED_URI_REGEXP`
described below stripping `target="_blank"` and `colspan="2"` — a
sanitiser-shaped bug that would have quietly damaged existing content rather
than exposed it.

### DOMPurify tests `ALLOWED_URI_REGEXP` against *every* attribute value.

Not only `href`/`src`. Its default pattern ends in an alternation that lets
non-scheme values through, so plain attribute values survive. Replace it with
something scheme-only — the obvious hardening — and every non-URI attribute in
the document is dropped too:

```js
// WRONG — also strips target="_blank", colspan="2", data-cols="3"
ALLOWED_URI_REGEXP: /^(?:https?:|mailto:|tel:|#|\/)/i
```

Leave the default in place (it already blocks `javascript:`) and scope any extra
rule to the attributes you mean, in an `afterSanitizeAttributes` hook.

Verified against content, not just unit tests: sanitising all 11 stored rich-text
rows left element counts and text byte-identical. `src/lib/sanitizeHtml.ts` is
the only place member HTML is cleaned, and `components/RichContent.tsx` the only
place it enters the DOM — **never add a second `dangerouslySetInnerHTML`**; nine
un-sanitised call sites had accumulated before this, three of them admin screens.

### Safe-area insets are only checkable through the `--sa-*` variables.

`env(safe-area-inset-*)` cannot be set from script, so on a desktop browser it
is 0 and a padded and an unpadded layout measure identically. Every call site
therefore reads `--sa-top` / `--sa-right` / `--sa-bottom` / `--sa-left`, defined
once in `FrontEnd/src/styles/tokens.css`; a check overrides those on `:root` to
reproduce a notched iPhone (47px top / 34px bottom), and asserts the top-edge
element's computed `padding-top` actually changed before trusting anything else.
Reusable audit: `.local-archive/tools/safearea_audit.js`. **Never write a bare
`env()` at a call site** — it re-creates a layout no test can see.

The other half of the same lesson: **do not express "nothing above me paints the
top edge" as a structural selector.** `:first-child` is a claim about the DOM at
the time of writing, and it decays silently — no error, no failing test, just a
rule that stops matching.

> **Incident (2026-07-26):** the redesign gave the tab shell's scroll region the
> top inset via `.vgc-phone > .vgc-screen:first-child`. Two commits later the
> motion system inserted the pull-to-refresh indicator as `.vgc-phone`'s first
> child. The selector then matched **zero** elements, every tab screen lost its
> top inset, and on a home-screen PWA the greeting and the bell rendered under
> the status bar. It shipped and was only caught from a member's screenshot.

Match on the condition itself instead — here "no sticky header inside me" — and
prefer `:last-child`-style tests only when the sibling being tested for is the
thing that owns the edge.

### Never size the app shell in `vh`/`dvh` on iOS. Fix it to the viewport.

`height: 100dvh` is resolved against a viewport iOS is still settling on at
launch and revises on every toolbar transition. The shell came out short, which
made the *document* scrollable, and everything downstream of that looked like a
different bug.

> **Incident (2026-07-26):** on the first open of the installed PWA the bottom
> nav sat well above the bottom of the screen and a scroll "over the nav"
> snapped it into place. The same document scroll was also stealing the
> pull-to-refresh drag — iOS sent `touchcancel` mid-pull, the pull ended below
> its threshold, and the gesture animated perfectly while refreshing nothing.

`position: fixed; inset: 0` on the shell plus `body { overflow: hidden }` (phone
widths only — the ≥600px device mock still needs the page scrollbar). Nothing to
mis-measure, and only `.vgc-screen` scrolls.

### A standalone iOS web app is given less screen than it appears to have.

With a translucent status bar, the layout viewport is the screen *minus* the
status-bar height, still anchored at the physical top. The leftover strip at the
bottom belongs to iOS: it holds the home indicator, it is painted from the
**manifest's `background_color`** — not `<meta name="theme-color">` — and page
content cannot be drawn into it. Safari on the same device has no such strip,
which is the tell that it is the viewport and not the layout.

> **Incident (2026-07-27):** 59px of dead space under the bottom nav on a
> 393×852pt iPhone: viewport ended at y=793, screen 852, and 59 is that device's
> top inset. The first fix extended the shell past 793 with a negative `bottom`.
> The nav's box duly moved down 59px — and its labels disappeared, because
> nothing below the viewport renders. **The strip cannot be reclaimed.**

Two things follow, and both are in the code:

1. Colour the strip so it is not a hole. `background_color` matching the bottom
   bar makes it read as the bar continuing to the edge of the screen.
2. Do not reserve the home-indicator inset *again* inside the viewport — the
   strip already is that clearance. `--sa-bottom-eff` (tokens.css) subtracts the
   measured strip from `env(safe-area-inset-bottom)`, and every bottom bar uses
   it instead of the raw inset. Reserving both stranded the tab labels ~100px
   above the bottom of the screen.

`lib/standaloneViewport.ts` measures the strip as `screen.height - innerHeight`.
**Measure it; never assume it equals the top inset** — on an iOS that reports the
viewport correctly the difference is 0 and everything falls back to the plain
inset. Guard the reading: standalone only, portrait only (iOS reports
`screen.height` orientation-independently, so the landscape subtraction is
nonsense), and reject anything implausible.

### Read the screenshot's pixels instead of eyeballing it.

Both of the above were diagnosed by decoding the user's screenshot in a canvas
and printing the colour transitions down one column, clear of text. The device
pixel row of each boundary, divided by the DPR, gives exact CSS coordinates to
compare against a local measurement. Eyeballing the same image had produced an
estimate 60px out — enough to have chased the wrong cause.

```bash
# serve the image somewhere http (a file:// canvas is tainted and cannot be read)
cd .playwright-mcp && python3 -m http.server 8899
```

### A sticky box rests against the scroll container's *content* box.

Not its scrollport. `bottom: 0` on a bar inside `.vgc-screen` parks it
`padding-bottom` (32px) above where it looks like it should be, and that gap
reads as a floating card.

> **Incident (2026-07-26):** the Buy now bar sat ~66px above the bottom nav —
> 32px from this, plus a home-indicator inset it added itself on top of the one
> `.vgc-nav` already owns. Measured at 634→715 inside a 747px region.

Offset by the padding (`bottom: calc(-1 * var(--s-8))`) and let exactly one
element per edge carry the safe-area inset.

### Layout checks are not correctness checks.

The route sweep verifies overflow, clipping, opaque bars, tap targets and safe
areas. It cannot tell a loaded list from an errored one: a screen whose data call
500s still renders its header and chrome and reports "ok".

> **Incident (2026-07-25):** `/loans` swept clean while `GET /loans/me` was
> returning a fatal error — the screen chrome rendered, the list did not.

Exercise endpoints directly as well as rendering screens.

### Lazy-on-read must sweep every due row, not only the one being read.

A time-based transition that runs only inside a single record's GET fires only
if someone opens that record after it is due. Nobody may.

> **Incident (2026-09-27):** period-pass expiry and post-delivery auto-settle
> lived in `orders/{id}` GET. Three tuition passes expired on 19 Sep, their
> dispute windows closed on 22 Sep, and on 27 Sep the escrow was still held —
> nobody had reopened those orders. The vendor was never paid and the PTS
> rate was reading the held tokens wrong the whole time.

Put the transition in a function that sweeps every due row
(`function/orders_tick.xs`, `function/season_tick.xs`) and call it from the
list endpoints and from `pts_compute_rate`, so anything that reads money state
brings it up to date first.

### Before building a new endpoint, check whether it already exists and is just unwired.

A missing button is not proof of a missing endpoint. Grep the API tree for the
verb before writing a new mutation — a prior pass sometimes built the backend
half of a feature and the frontend half never landed.

> **Incident (2026-08-22):** the reported bug was "a draft contract has no way
> to delete or post it." Both `contracts/{id}/publish` and the draft branch of
> `contracts/{id}/cancel` already existed, fully correct, with a doc comment on
> `cancel` explicitly noting it handles drafts. The fix was two buttons on
> `ContractDetailScreen`, zero backend changes.

The inverse matters just as much: **a CSP header change or a route addition
can make a feature "work" without touching the code that implements it** (see
§8) — so when a report describes something that "used to work" or "should
already work", read the implementation before assuming it needs to be built.

---

## 2. XanoScript quirks

These are language/platform behaviours, not bugs in our code. All have bitten
more than once.

### Never do raw arithmetic with `now` or a timestamp field.

`now + n`, `now - n`, `now - $row.some_timestamp` all throw a fatal
**"Not numeric."** Cast explicitly, or use the timestamp filters:

```xanoscript
// WRONG
value = now + $seconds
value = ($sess.scheduled_start - now)

// RIGHT
value = now|add_secs_to_timestamp:($seconds|to_int)
```

Hit **seven** times: TR-238 (group delete hold), TR-282 (marketplace
proof-of-delivery), TR-285 (course amendments), TR-287 (rate announcements),
TR-289 (`loans/me`, investment overdue-request, contract escalate,
admin investments). Several were latent — they only fire once data reaches the
relevant state, so a passing smoke test proves little.

Audit for regressions with:

```bash
cd XANO && grep -rnE "(now[[:space:]]*[+-]|[+-][[:space:]]*now)" --include="*.xs" . | grep -v archive
```

(Quote the `--include` glob — unquoted, zsh expands it and grep silently scans
nothing, which is its own instance of §1's "a check that cannot fail".)

### `now|to_int` is 0 inside an expression. Use `now|to_ms`.

The fix above used to end `value = ((now|to_int) - ($x|to_int))`. That form is
**wrong**, and wrong in the worst way: it throws nothing, returns a
plausible-looking number, and the endpoint answers 200.

`now|to_int` only yields milliseconds when it is the *entire* right-hand side
of its own assignment. Put it inside a larger expression and it evaluates to
`0`, so the expression collapses to whatever is left. Probed against live
2026-08-01:

```xanoscript
value = now|to_int              // 1785556209374   correct
value = ((now|to_int) - 5)      // -5              <- the `now` term became 0
value = ((now|to_ms)  - 5)      // 1785556340869   correct
value = ("x" ~ (now|format_timestamp:"Y-m":"UTC"))   // "x2026-08"  correct
```

So it is `to_int` on `now` specifically, not filtered-`now` in general and not
`|to_int` in general — `$row.some_timestamp|to_int` is fine inline. **Use
`to_ms` and the question does not arise.** Hoisting into a variable
(`var $now_ms { value = now|to_ms }`) is worth doing anyway, so that every row
in one response is measured against the same instant.

> **Incident (2026-08-01):** the TR-289 fixes all adopted the `to_int` form and
> all four were silently inert for the ~3 days they were believed fixed:
> - `loans/request`'s 12-month minimum computed a bound of 31449600000 — a date
>   in **1971** — so every term cleared it, including the 90-day one the check
>   existed to refuse. Caught only because a contract test asserted the
>   *rejection*, not the acceptance.
> - `contracts/{id}/escalate` read as `0 - completed_at >= 7 days`: false for
>   every contract that has ever existed. Escalation was refused
>   unconditionally, blaming the 7-day rule.
> - `investments/{id}/overdue_request` compared against December 1969, so no
>   payout was ever old enough.
> - `courses/{id}/amendments` measured a lead time of ~56 years, so no session
>   was ever inside the 48-hour urgent window.

This is the §1 rule in its purest form: **assert the negative case.** Three of
those four are guards, and a guard that never fires looks exactly like a guard
that is never needed. Only a test that demands a refusal can tell them apart.

```bash
cd XANO && grep -rn "now|to_int" --include="*.xs" . | grep -v archive \
  | grep -v "value = now|to_int$"        # anything left is a live defect
```

### Omitted inputs are never `null` — of any type.

`$input.foo ?? $fallback` **never fires** for an absent input. Each type has its
own empty value, and none of them is null:

| declared type | value when omitted |
|---|---|
| `int` / `decimal` | `0` |
| `text` / `enum` | `""` |
| `bool` | `false` |
| `int[]` / `json` | `[]` / `{}` |

So never write `?? $row.x` against an input. Start from the stored value and
override it inside a `conditional` that tests for a *meaningfully supplied*
value (`!= ""`, `> 0`, `|count > 0`).

Hit **six** times, and the failure gets worse the further you go down that table:

- TR-280 `totp_verify_code` clock-drift window (`int`).
- TR-284 proposal acceptance revenue split (`decimal`) — summed to 0, so every
  acceptance from the admin UI failed and the member-proposal pipeline was dead.
- TR-294 proposal acceptance category (`int[]`) — same endpoint, missed by
  TR-284; every accepted listing was uncategorised.
- TR-300 donor publication amount (`decimal`) — every public donor record was
  published showing 0.
- TR-302 activity-catalog PATCH (`text`, `int`, **`bool`**) — the destructive
  one. A PATCH that set a single field overwrote every field the caller did not
  mention, blanking the label, zeroing the reward and flipping `active` to
  false. A partial update silently deleted data.

**Booleans have no safe form.** An omitted `bool` is indistinguishable from an
explicit `false`, so a partial update cannot honour one. Where a PATCH must
support "leave this alone", declare the field as a tri-state
`enum { values = ["true","false"] }` and map it in the stack (TR-302).

**An omitted optional `date` is worse: it cannot be read at all.** It has no
entry in the table above because it has no value — the key is simply absent from
`$input`, and touching it is fatal:

```xanoscript
input { date proposed_completion_date? }

$input.proposed_completion_date              // 500 "Unable to locate input: proposed_completion_date"
$input|get:"proposed_completion_date"        // 500 "Unable to locate input: "   <- empty name
```

There is no `|get:` escape hatch. **Declare an optional date as `text`
instead** — an omitted text is `""`, which *is* readable, and Xano coerces the
string into the date column on write. `declarations_POST` already did this with
`text payment_datetime?`; the rule is now general.

**One qualifier, found 2026-08-12 and not yet fully explained.** `?? null`
*does* survive an omitted optional date, even though a bare read of the same
input is fatal:

```xanoscript
input { date dob? }

$input.dob                 // 500 "Unable to locate input: dob"
($input.dob ?? null)       // null — no error
```

`api/user_profile/profile_PATCH.xs` has relied on that since TR-234 and was
re-probed against live: a `PATCH /profile` sending only `name` and `city`
returns 200, and `$in_dob` is evaluated unconditionally on every request, so the
guard is genuinely exercised rather than skipped. `signup_POST.xs` uses the same
form.

So "cannot be read at all" is too strong — it is the *bare* read that is fatal.
Both fixes work; **prefer `text` anyway.** It needs no guard, it fails visibly
rather than fatally if someone later reads it bare, and it does not depend on a
`??` behaviour that we can demonstrate but cannot explain. Treat `?? null` as
the reason existing code is not broken, not as a pattern to copy into new code.

> **Incident (2026-08-12):** the rewritten `contracts/applications/{app_id}/update`
> declared `date proposed_completion_date?` and read it to decide whether to
> override the stored value. Every partial edit 500'd. It was caught only
> because the contract-flow test asserted the *wallet deltas* further down the
> flow — the price never changed, so the escrow was 100 points light, and that
> mismatch is what surfaced it. A test that had only checked HTTP 200 on the
> steps it cared about would have missed it, because the 500 was on a step
> nobody was watching.

That incident is also the cheapest available argument for asserting money rather
than status codes: one broken PATCH showed up as four wrong numbers three steps
later, and each of those numbers named the amount it was out by.

### Unknown input keys are dropped silently, with a 200.

Xano validates the inputs an endpoint *declares* and discards everything else
without a word. So a frontend can post a complete form to a real endpoint, get
`200` and a row id back, and have stored almost none of it.

> **Incident (2026-07-29):** the INR declaration form posted `full_name`,
> `contact_number`, `email`, `member_id`, `payment_mode`, `upi_transaction_id`,
> `payment_datetime` and `supporting_document`. The endpoint declared none of
> those names — it wanted `contact_email`, `contact_mobile` and `file_url`. Every
> declaration the app had ever created was stored as an amount and a payment
> type. Admin had no payment proof to review and no way to contact an
> unauthenticated donor. Nothing had ever errored.

**The tell is not always silence.** When the dropped key has a `filters=` rule,
the endpoint rejects the request by complaining about the field the caller
*thought* it sent — a validation error that reads as a bug in the member's input.

> **Incident (2026-07-29):** the reset screen posted `new_password` to
> `reset/update_password`, which declares `password filters=min:8`. The declared
> input arrived as `""` (an omitted text input is never null, §2), so every reset
> failed with *"Input does not meet minimum length requirement of 8 characters"*
> — for a 10-character password. Reported as a length-validation bug; it was a
> field-name bug. Reproduced by posting the old key and the new one back to back:
> `Missing param: password` versus `200`.

This is the failure mode §5's "copy the payload out of the frontend's own
`api/*.ts` module" exists to catch, running in the other direction. The cheap
check is to read a row back after writing one:

```bash
# not "did it 200" — "is what I sent in the row"
mcp__xano__getTableContent  # or GET the record
```

A field that is empty on **every** row of a table is the signature: it means no
caller has ever populated it, which for a form field means the name is wrong.

### The `password` input type hashes on the way in. Never compare against it.

A value declared `password` in an `input {}` block is hashed before the stack
runs, so `security.check_password` receives a hash where it expects the
plaintext, compares it to the stored hash, and returns `false` for every caller
— including one supplying the correct password.

> **Incident (2026-07-29):** `change-password` declared `password
> current_password` and had never once succeeded. "Incorrect current password"
> was reproduced against a login that had just accepted the same string.
> `login_POST.xs` reads the same field for the same comparison and declares it
> `text` — this endpoint was the odd one out.

Compare with `text`. Keep `password` only for a value being *written*, where the
hashing is what you want (`signup_POST.xs`).

**And the inverse is just as costly: a value being written must be `password`.**
A `text` input goes into the column verbatim, so `security.check_password` at the
next login compares a plaintext against a plaintext-shaped "hash" and fails — the
member is locked out by the very reset that was meant to let them back in.

> **Incident (2026-07-29):** `reset/update_password` declared `text password?`
> and wrote it straight to `user.password`. Nobody had hit it only because the
> field-name bug above meant the write never ran. Fixing one without the other
> would have converted a visible error into a silent lockout.

A `password` input also cannot be confirmed server-side — two hashes of the same
plaintext differ, so `password == confirm_password` never holds. Enforce re-entry
on the client and declare one input.

There is a trap in the fix: **`minAlpha` and `minDigit` are only valid on the
`password` type.** Switching an input to `text` and keeping the filters 400s
every request with `Invalid method for filter - minAlpha`, naming the field but
not the cause. `min:8` is valid on both.

### `digitOk` rejects `+`, so it rejects phone numbers.

The error is `Invalid characters detected.` — it names no field, so it surfaces
to the member as the whole form being broken. Hit as TR-315 on `profile PATCH`,
where the number is stored as a display string and never parsed, so the filter
protected nothing. Validate number shape on the client, where the message can
say which field is wrong.

### `type?` means nullable; `name?` means optional. They are not the same.

`int[]? evidence_file_ids` is nullable but **still required to be present** — omit
the key and Xano 400s with `Missing param`. `int[] evidence_file_ids?` is the
optional form. Hit as TR-305: `POST /contracts/{id}/dispute` used the first form
while its three sibling dispute endpoints used the second, so no contract-level
dispute could be opened. The same required-but-nullable trap is why
`POST /expenses` needs `reason`/`platform_ref` present-but-null.

### Compound `A != null && A.field == true` evaluates to `null`.

Not `false` — `null`, silently. Split the null check into its own `conditional`
gating a `var.update`. Documented in `enforce_role.xs`; hit again as TR-281
(admin TOTP login always fell back to the email path after enrolment).

### `startsWith` is not a valid filter inside a `where` clause.

It fails input validation, so the endpoint 400s for every caller before running.
Use `in` against an explicit list, or `includes`. Hit as TR-288 (`pts/audit-log`).

### Admin access needs a live 2FA session, and three constants define it.

`enforce_role.xs` gates admin endpoints on more than `is_admin`: it also
requires `admin_totp.last_login_at` to be inside a window, and that field is
written **only** by `admin/2fa/verify` — never by plain `/login`. So an admin
who signs in through the member screen holds a token every admin endpoint
refuses, with the error naming an HTTP method at whoever is running the
platform.

The window is **2592000s (30 days)** as of 2026-07-27, up from 86400s. Three
values have to move together, or the pair goes wrong in one of two ways:

| where | what |
|---|---|
| `function/quick_start/enforce_role.xs` | the 2FA window |
| `api/admin/admin/2_fa/verify_POST.xs` | token `expiration` |
| `api/admin/admin/2_fa/recover_POST.xs` | token `expiration` |

A window **longer** than the token buys nothing — the token dies first and the
admin is signed out regardless. A window **shorter** than the token strands a
signed-in admin in a console that refuses every screen inside it. Member login
(`api/authentication/login_POST.xs`) is separate and stays at 86400.

The frontend mirrors this: `setToken(token, { adminSession: true })` on the two
2FA success paths, and `RequireAdmin` sends an admin without that marker to
`/admin/login`. The marker is only sound while the token and the window are the
same span — one more reason they move together.

### A comment cannot live inside a `data = { }` literal.

Comments are fine everywhere else — above a statement, inside an `input {}`
block, between preconditions. Inside an object literal the parser rejects the
**whole document**, and the error names the key that follows the comment rather
than the comment:

```
Error: Push failed (400): Multidoc import failed:
  [query "contracts/applications/{app_id}/update" verb=PATCH {]
  Syntax error: unexpected 'status'
```

`status` was the first key after the comment, and was itself blameless. Nothing
in this workspace has ever done it, which is the quickest way to check a
construct is legal: grep for a precedent before assuming.

### A new `event_type` must be added to the `notifications` enum first.

`emit_notification` takes `text event_type`, so nothing complains at the call
site — but it writes to `notifications.event_type`, which is an **enum**, and
an unlisted value fails there:

```
Input "contract_proposal_submitted" is not one of the allowable values.
```

The trap is *where* that lands. The notification is emitted at the end of the
stack, after the `db.transaction` has already committed, so the endpoint
**does all of its work and then returns 400**. The proposal was saved, the
version row was written, the status moved — and the caller was told the request
failed. A member retries; a script records a failure against a step that
actually succeeded.

> **Incident (2026-08-16):** four new contract events (`proposal_submitted`,
> `changes_requested`, `application_rejected`, `application_withdrawn`) were
> emitted before being added to the enum. The flow test caught it only because
> it asserted the *state* after each step as well as the status code — the
> version history came back correct from an endpoint that had just returned
> 400.

Add the value to `table/notifications.xs` in the same commit as the endpoint
that emits it. Adding enum values is additive and safe; existing rows are
untouched.

### Date-only bounds parse to that day's midnight.

`created_at <= to` with `to = "2026-07-25"` excludes all of 25 July. Widen the
bound to `T23:59:59.999Z`. Hit as TR-286 — every admin report silently omitted
the current day and read as zeros.

### `db.query` with `paging` returns a wrapper object, not a bare list.

`return = {type: "list", paging: {...}}` comes back as
`{items, itemsTotal, nextPage, ...}`. `foreach` over that directly throws
`Please use a numerically indexed array` — it is iterating the wrapper's keys,
not rows. `return = {type: "list"}` with no `paging` block returns a bare
array and is the right shape when you mean to `foreach` immediately (cap
results with a counter inside the loop, as `search_GET.xs` does, rather than
asking `db.query` to page for you).

> **Incident (2026-08-22):** `members/search` queried `user` with `paging`
> then tried to `foreach ($rows)` to build a trimmed response — 500 on every
> call. Dropping `paging` and capping the result count in the loop fixed it;
> the query itself was already right.

### A bare field read on a nullable `db.get` result kills the whole endpoint.

`db.get` returns `null` when the row is gone. Reading a field off that null
throws **`Unable to locate var: <name>.<field>`** — and if the read is inside a
`foreach`, it fails the *entire response*, not the one bad iteration. A single
unreachable row takes down a whole screen.

```xanoscript
db.get ledger { field_name = "id" field_value = $tx.ledger_id } as $entry

if ($entry.ref_type == "blog_approval") { ... }        // WRONG — 500 when $entry is null
var $ref_type { value = ($entry != null ? ($entry.ref_type ?? "") : "") }   // RIGHT
```

Hoist every field of a joined row into a plain variable once, guarded, and let
the rest of the stack work off those.

> **Incident (2026-08-27):** two `wallet_transactions` rows pointed at `ledger`
> rows that had been deleted. `wallets/me/activity` read `$entry.ref_type` bare,
> so **every member's entire Passbook** rendered "Couldn't load this — Unable to
> locate var: entry.ref_type" instead of dropping two entries. Verified with a
> control run: with a deliberate orphan (`ledger_id 999999`) present the fixed
> endpoint returns 200 and renders it as a zero-amount "Wallet transaction".

### A `== null` where-clause does not match a field the insert never wrote.

`where = $db.t.deleted_at == null` looks like "rows not yet deleted" and
matched **zero** rows — including rows created *after* the column was added,
because every `db.add` in the tree omits the field, and an omitted field is a
*missing key*, not a stored null. The same comparison at stack level
(`$row.deleted_at == null` in a precondition or conditional) behaves as
expected; it is only the SQL-side where clause that goes quiet.

> **Incident (2026-09-05):** `marketplace/sales` filtered soft-deleted
> listings with `&& ($db.marketplace_items.deleted_at == null)` and returned
> `[]` for every member — the positive check ("live listing present") failed
> while the negative ("deleted listing absent") passed vacuously, which is
> §1's check-that-cannot-fail wearing a new hat. Verified live in both
> directions before and after the fix.

`notifications_GET` gets away with `read_at == null` because its insert path
writes the key. Two safe patterns: filter in the stack
(`conditional { if ($row.deleted_at == null) { … } }` inside the `foreach`),
or write the null explicitly on every insert. Prefer the stack filter — it
cannot be broken by the next `db.add` that forgets the field.

### `output` on a query with `paging` needs the `items.` prefix.
Because the answer is a wrapper, write `output = ["itemsTotal", "items.id", "items.title"]`.
Without the prefix the rows come back empty, and nothing complains.

### A line inside `data = {…}` that ends in a bare `0` is stored as null.
Put the zero in a variable first (`var $nothing { value = 0 }`) and use that.
Seen 2026-12-30 while a community changed its type (`community_points_off.xs`).

### Two source files may not differ only in upper and lower case.
macOS treats `Kinds.tsx` and `kinds.ts` as one module path, and TypeScript stops
with TS1149. Give the screen a name of its own (`KindPick.tsx`).

### A bare `now` in a comparison that is stored as a value is always true.

`value = ($t < now)` gave `true` for a date in the future. In an `if`, a
`precondition` or a `where` the same comparison is right. For a stored value,
take the time first: `var $now_ms { value = now|to_ms }`, then
`($t < $now_ms)` (measured 2026-12-26 for `late` in `community_contract_list`).

### `db.edit` also writes request inputs named like the table's columns.

A `db.edit` writes every **endpoint input whose name matches a column** of the
table being edited — even when that input is not in the `data` block. Listing
the column explicitly in `data` wins, so pin it to its current value.

> **Incident (2026-09-27):** `event-updates/{id}/comments` takes a `content`
> input (the comment) and then `db.edit event_updates` to bump
> `comment_count`. Every comment silently replaced the update's own `content`.
> Probed three ways: dropping the `table =` link on the `id` input changed
> nothing; renaming the input to `comment` stopped it; keeping `content` but
> adding `content: $u.content` to `data` also stopped it.

**Function inputs do the same, and `db.patch` does not (2026-12-26).** In
`community_contract_step`, giving points a second time to the same member
handed the member's wallet to the Admin: the function's input `user_id` was
written into `community_points.user_id`. Measured both ways on one row:
`db.edit` with only `points` in `data` changed `user_id`; `db.patch` with the
same `data` left it alone. So in new code use `db.patch` when only some columns
change. It takes `null` for an empty date (0 is refused) and has no
`enforce_hidden_fields`. The first payment looked right, because it added the
row; only the second one edited it. Test a save twice on the same row.

**Three more, all measured 2026-12-26 on the community contracts.**
- `{interest: 0, proposal_requested: 0, proposed: 0}` as a value loses every
  second name: the first came back `null` and the second was gone. Start from
  `{}|set:"interest":0|set:"proposal_requested":0`. It fails only when the name
  is used, so a list worked until a contract had two people.
- A key with a hyphen must be quoted, `"request-detail": […]`. Without quotes
  the function fails with "Not numeric." and names no line.
- A ternary whose result goes through a filter needs brackets around all of it,
  or a variable of its own first; otherwise it is fatal only when it runs.

**The original contract pages serve both sites.** `features/contracts/place.ts`
says where the page stands: with a `:community` in the address it calls the
`Blocks` group and the `community_contract_*` functions; without one it is the
original. The original's calls (`XANO/api/contracts/**`) use the old wallets:
never use them for a community.

An audit of the whole tree found 31 edits where an input shares a column name
with the edited table. Most write the same value back (a wallet's own
`member_id`), but three were live data-loss bugs, fixed the same day:
sponsorship refund overwrote `sponsorships.amount_inr` with the refund amount;
vendor-cancel overwrote the buyer's dispute `reason`; proposal decision zeroed
the proposal's `stock` when the override was omitted. Re-run the audit after
adding any `db.edit`:

```python
# columns per table vs inputs per endpoint; flag inputs that match a column of
# an edited table and are not in that edit's data block
import re, glob
cols = {}
for f in glob.glob('XANO/table/*.xs'):
    s = open(f).read(); m = re.search(r'table\s+(\w+)\s*\{', s)
    if m: cols[m.group(1)] = set(re.findall(r'^\s*(?:int|text|decimal|timestamp|bool|json|enum)\??\s+(\w+)\??', s[s.find('schema'):], re.M))
for f in glob.glob('XANO/api/**/*.xs', recursive=True) + glob.glob('XANO/function/*.xs'):
    s = open(f).read(); im = re.search(r'\binput\s*\{(.*?)\n  \}', s, re.S)
    if not im: continue
    inputs = set(re.findall(r'^\s*(?:int|text|decimal|timestamp|bool|json|enum)\??\s+(\w+)\??', im.group(1), re.M))
    for m in re.finditer(r'db\.edit\s+(\w+)\s*\{(.*?)\}\s*(?:as\s+\$\w+)?\n', s, re.S):
        dm = re.search(r'data\s*=\s*\{(.*)', m.group(2), re.S)
        keys = set(re.findall(r'(\w+)\s*:', dm.group(1))) if dm else set()
        risky = (inputs & cols.get(m.group(1), set())) - keys - {'id'}
        if risky: print(f, m.group(1), sorted(risky))
```

### A comment inside an object literal becomes a key.

Xano keeps a `//` line written inside `data = { … }` as a **key** — the pulled
file shows `"// my note": ``` — so the edit tries to write a field named after
the comment. Put comments above the statement, never inside the braces.
Found 2026-09-27 on `admin/games/{id}/review`, caught by diffing the pulled
file against local before any request ran. A quick check after a push:
`grep -rn '"//' <pull dir>` must print nothing.

### `null` in a `db.edit` data block does not clear a timestamp.

`data = {confirmed_at: null}` returns success and leaves the stored value
exactly as it was. Write `0` instead and test with `$x|to_ms == 0` (or
`> 0`), which is how every "unset timestamp" check in the tree already reads
it — an unset timestamp column comes back as 0 through the metadata API too.

> **Incident (2026-09-25):** `admin/pioneer-candidates/{id}/confirm` with
> `action: "reopen"` answered `{confirmed: false}` while the row stayed
> confirmed; the pioneer could then fund a proposal Admin had just reopened.
> Caught only because the test re-confirmed after reopening and got "already
> confirmed" — the reopen call itself looked perfect.

### The delete verb is `db.del`, not `db.delete`.

`db.delete` is not a thing; the tree uses `db.del` 19 times. This is the general
"grep for a precedent before assuming a construct is legal" rule (see the
comment-in-a-`data`-literal entry above) paying for itself again — one grep for
`db\.` verb usage showed the real vocabulary in seconds.

```bash
cd XANO && grep -rnE '^\s*db\.[a-z_]+ ' --include='*.xs' api function \
  | sed 's/.*\(db\.[a-z_]*\).*/\1/' | sort | uniq -c | sort -rn
```

### A variable declared inside one `conditional` branch may not exist in the next statement.

Two sibling `db.add ... as $x` calls inside different `if`/`else` branches of
the *same* `conditional` are fine to reference afterward (this codebase relies
on it constantly — `close_POST.xs`'s `$new_season` is written this way and
works). What is **not** verified safe here is reading a variable *outside* the
`conditional` that only *one* branch ever assigns via `as`. Prefer: declare the
variable **before** the `conditional` with the default/fallback value, then
`var.update` it inside the branch that needs to change it. That pattern is
used throughout the tree (`close_POST.xs`'s `$created_season_id`) and is known
to work; a ternary reading a some-branches-only `as` variable has not been
proven either way and is not worth risking on an endpoint that moves money.

> Applied without incident in `pioneer-candidates_POST.xs` (2026-08-22): a new
> game's id needed to reach the `db.add pioneer_candidates` call whether or not
> a new game was actually created this request. `$resolved_game_id` is declared
> before the `conditional` at `$input.game_id`, then `var.update`d to the new
> row's id only inside the `if ($is_new_game)` branch.

### `regex_matches` takes the pattern on the left

`regex_matches` is written **pattern first, subject as the argument**:
`("/^[a-z0-9._-]{2,}@[a-z]{2,}$/"|regex_matches:$in_upi)`. Written the natural
way round (`$in_upi|regex_matches:"/.../"`) it pushes cleanly and then rejects
every valid value. Keep the delimiting slashes. Also avoid putting it inside a
compound `$x == "" || (...)` test; gate it with `conditional { if ($x != "") { precondition (...) } }`
instead. Found on `profile_PATCH.xs`'s UPI check (2026-09-29).

### A bare `0` inside an object built with expressions loses fields.

When any value in a multi-line object is an expression (`~`, `??`, `? :`), Xano
evaluates the whole object as one expression, and a line that is only
`points: 0` came back `null` **and the next field was missing**. It pushed and
dry-ran clean, then failed at run time with `Unable to locate var: out.refunded`
(2026-12-19, `function/buyer_invoice.xs`). Put the zero in a variable first
(`var $none { value = 0 }`) and use that.

### `ledger.ref_id` is a number in the database, whatever the table file says.

`table/ledger.xs` declares `text ref_id`, but the live column is `bigint`.
`$db.ledger.ref_id == ($order.id|to_text)` fails with `operator does not exist:
bigint = text`. Compare it with the plain id. The same line had already gone
live in the single order page (2026-12-19).

**For both:** a dry run proves the syntax only. Run each new function on a real
record of **every** kind it handles, and put a new query from an endpoint (which
needs a login) into a function run first.

---

**One `db.add` or `db.patch` takes about a second on this server; the bulk
forms write many rows at once.** Found 2026-12-30: sharing a fee among 40
members, one `db.add` each, took 42 seconds; with bulk writes the whole request
takes 3 to 6. For a write per person, collect the rows first:

```xanoscript
db.bulk.add community_point_days {
  allow_id_field = false
  items = $new_rows
} as $added

db.bulk.patch community_points {
  items = $changed   // [{id, points}, …]
} as $written
```

`function/community_points_share.xs` is the example, and the one place that
gives points to many members at once.

**Made-up people for server tests.** A user id that belongs to nobody (9900xx)
works as a member in every `community_*` and `common_*` function, so no account
is created. The Admin of the test community has to exist, because
`community_ledger_code` refuses an empty name: use test member 34. Let the test
delete by its own exact ids at the end.

**Ask `api:blocks/front` whether the site is well, not the page of one
community.** On 2026-12-30 `landing/4` answered 404 right after a push. The push
was fine: the community had been deleted by its Admin two minutes earlier.

**A server test that undoes itself: one `db.transaction` around the whole test,
with a `throw` as its last step.** Found 2026-12-31. Everything written inside is
taken back, also what called functions wrote in their own transactions, and the
variables set inside are still there in the outer `catch`, so the test can report
what it saw. Nothing has to be deleted afterwards. Check once that the tables are
as before.

**Whoever lists communities goes through `community_near`, not the table.** Since
SRS 2.292 every adult can have an own place (`communities.is_own`), which is no
community for anyone else. `community_near` leaves out the own places of others.

**The link of one thing is `/r/{offer id}`** (`work_look`, public). `/s/…` belongs
to the earlier versions and is redirected to new.baroda.app. `work_look_place`
alone decides who may see what; what it does not allow answers `{"state": ""}`,
never “not found”, so that nobody learns what exists. A new field there needs the
question: may a stranger know this?

## 3. Xano sync discipline

Live workspace is the source of truth; the `XANO/` tree mirrors it.

```bash
# 1. Pull to a scratch dir and diff against the tracked tree
xano workspace pull -d /tmp/xano-check
diff -rq /tmp/xano-check XANO \
  -x .git -x .env -x archive -x README.md \
  -x LIVE_SYNC_STATUS.md -x SESSION_LOG.md -x .gitignore

# 2. Expect ONLY the files you changed. Copy them in, re-diff to zero.
```

To push local edits, always dry-run first and **scope with `--include`**:

```bash
xano workspace push --dry-run -i "api/path/to/file.xs"
xano workspace push --force --transaction -i "api/path/to/file.xs"
```

> **Incident (2026-12-30):** a push of 12 documents at once (one new table among
> them, 42.9 s) was followed at once by a test run. The database answered
> `out of shared memory … max_locks_per_transaction`, and the whole instance,
> baroda.app included, answered `503 Service temporarily unavailable` for about
> two minutes. It came back by itself, with everything in place. The cause is
> likely, not proven. So: push a new table alone first, then at most five or so
> files at a time; after each push ask one public address for a 200 before
> starting a test; keep a test function short. On a 503, stop and wait, never
> push again into it.

**Name every file, never a folder.** `-i api/leases/sub_uses/` (a folder, as
`git status` prints for a new directory) silently skips the files inside it —
the dry-run simply doesn't list them, and the endpoint never deploys (2026-12-18:
`sub-uses/{id}/confirm` was missing for a day this way). Expand new folders to
their files (`git status -uall`) and check the dry-run lists every new
`CREATE query` you expect.

**A push that ends `fetch failed` may still land.** The CLI gives up after about
300 s, but Xano can finish the work minutes later. Never resend on that error:
wait until a fresh `workspace pull` succeeds, compare it, and only then decide.

> **Incident (2026-12-19):** a 53-file push timed out and was resent in parts
> while the first was still running. The new function `market_price_check` was
> created twice, and nine live payment endpoints came back with a blank
> `function.run ""`. Fixed by giving the function a new unique name
> (`market_points_due`) and pushing the endpoints one at a time.

So: push new functions first and alone, then a few files at a time, and finish
with `grep -rl 'function.run ""'` on a fresh pull. Check that the pull really
downloaded the files — an empty folder also shows no blank links.

**Xano refuses a fixed path beside `/{id}` in the same API group.** `GET sales`
next to `GET {id}` fails the real push with "both answer the same requests" —
and the dry run passes it (2026-12-19). Use a two-part path, such as `me/sales`.

### Known comparator false-positives — do not push these to silence the preview.

An unscoped `push --dry-run` reports updates for files that were exported from
that very workspace and are byte-identical in intent:

- `GET /admin/orders`
- `DELETE /files/{id}`
- `GET /investments/{id}` (historically)

This is an import/export comparator artifact, not local drift.

A pull-diff also reports files as differing when the difference is only
formatting. Same class: ignore, don't push. Two kinds, and the second is why
enumerating the set stopped working:

1. **Trailing whitespace on otherwise-blank lines** — the exporter emits it, the
   tracked copy has it stripped.
2. **Code the exporter re-emits in its own canonical form.** `$x == true`
   becomes `$x`; `0.000001` becomes `1.0E-6`; redundant parentheses are
   stripped; **multi-line objects collapse to a single line, which adds commas
   the multi-line form does not have**; nested objects come back wrapped in a
   fence; comments are re-indented (an extra leading space after `//`).

None of that is drift, and `diff -b -B` only catches the first kind. **Classify,
don't enumerate** — the list used to be nine named files and is now most of what
has ever been pushed:

```bash
cd XANO
for f in $(diff -rq /tmp/xano-check . -x .git -x .env -x archive -x README.md \
             -x LIVE_SYNC_STATUS.md -x SESSION_LOG.md -x .gitignore -x .DS_Store \
           | sed 's|^Files /tmp/xano-check/||; s| and .* differ$||'); do
  a=$(sed 's|//.*||' "/tmp/xano-check/$f" | tr -d '[:space:](),')
  b=$(sed 's|//.*||' "$f"                 | tr -d '[:space:](),')
  [ "$a" = "$b" ] || echo "REAL DRIFT: $f"
done
```

**The comma in that `tr` set is load-bearing** and was added 2026-08-12, when a
41-file pull-diff came back with four "REAL DRIFT" files that were nothing of
the kind. Three were the object-collapse above; the fourth combined `== true`
removal with a fence. Without it the classifier cries wolf on roughly one file
in ten, which is worse than no classifier — it trains you to skim the output.

**The shell version above is now retired; use
`.local-archive/tools/xano_drift.py`.** Later the same day a 42-file pull-diff
flagged `loans/{id}/repay` and `loans/me`, and the token-stream diff showed both
were pure rendering. The comma fixed the object-collapse case but three more
canonicalisations were still missing, and two of them cannot be expressed in
`sed`/`tr` at all:

| the exporter writes | the tracked tree has |
|---|---|
| `$x` | `$x == true` |
| `1.0E-6` | `0.000001` |
| *(nothing)* | ` ``` ` fences around nested objects |

`== true` removal and fence-stripping are plain substitutions; **numeric
literals are not** — the two spellings only collapse if both are round-tripped
through a float. That is what moved the classifier into Python. It canonicalises
comments, fences, `== true`, numeric literals, then whitespace/commas/parens,
and reports files that still differ.

```bash
xano workspace pull -d /tmp/xano-check
python3 .local-archive/tools/xano_drift.py /tmp/xano-check XANO
```

It carries its own control run — `--self-test` inverts a real guard (`!= ""` to
`== ""`) in a tracked file and asserts the classifier catches it, restoring the
file either way. **Run that before trusting a "no real drift".** A classifier
whose whole job is to stay silent is the exact shape of a check that has quietly
stopped checking (§1), and this one has now been wrong in both directions.

That is the same lesson as §1's "a check that cannot fail": a check that fails
*spuriously* also stops being read. When this script reports drift, either the
drift is real or the script needs another canonicalisation added to it — decide
which by diffing the two token streams, not by eyeballing the file:

```bash
diff <(sed 's|//.*||' "/tmp/xano-check/$f" | tr -s '[:space:]' '\n' | grep -v '^$') \
     <(sed 's|//.*||' "$f"                 | tr -s '[:space:]' '\n' | grep -v '^$')
```

Anything that survives that is genuine. **Do not push files to silence the
preview.** The local tree is kept in its readable form deliberately; adopting the
exporter's rendering loses the comments and gains no correctness.

### More exporter renderings (2026-11-14) — handled or known.

- **An empty `input = {}` block is dropped:** `function.run f { input = {} } as $x`
  comes back as `function.run f as $x`. `xano_drift.py` now canonicalises it.
- **`output` and `return` swap places** in a `db.query` with both. Not
  canonicalised; `games_GET` and `seasons_GET` are flagged for this alone.
  Confirm with the token diff above and leave them.
- **Folder layout:** the exporter writes `me/games_GET.xs` where a hand-made
  file was `me_games_GET.xs`. A pull-diff shows these as ONLY ON LIVE / ONLY IN
  TRACKED pairs. Compare the pair's canonical forms and `git mv` the tracked
  file to the live path when they match (12 renamed on 2026-11-14). Name new
  files the exporter's way: one folder per path segment.

### Scoped pushes emit bogus "does not exist" warnings — for functions too.

Pushing a subset of files without their table definitions warns e.g.
`db.* → table "loans" does not exist` for tables that plainly do exist. The push
still succeeds — verify the endpoint by calling it rather than trusting the
warning either way.

The same happens for **cross-file function references**, and there the wording is
alarming enough to be worth naming. Pushing `reset/request-reset-link` alone
warned:

```
=== Unresolved References ===
  WARNING   query   reset/request-reset-link
            function.run → function "Quick Start/generate_magic_link" does not exist
```

"These will become placeholder statements after import" would mean a silently
gutted function stack — password reset generating no token at all. It did not
happen: the function was untouched on the server, and the warning only means the
referenced function wasn't part of *this* push. **Verify rather than assume, in
the direction that catches the bad case** — pull the workspace back to a scratch
dir and diff the pushed file against local. Byte-identical, with the
`function.run` line intact, is the proof. A 200 from the endpoint is not: the
call sits inside a `try_catch`, so a placeholder would be swallowed and still
return 200.

---

### A unique index is written `btree|unique`.

`{type: "unique", field: [{name: "lock_key"}]}` in a table file fails the push
with "Multidoc import failed: An unknown error occurred" and nothing else. The
working spelling, as every existing table uses it:
`{type: "btree|unique", field: [{name: "lock_key", op: "asc"}]}`.

### Money operations take a one-time lock inside their transaction.

2026-10-30: Admin's verify of declaration 117 hung 91 s on a slow server; a
second verify arrived 58 s in, both passed `status == "pending"`, and the member
got 6 tokens twice (reversed as `declaration_duplicate_reversal`). A status check
is not a lock when the first request has not committed yet.

`function/op_lock.xs` inserts a key into `op_locks` (unique on `lock_key`) and
fails with "already being processed" on a duplicate. **Call it as the first
statement inside the `db.transaction`**, never before it: inside, a second
request waits for the first and then fails, and a failed attempt rolls its lock
back. Taken before the transaction, a later precondition failure (buyer short of
tokens) leaves the key behind and blocks every valid retry forever — found in
testing the blog sale, 2026-10-31. Used by declaration verify/reject and
`blog-sale-offers/{id}/respond`; key them per operation
(`decl_decide_<id>`, `blog_sale_<offer id>`).

### In an object over several lines, a line that ends in a bare `0` swallows the next line.

Found 2026-12-28 in `community_delete`. In `db.patch … data = { … }`, in `var` values and in `|push:{ … }`:

```
data = {
  admin_id: 0          // becomes null
  name    : $new_name  // is dropped, without an error
}
```

`0` followed by a comma on one line is fine, and so are other numbers, `null`, `true`, `false` and `""`.
`db.add`, `db.edit` and `function.run … input = { … }` are not affected (all tested). Put the 0 into a
variable first, or write the object on one line. Always read the row back in the test.

### A ternary straight inside a `precondition` is always false.

Found 2026-12-28 in `trade_issue_step`: `precondition (($step == "again") ? ($a) : ($b)) { … }` refused every
call, with no error when it was pushed. Work it out in a `var` first, then `precondition ($may)`. The same
expression in a `var` or a `conditional` is fine.

### In a `catch`, `$error.message` is null when it is used directly inside `|push:{…}`.

Found the same day in a server test that collected refusals. Put it in a `var` first (`var $said { value = $error.message }`),
then push `$said`.

### The comment-in-an-object trap recurred (§2) — check the live export.

`session_cancel` had a `// comment` inside a `db.edit … data = { }` block; on
the server it became a field literally named `"// A seat refunded …"`. A pull
and `grep -rn '"// ' /tmp/xano-check` finds any such key; it found only this one
(fixed 2026-11-14).

## 4. Free-plan constraints

- **API rate limit: 10 requests / 20 seconds — one bucket for the whole
  instance.** Measured 2026-07-26, not assumed. It is *not* per token, per
  session or per IP: exhausting the budget with one member's token immediately
  429s a second member's token, and an unauthenticated `GET /config` too. So
  spreading test load across accounts or machines buys nothing.

  Consequences worth holding on to:

  - **The metadata API (`/api:meta/...`) is on a separate budget.** It answered
    200 while the app API was fully throttled. Use it for verification, row
    counts and fixture seeding (`addTableContentBulk`, `patchTableContentBulk`
    write many rows in one request) and reserve app-endpoint calls for the
    behaviour actually under test. Metadata writes bypass business logic, so
    they are for fixtures — never for contract tests.

    **Separate is not unlimited.** A 90-table sweep with no pacing answered 200
    for ~25 tables and then 429'd every one of the remaining 63 (2026-08-05).
    Pace metadata reads ~2.2s apart and retry once past the 20s window; the
    budget is its own, but it is the same size.
  - **Pace browser sweeps at ~24s per route.** Bulk operations and test sweeps
    must be paced or they fail with 429 — and a 429-starved screen renders
    skeletons that pass a naive audit (§1). At 7s per route, 45 of 52 routes
    came back rate-limited.
  - **Never retry a 429.** The default TanStack backoff is far shorter than the
    20s window, so retries are throttled too and one over-budget request
    becomes three. `lib/queryClient.ts` allows a single retry delayed past the
    window; keep it that way.
  - **~30 requests/minute is the whole platform's ceiling.** Budget polling
    against it: every `refetchInterval` needs a `document.hidden` guard, and a
    10s poll costs 6 req/min — 20% of the instance — per open tab.
- **Email** goes through **Resend** (`no-reply@baroda.app`), not Xano's native
  sender, which only delivers to the workspace owner. Key is the workspace env
  var `RESEND_API_KEY`.

  > ⚠️ **As of 2026-08-26 the key recorded in `.local-archive/SESSION_START.md`
  > is rejected** — Resend answers `401 "API key is invalid"`. It has been
  > rotated or revoked since that file was written on 2026-07-26. Whether the
  > *workspace env var* still holds a working key is unverified, and its value
  > cannot be read back. **Resend is the only working mail path on this plan**,
  > so if the env var is stale too, every password reset, magic link and
  > guardian approval is failing silently right now. Confirm before assuming
  > any member-facing email flow works.

  Also note Cloudflare fronts the Resend API and blocks urllib's default
  User-Agent with `403 error code: 1010`. Post with `curl`, which is not
  blocked — a 403 there is not an auth failure.
- **File uploads** go to **Cloudinary** via an unsigned preset; Xano file
  storage is not available on this plan. Only the returned `secure_url` is
  stored.

---

## 5. Test data

Test members are `vgcreinventinggaming+vgctest.<name>@gmail.com`, all sharing one
password, all real deliverable inboxes (aliases of the admin Gmail).

**As of the 2026-08-16 production reset there are none.** All 16 were deleted and
82 tables truncated, so the workspace now holds real members only — anything a
test needs must be created first, and creating it touches production. The alias
pattern still works for new signups; the deleted rows are in the CSV backup under
`.local-archive/`. The rest of this section is about how to re-populate, and it
matters more now than when the roster already existed.

**A corollary the reset made concrete: the live workspace is the only workspace.**
There is no staging instance, the app is publicly reachable, and a real signup
landed *in the middle of* the wipe — which is why the surviving `user` count came
out one higher than the plan predicted. Any bulk operation must re-read state
rather than trust a snapshot taken minutes earlier, and must be verified against
what is actually there afterwards.

**Populate through the real UI, not by poking the API.** API-shaped test data
hides contract mismatches.

> **Incident (2026-07-25):** a group post written via the API stored
> `media: [url]`, but the app reads `media: { urls: [...] }`. The image silently
> never rendered. Only exercising the actual upload path surfaced it.

When a script must drive the API directly for volume, **copy the payload out of
the frontend's own `api/*.ts` module** rather than writing what the endpoint
looks like it wants. Population then doubles as a contract test.

> **Incident (2026-07-26):** doing exactly that turned up **nine** endpoints the
> app could never successfully call — proof of delivery, loan approve and
> write-off, expense settle, donor publish, investor payout mark-paid,
> marketplace partial-refund, sponsorship dispute, course amendments — each
> failing on a required input the screen never sent. Several sat behind buttons
> that had been "exercised" in an earlier pass by calling the endpoint with
> backend-shaped input, which is why they read as working.

A cheap way to find the rest of that class without firing anything:

```bash
# every write endpoint's REQUIRED body inputs, to diff against what the FE sends
grep -A40 'input {' XANO/api/**/*_POST.xs   # or scratchpad/contract_audit.py
```

Likewise use **real image files** of varied and hostile aspect ratios (64×64
through 2400×1800, plus 1600×600 and 600×1600) rather than hotlinked
placeholders, and verify rendered `<img>` elements for distortion, overflow and
broken loads.

### An endpoint that needs a login can be run as a temporary function.

To run an endpoint as a test member without their password, copy its file into a
`zz_` function: replace the `query … verb=` header with `function zz_…`, add an
`auth_id` input, change `$auth.id` to `$input.auth_id`, and give it a new guid.
Push it, run it as the test members, refusals included, then delete the rows and
every `zz_` function and check both are gone. This runs the logic only: check
separately that the real endpoint answers 401 without a login.

---

## 6. Form inputs

### `inputMode` is a promise about the character set. Check it against the format.

A phone shows the keyboard the field asks for and offers no way back. So an
`inputMode="numeric"` field whose value is not purely digits is not awkward — it
is impossible to fill.

> **Incident (2026-07-29):** the under-18 signup asks for the guardian's VGC
> Member ID, which is `"VGC" ~ user.id` ("VGC21"), and the field carried
> `inputMode="numeric"`. Members got a number pad and could not type the letters
> the label was asking for. Reported from a real phone; no test catches it,
> because on a desktop browser every keyboard is the same keyboard.

The field's *display* format and the endpoint's *declared* type are allowed to
differ — `guardian-registration` declares `int guardian_member_id` — but the
frontend does the narrowing (`raw.replace(/\D+/g, '')`), and the input stays
text. Any field showing an ID, a code or a reference is in this class.

### Mirror server-side `filters=` in the client check.

Otherwise the member gets Xano's raw validation string, which names a filter and
not a rule. `ResetPasswordScreen`/`SignupScreen` restate `min:8|minAlpha:1|
minDigit:1` in a sentence; if the endpoint's filters change, these change too.

### Anything typed into a `<textarea>` needs `white-space: pre-wrap` where it is read.

A `<textarea>` offers no formatting but the Enter key, so the member's line
breaks and blank lines **are** the formatting. HTML collapses every run of
whitespace by default, so the reading surface has to opt back in — and nothing
about the code says otherwise. The component renders, every character is
present, and no test in this repo can see the difference.

> **Incident (2026-08-01):** a teacher's five-line class notice ("Dear Students,
> / Subject : English (Beehive) / Chapter 1: … / Message: …") posted to a group
> rendered as one run-on paragraph. The newlines were in `group_posts.content`
> the whole time — `.group-post-text` simply had no `white-space` declaration.
> Reported by the owner from the live app, months after the feature shipped.

Two things travel with the rule:

1. **`overflow-wrap: anywhere` is not optional alongside it.** `pre-wrap` also
   stops the browser breaking a long unbroken token, so a pasted URL walks out
   of the card. Fixing the collapse without it trades one visible defect for
   another.
2. **Re-check any line clamp afterwards.** Preserved breaks make the same post
   two or three times taller, so content that used to fit now gets truncated.
   The group post body clamps at five lines and had no affordance at all — the
   `See more` toggle in `PostCard.tsx` measures `scrollHeight > clientHeight`
   and appears only when there is something to reveal.

The rule lives in exactly one place — `.text-block` in `global.css`, with the
three group selectors folded into the same declaration. Add that class at any
new call site rather than restating the pair.

### To find the rest of this class of bug, scan the data, not the code.

The first pass at "where else does this happen?" was a grep over JSX for
rendered `description`/`content`/`notes` expressions. It produced a nine-row
table that was wrong three different ways: two sites already carried
`whiteSpace: 'pre-wrap'`, three more render a field whose only writer is an
`<input>` — where a newline cannot be typed in the first place — and the one
site with real affected rows in the database was buried among them with no
indication it was different.

Ask the database which columns have ever held a newline instead:

```python
# .local-archive/tools/newline_scan.py — one metadata read per table, ~2.2s apart
for name, tid in TABLES.items():
    rows = xmeta.table_rows(tid, per_page=100)[1]['items']
    for row in rows:
        for k, v in row.items():
            if isinstance(v, str) and '\n' in v:
                print(f'{name}.{k}')
```

Run 2026-08-05 over all 90 tables: **exactly two columns** have ever stored a
newline — `group_posts.content` and `blog_comments.content`. The second was a
live defect with two rows already affected, sitting on the public blog page.

That reframes the fix. Apply the rule where a `<textarea>` is the writer, since
it is only a matter of time there; **do not apply it to a field written solely
through an `<input>`** (game description, gaming-group description,
activity-catalog description). The rule would be decoration implying a guarantee
nobody is making, and the next reader would have to re-derive that it is inert.

Pin both halves with `src/styles/multilineText.test.ts`, since no render test can
see either: it asserts the declarations against `global.css` **and** walks the
JSX of every screen listed in it to confirm the element rendering the field still
carries an opting-in class. Both halves have a control run — strip the CSS and 8
fail; drop the class from one call site and that site alone fails.

**It matches on source text, so the listed expression must appear exactly once
in the file — including inside comments.** Wrapping `{g.description}` in a
fallback (`{g.description || <span>…</span>}`) fails with "not found"; mentioning
the literal in a nearby comment fails with "is not unique". Both happened while
making the group description editable (2026-08-27). Render the bare expression
inside the opting-in element and put any empty-state in a sibling branch, and
describe the expression in prose rather than quoting it.

**Correction to §4 while you are at it:** the metadata API is on a *separate*
budget from the app API, but it is not unlimited. An unpaced 90-table sweep 429s
after about 25 requests. Pace it ~2.2s apart and retry past the 20s window.

---

## 7. Token flows

### A token is only a token if the reader looks where the writer wrote it.

There are two token stores in this workspace — `email_verification_tokens` (rows,
read by `verify-email`) and `user.password_reset` (an object on the user row,
read by `reset/magic-link-login`). They are not interchangeable, and writing to
one while pointing the member at the other fails *politely*: the reader finds
nothing and says the token is invalid, which reads as an expired link rather than
a wiring mistake.

> **Incident (2026-07-29):** guardian approval issued a setup token into
> `email_verification_tokens` and emailed the minor to "use it with the
> magic-link-login endpoint" — which reads `user.password_reset.token`. Every
> approved minor was handed a token that could only answer "The token did not
> match". Both accounts ever created this way still had `password = null` and had
> never logged in, months apart, with nothing in any log to say so.

Two habits fall out of it:

- **Trace a token end to end before believing the flow exists.** Grep for the
  field the *reader* reads, not the table the writer writes.
- **An account with `password = null` and no successful login is the signature.**
  A completed onboarding flow leaves a hash there. Check the column, not the
  happy-path 200 the endpoint returned.

### Read the session token with `sessionTokenFrom`, never by key.

The auth endpoints spell it three ways — `token` (login, signup, admin 2FA),
`authToken` (`reset/magic-link-login`), `auth_token` (admin impersonate). Reading
the wrong one throws nothing: no token is stored, and the *next* request goes out
unauthenticated. The error surfaces on a different screen from the mistake, as
`Unauthorized - Authentication Required` — or, if a stale token is still in
`localStorage`, as `This token is expired.`

> **Incident (2026-07-31):** the reset screen read `token` from a response
> carrying `authToken`, so every member reached the password form, submitted it,
> and was refused. Admin impersonation had the identical bug on `auth_token`.
> Both had been "verified" the day before by calling the endpoints with a Bearer
> token supplied by hand — which is precisely the part the app was getting wrong.

`api/session.test.ts` pins all four live response shapes plus the
no-session case; keep it updated when an endpoint's response changes.

### Verify a flow by driving the app, not by calling its endpoints.

§5 says this about test *data*; it is just as true of verification. A curl run
supplies the Authorization header itself and so cannot see a session that was
never stored, a route that never navigates, or a cached service worker still
serving last week's bundle. The rule that would have caught all three:
**the last step of verifying a member-facing fix is a browser on `baroda.app`.**

Two things that bite specifically there:

- The PWA serves the previous bundle until the update banner is accepted, so the
  first load after a deploy can exercise the *old* code. Reload, then test.
- `localStorage` persists between runs, so a stale token can mask a missing one.
  Sign out (or clear the origin) before testing an auth flow.

### Never put an API endpoint name in a member-facing email.

The same email told a child to use a token "with the magic-link-login endpoint".
Emails carry links to `baroda.app` routes; if a flow has no route to link to,
that is the missing piece — not something the member can work around.

### Data the flow was told to discard has to actually be deleted.

`guardian_approvals` kept every rejected and expired applicant's name, DOB, email
and mobile with only `status` flipped, against SRS §2.1.2 5b. Blanking was not
available — `minor_name`, `minor_dob` and `minor_email` are non-nullable — so the
row is deleted and an `event_log` entry records the outcome without the details.
**Check the column types before promising to blank a field**; "set it to empty"
is not always a thing the schema allows.

---

## 8. Content Security Policy

### The dev server has no CSP. A feature can work in every local test and still be dead on `baroda.app`.

`vercel.json`'s `Content-Security-Policy` header only applies to what Vercel
serves — `npm run dev` never sends it, so an iframe or `<img>` pointed at a
host the policy doesn't allow loads perfectly in local testing and silently
fails (blank box, no network request, a CSP violation in the browser console
that nothing in this repo was watching for) the moment it's live.

> **Incident (2026-08-22):** three independent-looking bug reports — "YouTube
> embed doesn't work" (blog/contract editor), "GIF under a group post doesn't
> work", "video under a group post doesn't work" — were all this one cause.
> `frame-src` allowed only `'self' blob:`, so the editor's own YouTube iframe
> (which the sanitiser, the extension config and the editor DOM all handled
> correctly) never had a chance to load in production. `img-src` was scoped to
> `'self' data: blob:` plus the Cloudinary hosts only, so a GIF pasted from any
> other host — the entire point of a "paste a GIF URL" field — was blocked
> the same way.

Fixed by widening `frame-src` to name the specific embed hosts the app
actually generates iframes for (`www.youtube.com`, `www.youtube-nocookie.com`,
`player.vimeo.com` — add a host here in the same commit as any new embed
provider), and widening `img-src` to `https:` generally, since member-pasted
image URLs are open-ended by design and an allowlist of hosts would just
relocate the same bug to the next provider a member tries. `img-src` cannot
execute anything, so the broadening carries the risk a `<script src>`
broadening would not.

**The tell:** a feature whose editor-side code, sanitiser and stored data all
look correct, but "doesn't work" only for the reader — check the CSP header
before re-reading the feature code a third time. `curl -sI https://baroda.app/
| grep -i content-security-policy` shows the live policy without needing a
browser.

---

## 9. Frontend UI pitfalls

### A controlled input's `value` must be the raw typed string, not a derived/filtered copy of it.

`value={someTransform(text).join(', ')}` with `onChange` feeding the same
transform back in creates a loop that can erase what the member is mid-typing.
A trailing comma parses to an array with an empty last element,
`.filter(Boolean)` drops it, and the next render redisplays the string
*without* the comma the member just pressed — it reads as "the comma isn't
accepted," because visually it never appears.

> **Incident (2026-08-22):** the marketplace proposal's dropdown-options field
> (`BuyerFieldSchemaBuilder`) parsed `"Small, Medium,"` into `['Small',
> 'Medium']` on every keystroke and redisplayed the joined result — so typing
> a comma to start the next option always vanished immediately.

Fix: give the field its own local `text` state that mirrors exactly what was
typed, and derive the clean array from it only for the `onChange` callback
sent to the parent — never feed the derived value back into the input's own
`value`. Any input whose displayed value is computed from a `.filter`/`.map`/
`.trim` of itself is a candidate for this bug; check it by typing a trailing
separator character and confirming it stays on screen.

### `.vgc-scroll` hides the scrollbar on purpose — never put it on a horizontal chip row.

It exists for full-page vertical scroll regions ("matches prototype" per its
own comment in `global.css`) where a hidden scrollbar is the intended mobile
feel. Applied to a horizontal row of filter chips, it hides the *only* signal
that there's more to scroll to — which reads as "there's no scrollbar here"
even though `overflow-x: auto` is doing its job.

> **Incident (2026-08-22):** found once in the reported location (marketplace
> category row) and, once the shape was known, grepped straight to two more
> copy-pasted instances (`CommunityScreen`, `SearchScreen`) with the identical
> bug. A single-file fix would have left the other two.

Horizontal chip/tab rows that need a scroll affordance use a dedicated class
with `scrollbar-width: thin` and a styled `::-webkit-scrollbar` instead —
`.chip-scroll-row` is the current shared one; `.cp-type-row` and
`.contracts-main-tabs` are earlier per-screen instances of the identical
three-rule block. Grep for `vgc-scroll` before adding a new horizontal
scroll row — copying the nearest example is how this spread the first time.

---

### A pinned bar inside a box with `overflow: hidden` does not pin.

`position: sticky` sticks to the nearest scroll container, and `overflow:
hidden` makes the box one. The rich editor's toolbar did not pin until
`.rte-wrapper` used `overflow: clip`, which clips without creating a scroll
container. A scroll inside a scroll (the editor's own 70vh scroll) also defeats
it on phones — there the box grows with its text instead.

### A phone's keyboard is measured with `visualViewport`.

The editor's toolbar sits at the bottom on phones (owner 2026-10-31), raised by
`scroller.bottom − (visualViewport.offsetTop + visualViewport.height)` minus the
screen's bottom padding (sticky counts from inside the padding). Headless
Chromium has no on-screen keyboard: verify on a real phone, iOS especially.

## 10. Auditing wallets against their ledger trail

### A wallet's balance and its `ledger` history are not guaranteed to agree.

`mutate_wallet` (the only sanctioned way to move a balance) always writes a
matching `ledger` row, so anything moved *through it* is fully explained by
the ledger. But a wallet's *starting* balance — set directly during initial
data seeding, before `mutate_wallet` existed or was adopted for that
currency — has no such row, and nothing distinguishes "legitimately
untracked seed value" from "someone edited a balance out-of-band" by looking
at the wallet alone.

**The check:** compare the wallet row's `created_at` against the earliest row
in `ledger` for that member. If the wallet predates the first ledger entry
*in the whole system* (not just for that member), its balance is definitionally
unexplained by anything the ledger records.

> **Found while compiling a 2026-08-23 ecosystem report:** VGC Admin's INR
> wallet held ₹1,17,670 while every tracked inflow source (verified
> declarations, sponsorships, loans — the channels item #28's fix, above,
> made correct) summed to ₹0. The wallet row was created 2026-07-25;
> `ledger`'s very first row of any currency, for any member, dates to
> 2026-08-21. The balance is a pre-ledger seed value, not evidence of
> anything the current INR-crediting rules produced — reconciling it against
> "sources" is not possible from the data, and reporting it as such would be
> presenting fabricated provenance as fact. Say "no ledger trail; predates
> tracking" rather than backfilling a plausible-sounding source.

This generalises past INR: any wallet type, on any member, can carry a
pre-tracking balance. When a reported total doesn't reconcile with the sum of
its supposed sources, check `created_at` before assuming the sources list is
incomplete.

### The metadata API can create and delete table rows, but cannot PATCH them.

`POST /table/{id}/content` and `DELETE /table/{id}/content/{row}` both work.
`PATCH /table/{id}/content/{row}` answers **404 `Unable to locate request`** —
which reads like "no such row" and is actually "no such route". Use the MCP
tools for updates: `mcp__xano__patchTableContentBulk` (many rows, one call) or
`mcp__xano__updateTableContentItem`.

> **Incident (2026-08-26):** the wallet reset wrote 11 corrective `ledger` rows
> and then 404'd on every wallet update, leaving the ledger claiming a zero
> balance for 11 wallets that were still fully funded. Nothing was lost — the
> balances were simply untouched — but the intermediate state was incoherent,
> and only re-reading the wallets revealed which half had landed.

**So never let a two-step money change straddle an unverified write path.**
Read the state back before concluding, rather than trusting that step 2
succeeded because step 1 did.

### Reconciling balances cannot see a dangling foreign key.

A wallet whose balance equals the sum of its ledger rows is *not* proof the
data is intact. Rows in other tables may reference ledger rows that no longer
exist, and balance arithmetic is blind to it.

> **Incident (2026-08-27):** cleaning up a loan-approval test deleted the
> `ledger` rows, the expense and the loan, and verification confirmed all 45
> wallets reconciled exactly. It did not check `wallet_transactions` — the very
> table the change under test had just started writing to — which still held two
> rows pointing at the deleted ledger ids. That took down the Passbook for
> everyone (see §2). The reconciliation was correct and still missed it.

After deleting rows from a table anything references, check the referrers:

```bash
# every table with a *_id column pointing at what you deleted
cd XANO && grep -rn "table = \"ledger\"" --include='*.xs' table/
```

**When cleaning up a test, delete what the code wrote, not what you think it
wrote.** The disbursement began writing `wallet_transactions` rows in the same
change being tested, which is exactly why they were absent from the mental model
of what needed removing.

### Adding a new money path? Check the rate formula for double counting.

`function/pts_compute_rate.xs` builds the platform's INR position `D` by summing
several independent terms. Routing an existing flow through a *different* one of
those terms without removing it from the old one subtracts it twice.

> **Caught before shipping (2026-08-27):** making loan approval write a
> `Platform_Outflow` expense put every disbursed rupee inside `I_expense`, while
> `I_loan` still summed `amount_disbursed_inr` separately and both were
> subtracted. Every loan would have been deducted twice, understating the Point
> Token Scheme rate. `I_loan` is now reported but not subtracted.

Before adding any endpoint that credits or debits INR, read the `$i_*` terms in
that function and confirm the flow lands in exactly one.

---

## Closed parts (since 2026-12-20)

Two separate switches; change each in **both** repos, and only on the owner's word.

| What | Server | Front end |
| --- | --- | --- |
| Member sign-in | `$closed` in `function/platform_gate.xs` | `PLATFORM_CLOSED` in `src/lib/platformClosed.ts` |
| Tokens, points, marketplace and the rest | `$off` in `function/parts_gate.xs` | `PARTS_CLOSED` in `src/lib/openParts.ts` |

- A new member endpoint in a closed group must call `parts_gate` at the top of its stack. A new member screen that should be open must be added to `OPEN` in `openParts.ts`; everything else is closed by default.
- An endpoint that gains `auth = "user"` needs the front end to send the token **first** (drop `public: true`, deploy), because a 401 signs the caller out.
- XanoScript: `includes` works only in a `where` clause. In a conditional use the filter, `$text|icontains:$input.q`.

## Cashfree, practice mode (since 2026-12-20)

- Files: `table/online_payments.xs`, `function/cashfree_practice.xs` (the only place that calls Cashfree), `function/practice_payment_check.xs`, `api/admin/admin/practice_payments*`; front end `features/admin/PracticePayScreen.tsx`, `lib/cashfree.ts`.
- Keys: `CASHFREE_TEST_APP_ID` and `CASHFREE_TEST_SECRET_KEY` in Xano's environment variables, entered by the owner. A missing `$env` value reads as empty, not an error.
- Uses Cashfree's **payment links** (`POST /links`, `GET /links/{link_id}`), so the browser only opens a page: no Cashfree script, no CSP change. `link_id` is at most 50 characters, letters, numbers, `-` and `_`.
- Going live is new work, not a setting: the sandbox address is fixed in the code, and nothing connects a payment to `fee_dues`. It will also need a webhook (signature checked on the raw body) or a re-check of open payments whenever the fee book is read, for parents who pay and never come back.

---

## Version 1 in rupees (live since 2026-12-21, at new.baroda.app since 2026-12-30)

One code base builds two VGCs. **`npm run build` makes version 1**, live on `new.baroda.app` since 2026-12-30 (before that on `baroda.app`); `npm run build:v2` makes the smaller VGC; plain `npm run dev` is still version 2, `npm run dev:v1` version 1. Going back to version 2 means all three: `build` in `package.json`, `$on` false in `vgc_rupees.xs`, `$off` true in `parts_gate.xs`. The two switches:

1. Front end: build with `VITE_VGC_VERSION=1` (`src/lib/edition.ts`). Locally `npm run dev:v1` or `npm run build:v1` (goes to `dist-v1`).
2. Server: `$on` in `XANO/function/vgc_rupees.xs`.

Sign-in (`platformClosed.ts`, `platform_gate.xs`) and the closed parts (`openParts.ts`, `parts_gate.xs`) are separate switches.

- **Stored prices stay in tokens** (1 = ₹10). Convert only at the edge: `tokenText`/`tkText` to show, `<Field money>`/`MoneyInput` to type, `serverText` for sentences the server wrote.
- **Never write "tokens", "points", "pts", "wallet" or "escrow" in a shared screen** without a `RUPEES` wording beside it.
- **Hidden parts** are listed once in `lib/hiddenParts.ts`; their endpoints call `curtain_gate` instead of `parts_gate`.
- **Shares** come from `rupee_split.xs` on the server and `lib/rupeeShares.ts` in the app (every answer is read with 10% or 5% in place of the old share). Don't read a stored percentage.
- **A new call that takes money** goes into `TAKES_MONEY` in `lib/payGuard.ts`. On the server `mutate_wallet` refuses every debit when rupees are on.
- **30 days to deliver** (2026-12-21): the number is `max_delivery_days` in `vgc_rupees.xs` and `MAX_DELIVERY_DAYS` in `lib/deliveryLimit.ts`; change both. Any endpoint that sets a delivery time calls `delivery_limit_check`.
- **A month at a time** (2026-12-21): the numbers are in `vgc_rupees.xs` (`month_days`, `max_run_days`, `start_within_days`) and `lib/deliveryLimit.ts`; change both. Listing calls `month_limit_check`; every way to buy calls `sale_span_check`. A pack's end is `orders.pass_valid_until`, empty in version 2.
- **For the payments part:** orders made from the basket get no `delivery_deadline_at` (only `orders_POST` sets it), so a buyer could not report a late delivery. Set it when checkout is rewritten.
- **Version 1's website pages:** words in `FrontEnd/site/pages-v1.mjs`; run `node site/build.mjs --v1` and commit `site/v1/`. `site/place.mjs` puts them into the build only when `VITE_VGC_VERSION=1`.
- **Inviting a reviewer** while the platform is closed: add the user id to `$guests` in `platform_gate.xs`; take it out after. The sign-in page opens only in version 1.
- **The VGC in communities (baroda.app since 2026-12-30, before that the private site new.baroda.app; owner 2026-12-24, SRS 21.21 and 21.77).** Its code is `FrontEnd` branch `blocks`, folder `src/blocks`; `src/blocks/router.tsx` holds every address it has. Publish with `npm run publish:blocks` (tests, build with `VITE_VGC_VERSION=blocks`, then a deploy to its own Vercel project `vgc-private`, which has no git connection). The earlier VGC at new.baroda.app is frozen: branch `version-1-rupees` is its code, for urgent faults only, and the pre-push hook on `blocks` refuses `main` unless `GO_LIVE=1`. The server is shared, so there only ADD: new calls go in the `Blocks` group and start with `blocks_gate`, which also holds the list of people and the main account. Put the work of a call in a function that takes `user_id` (like `community_start`), so it can be tested live with test members 34 and 35 through "run function"; remove the test rows after. The fixed rules live only in `src/blocks/rules.ts`; never store them or take one as an input.
- **The original (old.baroda.app, owner 2026-12-29, SRS 21.69).** The VGC of tag `original-vgc-2026-12-20` stands in the same Xano workspace as 157 tables, 139 functions and 33 API groups named `old_…` / `Old …` (addresses `api:old-…`), with its own hidden ids (guids). Nothing else may use them, and they use nothing else. The code is branch `original` of XANO and FrontEnd, only on the owner's computer (`.local-archive/original-vgc/`): never push it to GitHub (Vercel would build it under baroda.app's project) and never send XANO's own `table/ function/ api/` of that branch to the server: they carry the live names. Change a source file there, run `scripts/beside.py` (writes the renamed copy to `../server`), `scripts/beside-check.py <a fresh pull>`, then send with `scripts/beside-push.py`, which sends only what the preview calls CREATE. The pages are Vercel project `vgc-old` (no git connection).
- **Two traps found while copying a server beside itself (2026-12-29).** An endpoint whose API group doesn't exist yet is matched by name and verb alone, so the preview says UPDATE on the LIVE endpoint: create groups first and never send a preview line that isn't what you expect. A copied file keeps its `guid`: give the copy a new one, or it is taken for the original. Also: Xano now refuses two addresses in one group that can answer the same call (`blog/{id}` beside `blog/library`), and `includes` outside a `where` (use `|icontains:`); the live ones from before that rule still work, but can't be created again.
- **The original VGC** (tokens, points, INR, loans, investment, all open) is tagged `original-vgc-2026-12-20` in all three repos. Never move or delete that tag. Database changes must stay add-only, or that version stops working.
- `lib/edition.test.ts` reads the same files as both versions. Add to it when a screen differs.

### Visitors (no sign-in)

- Screens: `features/look/`. Server: `look` and `share/{type}/{id}` only. Never open a member endpoint to visitors; add what is needed to those two, with no private field, and take a person's name only from `share_owner` (`brief: true` for writers).
- In production the browser asks `/api/look` (`FrontEnd/api/look.ts`), which Vercel keeps for five minutes. On a developer's machine it asks Xano directly.
- `look` is open when `vgc_rupees.on` is true and `parts_gate` is open; `platform_gate` (sign-in) does not close it.
- **Sign-in is open since 2026-12-21** (SRS 21.16). To close or open it, change both `$closed` in `platform_gate.xs` and `PLATFORM_CLOSED` in `platformClosed.ts`. Opening: server first, then the website. Buying is a separate switch, `CAN_PAY` in `edition.ts`.
- To check the door without making an account: a wrong password must answer "Invalid email or password", and joining without consent must ask for consent. "We're building" means it is shut.
- **Visitors browse first (SRS 21.17).** `vercel.json` sends `/` to `/browse`; in the app `/` goes to `/home`, and `RequireAuth` sends a visitor to the page `src/lib/visitor.ts` names (null = sign in). A new app page with a public version: add it there and to `look.test.ts`. The top bar is in two places, `features/look/LookShell.tsx` and `site/build.mjs` + `site/pages-v1.mjs` (`NAV`): keep them the same. If version 2 is ever deployed again, put the `/` redirect back to `/welcome`.
- `public/sw-take-over-once.js` forces one update per device per name; the name was last changed 2026-12-21 (`…-open`). Change it only when old copies must not linger, since it reloads open windows once.
- What was hidden on 2026-12-21, by id, is in SRS 21.15. To show one again: items `active`, shops `active`, blogs `published` (clear `takedown_reason`), courses `listed`, tests `listed: true`, topics `active`.
- Comparing a Xano pull with the repo: ignore comments, spaces, commas, brackets, empty `input = {}` and `== true`; the rest should be equal. The CLI's "Unresolved References" warning for one file pushed alone is false when the thing is already on the server.

## Starting a session

Read **`.local-archive/SESSION_START.md`** first. It is the single entry point
for every credential and tool on this project — Xano metadata token and CLI,
admin 2FA (including the TOTP secret), the test-member roster, Cloudinary,
Resend, Vercel — plus the free-plan constraints and the current state of the
data. `AUTH_REFERENCE.md` alongside it holds the longer-form auth flows and the
test-data inventory; `RENDER_LOG.md` holds the sweep history.

Reusable tooling is preserved in `.local-archive/tools/` (Xano API wrappers, a
TOTP-aware admin login, the paced route sweeps, the required-input contract
audit, image generators, and a table-name → id map).

All of `.local-archive/` is gitignored and machine-local — **never commit it**,
and never paste its contents into a commit message, issue, PR, or any external
service. Verify with `git check-ignore -v .local-archive/SESSION_START.md`.

## Two payments for one order (SRS 2.295)

- `trade_bills.part` is `advance`, `rest` or empty (the whole price). `trade_bill_end` ends the rest and its advance together; `trade_undo` with `keep: true` gives the advance to the seller and is only for a buyer who stops or doesn't pay.
- There is no own status for "ready": the deal stays `making`, with `ready_at` set and a `due` bill with part `rest`. So lists of open statuses need nothing new.
- `trade_charge` refuses a real rupee payment at the order for anything over 30 days that has no advance. It is a safety stop, keep it.
- **To build with the real payments:** on the seller's `take`, release the advance at the payment company (it holds a payment 45 days at most), and take a later refund of it from the seller.
- **Both parts with the order (SRS 2.296):** the line key `whole` of `trade_buy` writes both bills at once, no 1 `advance` and no 2 `rest`. So "all paid" no longer means "it was ready": look at `ready_at` too (`$early` in `trade_deal_step`, `early` in `twoOf`). A deal can now have two held bills before the yes: loop over them, and end the advance before the rest when the advance stays (`trade_undo` sorts by `no`). With real payments and more than 30 days, the seller's `take` must release both.
- **Percent (SRS 2.297):** only the form knows it (`pct`, `advanceOf` in `trade.ts`). The server keeps the amounts `advance_inr` and `advance_points`, so an order never changes because of rounding.
- Right after `vercel deploy --prod` the address can still answer with the old version for some seconds. Check the bundle name again before saying that it is live.

## What a visitor without an account may get (SRS 2.298, 2.300)

- The link of a thing: `look/{id}` asks `work_look_door`, the one place where the rule stands. In a community it gives the whole page (`work_look`). Only in someone's own place (`is_own`) it gives the door: kind, title, maker; the rest is behind `look/{id}/all`, which needs a sign-in. Never add a field to the door that a member can fill with a picture or free words: a QR code or a UPI ID fits into it.
- Which place counts when there are several: `work_look_place`, a community before the own place.
- The same for the preview in WhatsApp (`preview.mjs`, `ofThing`): picture and words only for what stands in a community.
- `landing/{id}` is open for communities. For a place of one's own (`is_own`) it leaves out photo and words; signed in, the pages ask `landing/{id}/all`. The form of the landing page must use the second one, or an owner would save an empty page over their own.
- Pages first, then the open addresses: when an open answer gets smaller, publish the pages that can handle both answers before the server changes.

## Words from the editor (SRS 2.302)

- `details` of a thing or a shop, `what` of a test and the body of a work come from the rich editor. Show them with `BlogWords` or `RichContent` after `isBlankRich`, never as `{text}` in a paragraph. A test in `src/blocks/own.test.ts` looks for `details` printed plainly. Test pages with a real description that holds an HTML block, not only with plain sentences.
- Pictures of an HTML block taken with an emulated `deviceScaleFactor: 2` show the frame half as wide and cut off. That is the picture tool: take them with 1.

## Guests by a link (SRS 2.303)

- `community_guests` holds who has the link of a place that is on no list. `community_guest` alone writes it, when `look/{id}/all` is opened with the right key. A row counts only while its `link_key` is the one of the community, and never for a private one.
- `work_offer_homes` is the one place that lets a guest in, and marks such a home with `guest: true` and its `key`. **Every list must leave these out** (`academy_list`, `work_offers_list` do; `trade_lines` gives them only with `by_link: true`, for the page of one thing). `mine` stays false for a guest, so points, likes and comments stay for members.
- In the pages, use `doorOf(home)` for the way to a community and `guestLink` for a link to copy: `/communities/{id}` and `/inr/{id}` don’t open for the next person.
- Server tests use made-up offers only. Never patch a member’s real row, not even in a transaction that is undone.

## Taking a blog back (SRS 2.304)

- `Unpublish.tsx` is the one place for “Unpublish” (`/inr/{id}/off`) and “Send it back to your blogs” (`academy/programmes/{id}/back`, `learn_programme_back`). The word is the one members look for: don’t call it “Take it off” for things to read or to learn.
- “Teach from it” makes a second row in `member_works` (form `programme`); `made_from` holds the blog. `learn_programme_blog` finds it, by the same title for rows from before.
- Publishing again makes a new row in `work_offers`, so the link changes. Likes, comments and readers hang on the work and stay.
- What a member did before they wrote to us is in the request history (`searchApiRequestHistory` with `xdo|@>` and their id). Here it showed that nobody had ever pressed the button: it was not found.

## A member without a community (SRS 2.305)

- `fronts.ts` holds the features (tile, first card, three steps) and the choice “Where does it go?” (`choosesDest`, `destOf`, `pickPlace`, `afterSave`). A new feature that works alone gets a line in `FRONTS`; one that needs others goes into `TOGETHER`.
- Pages where one looks around use `lookAt` (one’s own quiet place counts as no place, so everything shows together). Forms use `placeAt` (one’s own place is the default).
- `PlacesField` changes into the three cards (`Where.tsx`) by itself when `choosesDest` is true. Forms pass `naming` from `useNaming()` and go to `naming.then(path)` after saving. `/communities/own/name?then=` accepts only paths of this site (`insideOnly`).
- On a computer the site stands in a phone frame about 370px wide: never use `@media (min-width)` for the layout of a page, it measures the window and not the frame.

## Three features instead of the Academy (SRS 2.306)

- The names people see live in `FrontEnd/src/blocks/names.ts` (`NAMES`). Never write “Articles”, “Live Sessions” or “Tests & Quizzes” by hand on a page; `names.test.ts` also fails when “Academy” comes back in a sentence.
- In code, tables and addresses the old words stay: `academy`, `learn_*`, `/academy/programmes/…`, `/academy/tests/…`. Sent links depend on them. `/academy` itself only leads on (`academyTo`).
- `halfOf(items, 'sessions' | 'tests')` splits to-dos and news. `library_news` takes `of`, so that seeing the one leaves the other.
- In a community’s design, `tests` and `who.test` follow `academy` and `who.teach` where nothing is stored (`community_parts`, `community_without`, and `hasPart`/`mayDo` in `parts.ts`). A new part that grows out of an older one needs the same fallback in all of these.

## The Marketplace and Contracts in four parts (SRS 2.307)

- Links into the Marketplace go through `marketTo(tab, community)` and `ordersTo(params, busy)` in `names.ts`; `withPlace` adds `?community=` to an address that already has a question mark. Never write `/market?tab=…` by hand. `/market/orders` only leads on.
- `library_news` with `market: true` takes `of`: `items` (no deal), `sales` (my own work), `purchases` (somebody else’s work). Without `of` everything counts as seen, as before.
- In sentences: client and contractor, never giver and taker (`names.test.ts` looks for it). Fields, tables and addresses keep `giver_…`, `taker`, `as_giver`, `as_taker`.
- Contracts: which group and which line a card gets is decided in `features/contracts/workLines.ts` (tested), not in the page.
- `.ac-row` wraps its children. A price beside the text squeezes the text into one letter per line on a phone: put it under the text, and look at lists with real lengths, not only at empty ones.

## Wallet, and someone alone (SRS 2.308)

- `purse.ts` decides which wallets stand on `/wallet` (`pointPlaces`, `purseOf`, `earnedNow`). The INR wallet itself is `/wallet/inr`. `wallet_open` comes from `trade_wallet_home.xs`: only with a real sale as a seller, or a share as an Admin.
- An own place (`is_own`) has `no_points: true` and is no community. `community_door`, `community_may`, `talk_room`, `community_landing_view` and the settings functions refuse it one by one. A new feature for communities has to refuse it too; a new page for communities sends its owner back to `/communities/{id}`.
- `community_name` turns it into a community; `points` (default true) says whether points count there.
- In forms use `payFor(chosen, places)`, not `payWays(chosen)`, where nothing is chosen yet: `payWays([])` offers everything, also points to someone who could never use them.
- A group with `community_id` 0 is either one of the copied ones (`old_id`) or a private group by Member ID (`by_id`). Never show a list of people for the second kind, and give one answer for every reason why somebody can’t be invited.
- `standsAlone(homes)` hides “Follow” where a thing stands only behind its link.

## Selling on one’s own (SRS 2.309)

- `communities_GET` says `own: true` until the person has an own place, also when they run communities. `placesFor` then adds `OWN_PLACE` (id -1); saving makes the real one first (`/own_place`).
- In lists of places use `nearFirst` (own communities, then the own place) and `placeName(c)`, never `c.name`: an own place reads “On my own, with a link”. Where something stands is `homesText(homes)`; it needs `is_own` in what the server sends.
- `standsAlone(homes)`: what one sees through such a link leads to nothing else of its seller. A new card on the page of a thing has to ask this first.
- `work_look_place` chooses which place a maker’s link opens. A place where nothing can be bought for rupees comes after the own place when the thing costs rupees.
- The maker’s link stands once per page (`SendLink`); `Tools copy={false}` leaves the second copy button out.

## Drafts, deleting, and the books of rules (SRS 2.310)

- Goods with `work_offers.off_at` are drafts of their seller; with `gone_at` they are deleted (orders still need the row, so it is never removed). `trade_things.draft` holds the form of a half-filled one. Every new list or page of goods has to leave `gone_at` out.
- Unpublish from the page sets the status `hidden` and keeps the places, so one tap brings it back. `isDraft` in `trade.ts` covers both kinds.
- `/market/:id/change` must also open for things that are off sale (`?go=1` jumps to the last step). A redirect there made “Put it on sale” do nothing; only the walk on screen found it.
- Never ask someone to type a name exactly: VGC writes ’ and phones type '. Compare with `typedName`.
- Rules of a type: `typeRules.ts` (`bookOf`, `rulesPath`). The book `inr` may not contain the word “points” (tested); the general book `rules.ts` may not name rupees (tested). A new rule goes into every book it holds for.
- Don’t name a file only by capitals different from another one (`books.ts` and `Books.tsx`): the disk takes them for the same.

## The page of a community (SRS 2.311)

- Its tiles come from `tiles.ts` (`settingsOf`, `insideOf`) and are drawn by `CommunityTiles.tsx` with `FxTile`, the tile of Home. A new setting is one entry there; don’t put a `RowGroup` between the colour cards again.
- `community_parts` answers `others_sell`; the client has the same rule in `othersSell(c)`. The card sends `market_asks: []` and `asks_rest` while only the Admin sells, so no form has to know about it. Code that reads `communities.market_asks` from the table itself must ask `others_sell` first.
- A page that turns away by what the Admin has set must wait while its answer is being fetched again (`q.isFetching`), or it turns away right after the change.

## On one’s own, as a member of a community (SRS 2.312)

- `?community=-1` (`OWN_ID`) in an address means “not about my community, about me”. It is the only signal. `lookAt` then answers nothing (everything together), `beginsHere` puts the three steps first, `placeAt` finds the own place whether it exists already (its real number) or is still only a choice (`-1`), and `tabAt` lights “Explore”.
- Every page and form that leads further must carry it: `withPlace(path, at)`. A form that loses it falls back to the community chosen last, where its member may not be allowed to do anything.
- `FrontTiles` draws the tiles for both Home of someone alone and Explore. A new feature for individuals is one entry in `FRONTS`.
- In the picture scripts, BSD `sed` knows no `\\b`; use `perl -pi -e` to rename a helper.

## Joining days, and the same subscription twice (SRS 2.313)

- `joining(thing)` in `trade.ts` is the one place that knows the days to join of a fixed start (null = always open); `joiningOwn` says the same to the seller, `JoinDays` draws both. The server refuses by itself in `trade_buy`; a change of the 7 days must be made in both.
- `trade_deals.whom` tells orders of one buyer for one thing apart. Show a deal’s title with `titled(deal)`, never `deal.title` alone, or a parent with two children sees two equal lines. It is private between buyer and seller: never send it to an Admin.
- `my_deal` is the newest order, `my_deals` all that run. Old code that reads only `my_deal` opens the newest.
- A server test that lets a group meet must buy a subscription that starts today; with a later start its first paid period has not begun and nobody can enter.
- When a front-end build fails, `dist-blocks` keeps the earlier build and the picture run still succeeds. Read the build’s last line (“VGC ready in dist-blocks”) before looking at pictures.

## Batches and sessions (SRS 2.314–2.315)

- Names: a batch is `batch.ts`, `BatchScreen.tsx`, `BatchFields.tsx`; `GroupScreen.tsx` and `groups` are the chats. Look with `git ls-files` before creating a file: one was overwritten and had to be restored.
- The leaving sums are written twice, in `leaving()` of `batch.ts` and in `trade_bill_part.xs`. Change both, and the public page `/refunds` (`site/pages-vgc.mjs`).
- `trade_group_in.xs` is the one place that decides who may see the link, the sessions and what is shared. `trade_view`, `work_look` and `trade_lines` send only `has_link`, never `link`. A new endpoint must do the same.
- A session has no row until something is written down: the timetable (`slots`) or the named days (`dates`) make it, `trade_session_row` adds the row. Times are by the clock of India.
- All marks go through `trade_session_mark`, which also fills the log sheet (`trade_sheet_mark`). Never write attendance anywhere else.
- `trade_bills.pay` is "" until a bill is paid; take the price from `price_inr`.
- Compare the fields of a page’s type with a real answer of the server before publishing (a test that lists missing keys). Made-up picture data hides a field the server never sends; `dated` was found this way.
