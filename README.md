# AdHUB

AdHUB is a Chromium Manifest V3 extension built from local TypeScript, filter text, CSS, and fonts. The popup follows the supplied `Design/` reference. It makes no request for executable code at runtime.

## Build and load

Run these commands in `D:\Users\visha\Music\AdHUB`:

```powershell
npm install
npm run build
```

Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, choose **Load unpacked**, and select `D:\Users\visha\Music\AdHUB\dist`. After editing rules or source files, run `npm run build` again and reload the extension.

If you only want the finished extension, select `D:\Users\visha\Music\AdHUB\AdHUB-Ready` instead. That folder contains the packaged files without the TypeScript source or development dependencies. The toolbar popup is part of the extension; AdHUB does not require a separate website or local server. Keep the selected folder in place after loading it, because Chromium reads extension files from that location. When replacing the package, reload the extension from the extensions page and refresh any tabs that were already open.


## Controls

- **Ad blocker** is the master power switch.
- **Block ads on this page** adds or removes the current domain from protection. In universal mode, switching it off creates a site exception. In selected-site mode, switching it on selects the site.
- **Block ads on all websites** switches between universal protection and selected-site mode. Turning universal protection on clears earlier site exceptions. Selected-site mode starts with no selected sites.
- **Total blocked** and **This page** show observed network block errors plus scriptlet and cosmetic events. The page count resets on top-level navigation.

## Filter input

`rules/raw/` includes bundled EasyList and EasyPrivacy snapshots downloaded from the official EasyList site on 3 December 2026, plus AdHUB-specific filters. EasyList and EasyPrivacy are distributed under [GPLv3 or later / CC BY-SA 3.0 or later](https://easylist.to/pages/licence.html); their original headers and attribution remain in the raw files. The compiler selects supported domain-anchored rules up to the MV3 static quota. It supports common resource type and party options, simple `@@` exceptions, exact query parameter names, global CSS selectors, and the documented `:has-text()` procedural pattern. Unsupported rules are counted during compilation. Static DNR lists change only when the extension package is rebuilt and reloaded.

The compiler caps enabled static rules at 30,000. Runtime reconciliation also checks the dynamic rule and unsafe dynamic rule limits. All resources in `dist/` are local; the only runtime network request initiated by the extension is a DNS-over-HTTPS CNAME lookup to Cloudflare for candidate same-site subdomains. Ad-marked overlays are hidden by cosmetic CSS. New pop-up tabs headed to a small set of known ad networks are closed when opened by a protected site.

On YouTube, AdHUB hides sponsored feed cards and companion ad containers, removes known ad fields from player JSON, presses a visible Skip button when available, and mutes and accelerates an ad while the player reports ad playback. Reload an already-open YouTube tab after reloading the extension so its document-start scripts run.

YouTube Music uses the same player JSON filtering plus selectors for its ad slots and sponsored music items. Spotify Web Player and Prime Video receive targeted filtering for elements explicitly marked as ads or sponsored, and available Skip Ad buttons are clicked. The global network rules remain enabled on all HTTP and HTTPS sites when universal mode is on.

For ordinary sites, AdHUB also removes AdSense containers, Google ad iframes, and other clearly marked ad elements as they enter the DOM. LearnCBSE has an additional rule for its observed VidCrunch ad endpoint and article ad wrapper.

The packaged rules immediately block common `/adserver/` and `/adservice/` subresource paths. The service worker also observes request URL metadata on protected pages. When it sees another clearly ad-named host or path, it installs a site-scoped DNR session rule for later requests to that endpoint. These learned rules are removed when protection is turned off or a site is excluded, and they expire when the browser closes. The first unseen request may already be in flight; AdHUB does not inspect response bodies or block ambiguous paths solely because they contain the letters `ad`.

## Runtime limits

Chromium does not expose a production DNR rule-match event. Network counts use `webRequest.onErrorOccurred` with `ERR_BLOCKED_BY_CLIENT`, which may include blocks by another extension and cannot prove AdHUB caused each error. The DNR toolbar action count is maintained by Chromium. CNAME lookups are asynchronous, so a newly discovered alias can block later requests, not the first request already in flight. HLS filtering acts only on playlists with explicit ad cues and cannot reliably remove every server-stitched ad. YouTube can change its player and DOM; an unskippable in-player ad may still play, although AdHUB hides and mutes its video. Spotify and Prime Video can deliver ads through the same media path as the requested content; AdHUB does not block shared media endpoints because doing so can break playback. Pop-up tabs from unrecognized ad domains and ads embedded in first-party content may remain. Open pages may need a refresh after changing protection; the popup refreshes the active page automatically.

## Troubleshooting

If ads remain visible, first check that the master switch and site switch are both on. Then open `chrome://extensions`, press **Reload** on AdHUB, and refresh the affected page. Content scripts registered after a page loaded cannot retroactively run at document start. If Chromium reports a skipped static rule, open the extension's **Errors** panel and record the ruleset name and rule ID. The query-parameter rules now use short URL filters rather than a large regular expression, avoiding the reported regex memory limit. Build output should end without TypeScript errors, and `npm run verify` checks the package structure and representative filters.

For a reproducible report, record the page URL, the visible ad's location, whether it appears immediately or after scrolling, and the relevant extension error message. A screenshot can help identify whether the ad is a network request, an embedded frame, a sponsored card, or a player segment. Do not include passwords, account details, or private browsing information in a report. Filter lists and site markup change over time, so a newly appearing ad may require a new rule and a rebuild.
