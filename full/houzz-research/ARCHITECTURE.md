# houzz.com — Architecture & Infrastructure (blackbox, evidence-first)

Target: `houzz.com` (+ `pro.houzz.com`, `m.houzz.com`, `st/sk.hzcdn.com`, `evt.houzz.com`).
Method: external GET/HEAD with browser UA, one GraphQL POST probe, Playwright WebKit for JS/network/render,
`dig` for topology. Window 2026-12-13 16:52–17:05 PST. No account, no source access.
Raw proof: [`research/houzz/evidence/captures/`](../evidence/captures/) — index and per-file status in
[`captures/INDEX.md`](../evidence/captures/INDEX.md); layer-by-layer quotations in
[`EVIDENCE.md`](EVIDENCE.md); machine-readable observations in [`notes.json`](notes.json).

**Confidence scale** — **A** observed repeatedly/cross-checked · **B** observed once (artifact itself) ·
**C** tight inference from artifacts · **D** explicitly marked **INFER**, alternatives open.

**Scope & limits.** Only unauthenticated, external surfaces were observable: consumer pages, photo browse,
Pro marketing and CMS pages, robots/sitemaps, edge and asset behaviour. Logged-in Pro UI, mobile apps, internal
services and source are out of reach (`/manage/*` always 302s to the auth exchange). CloudFront asset hosts were
reached only through page markup, not enumerated. Numbers are single-run lab measurements on a fast link, so treat
them as a floor, not a field distribution.

---

## 0. One-paragraph conclusion

Houzz is not one application; it is a **four-stack estate behind one Fastly front door**. Consumer inspiration
pages are a 2010s server-monolith (`jukwaa-vs-delegate`) that streams 943 KB of fully server-rendered HTML with a
638 KB serialized store context and a jQuery-era ordered script loader, locked to a `width=1024` viewport. A separate
React/TanStack/tRPC micro-frontend (`photo-browse-vs-delegate`, `/jm/photos/*`) serves image browse behind a
**Fastly Compute@Edge client challenge**. Pro marketing is a third React app (`pro-growth`) fed by a Prismic CMS
service (`prismic-cms`), and the real Pro product is a large module-per-service SaaS (`ivy-*`) reached only through a
**signed-JWT auth exchange** between `www` and `pro`. Origin is EKS with Varnish 6.4 and Istio sidecars; assets are
immutable release-stamped and split across two CDNs; UA-keyed edge caching gives Googlebot 10-minute HTML caches
that humans never get. The engineering is competent at edge security, release discipline and SEO, and visibly
inconsistent at responsive layout, HTML weight, client payload and push-down of image optimisation.

---

## 1. Request path (observed components only)

```mermaid
flowchart TD
  U[Browser / bot] -->|TLS 1.3 · h2/h3| F[Fastly POP<br/>`houzz.map.fastly.net`<br/>x-fastly-backend-ip-port]
  F -->|bot? · _fs-ch challenge<br/>route-class + IP rep| C[Compute@Edge client challenge<br/>200 + sha256 hash-CSP + _fs_ch_st_ ≤10s]
  C -->|pass| F
  F -->|Varnish 6.4 · bot-aware cache<br/>human=no-store · Googlebot=600s| V[envoy / Istio ingress<br/>x-istio-vs per VirtualService]
  subgraph K8S[Kubernetes · prod-main-eks · backend.svc.cluster.local]
    VS1[jukwaa-vs<br/>consumer monolith]
    VS2[photo-browse-vs<br/>React 18 + tRPC]
    VS3[pro-growth-vs / pro-solutions-vs]
    VS4[prismic-cms-vs<br/>CMS renderer]
    VS5[ivy-documents-vs / ivy-ji-vs<br/>Pro modules + GraphQL fed]
    VS6[varnish-static-svc<br/>static/sitemap]
  end
  V --> K8S
  S3[(S3 · SSE-AES256<br/>sitemaps)] --> VS6
  VS1 -->|serialize 38 stores| HTML[HTML 943 KB<br/>hz-ctx 638 KB]
  VS2 -->|__INITIAL_PROPS__| RPH[React SSR shell<br/>CSR content]
  F -.->|separate CDN| CF[CloudFront d2ef43yzwg9skp<br/>pro-growth · prismic-cms]
  F --> SK[sk.hzcdn.com<br/>immutable bundles]
  F --> ST[st.hzcdn.com<br/>image transform · webp]
  U --> EVT[evt.houzz.com/j/cdp-api/events<br/>CDP collector]
  U --> GTM[gtm.houzz.com<br/>first-party GTM proxy · sign=]
```

