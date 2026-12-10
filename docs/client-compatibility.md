# Client compatibility (readable class names and custom colours)

## Root cause 1: the client only has CSS-module hashes (issue #4)

Aika styles and scripts use names such as `SuperNav`, `HomeBox`,
`LibraryItemBox`, `BottomBar` and `AddGameButton`. In the production Steam
clients of 2026 the corresponding DOM elements only had CSS-module hashes. The
original Aika stylesheet and all of its imports loaded successfully, but these
selectors matched nothing. Changing injection regexes, concatenating CSS, or
pasting it into Quick CSS does not repair missing selectors.

The Store is a separate document, explaining why it could already look themed.
This fix does not add styles for sections that Aika has not designed yet.

The hashes are not stable: Valve renames them with every client update, so no
hard-coded table can be shipped with the theme. The names are, however, still
in the client's own JavaScript - the CSS-module export tables
(`module.exports = { SuperNav: "_2D64jIEK7wpUR_NlObDW76", ... }`).

The Windows client is affected in exactly the same way. The adapter was
started only on Linux, so a Windows installation ran the theme without a
single readable class name and rendered unstyled.

## Root cause 2: the custom colours were overwritten by the theme defaults

Millennium keeps the colours picked in its theme editor in
`millennium/config/config.json` (`themes.themeColors.<theme>`) and injects them
into every patched document as a plain `:root { ... }` rule.

Aika's `root-colors.css` also declares those variables, because Millennium's
parser reads that file to build the colour list of the editor. Both rules have
the same specificity (0,1,0), so the last one in the document order wins.

Millennium appends its `RootColors` style synchronously
(`patcher/index.ts`) but the theme's stylesheets asynchronously
(`DOMModifier.AddStyleSheet` awaits the settings store), so the theme's
`root-colors.css` ended up *after* the injected colours and the defaults
silently overwrote the user's choice. The theme looked like it had no custom
colours at all.

The fix is to put Aika's defaults in a cascade layer
(`@layer aika-root-colors`). Unlayered declarations always win over layered
ones, so Millennium's injected colours now beat the defaults regardless of the
order in which the style sheets are inserted. The block stays a `:root { ... }`
rule because that is what Millennium's parser looks for.

## Implementation

- `client-classes.js` reads `sp.js` and `library.js` from Steam's own
  `https://steamloopback.host/` endpoint, once per shared client window/session.
  Nothing is fetched from third-party mapping services.
- `client-classes-core.js` parses literal CSS-module export objects without
  evaluating the bundles and derives hash → readable-name aliases.
- The adapter runs in every Steam client window, on every platform: the client
  renders hashes on Windows too, so the old "Linux only" gate (Steam's
  `PLATFORM` parameter) would leave Windows unstyled. The gate now tests the
  client's origin (`https://steamloopback.host`) instead of the platform.
- The Linux-only menu workarounds keep their own marker: `html.aika-linux` is
  still added only when Steam reports `PLATFORM=linux`.
- Original hashed classes are preserved. Native readable classes are preserved.
  Only aliases owned by the adapter are removed when their hashes disappear.
- A MutationObserver handles React rerenders, state changes and inserted
  subtrees. It does not rescan the whole document every frame or run a timer.
- Small client entry points await initial alias setup before starting the
  existing main/menu/toast/friends scripts. Modal, friends and sign-in contexts also
  receive the adapter. Web Store/Community entry points are unchanged.
- Maintainer integration (2026-11-02): Linux menu workarounds use
  html.aika-linux; native resize is bounded to remaining screen space and long
  menus scroll. The loading curtain starts before alias setup. Native ban
  colors are kept. Both main-window titles are matched, including the new
  scroll preset options.
- Centered navigation uses CSS-generated spacers instead of inserting a child
  into Steam's React-owned navigation. The profile dropdown stays attached to
  its own tab, and rerenders cannot remove the centering spacer.
