# Free sign-in for invited planners

Research for [issue 4](https://github.com/mcfitz2/trip-planner/issues/4). Sources read 30 December 2026. Nothing was deployed or tested on a phone. The final choice belongs to a separate ticket.

## Answer

**Recommended: Google sign-in built into the app, plus a list of invited planners in the app's database.** It costs nothing, needs no email service or custom domain, and leaves account recovery to Google. The app then issues its own long-lived session cookie. The same sign-in can serve as the login step for the Claude and ChatGPT connector.

**Runner-up: Cloudflare Access with emailed PIN codes.** It is the least code, is free for up to 50 users, and also needs no email service or custom domain. It fits less well because sessions last at most one month, expiry needs special handling in an installed app, and the open/protected split depends on URL paths being set up correctly.

- **Emailed links** are workable only with a custom domain on the services checked, and behave poorly with an installed iPhone app. Prefer a typed code if email is used.
- **Passkeys** are free and quick to use, but still need another method for first sign-in and recovery. They are a good later addition.
- **Passwords** are a poor fit for the free plan's 10 ms CPU limit.

If any planner will not use a Google account, choose Access, or add emailed codes once there is a domain.

## Comparison

"Inference" marks our reasoning rather than a documented statement.

| | Google sign-in | Emailed link or code | Passkeys | Cloudflare Access |
| --- | --- | --- | --- | --- |
| Free for under 10 people | Yes | Yes, within sending limits | Yes, no outside service | Yes, 50 users |
| Custom domain needed | No | Yes, for Resend and Cloudflare Email | No, but changing domain later breaks them | No |
| Setup effort (inference) | Medium | Medium to high | High, with recovery | Low for pages, medium with the connector |
| iPhone installed app | Should work; test it | Link opens the wrong place; code works | Should work; test it | Should work; test it |
| Android installed app | Good | Good | Good | Good |
| Recovery | Google account | Email account | Apple or Google sync, plus your own fallback | Email or Google account |
| Connector login | Yes, documented example | Yes (inference) | Yes (inference) | Yes, built in |

## Google sign-in

**Testing versus production.** The usual warnings do not apply to a basic sign-in:

- Testing status normally allows 100 listed test users, shows a warning, and expires authorizations after seven days. Apps that request only name, email and profile are exempt from all three: users need not be listed, see no warning, and do not expire ([Google, app audience](https://support.google.com/cloud/answer/15549945?hl=en)). The OAuth guide gives the same exception for refresh tokens ([Google, OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)).
- The 100-user lifetime cap applies to apps that show the "unverified app" screen, which is triggered by sensitive or restricted scopes ([audience](https://support.google.com/cloud/answer/15549945?hl=en), [unverified apps](https://support.google.com/cloud/answer/7454865?hl=en)).
- Do not choose the "Personal" user type. It admits only the account that created it and cannot be changed later ([audience](https://support.google.com/cloud/answer/15549945?hl=en)).
- A production app needs a home page and privacy policy on a verified domain you own ([policies](https://developers.google.com/identity/protocols/oauth2/policies)). Its name and logo appear only after verification; Testing status does not need verification ([branding](https://support.google.com/cloud/answer/15549049?hl=en)).

*Inference:* keep the app in Testing for v1 and request only `openid email profile`. Because the exception admits **any** Google account, Google's test-user list is not an invite list. The app must enforce its own.

**Tokens.** The app needs Google only at sign-in, so it need not keep Google tokens (inference). Google says to identify people by the `sub` value, never by email, because email can change ([OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect)). Invite by email, then store `sub` at first sign-in.

**Address.** Cloudflare's own Google example uses a `workers.dev` address for the callback ([example](https://github.com/cloudflare/ai/tree/main/demos/remote-mcp-google-oauth)).

**Recovery.** Google handles lost passwords and phones. If someone loses the account itself, a maintainer invites a new email.

## Emailed links and codes

| Service | Free allowance | Catch |
| --- | --- | --- |
| [Resend](https://resend.com/docs/knowledge-base/account-quotas-and-limits.md) | 100 a day, 3,000 a month | Without your own verified domain, it sends [only to your own address](https://resend.com/docs/knowledge-base/403-error-resend-dev-domain.md) |
| [Cloudflare Email](https://developers.cloudflare.com/email-service/platform/pricing/) | Free to verified addresses | On the free plan, each planner must first [confirm an email from Cloudflare](https://developers.cloudflare.com/email-service/configuration/destination-addresses/); needs a [domain in your account](https://developers.cloudflare.com/email-service/configuration/domains/) |
| [Postmark](https://postmarkapp.com/pricing) | 100 a month | Until approved, sends [only to domains you have verified](https://postmarkapp.com/support/article/1084-how-does-the-account-approval-process-work) |
| [Amazon SES](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html) | Free allowance not checked | New accounts send only to verified recipients, up to 200 a day, until approved |

Brevo and Mailjet refused automated reading, so their terms are unverified. A domain is a yearly cost, so this route is not strictly free unless you already own one.

Ten planners would not approach the Resend limits (inference). The burden is the domain, DNS records and spam filtering.

Mail scanners can open a one-time link before the person does; Cloudflare documents this for [its own emails](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/). A typed code, or a link whose page requires a button press, avoids that (inference).

## Passkeys

- No outside service or fee is involved; the server only checks a signature.
- Apple passkeys sync through iCloud Keychain and can be [recovered even if every device is lost](https://support.apple.com/en-us/102195). Google passkeys [sync through the Google Account](https://support.google.com/chrome/answer/13168025).
- A passkey is tied to the site's domain ([WebAuthn](https://www.w3.org/TR/webauthn-3/)). *Inference:* moving from `workers.dev` to a custom domain would normally mean registering again, so settle the address first.
- The app still needs an invite link for enrolment and a reset route. With no email service, the simplest reset is a maintainer sending a fresh one-time invite (inference). That invite is as powerful as a password while it is valid.

## Cloudflare Access

**Cost.** The free plan covers [50 users](https://www.cloudflare.com/plans/sase-zero-trust.md). Each person who signs in [holds a seat](https://developers.cloudflare.com/cloudflare-one/team-and-resources/users/seat-management/) until removed. Setup [asks for payment details](https://developers.cloudflare.com/cloudflare-one/setup/) even on the free plan, without charging.

**Open guest links beside protected planner pages: yes.**

- Access can protect a `workers.dev` hostname, a custom domain, or [a single path](https://developers.cloudflare.com/workers/configuration/cloudflare-access/#protect-a-specific-hostname-custom-domain-or-path).
- It can instead protect a whole site and [leave chosen paths public](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/self-hosted-public-app/#make-specific-paths-public).
- Do not use the one-click "protect this Worker" option for this; it covers [every address of the Worker](https://developers.cloudflare.com/workers/configuration/cloudflare-access/#protect-one-worker).
- Matching uses paths, [not query strings](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/app-paths/#query-strings). *Inference:* planner and guest APIs need separate paths, such as `/plan/*` and `/t/*`, and the Worker should still check identity on every planner request.

**Sign-in.** Access can email a [PIN valid for 10 minutes](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/one-time-pin/) to approved addresses, or use [Google](https://developers.cloudflare.com/cloudflare-one/integrations/identity-providers/google/). New accounts default to Cloudflare-account login, so PIN must be switched on.

**Limits.** Sessions default to 24 hours and [last at most one month](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/). Background requests can fail silently once a session expires unless the app [asks for a 401 response](https://developers.cloudflare.com/cloudflare-one/access-controls/access-settings/session-management/) and handles it. That matters for a trip kept readable offline.

## Installed app on a phone

**iPhone**

- A Home Screen app has [cookies and storage separate from the browser](https://developer.apple.com/videos/play/wwdc2023/10120/). Since iOS 17.2, cookies are [copied once, when it is added](https://webkit.org/blog/14787/webkit-features-in-safari-17-2/).
- *Inference:* sign in first, then add to the Home Screen, and keep the login in a cookie rather than local storage. An emailed link opened later signs in the browser, not the installed app. A typed code avoids this.
- Links outside the app's scope open in an in-app Safari view. Apple says third-party OAuth sign-in stays in the web app, [using heuristics](https://developer.apple.com/videos/play/wwdc2023/10120/). That passage discusses Mac web apps, so Google and Access sign-in need a real iPhone test.

**Android**

- Installed apps [share cookies and storage with Chrome](https://web.dev/articles/webapks), and in-scope links open in the app. All four methods should carry over (inference), at least when Chrome installed the app.

## Using the same sign-in for Claude and ChatGPT

A connector does not accept a Google login directly. The app must run a small OAuth server: Claude or ChatGPT sends the person to the app's authorize page, the app signs them in, asks for consent, and issues its own token. **Any method above can be that sign-in step.**

- Claude supports [automatic client registration (DCR) and client metadata documents (CIMD)](https://claude.com/docs/connectors/building/authentication.md), and requires S256 PKCE. ChatGPT [supports both too](https://developers.openai.com/apps-sdk/build/auth.md), prefers CIMD, and also requires S256.
- Cloudflare's [`workers-oauth-provider`](https://github.com/cloudflare/workers-oauth-provider) supplies the OAuth server, and [documents Google-style sign-in as the identity step](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/upstream-sign-in.md). The consent page is yours to build and must appear before the redirect to Google.
- It stores data in Workers KV, whose free plan allows [1,000 writes a day](https://developers.cloudflare.com/kv/platform/pricing/). That should be ample here (inference). Connections last [30 days by default](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md), adjustable.
- **Access can do this without OAuth code.** Its [managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/) feature acts as the OAuth server, and the Worker checks a signed header. Cloudflare has an [example](https://github.com/cloudflare/ai/tree/main/demos/remote-mcp-cf-access-self-hosted). The Claude and ChatGPT callback addresses must be allowed. We found no Cloudflare page confirming it with either hosted client.

*Inference:* use one planner record for both routes, and recheck it on each connector call, so removing a planner cuts off both.

## Libraries and the 10 ms limit

The free plan allows [10 ms of CPU per request](https://developers.cloudflare.com/workers/platform/limits/#cpu-time). Waiting on Google or a database does not count. Cloudflare says heavier work, including authentication, typically uses 10 to 20 ms, and tolerates only infrequent overruns.

**Password hashing does not fit.** OWASP recommends [600,000 rounds of PBKDF2-SHA256](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), while the Workers runtime source [caps PBKDF2 at 100,000 by default](https://github.com/cloudflare/workerd/blob/main/src/workerd/io/limit-enforcer.h). A rough local check (Node 24, Apple M2 Pro, not Workers) gave:

| Operation | CPU time |
| --- | --- |
| scrypt, N=16384 r=16 p=1 | 60 ms |
| PBKDF2-SHA256, 600,000 rounds | 130 ms |
| PBKDF2-SHA256, 100,000 rounds | 23 ms |
| Verify a login token or passkey-type signature (RS256, ES256) | under 0.1 ms |

The signature itself is therefore cheap; library overhead on Workers is unmeasured.

All of these had releases in November or December 2026:

- [`openid-client`](https://github.com/panva/openid-client): Google sign-in; lists Workers as supported.
- [`workers-oauth-provider`](https://github.com/cloudflare/workers-oauth-provider): the connector's OAuth server.
- [`SimpleWebAuthn`](https://github.com/MasterKale/SimpleWebAuthn): passkeys; lists Workers as compatible.
- [`Better Auth`](https://better-auth.com/docs/guides/cloudflare): all in one, with Google, [emailed links](https://better-auth.com/docs/plugins/magic-link), [codes](https://better-auth.com/docs/plugins/email-otp), [passkeys](https://better-auth.com/docs/plugins/passkey) and an [MCP plugin](https://better-auth.com/docs/plugins/mcp). It has a Workers guide, which gives no CPU figures. Leave its password option off; it [uses scrypt](https://better-auth.com/docs/authentication/email-password).

*Inference:* `openid-client` plus `workers-oauth-provider` is the smaller starting point. Better Auth is worthwhile if several methods are wanted, after measuring its CPU use.

## Still unsettled

1. Will every planner use a Google account? This decides between the top two options.
2. Does Google sign-in return cleanly to an installed iPhone app? Needs a device test.
3. Do sign-in and token requests stay under 10 ms on Workers? Needs a small deployed test.
4. Will the app stay on `workers.dev` or get a custom domain? This affects emailed codes, passkeys and Google production status.
5. If Access is chosen: does managed OAuth work with hosted Claude and ChatGPT, particularly when only some paths are protected?