Auth hop (separate, observed):

```
pro.houzz.com/manage/d/estimates
  └─302─> www.houzz.com/j/pro-authex/pro?t=<RS256 JWT {ru,host,iat,exp}>
             └─ (login on www) ─> pro.houzz.com/j/authex/houzz ─> back to `ru`
```

---

## 2. Infrastructure layers (each with evidence, confidence, consequence)

| # | Layer | Observation | Conf | Consequence |
|---|---|---|---|---|
| L1 | **Edge / CDN** | `x-fastly-backend-ip-port`, `alt-svc h3`, CNAME `houzz.map.fastly.net`, Varnish 6.4 `via` chain, Fastly 404 page `cache-sjc1000114-SJC` | A | Fastly is the single front door; HTTP/3 everywhere; edge does cache *and* execution (challenge). |
| L2 | **Origin platform** | `x-varnish-host: prod-main-eks`, `x-envoy-decorator-operation: varnish-static-svc.backend.svc.cluster.local:80/*`, `x-amz-server-side-encryption: AES256`, `server: istio-envoy` | A | AWS EKS + Varnish tier + Istio sidecars + S3 for static; container/pod-per-request (`hz-serverid` suffix rotates). |
| L3 | **Service mesh / domainisation** | 7 distinct `x-istio-vs` names: jukwaa, photo-browse, pro-growth, pro-solutions, prismic-cms, ivy-documents, ivy-ji | A | One VirtualService per bounded context; header leaks internal service inventory; module ↔ service mapping is 1:1 (`/manage/d/*` → ivy-documents). |
| L4 | **Release identity** | `hz-serverid: jukwaa-main-release<buildts><sha>-<rs>-<pod>`, URLs `version=20261210102843`, `etag: W/"20261210102843"`, per-service stamps (20261207121415, 20261210052637) | A | Immutable, greppable release token per deploy; multiple services ship independently within hours/days. |
| L5 | **Canary / experiments** | `x-is-canary`, `hzmgcan`/`kcan`/`hzcan-photo-browse` (≤300 s), `abTestSeed` hashed from IP/visitor, server-assigned `abTests` variants | C | Per-surface cohort routing + server-side A/B decided before HTML is built. |
| L6 | **Identity / session** | `x-jsid` 75-byte signed blob mirrored to `visitorId`; `v`/`hzv` signed `ts_uuid_hmac` cookies (400 d), `_csrf`, `vct` locale, separate `.pro.houzz.com` scope | B | Server-minted signed identity, host-scoped mirrors, no third-party IdP for anonymous traffic. |
| L7 | **Auth boundary** | RS256 JWT with `ru` return URL (14 d exp) minted for `pro.houzz.com`; `/j/pro-authex/pro` bounce; base64 `u=` on signup | A | Explicit trust boundary between consumer and SaaS origins; no cookie sharing. |
| L8 | **Bot defence** | Fastly Compute challenge on browse routes: hash-CSP, `_fs-ch-1T1wmsGaOgGaSxcX`, `_fs_ch_st_` 10 s cookie, 200 status, canonical redirects evaluated first, `vary: X-Is-Bot` | A | Route-class + reputation defense; a real engine passes in ~1 s; curl/HTML scrapers get an empty shell; HEAD and robots stay open. |
| L9 | **Cache policy** | humans `no-store`, Googlebot `public, max-age=600`, assets `immutable` 81 d, images/sitemaps 30 d, `x-accel-buffering: no` + no `content-length` on HTML | A | Deliberate no-HTML-cache-for-humans; crawler-only edge cache; streamed SSR. |
| L10 | **Security headers** | legacy: only `frame-ancestors 'self'`; new app: nonce'd full CSP, `frame-ancestors 'none'`, `DENY`, permissions-policy, referrer-policy | A | Per-app maturity, platform-wide floor missing; photo CSP already breaks consent iframes (9 console violations). |
| L11 | **Observability** | `x-request-id`, 1–2 `trace-id`, `x-envoy-upstream-service-time`, Sentry, `/uiLoggerAjax`, `__hzPerfMonitoringStarted`, `hzIsCached` | A | Request→trace correlation and RUM are platform defaults. |
| L12 | **Data / edge compute** | image transform grammar `img~hash_…-w186-h135-b0-p0.jpg`, `srcset` 180w…, webp by `Accept`, `vary: Accept,Origin` | A | Resize+format negotiation is an edge service; every variant is URL-cacheable. |

