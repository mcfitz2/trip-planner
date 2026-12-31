# Can the connector run on Cloudflare's free plan?

Researched 2026-12-30 for [issue 3](https://github.com/mcfitz2/trip-planner/issues/3).

**Answer: yes, probably, as one stateless Worker.** Every piece it needs is available on the free plan, and one server can meet the documented sign-in and transport rules of both Claude and ChatGPT. The only real risk is the 10 ms CPU limit. In a local test, ordinary calls used about 2 to 3 ms, but the first call of each kind in a fresh process used about 8 to 11 ms. Cloudflare tolerates occasional overruns but publishes no threshold, so **a short deployed test should confirm this before the spec depends on it**.

**If it does not fit:** first move the MCP work into a free SQLite Durable Object. If that fails too, run the MCP server on the self-hosted cluster behind Tailscale Funnel.

This covers fit with each client's documented rules. Whether ChatGPT Go can add a custom server is a separate ticket.

## CPU limit

Documented:

- Free Workers get 10 ms of CPU per HTTP request. Waiting on `fetch()`, KV or database calls does not count ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/#cpu-time)). Running code and parsing JSON do ([error 1102](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1102/)).
- Cloudflare says the average Worker uses about 2.2 ms, and that heavier work such as authentication or parsing large payloads "typically" uses 10 to 20 ms ([same page](https://developers.cloudflare.com/workers/platform/limits/#cpu-time)). That is a warning for this design.
- Bursts are tolerated: each isolate has some flexibility for a Worker that "infrequently" runs over. One that does so consistently is terminated ([same page](https://developers.cloudflare.com/workers/platform/limits/#cpu-time)), and the caller gets error 1102.
- Only paid plans can raise the limit ([same page](https://developers.cloudflare.com/workers/platform/limits/#increasing-the-cpu-time-limit)).

Measured locally, not on Cloudflare:

| Request | Repeated, mean | First in a fresh process, mean (max) |
| --- | --- | --- |
| Do-nothing request | 0.3 ms | not measured |
| MCP `initialize` | 1.9 ms | 10 ms (20) |
| MCP `tools/list`, 20 tools | 2.7 ms | 11 ms (20) |
| MCP `tools/call`, 36 KB result | 1.9 ms | 8 ms (10) |
| Whole sign-in, 3 requests together | 6.7 ms | 13.5 ms (20) |

Method: one Worker combining `@cloudflare/workers-oauth-provider` 1.5.0, `agents` 0.39.0 and `@modelcontextprotocol/server` 2.6.0, run in Cloudflare's open-source runtime (`workerd`, through Miniflare 4) on an Apple M2 Pro. Figures are CPU time of the whole runtime process, over 500 repeated requests or 20 fresh starts.

Limits of the test:

- It includes runtime overhead and simulated KV, which overstates the cost. Cloudflare's servers may be slower, which would understate it.
- The first-call clock only resolves 10 ms steps, so trust those means only roughly and the maximums less.
- It made no database queries, and did not cover fetching client metadata, checking signed client assertions, or an upstream login.

What this suggests (inference):

- **OAuth crypto is not the problem.** The library uses short built-in operations such as SHA-256, HMAC and AES ([source](https://github.com/cloudflare/workers-oauth-provider/tree/main/src), [storage design](https://github.com/cloudflare/workers-oauth-provider/blob/main/storage-schema.md)).
- **First calls are the problem.** A low-traffic household app will often start cold, so "infrequent" overruns may not be infrequent here.
- **Ways to lower the cost:** fewer tools, simple input schemas, small results, and sign-in through an existing provider instead of hashing passwords in the Worker.

## Sign-in rules

One OAuth server can satisfy both clients:

| Requirement | Claude | ChatGPT |
| --- | --- | --- |
| Client registration | Client ID Metadata Document (CIMD) or Dynamic Client Registration (DCR), both by default; a client ID can also be typed in ([docs](https://claude.com/docs/connectors/building/authentication.md#custom-connectors)) | CIMD preferred; DCR and predefined clients also supported ([docs](https://developers.openai.com/plugins/build/auth#client-registration)) |
| To use CIMD, advertise | `client_id_metadata_document_supported: true` and `none` as a token endpoint method ([docs](https://claude.com/docs/connectors/building/authentication.md#dcr-and-cimd-details)) | The same flag, with `none` or `private_key_jwt` ([docs](https://developers.openai.com/plugins/build/auth#client-registration)) |
| PKCE | S256 required ([docs](https://claude.com/docs/connectors/building/authentication.md#pkce-and-requested-scopes)) | S256 required and must be advertised ([docs](https://developers.openai.com/plugins/build/auth#publish-oauth-metadata-from-your-authorization-server)) |
| Discovery | `401` pointing to protected resource metadata; `resource` must exactly match the entered URL ([docs](https://claude.com/docs/connectors/building/authentication.md#serve-discovery-metadata)) | The same metadata; sends `resource` and expects the token to be bound to it ([docs](https://developers.openai.com/plugins/build/auth#echo-the-resource-parameter-throughout-the-oauth-flow)) |
| Redirect URL | `https://claude.ai/api/mcp/auth_callback` for web, desktop and mobile ([docs](https://claude.com/docs/connectors/building/authentication.md#callback-urls)) | Shown on the server's management page; stable only if the server returns `iss` ([docs](https://developers.openai.com/plugins/build/auth#redirect-url)) |
| Staying signed in | Refreshes tokens; adds `offline_access` if advertised ([docs](https://claude.com/docs/connectors/building/authentication.md#token-refresh)) | May lose access without `offline_access` or an equivalent ([docs](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)) |

- Cloudflare's [workers-oauth-provider](https://github.com/cloudflare/workers-oauth-provider) library covers CIMD, DCR, PKCE, resource binding and `iss`. Its docs name ChatGPT's CIMD document as a supported case ([registration docs](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md#client-registration)).
- CIMD needs the `global_fetch_strictly_public` compatibility flag ([same docs](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md#client-id-metadata-documents)).
- Grants expire after 30 days by default even when in use. Set `refreshTokenIdleTTL` for a sliding lifetime ([same docs](https://github.com/cloudflare/workers-oauth-provider/blob/main/docs/authorization-server.md#pkce-and-token-lifecycle)).
- Recommendation: enable CIMD, and keep DCR on as a fallback. The current MCP spec [deprecates DCR](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#dynamic-client-registration) but keeps it for compatibility.

## Transport: stateless is enough

- Use Streamable HTTP. [Claude](https://claude.com/docs/connectors/building/index.md) recommends it, supporting the older SSE transport only as a legacy option. [ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt) asks for it on public endpoints, and OpenAI's [server examples](https://developers.openai.com/plugins/build/mcp-server) run statelessly.
- `McpAgent` is not needed. Cloudflare has [deprecated it](https://developers.cloudflare.com/agents/model-context-protocol/apis/agent-api/) in favour of [`createMcpHandler`](https://developers.cloudflare.com/agents/model-context-protocol/apis/handler-api/), which creates a server per request, keeps no session, and by default still accepts older clients' ordinary tool calls.
- The current MCP version, [2026-07-28](https://modelcontextprotocol.io/docs/2026-07-28/learn/versioning), [removes protocol sessions](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) altogether.
- Statelessness gives up resumable streams and server-pushed requests to older clients ([handler docs](https://developers.cloudflare.com/agents/model-context-protocol/apis/handler-api/#compatibility-with-legacy-clients)). Reading and editing a trip should need neither (inference).

## Storage and paid features

| Need | Use | Free allowance |
| --- | --- | --- |
| OAuth clients, grants, tokens | KV (the library requires it) | 100,000 reads and 1,000 writes a day, 1 GB ([KV limits](https://developers.cloudflare.com/kv/platform/limits/)) |
| Trip data | D1 | Already established as sufficient |
| MCP sessions | Nothing | Not applicable |
| CPU relief, if needed | SQLite Durable Object | 100,000 requests and 13,000 GB-s a day ([pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)) |

- From the library source, a sign-in writes to KV about three times, plus once if the client registers dynamically. A refresh writes about twice. With hourly tokens, a handful of planners stays far below 1,000 writes a day (inference).
- KV changes can take [60 seconds or more](https://developers.cloudflare.com/kv/concepts/how-kv-works/) to appear in other locations, so a revoked token could briefly keep working (inference).
- **No required feature is paid-only.** The only paid-only item that matters is a higher CPU limit.
- `workers.dev` addresses have a [Browser Integrity Check that cannot be turned off](https://developers.cloudflare.com/workers/configuration/routing/workers-dev/#browser-integrity-check-on-workersdev) and rejects some automated clients. A custom domain avoids that dependency. Nothing found says Claude or ChatGPT is affected.

## If the CPU limit bites

Try these in order:

1. **Move MCP handling into a SQLite Durable Object.** It stays free and on Cloudflare. The docs list [30 seconds of CPU per request](https://developers.cloudflare.com/durable-objects/platform/limits/) with no separate free figure, and Cloudflare suggests Durable Objects for [offloading CPU work](https://developers.cloudflare.com/workers/platform/limits/#cpu-time). But the same page says plan-dependent Workers limits also apply, so test this on a free account.
2. **Run the MCP server on the self-hosted cluster behind Tailscale Funnel.** This is the smallest workable option off Cloudflare, with no per-request CPU cap. Funnel is on [all Tailscale plans](https://tailscale.com/docs/features/tailscale-funnel) and serves port 443, but is in beta, has fixed bandwidth limits, and allows only `ts.net` names. The connector would then depend on the cluster being up, and need a way to reach trip data and check tokens, because Cloudflare's OAuth library is tied to KV.
3. **Google Cloud Run.** Its [free tier](https://docs.cloud.google.com/free/docs/free-cloud-features) includes 2 million requests and 180,000 vCPU-seconds a month. It has the same data and token problem, and adds a second cloud provider.

Separately, Cloudflare Access [Managed OAuth](https://developers.cloudflare.com/cloudflare-one/access-controls/applications/http-apps/managed-oauth/) can take over sign-in, and its free plan covers [50 users](https://www.cloudflare.com/plans/zero-trust-services/). It would remove token handling from the Worker but not the cost of MCP handling. Its docs describe DCR and do not mention CIMD.

## Still unsettled

- **Real CPU use on a free account**, especially first calls after idle time. Test with the planned tools and realistic trip data, then read CPU time from Workers Logs.
- **How often a Worker may exceed 10 ms.** Cloudflare gives no number.
- **Whether free Durable Objects really get 30 seconds.** The docs imply it but never say so.
- **End-to-end sign-in with the real clients.** This is based on documentation; neither client was connected.
