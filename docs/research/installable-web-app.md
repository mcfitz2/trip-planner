# Installable web app limits on iPhone and Android

Research for [issue 5](https://github.com/mcfitz2/trip-planner/issues/5). Sources read 30 December 2026, when the newest released Safari in Apple's notes was 27.3 (27.4 in beta). Nothing was built or tested on a phone. "Inference" marks our reasoning rather than a documented statement.

## Answer

**An installable web app meets both needs, but on iPhone the browser and the installed app are two separate places.** Only cookies cross over, once, at install. On Android with Chrome they are the same place.

- **Guest, no account, reads the trip offline later:** works in the browser without installing. On iPhone the saved copy can be deleted after 7 days of Safari use without a visit, so it is not dependable for a link opened weeks ahead. Reopening the trip before travel, or installing it, fixes that. An installed iPhone app must be opened once online before it works offline (inference).
- **Signed-in planner using the installed app:** works well on both. On iPhone, tapped trip links should be expected to open the browser, not the app.
- **Opening at a specific trip:** possible, by giving each trip page its own manifest.
- **The guest's typed name:** keep it in a cookie set by the server, not in `localStorage`. That should survive installing from Safari on iOS 17.2 or later. On Android Chrome all storage carries over. It will not survive a move out of a messaging app's built-in browser on iPhone.

Treat installing as an optional extra for guests, never a step they must complete.

## Comparison

| | iPhone | Android (Chrome) |
| --- | --- | --- |
| Install | By hand: Share, then Add to Home Screen | Browser menu, or an install button in the page |
| Opens at a specific trip | Yes, through the manifest; test it | Yes, through the manifest |
| Offline reading | Yes | Yes |
| Unused data deleted | After 7 days of browser use without a visit; installed apps exempt | No time limit; only when space runs low |
| Tapped link opens installed app | No documented support | Yes, if Chrome is the default browser (inference) |
| Cookies shared with installed app | Copied once at install (iOS 17.2+), then separate | Shared |
| Other storage and offline copy shared | No | Shared |

## Installing from a shared link

**iPhone**

- The route is Share, Add to Home Screen, "Open as Web App", Add ([Apple, iPhone User Guide](https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios)). A page cannot trigger it: there is no install prompt on iOS ([web.dev, installation](https://web.dev/learn/pwa/installation)).
- Since iOS 26, any site added to the Home Screen opens as a web app by default, with no manifest or service worker needed. The user can switch that off and save a bookmark instead ([WebKit, Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)). Before iOS 26 the site needed a manifest with `display` set to `standalone` or `fullscreen`, or the older meta tag.
- Since iOS 16.4, other browsers can offer Add to Home Screen, but only apps holding Apple's web browser entitlement ([WebKit, web push post](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)). MDN lists Safari, Chrome, Edge, Firefox and Orion ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)). Some web.dev pages still say Chrome and Edge cannot; they are out of date.
- *Inference:* a messaging app that shows links in its own embedded browser normally lacks that entitlement, so its share menu will not offer Add to Home Screen. Apple's ready-made in-app browser, `SFSafariViewController`, has a button to open the page in Safari ([Apple](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller)). We found no Apple statement on whether it offers Add to Home Screen.

**Android**

- Chrome installs from its menu ([Google, Chrome help](https://support.google.com/chrome/answer/9658361?hl=en&co=GENIE.Platform%3DAndroid)). A page can show its own install button once the manifest is complete and the visitor has tapped the page and spent 30 seconds on it ([web.dev, install criteria](https://web.dev/articles/install-criteria)).
- Only Chrome on phones with Google services, and Samsung Internet on Samsung phones, install a full app package (a "WebAPK"). Firefox, Edge and Opera add a shortcut that opens in the browser ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)).
- In-app browsers come in two kinds. Custom Tabs run on the user's own browser and share its cookies; embedded WebViews share nothing with the browser ([Chrome, Custom Tabs](https://developer.chrome.com/docs/android/custom-tabs)). Current Chromium source shows an add-to-home-screen item in ordinary Custom Tabs, but not in Incognito or several special types ([source](https://github.com/chromium/chromium/blob/cb0de6efca8a79a04e66d31e561494c8c888b42d/chrome/android/java/src/org/chromium/chrome/browser/customtabs/CustomTabAppMenuPropertiesDelegate.java#L157-L255)).

## Opening at a specific trip

- `start_url` sets the page the icon opens. It must be on the same origin as the page, and browsers may ignore it or let the user change it. If it is missing, the page being installed is used ([W3C manifest](https://www.w3.org/TR/appmanifest/#start_url-member)). WebKit's current parser follows the same rule ([source](https://github.com/WebKit/WebKit/blob/ce5a0ea0ff8d1480347401f47017aaeb5f807c94/Source/WebCore/Modules/applicationmanifest/ApplicationManifestParser.cpp#L153-L182), [confirmed March 2026](https://bugs.webkit.org/show_bug.cgi?id=212417)).
- So one fixed manifest with `start_url: "/"` sends every guest to the generic start page. *Inference:* the server should instead return a different manifest for each trip page, with that trip's address as `start_url`. This is ordinary server output; nothing in the specification requires one manifest per site.
- **Give each trip its own `id` too.** Chrome treats a manifest with a new `id` as a new app, and one with a known `id` as the same app ([Chrome, manifest id](https://developer.chrome.com/docs/capabilities/pwa-manifest-id)). *Inference:* per-trip manifests sharing one `id` could make an installed icon change which trip it opens, because Chrome applies `start_url` changes to installed apps ([web.dev](https://web.dev/articles/manifest-updates)). Chrome 144 made most updates apply without the earlier daily limit ([Chrome, January 2026](https://developer.chrome.com/blog/improvements-to-web-app-updates)).
- **Keep trip scopes from overlapping.** Chromium hands a link to an installed app only when exactly one app matches ([source](https://github.com/chromium/chromium/blob/cb0de6efca8a79a04e66d31e561494c8c888b42d/components/external_intents/android/java/src/org/chromium/components/external_intents/ExternalNavigationHandler.java#L2616-L2629)). *Inference:* set `scope` to the trip's own path, such as `/t/<token>/`. A phone with both a planner app scoped to `/` and a guest trip app would match twice, so links would stay in the browser.
- iPhones allow several installs of one web app, each with separate storage ([web.dev](https://web.dev/learn/pwa/installation)).
- The browser fetches the manifest without cookies unless the link tag has `crossorigin="use-credentials"` ([MDN](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Manifest)). Put the trip token in the manifest's address rather than relying on a cookie.
- The icon then holds the share link. The specification advises against putting user identifiers in `start_url`, because clearing site data does not remove them ([W3C](https://www.w3.org/TR/appmanifest/#start_url-member)). Use the trip's token, never a per-guest one.

## Offline reading

- A service worker can answer requests from a saved copy with no connection, in a browser tab as well as an installed app ([web.dev, service workers](https://web.dev/learn/pwa/service-workers)). Installing is not required.
- On the first visit the service worker is not yet in control, so requests bypass it ([web.dev](https://web.dev/learn/pwa/service-workers)). *Inference:* "opened once" is only true if the page deliberately saves the trip data and its own files during that first visit. Show "Saved for offline" only after that finishes.
- *Inference:* on iPhone, the copy saved in Safari does not reach the installed app, because storage is separate (below). The first launch from the icon needs a connection.
- Private browsing usually deletes everything when the session ends ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)).

## When saved data is deleted

**iPhone, in the browser.** Safari deletes script-written storage, including service workers and their caches, after 7 days of Safari use without the user interacting with the site. It has done so since iOS 13.4 ([WebKit, 2020](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/); [current policy](https://webkit.org/tracking-prevention/)). The count is days Safari is used, not calendar days. Cookies set by the server are exempt ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)).

**iPhone, installed.** The app's own domain is exempt from that rule ([WebKit policy](https://webkit.org/tracking-prevention/)). The exemption does not cover an icon that opens in Safari ([WebKit bug 232302](https://bugs.webkit.org/show_bug.cgi?id=232302)). Cookies written by JavaScript stay capped at 7 days even when installed; ordinary server-set cookies are not ([WebKit engineer, bug 237350](https://bugs.webkit.org/show_bug.cgi?id=237350)).

**Android.** Of the main browsers, only Safari deletes data merely for being unused. Chrome removes the least recently used sites when space runs out ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)). Clearing Chrome's site data also clears the installed app's ([web.dev, WebAPKs](https://web.dev/articles/webapks)).

**Asking for persistent storage.** `navigator.storage.persist()` asks the browser not to evict a site.

- Safari has fully supported it since 17.0. It decides by rules of thumb, such as whether the site is open as a Home Screen app ([WebKit, storage policy](https://webkit.org/blog/14403/updates-to-storage-policy/)).
- Chrome decides without asking the user, based on engagement, installation and notification permission ([web.dev](https://web.dev/articles/persistent-storage)).
- *Inference:* call it, but do not rely on it for a guest in a Safari tab. WebKit says persistent sites "might" be excluded from eviction and does not say a tab will be granted it.

**Custom domains.** Safari 27.2 fixed a bug that capped server-set cookies at 7 days when the site's hostname is a DNS alias (CNAME) to another domain ([Safari 27.2 notes](https://developer.apple.com/documentation/safari-release-notes/safari-27_2-release-notes)). *Inference:* older versions may still forget guests sooner if hosting uses such an alias, so point the domain directly where possible.

## Which app a tapped link opens

**iPhone.** Apple documents links opening in web apps for macOS only, from Safari 18 ([Safari 18 notes](https://developer.apple.com/documentation/safari-release-notes/safari-18-release-notes)). We found no iOS equivalent in the notes we searched, from Safari 17 to the 27.4 beta. *Inference:* a trip link in Messages opens the default browser even when the trip is installed. That is absence of evidence, so test it. The browser then uses its own cookies, so a planner may have to sign in there as well.

**Android.**

- An installed WebAPK registers for links in its scope ([web.dev, WebAPKs](https://web.dev/articles/webapks)).
- Since Android 12, links go to the default browser unless an app is approved for that domain ([Android 12 changes](https://developer.android.com/about/versions/12/behavior-changes-all#web-intent-resolution)). Chromium's source says WebAPKs are not verified, so Chrome receives the link and passes it on to the installed app ([source](https://github.com/chromium/chromium/blob/cb0de6efca8a79a04e66d31e561494c8c888b42d/components/external_intents/android/java/src/org/chromium/components/external_intents/ExternalNavigationHandler.java#L1036-L1055)).
- *Inference:* this works when Chrome is the default browser. With another default, links open there. A messaging app that uses its own WebView keeps the link inside itself.
- Chrome 139's newer link-capturing feature covers Windows, Mac and Linux, not Android ([Chrome](https://developer.chrome.com/docs/capabilities/pwa-navigation-management)).

## What survives installing

**iPhone.**

- Home Screen apps are isolated from the browser by design ([WebKit bug 181849](https://bugs.webkit.org/show_bug.cgi?id=181849), [policy](https://webkit.org/tracking-prevention/)).
- Since iOS 17.2, cookies are copied when a site is saved to the Home Screen ([Safari 17.2 notes](https://developer.apple.com/documentation/safari-release-notes/safari-17_2-release-notes)). Apple gives no more detail for iOS. For the same feature on Mac, WebKit says that only cookies are copied, no other storage, and nothing is shared afterwards ([Safari 17.0](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/)). *Inference:* iOS matches; a WebKit request to bring the Mac behaviour to iOS points to the same Apple ticket number ([bug 257786](https://bugs.webkit.org/show_bug.cgi?id=257786)).
- Later changes do not cross. A guest who changes their name in the app keeps the old one in Safari, unless the server holds the name.
- Apple says apps should use a different component if they need to share data with Safari ([Apple](https://developer.apple.com/documentation/safariservices/sfsafariviewcontroller)). *Inference:* a name typed in an in-app browser will not be in Safari or the installed app.

**Android.** Chrome uses the same profile for both: cookies, storage and the service worker are all shared ([web.dev, WebAPKs](https://web.dev/articles/webapks)). A name typed inside an embedded WebView does not carry over.

## What this means for the two needs

**Guest with a trip link** (recommendations are inference)

1. Save the trip for offline use on first open, in the browser, with no install step.
2. Store the guest's identity on the server, and set a long-lived cookie from a server response. If the cookie is missing, ask for the name again and offer the names already on the trip.
3. Give each trip page its own manifest: own `id`, `start_url` and `scope`.
4. On iPhone, tell guests to open the trip again within a few days of leaving. Offer "Add to Home Screen, then open it once" as the sturdier choice.
5. In an in-app browser, suggest opening the link in Safari or Chrome before typing a name.

**Signed-in planner**

1. Use one planner manifest that opens at the trip list, with a server-set session cookie. The copy at install should carry the sign-in across on iPhone; if not, the planner signs in once more.
2. The browser and the installed iPhone app hold separate copies of the session. Keep both valid: replacing one shared session token on use could sign the other out.
3. Give the app its own way to reach a trip, since tapped links on iPhone will probably open the browser.
4. Save recent trips from inside the installed app, so that they are in its own storage.

## Test on real phones

| Test | Phone | Why |
| --- | --- | --- |
| Install from a trip page: does the icon open that trip? | Both | Browsers may ignore `start_url` |
| Type a name, install, open: is the name still there? Try Safari, then Chrome | iPhone | Cookie copying is documented in one line; other browsers are not mentioned |
| Open the installed app for the first time in airplane mode | Both | Confirms the "open once online" rule |
| Tap a trip link in Messages with the trip installed | Both | No iOS documentation; Android depends on default browser |
| Open the link inside the messaging apps guests use. Is there an install option? A way out to the browser? | Both | Varies by app |
| Leave a trip unopened through 8 or more days of Safari use, in a tab and installed, then go offline | iPhone | Confirms the 7-day rule and the exemption |
| Call `persist()` in a tab and in the installed app; record the result | Both | Rules are not published in full |
| Install two trips, plus the planner app, then tap links to each | Android | Checks the overlapping scope risk |

Test iOS 27, plus the oldest iOS version we decide to support. Versions before 17.2 lose the guest's name on install.
