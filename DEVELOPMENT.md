# Development

Building, testing and releasing Post-Traumatic. For what it does, see [CHANGES.md](CHANGES.md).

## Diagnostics

The script logs what it decided (URL seen, viewport check, whether the
calendar was found, chosen mode, errors) with `console.debug` under the
prefix "Post-Traumatic". On a phone, read them with remote debugging from
desktop Firefox (`about:debugging`, USB).

## Layout

```
src/
  manifest.json   Manifest V3, Firefox 142+
  content.css     all styling, scoped to html[data-tsm="on"]
  content.js      adds classes, wraps the day numbers, builds the pager and calendar,
                  fits the login card and remembers the login username
  icons/
test/render.mjs   renders saved pages at phone width and checks the result
test/mht.mjs      unpacks a page a phone saved as .mht into a fixture
test/preview.mjs  writes a fixture as the add-on leaves it, to open without the add-on
test/run-fixture.mjs  opens a fixture in desktop Firefox with the add-on loaded
test/splice.mjs   rebuilds clean More Options fixtures from tainted saves
```

## Build

```sh
npm install
npm run lint
npm run build      # dist/post-traumatic-<version>.zip and userscript/post-traumatic.user.js
```

## Test

The test needs saved copies of the real page, which contain names and are not
committed. In desktop Firefox, open the schedule view you want, press Cmd+S,
choose "Web Page, complete", and save into `test/fixtures/` (gitignored), or
anywhere and point `TSM_FIXTURES` at the folder. Save one file per view you
care about, e.g. the Individual Month View and the BLS Vehicle/Location view.
Save the login page too, as a file called `login` (no extension), to exercise
the username memory, and its two steps as `login1.html` (username) and
`login2.html` (password) for the layout; the punch clock page as
`punchClockPage.html` and, saved while punched in so it carries the vehicle
table, as `punchedIn.html`; and the memo pages the site shows at login as
`memoNotification.html` (the list of unsigned memos) and `memoAlert.html`
(one memo with its sign-off box). A saved password step carries the typed
password in its field's value attribute; blank it.
Save pages with the add-on disabled: a page saved while it was running
already contains its markup and is skipped. Any schedule page saved since
the site grew its floating "Ask Compass" button (`scheduleCompass.html`,
say) exercises the rule that hides it.

The More Options sub-pages (follow Shift Substitutions, Shift Trades, Time
Off and Pickup Shifts from the schedule) are the schedule page with that
section's form served inline; save them as `shiftSubstitution.html`,
`shiftTrade.html`, `timeOff.html` and `pickupShifts.html`. If they were saved
with the add-on running, `node test/splice.mjs ~/Desktop/Schedule test/fixtures`
rebuilds clean copies from the clean `Schedule.html` save (link the `*_files`
folders into `test/fixtures` too).

A page only a phone shows (the memo sign-off) can be saved there by Chrome
as a single `.mht` file; `node test/mht.mjs "<saved>.mht" <folder>/<name>.html`
unpacks it into the page and a `<name>_files` folder, the shape of a Firefox
save, with the page's links to its stylesheets and images rewritten. Such a
save carries none of the site's scripts, inline handlers or hidden fields, so
on a schedule page saved this way the harness does not check where a view
change submits or that the unit-view request carries the `_csrf` token.

To look at the result without the add-on installed (a page that only
turns up now and then, say), `node test/preview.mjs <folder>/<name>.html`
writes `<name>-restyled.html` beside the fixture, with the add-on's work
baked into the markup and its stylesheet inline, and `<name>-preview.html`,
which shows the saved page and the restyled one side by side at phone
size. Given the `.mht` as a second argument it also writes
`<name>-restyled.mht` next to that file, which Chrome on the phone opens.

```sh
npm test
TSM_FIXTURES=~/Desktop/Schedule npm test
```