**Footer note on the "Envoy/Istio" surface:** `x-istio-vs: jukwaa-vs-delegate` appears on *every* consumer response,
including `/robots.txt` and asset responses — i.e. the mesh is the default path, not a special path.

---

## 3. Rendering strategy (A)

Four distinct rendering regimes coexist; the domain path decides which you get:

| Surface | Stack | HTML first paint | JS | Viewport |
|---|---|---|---|---|
| `/`, `/ideabooks`, `/discussions`, all legacy pages | jukwaa monolith, server command (`pageClass=Home`), 638 KB `hz-ctx` store dump, `hzAsync` ordered loader, jQuery 3.7.1 | **SSR-complete** (91 % of copy in HTML; 5 028 chars without JS) | enhancement only; no React/Backbone runtime | fixed `width=1024` |
| `/photos/*` and other `/jm/*` | React 18 + TanStack Query + tRPC, `framework/design-system/main` chunks, `__INITIAL_PROPS__` | shell + image markup only (260 chars without JS) | CSR content | `device-width` |
| `pro.houzz.com` marketing | React/webpack chunks, vendor-react + vendor-graphql, styled-components | SSR 88 % | hydration | fixed `width=1024` |
| `pro.houzz.com/for-pros/*` | Prismic CMS renderer | SSR from CMS | hydration | fixed `width=1024` |

**Conclusions.**
1. The consumer product is **SSR-first by construction** — a `commandName`/`pageClass` front controller renders HTML,
   serializes every store it needed, and the client only rehydrates stores through `/j/ajax/*`. This is why SEO works
   and why no-JS users still read the page.
2. The **newest surface is the least SSR-complete** (`/photos` text is 98 % JS-delivered) while carrying the most
   security. Rendering and security maturity moved in opposite directions across the estate.
3. Mobile is not a separate product: `m.houzz.com` is unreachable (dead host, `35.85.97.255`), so phones get the
   1024-px desktop canvas zoomed to 390 px with 7 px horizontal overflow. Only `/photos` is responsive — and it still
   overflows 129 px at 390.
4. `hz-ctx` is a **hydration transport, not an API**: 67 % of the HTML byte weight is per-visitor state that can never
   be edge-cached. That is the root cause of the `no-store` policy.

## 4. API and data strategy (A/B)

- **Legacy `jukwaa` actions**: verbs in the path (`/j/ajax/setVisitorProperty`, `/j/ajax/searchSuggest`,
  `/j/ajax/consents`, `/j/project-match/get-popular-services`, `/uiLoggerAjax`, `/j/pxy/webSocketsAjax`). XHR-gated —
  a plain GET returns `403 Not an AJAX request`; POST-only handlers return `503` on GET. JSON is serialized by handler
  methods, not resources.
- **tRPC + Zod** inside the new browse app (`/jm/photos/api/trpc/browse.getAds?input=…`,
  `ads.getProEventTrackings?batch=1`), with structured validation errors and batching — same-origin only.
- **GraphQL federation** (`/graphql-fed`, POST-only, `ivy-ji-vs`, Express error pages) for Pro cross-service reads,
  behind the auth exchange.
- **Server props as API**: page-level data (ads sizing, targeting, A/B, page size, filters) is decided server-side and
  handed to the client in `__INITIAL_PROPS__`, so the browser does not re-derive layout decisions.
- **SEO data is path-addressed**, not query-addressed: facets are segments (`phbr0-bp~t_709`, `~a_13-517`,
  `probr0-bo~t_11785~r_5335663~q_kitchen-design`), pagination is `?pg=N` with `rel=next`, and variant paths (`hznb`)
  are disallowed in robots.txt. `/sitemap.xml` is 404; sitemaps are static S3 files under `/sitemap/v3/…` (68 indexes,
  regenerated daily).