- Theme option conditions accept both `Steam` and `Steam Games List` titles.
- There is no hard-coded hash table or persistent mapping cache. Restarting
  Steam reads its current bundles, including after client updates.
- If the bundle format changes or a fetch fails, a warning is logged and the
  original theme scripts still start. A ten-second fetch timeout bounds setup.

This requires theme JavaScript to be enabled in Millennium, as do Aika's
existing interactive features. The class compatibility fix is included in
Aika 0.1.8; the platform gate and the custom colour fix are newer.

## Tests

Node 22+ (no dependencies):

```sh
node --test tests/client-classes.test.mjs tests/client-compat.test.mjs
```

DOM regression test: open `tests/client-classes-dom.html` through a local HTTP
server, or run Chromium from the repository root:

```sh
chromium --headless --no-sandbox --disable-gpu --allow-file-access-from-files \
  --user-data-dir=/tmp/aika-dom-tests --dump-dom --virtual-time-budget=3000 \
  "file://$PWD/tests/client-classes-dom.html"
```

Expected: `PASS: 7 DOM regression checks`. Tests cover initial/inserted DOM,
React class replacement, removal of stale state aliases, native readable class
preservation, removal of source hashes, and absence of observer feedback loops.
Parser tests cover quoted keys, deduplication, multiple bundles, Windows-style
readable names, invalid/prototype keys, and changed hashes.
`client-compat.test.mjs` additionally checks that the adapter starts on Windows
without the Linux marker and that `root-colors.css` keeps a `:root` rule inside
a cascade layer.

## Live verification, 2026-12-09 (Windows)

- Windows 11 26H2 (build 26300.9974), Steam build 1794536281, client UI build
  11229305, Millennium v3.7.0, Aika 0.1.8.
- Full Steam restart with the installed theme: the adapter runs in the client
  window (`https://steamloopback.host/index.html?...&PLATFORM=windows`).
- 10 008 hash → name entries and 7 191 alias names parsed from the running
  client's own bundles; 133 of the 148 hash classes in the client document
  resolved.
- Readable names present in the live DOM after the adapter ran: `SuperNav`,
  `BottomBar`, `AddGameButton`, `ContentFrame`, `FocusNavigationRoot`, `TopBar`
  (the library-only names `HomeBox` and `LibraryItemBox` appear with the
  library view).
- Custom colours: `--aika-user-accent` and `--aika-accent` resolve to the
  colour saved in Millennium's editor (`#e21f40`), not to the theme default
  (`#8B7FF0`).
- Steam's own class names are untouched: the adapter only adds aliases for
  hashes it mapped and never removes a native readable class.

## Live verification, 2026-10-22 (Linux)

- EndeavourOS (Arch-based), Umbriel/Wayland.
- Steam build 1791918634, Millennium v3.6.2, Aika 0.1.5.
- Full Steam restart, with the installed theme loading `js/client-main.js`
  automatically: adapter version 2 active without a console import or Quick CSS.
- Icon navigation, selected tab, wordmark and floating bottom buttons restored.
- Library Home: readable aliases present; 20 visible cover elements; computed
  cover corner radius 12px. Game details visually checked as well.
- Collections and Downloads navigation exercised; newly rendered content gained
  readable aliases while the navigation remained themed.
- Four Node tests and seven Chromium DOM regression checks passed.

Maintainer verification of the integrated 0.1.8 code includes Windows Steam,
Node regression tests and isolated CEF checks for Linux class restoration,
bounded menus, scrolling and monitor coordinates. The exact integrated release
has not been run on a native Linux desktop; Linux community testing remains
necessary. All locales and the logged-out Linux sign-in form are not covered.
Steam can change its bundle format in future releases.

The live checks above ran on Aika 0.1.5. The fix was then carried over to 0.1.7
with `skin.json` merged by hand (`js/client-friends.js` and the cover-press
options are new in that step). The automated tests were rerun, and the merged
version was then used in Steam on the same machine and looked good.