It serves each page in headless Chromium at a made-up origin under the
site's real paths, with the saved asset folders answered from disk and every
other request blocked, injects the add-on's CSS and script, and checks that
the page no longer overflows, that the individual view's crew lines come from a correctly
formed request for the BLS view (answered with the saved BLS page for the
same month) and that each card's partners, open seats and hours without a
partner, and its spares list, match an independent reading of that page, that the pickup handlers are untouched, that the location
view shows exactly one day with a chip per day, that the colour key waits
behind its button, that the Base dropdown lists the units' leading names and
one base leaves only its units with the day chips recounted, that the
person filter hides the right units, that the person calendar's dots agree
with the day chips and its shift card matches the day's own unit list, that
the confirmation dialog fits the viewport, that a unit view (run once as itself and once standing in for the Dispatch view, with the harness clock set inside the saved month so today is known and the site's own today class is ignored) carries seats across midnight and marks the hours alone, and that the punch clock page
shows one button, does not scroll, asks before early punches (the fixture's
server clock is moved and a punched-in state synthesised for the variants)
and hands non-early punches to the site's handler, that the page saved while
punched in shows Punch Out above the fold with the vehicle as a card and
the equipment and radio rows hidden, that the top bar has its
four buttons with working menus and the rest of the header hidden, and that
the form pages fit the phone with full-width controls and an odometer field
that keeps no upper limit even after a shift change, and that the overtime
form (served after a late punch out) shows its summary card, stacks its
fields full width and still reveals the reason-specific rows, and that the
memo list shows a full-width link per memo with the saved addresses and
wording, the memo sign-off page shows the memo as a card with its words
unchanged, a full-width employee-number box and button that still post, and
both show the logo in place of the quick links, and that the login page at
either step keeps its card within the screen with the field and button full
width and the vendor banner gone, and that the site's Ask Compass button has
no box on any page that carries it, at desktop width too. Screenshots of
every state land in `test/out/`.

## iPhone: the userscript build

Firefox on iOS cannot run add-ons, so the same code also ships as a single
userscript, `userscript/post-traumatic.user.js`, built by
`npm run build:userscript` from `src/content.css` and `src/content.js`
(the script injects the stylesheet itself). It is committed, and published as a public gist (`npm run gist` on each release) so the raw
GitHub URL in its `@updateURL` stays stable. In the gist the file is still called
`traumasoft-mobile.user.js`, because the short link https://tinyurl.com/post-traumatic points at that
name and cannot be changed.

To install on an iPhone:

1. Install the free **Userscripts** app from the App Store.
2. Settings → Safari → Extensions → Userscripts: turn it on and allow it on
   `traumasoft.com` (or all websites).
3. In Safari, open the script's raw URL
   (https://tinyurl.com/post-traumatic, which redirects to
   `https://gist.githubusercontent.com/julianeden/ded7365e07fe74e89676e93bc5901c66/raw/traumasoft-mobile.user.js`),
   tap the Userscripts icon in the address bar, and tap Install.
4. Open the Traumasoft site; the restyle is on.

Updates are not automatic: tapping the Userscripts icon on the site and
choosing update, or re-opening the raw URL, picks up a newer version.

The test harness runs the bundle the same way it runs the add-on
(`npm run test:userscript`), and in Safari's engine with
`TSM_BROWSER=webkit` after `npx playwright-core install webkit`.
`TSM_ONLY=name.html` runs one fixture; the others still answer as unit views.

## Distribution

### Public listing on addons.mozilla.org

The add-on is published as a listed add-on so anyone can install it from its
AMO page in Firefox for Android. Listing metadata (summary, description,
category, license) lives in `amo-metadata.json`. To publish a new version:

1. Bump `version` in `src/manifest.json` and `package.json`.
2. Run, with your AMO API credentials from
   https://addons.mozilla.org/developers/addon/api/key/:

   ```sh
   WEB_EXT_API_KEY=... WEB_EXT_API_SECRET=... npm run sign:listed
   ```

AMO validates the package automatically and usually publishes within minutes;
a human review can follow. If the API refuses the first listed version of an
add-on that already has unlisted versions, upload `dist/*.zip` on the website
instead: Developer Hub, the add-on, Upload New Version, "On this site".

### Self-distributed (unlisted)

`npm run sign` signs it as unlisted and downloads the `.xpi` to `dist/`. On
the phone: Settings, About Firefox, tap the logo five times, then Settings,
"Install extension from file".

## Develop

```sh
npm run run:desktop   # desktop Firefox with a phone user agent; log in, open the schedule
npm run run:android   # phone over USB with adb
TSM_FIXTURES=~/Desktop/Schedule npm run run:fixture -- memoAlert.html   # a saved page instead of the site
```

`run:fixture` serves the saved pages on localhost and starts desktop Firefox
with the add-on, a phone user agent and a phone-sized window on the named
page, with `fixtures.traumasoft.com` resolving to that server inside the
profile so the content script matches; nothing reaches the real site. It is
the way to see the add-on run on a page that only turns up now and then.
Add `--verbose` to see the add-on's console lines in the terminal.

## Notes on the page

- Both calendar views are a `table.month` of `td#day_N` cells, each holding a
  `table.eventcontent`. The individual view puts one small table per shift
  inside; the location views put a `div.location` unit header followed by one
  `table.shifts` per crew slot (`tr.employee`, `tr.unassigned` for a
  requestable open slot with an `onclick`, `tr.unassigned-unavailable` for an
  open slot you cannot take).
- The site's `today` class on a day cell follows the server's clock (UTC: from
  7 pm Eastern it sits on tomorrow) and is replaced by `selectedday` on the
  1st of the month, so the add-on works today out from `#StartMonth`,
  `#StartYear` and the clock instead, and marks it `tsm-today`.
- The signed-in name is read from `#ts_menus_user_div` in the site header,
  which the site renders after load, so the add-on polls briefly for it.