- **CDP ingestion** is first-party (`evt.houzz.com/j/cdp-api/events`, ~1 POST per impression) plus
  `setVisitorProperty` and `/uiLoggerAjax`.

## 5. Identity, consent, and the trust boundary (A/B)

`x-jsid` (signed 75-byte blob) + `v`/`hzv` signed cookies are minted per response and are the same value as the
`visitorId` in the page context. `vct` carries locale with a signature. `hzv` is `Domain=.houzz.com` while `v` is
host-only and `pro.houzz.com` gets its own — so identity travels but cookie scope does not.

Crossing into Pro requires a **fresh RS256 JWT** with `ru` (return URL) and a 14-day expiry; the consumer origin is the
only place login happens. Consent is likewise server state (`ConsentsStore`: `saf` bitmask, per-country `mc` purposes),
then mirrored into Google Funding Choices TCF/GPP — ads and analytics can be gated during SSR.

## 6. Third parties (A)

First-party-proxied GTM (`gtm.houzz.com/gtm.js`, signed `gtag` with 64-hex `sign=` and a date stamp, GA collect proxied
to `gtm.houzz.com/g/collect`), GAM/GPT, self-hosted prebid (+ jsDelivr copy 11.29.0 in CSP), Facebook pixel + CAPI,
Google One Tap, Google Funding Choices, Sentry, Intercom (Pro only), Mutiny (Pro ABM), Vimeo/YouTube/BigMarker/Calendly.
Ad traffic quality beacons (`adtrafficquality.google` SODAR) indicate IVT measurement outsourcing.

## 7. Performance (lab, A — fast link; treat as floor)

| Metric | Home | Photo browse |
|---|---|---|
| HTML | 942 929 B, streamed, no `content-length` | 467 481 B |
| Requests / content-length total | **173 / 8 001 KB** | 86 |
| Images in DOM (lazy) | 98 (29) | 42 (47 lazy nodes, 3 eager, 4 `fetchpriority=high`) |
| TTFB / FCP | 441 / 592 ms | 288 / 393 ms |
| **LCP** | **1 176 ms — element is a 1 638 KB JPEG from `stg.hzcdn.com`** | 760 ms (transformed `-w360-h360`) |
| CLS / long tasks | 0 / 0 | 0 / 0 |
| Mobile 390 px `scrollWidth` | 1 031 (7 px overflow) | 519 (129 px overflow) |

Reading: on a fast link LCP looks fine, but **8 MB before first scroll** and a staging-hosted 1.6 MB hero mean mobile
4G/CPU-poor sessions will be dominated by image bytes. Almost every byte problem is a `/static/` asset bypassing the
existing transform pipeline that `/fimgs/` already supports.

## 8. Houzz Pro module map (A — URL/UI level)

Marketing funnel (CMS, `/for-pros/feature-*`, `software-*`): 3D Floor Plans, Estimates, Takeoff, Selections,
Invoices, Change Orders, Bid Management, Contracts, Mood Board, Clipper (product sourcing), Job Costing, Procurement,
Proposal, Schedule, Client Dashboards, Homeowner Financing, QuickBooks/Xero/Gusto integrations, AI Note-Taking, AI/AR
tools. Each page ends in `www.houzz.com/signup/ps=1/t=/m=/u=<base64 return>/s=unknown`.

App (auth-gated, module-per-service): `/manage/d/{estimates,invoices,contracts,change-orders,bills-and-expenses,
credits-and-retainers,purchase-documents,request-payments,templates}` → `ivy-documents`; `/manage/tjp/takeoffs`;
`/manage/l/*` library; `/manage/selections/{boards,tracker}`; `/manage/floorplans`; `/manage/moodboards`;
`/manage/bids/*`; `/manage/py/*` payments; `/manage/build/company/*` accounting; `/manage/projects/*` execution;
30+ `/settings/*`.

**Loop:** photo inspiration → pro discovery (`/professionals/hznb/query/…`, `get-popular-services`) → lead →
boards/clipper/selections → takeoff → estimate → invoice/payment. Consumer traffic monetises as leads; the Pro suite
bills the subscription. Splitting the loop across origins *and* an auth exchange is also what makes it measurable
end-to-end.

---

## 9. Implications for a photo → design → estimate app

