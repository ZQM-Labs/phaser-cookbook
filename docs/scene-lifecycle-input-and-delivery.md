# Scene lifecycle, input, and delivery for browser games

A Phaser game that works on the developer's desktop can still fail players in
three predictable places: scene transitions that leak state, input that only
works with one device, and a delivery setup that depends on a network path
nobody tested. This guide covers those three areas for small, touch-friendly
browser games, grounded in the first pattern in this cookbook,
`examples/01-scene-setup/`: one scene, responsive canvas scaling, pointer,
touch, and keyboard activation, a DOM live status region, and a visible
failure message if the Phaser library fails to load. The pattern targets
Phaser 3.90.0, pinned rather than floating, and its automated tests run in
Node.js against a deterministic harness — they do not launch a real browser,
so the browser and device checks described here remain manual gates.

## Scene lifecycle and state ownership

Phaser scenes move through a lifecycle: initialization, asset preloading,
creation of game objects and input handlers, then the per-frame update loop,
with shutdown and destroy steps when a scene stops or restarts. Most
state-leak bugs come from ignoring the back half of that cycle. Event
listeners registered on global systems, timers, and tweens that outlive their
scene keep firing after a transition, producing doubled input handling,
ghost counters, or errors referencing destroyed objects. The discipline that
prevents this is ownership: everything a scene creates, the scene cleans up,
preferably by registering cleanup at creation time rather than remembering it
at shutdown time.

Separate responsibilities as the game grows. A boot scene that configures
scaling and loads the minimum needed to show a loading indicator, a preload
step that owns asset loading and its failure handling, and gameplay scenes
that assume assets exist will age better than one scene doing all three. Keep
game state that must survive a scene restart — score, inventory, quest
progress — in an explicit state object outside the scene, and treat everything
inside the scene as disposable presentation. The first pattern's counter is
presentation state only, and that boundary is worth keeping as examples grow:
client-side state must never be used as proof of payment, entitlement, or
trusted score, because anything running in the player's browser is under the
player's control. Authoritative decisions belong on a server; the client
displays outcomes.

Asset loading needs the same failure thinking as the library load itself. The
example shows a visible message when Phaser fails to load rather than a blank
page; extend that pattern to sprites, audio, and data files, because a missing
texture that renders as a green box or a silent audio failure will otherwise
be discovered by players. Decide per asset class whether failure blocks play,
degrades gracefully, or retries, and surface that decision in the DOM where
assistive technology and support staff can both see it.

## Input that works across devices

Touch-friendly does not mean touch-only. The example accepts pointer and
touch activation and the Enter and Space keys, and that pairing is the minimum
bar: every interaction reachable by tapping must be reachable by keyboard, with
a visible focus indication, or keyboard and switch-device players are locked
out of the game. Keep instructions and important state in the DOM, not only
drawn on the canvas. Canvas pixels are invisible to screen readers, so the
example's live status region — which announces counter changes as text — is
what makes the interaction perceivable without sight. Apply the same rule to
menus, quest text, timers, and win or lose states as the game grows.

Design targets for fingers, not cursors. Interactive elements need generous
hit areas, spacing that tolerates imprecise taps, and feedback that confirms
activation immediately, because touch has no hover state to preview intent.
Test on a real phone at arm's length, in portrait and landscape, and confirm
the responsive scaling keeps targets usable rather than merely visible: a
canvas that shrinks to fit a narrow viewport also shrinks its buttons. Decide
whether the game scales the whole canvas, reflows layout, or locks orientation
with a clear message, and test the choice on the smallest viewport you intend
to support. Also handle the interruptions mobile browsers specialize in —
tab switches, incoming calls, address-bar show and hide resizing the viewport
— by pausing timers and audio when the page loses visibility, rather than
letting game time run on without the player.

## Delivery: dependencies, caching, and policy

The example loads Phaser 3.90.0 from a content delivery network, pinned to an
exact version. Pinning is the important part: an unbounded latest-version
reference means the game can break on a day nobody on the team changed
anything. For production, prefer a reviewed, lockfile-pinned local package
bundled with the game, served from infrastructure you control, under a
content-security policy you wrote. That removes a third-party availability
dependency, makes the exact library bytes part of your release, and lets the
policy forbid script sources you did not intend. If a CDN is used, treat it as
a deliberate architectural choice with a failure message and a fallback plan,
not as a default.

Caching cuts both ways. Long-lived cache headers make repeat visits fast and
make broken releases hard to retract, so version asset filenames or use
cache-busting query values tied to the build, and keep the HTML entry point
on a short cache lifetime so players pick up new builds. Audio deserves a
specific check: browsers block audio playback before a user gesture, so sounds
must be unlocked by the first tap or click, and a game that assumes music
starts on load will be silent until it handles that policy. Finally, measure
on representative devices and network conditions before claiming smoothness:
the contract tests in this repository do not benchmark frame rate, asset
loading, memory, or mobile GPU behavior, and a scene that holds sixty frames
per second on a desktop can struggle on a low-end phone.

## Validation sequence

Run the automated contract first: `npm test` in the example directory runs
source-level checks plus a deterministic Node.js harness that exercises
pointer and keyboard activation and the library-load failure path. Then serve
the example locally with a static file server, open it in a real browser, and
verify the counter advances by click, tap, and keyboard, with the DOM status
updating each time. Repeat on a phone or a faithful device emulation at
minimum and maximum supported viewports, with the network throttled, and with
the library request blocked to confirm the failure message appears. Record
the Phaser version, browser, device, and viewport for each pass. A green
contract run plus an unrecorded glance at a desktop browser is not a
validation result; the recorded matrix is.

## Provenance and licensing

Repository code is MIT-licensed; Phaser and any external art or audio retain
their own terms, and the pinned CDN dependency's version and origin should
stay explicit in the page and in project notes. Record origin, license, and
modification history for every art and audio fixture, keep secrets and trusted
state out of browser code entirely, and review third-party scripts with the
same suspicion as any other dependency: code loaded into the page runs with
the page's full privileges.
