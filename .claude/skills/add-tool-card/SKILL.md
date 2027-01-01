---
name: add-tool-card
description: Publish one of the ergarcade PM5 apps (its own sibling repo, e.g. pm5-base, virtual-monitor, recorder) as a Tool card on www-ergarcade -- screenshot it running against the Mock transport and add its content/tools/<slug>.md card. The app must already be live (the workspace's launch-product skill does that). Use when asked to add/publish a tool to www-ergarcade, add a tool card, or make an app available on ergarcade.com.
---

# Adding a new tool card to www-ergarcade

This is a **cross-repo, mechanical process**: most of it happens in the
tool's own repo (a sibling directory, e.g. `../virtual-monitor`), and the
last step happens here in `www-ergarcade`. First worked through end-to-end
for `virtual-monitor` — see that repo's git history and this repo's
`content/tools/virtual-monitor.md` for a worked example.

Read `CLAUDE.md`'s "Adding a new tool card" section first for the front
matter schema and card conventions. This file is the detailed how-to.

## 0. Figure out the category

Tools vs Visualisations are different `content/` sections with different
front matter conventions (see `CLAUDE.md`). A PM5-connected utility or app is
a **Tool**. A generative/visual thing driven by pace data with no real
"utility" purpose is a **Visualisation**. If it's genuinely unclear which,
ask the user rather than guessing — don't invent a third category.

## 1. Verify the app works, in its own repo

```
cd ../<tool-repo>
git status --short          # clean tree, expected branch
node --test                 # or whatever its test command is
```

Also do a quick local-serve smoke test (e.g. `python3 -m http.server` +
`curl` every asset path the HTML references) — confirms nothing 404s before
you build a whole deploy pipeline around it.

## 2. Check it is live

The card links to `https://ergarcade.github.io/<slug>/`, so that has to work
first. Making the repo public, the Pages workflow and turning Pages on are
steps in the workspace's `launch-product` skill, which then hands over to this
one. If the site isn't up, go back to that.

## 3. Screenshot it running, via Playwright + Mock

No hardware needed — every one of these apps has a Mock transport for
exactly this. Use headless Chromium via the `playwright` npm package (not
the `chromium-cli` skill tool, which isn't set up for this and would need
its own session) in a **scratch** location, not as a project dependency:

```
cd <scratchpad>
npm init -y --silent
npm install --no-save playwright
npx playwright install chromium     # ~100MB+ download, one-time per machine;
                                     # cached at ~/Library/Caches/ms-playwright
```

See `screenshot-mock.mjs` alongside this file for a working template
(works as is for apps with the shared readout, and `virtual-monitor`). It:

- launches headless Chromium with `viewport: 800x450` (matches
  `.entry-thumb`'s 800×450/16:9 convention) and `colorScheme: 'dark'`,
- opens the Source panel, on apps with the shared interface,
- selects Mock from the transport dropdown (don't rely on it being the
  default — `navigator.bluetooth`/`navigator.hid` often exist in a headless
  Chromium context and would otherwise win the "first supported transport"
  default),
- winds the mock speed up (e.g. 16x) and waits for a real, populated
  moment (a few simulated minutes in) rather than screenshotting the 0:00
  startup state — "try to get something interesting",
- screenshots and closes.

**Adapt the DOM selectors and the "wait until populated" condition per app**
— it waits for minute 4 on the shared readout or `virtual-monitor`'s
`#slot-time`; an app with a different
layout (e.g. `pm5-base`'s example, which builds cards per event type) needs
a different selector. Check `console`/`pageerror` events came back empty
before trusting the screenshot.

Before trusting the shot as "interesting", check the tool's sample CSV
(`pm5-base/lib/mock-data/*.csv` or equivalent) for what data it actually
contains — the shipped sample has **no heart rate data at all**, so a blank
heart-rate reading in the screenshot is correct, not a bug.

Save the output to `static/images/tools/<slug>.png` here in www-ergarcade,
exactly 800×450.

## 4. Add the card

`content/tools/<slug>.md` — see the template in `CLAUDE.md`. Set `date` to
now (full ISO timestamp, e.g. `2026-07-11T19:36:16+10:00`) — cards sort
newest-first by `date` everywhere (listing pages and homepage previews);
`weight` is no longer read for ordering, don't add it to new cards.

## 5. Verify

```
hugo server -D
```
Check `/tools/`, the homepage preview, and both light/dark themes. Then
confirm production build is clean:
```
hugo --minify
rm -rf public resources .hugo_build.lock
```

A quick Playwright screenshot of the rendered `/tools/` page (same
headless-Chromium setup as step 3, no Mock/app-specific logic needed) is a
fast way to visually sanity-check the card without a manual browser check.

## 6. Hand off

Tell the user it's ready for local review (`hugo server -D`). Once they
approve: create a branch in www-ergarcade, stage the changed/new files, show
the commit message, get confirmation, commit. The user handles push/merge
to `master` themselves (matches this workspace's established pattern) unless
they say otherwise.