| # | Houzz pattern | Verdict | Why (evidence) | What we do instead |
|---|---|---|---|---|
| 1 | Server-side store hydration instead of client fetch waterfalls (`hz-ctx`, 38 stores) | **Adopt** | Page needs zero data round-trips after HTML; 91 % of copy is in HTML even with JS off (L3/E11/E10) | One SSR pass that serialises page-level JSON (`props`) for the estimate/design view; no per-widget fetches on first paint |
| 2 | Streaming SSR with buffering disabled (`x-accel-buffering: no`, no `content-length`) | **Adopt** | Faster FCP 592 ms with TTFB 441 ms while still SSR-complete (E9/E20) | `renderToPipeableStream` / chunked Shell + Suspense; flush the photo strip before the estimate table |
| 3 | Immutable, release-stamped asset URLs + `etag=<release>` | **Adopt** | `max-age=604800000, immutable`, release token doubles as ETag (E4/E9) | Content-hashed filenames, 1-year immutable, per-deploy manifest |
| 4 | Width-descriptor `srcset` + on-demand transform + WebP/AVIF negotiation | **Adopt** | `-w180-h180…` variants, `image/webp` on Accept, `vary: Accept` (E18) | Single image service, transform params in URL, `srcset` for every grid thumb, AVIF+WebP |
| 5 | Route-class bot challenge with canonical redirect first and robots/HEAD exempt | **Adopt** | Challenge only on browse/product/discussion; 301 before challenge; HEAD/robots open (E8) | Challenge only `/search`, `/projects/*`, `/estimates/*`; keep `/robots.txt`, `HEAD`, sitemaps open |
| 6 | UA/`X-Is-Bot`-keyed edge cache for crawler HTML only | **Adopt** | Googlebot gets `max-age=600`, humans `no-store` (E9) | Cache prerendered SEO pages 10 min at edge for verified crawler ASNs; never cache personalised HTML |
| 7 | Release identity in a response header + per-service deploy trains | **Adopt** | `hz-serverid` gives build/sha/pod; independent stamps per service (E4) | `x-app-version: <sha>` on every response, deploy units per service, one dashboard joining version→errors |
| 8 | Server-decided A/B variants in props (`abTests`, salted IP/visitor hashes) | **Adopt** | Variants chosen before render; no client flicker (E12) | Bucket in the SSR layer, expose variant on the root element, log it with the estimate events |
| 9 | Namespaced module paths (`/manage/d/*`, `/manage/tjp/*`) mapped 1:1 to services | **Adopt** | Separates estimates, takeoffs, selections by prefix and by Istio service (E23/L3) | Path-prefix per domain (`/estimate`, `/takeoff`, `/selections`) even inside one deploy; extract services later |
| 10 | Fixed `width=1024` viewport for desktop-only pages | **Avoid** | 7–129 px horizontal overflow at 390 px; `m.houzz.com` dead (E20/E22) | `width=device-width` from day 1 + container queries; test 320/390/768 |
| 11 | 638 KB of inline per-visitor state inside HTML | **Avoid** (for our size) | 67 % of a 943 KB document is uncacheable context; 8 MB cold load (E11/E19) | Send normalised props only (ids + display fields), fetch the rest from one batched endpoint |
| 12 | Full-size static `/static/` hero JPEGs + staging CDN in prod | **Avoid** | LCP element = 1 638 KB `stg.hzcdn.com` hero; 11 category tiles 160–360 KB eager (E18) | Every hero goes through the transform service; preload one LCP image, eager only above the fold |
| 13 | jQuery-era ordered loader with `document.write` fallback | **Avoid** | `pendingScripts` queue + `document.write` (E10) | Native `type=module` + `defer`, one entry chunk, no document.write |
| 14 | CSP only where the newest team is (`frame-ancestors 'self'` elsewhere) | **Avoid** | Full nonce CSP exists on `/photos` but not `/` or Pro; 9 CSP violations already (E17) | One CSP baseline with nonce from the SSR template, tightened per route; report-only first |
| 15 | XHR-header-gated "AJAX" verbs (`/j/ajax/*`, 403 without header) | **Avoid** | `Not an AJAX request`, 503 on GET, 25–30 s suggest endpoint (E13) | Real resource routes (`/api/estimates/{id}`) with typed schema + explicit methods |
| 16 | Hand-rolled base64 return-URL auth chain (`ps/t/m/u/s=`) | **Adopt, simplify** | Works, measurable, but opaque and needs a dedicated exchange gateway (E7) | Signed short-TTL return token + standard OIDC; no bespoke `t/m/u/s` segments |

### 9.1 Concrete design consequences for our build

1. **One SSR page = one data contract.** Model the photo page and the estimate page as two server-rendered documents
   with typed props; no client fetch before first paint (items 1, 2).
2. **Image service is a first-class subsystem, not a library call.** Uploads get a stable id; the renderer emits
   `srcset` widths 180/360/720/1080 with WebP+AVIF negotiation, and every hero is preloaded exactly once (items 4, 12).
3. **The estimate is a document with a version, not a form.** Houzz ships `/manage/d/estimates` + `purchase-documents`
   + `templates` as separate routes; we mirror that with `/estimate/{id}/versions` so takeoff lines stay auditable.
4. **Photo → design → estimate needs one identity.** Houzz splits identity across `v`/`hzv` and forces an exchange
   into Pro; for a single product we keep one session and one visitor id, and reserve the signed-return-token trick
   only for the client-facing share links (item 16).
5. **Crawl strategy:** facet paths for style/room, `?pg=` pagination, `ImageGallery`/`Product` JSON-LD, crawler-only
   edge cache; challenge only the heavy filter routes (items 5, 6).
6. **Budget the HTML.** Keep documents under ~150 KB compressed; move anything the browser can re-derive out of SSR
   (item 11). Set a hard LCP image budget of 200 KB.

---

## 10. What is genuinely hard / notable here

- The **challenge-before-served-HTML** design means any scraper without JS sees 3 KB; the site is effectively
  JS-required for browse routes while being perfectly readable without JS on marketing routes. Cheap defence,
  real UX/SEO cost.
- **Two CDNs, two cookie scopes, an auth exchange**: the Pro boundary is architecturally clean but operationally
  amortised over every interaction (JWT in query strings is referrer/leak-sensitive).
- The `hz-ctx` blob is **personalisation made visible**: geo `postalCode`/`dma`/IP, entitlement version catalog,
  consent purposes and A/B seed ship to the client on every page.
- **SEO discipline** (facet matrix in robots.txt, path-based facets, JSON-LD per page class, daily sitemaps) is the
  most transferable craft in the whole estate.
- Image infrastructure is good; **image usage is not** (staging host in prod, no transform on hero, 0 `fetchpriority`
  on the home page).

## 11. Open questions

1. Does the challenge actually clear for Google's crawler ASN, or do browse pages rely on the `max-age=600` bot cache?
   (UA spoofing alone did not pass from this IP — D.)
2. Are `v`/`hzv` signatures HMAC-SHA256 or keyed BLAKE? Prefix is `timestamp_uuid_`, MAC is 32 hex; not verified (C).
3. `jukwaa` is likely Java/Spring by `pageClass`/`commandName`/`/j/` conventions, but no server banner is exposed (D).
4. `kcan` scope is unknown — `mg` ≈ main-global, `k` possibly "kohort"/koa; `photo-browse` is explicit (C).
5. Whether `/jm/` is a shared runtime for several micro-frontends (only `photos` observed) (D).
6. Sitemap → page crawl budget effects of `Disallow: *hznb*` vs the `/professionals/hznb/query/…` links that appear
   in page bodies: internal links land on blocked paths (observed, impact unmeasured).

## 12. Reproduction

```bash
# headers + body, browser UA, GET/HEAD only
curl -sS --http2 -A "$UA" -D hdr.txt -o body.bin 'https://www.houzz.com/photos/kitchen-ideas-and-designs-phbr0-bp~t_709'
# JS-rendered + network capture (needs .build-cache/pw node_modules)
node research/houzz/architecture/scripts/net_capture.mjs photos research/houzz/evidence/captures
# CWV lab
node research/houzz/architecture/scripts/cwv.mjs 'https://www.houzz.com/'
```

Scripts are read-only probes: `scripts/net_capture.mjs` (network/render/no-JS diff), `scripts/meta_probe.mjs`
(doc headers, props, CSP), `scripts/cwv.mjs` (LCP/CLS/long tasks), `scripts/challenge_cookie.mjs` (challenge passing).
