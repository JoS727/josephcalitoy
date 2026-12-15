# Calitoy domain roles and migration

Decision date: December 10, 2026 (Pacific time).

## Requested destinations

| Domain | Role | Content source |
| --- | --- | --- |
| `josephcalitoy.com` | Joseph M. Calitoy's author website | Root `index.html`, `author.css`, and `thatnewsiekid/` |
| `calitoy.me` | A true mirror of the author website | The same checkout, pages, and assets as `josephcalitoy.com` |
| `calitoy.work` | Consulting and professional services | `consulting/index.html` served at `/`; existing research, articles, and assets |

The author mirror retains its `.me` address in the browser. Corresponding pages
declare `josephcalitoy.com` as their canonical URL. It is not an iframe or an
independently maintained copy.

## Readiness and deployment boundaries

- The author-only site is deployed on OVH at `main` commit
  `bfb79a573814f66102b6712f0f7f01448f11aa01`. Public HTTPS checks confirmed the
  homepage, stylesheet, book page, and sitemap. A live browser review confirmed
  the layout, loaded images, and canonical URL.
- The old Cloudflare route `josephcalitoy.com/sitemap.xml*` was backed up and
  removed because it still returned a consulting sitemap. The public author
  sitemap now exactly matches this repository's root and book URLs. The shared
  Worker script and the separate blog route were preserved.
- The complete pre-change website and nginx configuration are backed up on OVH
  under `/var/backups/calitoy-domains/20261210T191235Z`; the original sitemap
  route JSON is stored there as well.
- The consulting migration changes and nginx templates in this branch are
  **prepared, not active**. Do not activate redirects until the destination works.
- Live hosting is nginx on OVH core8 at `/var/www/josephcalitoy.com/html`.
  A GitHub push alone changes the Cloudflare Pages preview and Functions backend,
  not the OVH website. See `DEPLOY.md`.
- At the December 10 check, all six new Calitoy domains returned empty zone
  results from the connected Cloudflare account. `calitoy.work` and `calitoy.me`
  also had no observable NS/SOA answers. The screenshot says registration is
  being completed; this check does not establish the transaction's final outcome
  or exclude registration under another account.
- The existing OVH origin certificate does not cover `calitoy.work` or
  `calitoy.me`. The new hosts need a certificate covering their apex and `www`
  names before use with Cloudflare Full (strict).
- Existing consulting URLs remain usable while these prerequisites are pending.
  Do not change the whole `josephcalitoy.com` Search Console property to `.work`:
  the author identity stays on that domain.

## DNS records when registration is complete

Use the confirmed existing OVH origin. Preserve any independently configured
mail or verification records.

| Zone | Type | Name | Content | Proxy |
| --- | --- | --- | --- | --- |
| `calitoy.work` | A | `@` | `40.160.137.11` | Proxied |
| `calitoy.work` | CNAME | `www` | `calitoy.work` | Proxied |
| `calitoy.me` | A | `@` | `40.160.137.11` | Proxied |
| `calitoy.me` | CNAME | `www` | `calitoy.me` | Proxied |

Verify that this is still the intended origin immediately before changing DNS.
No DNS records were created by preparing this branch. Domain registration and
renewals remain separate from hosting; this plan adds no hosting service.

## Activation order

1. Confirm registration, the correct Cloudflare account, and active zones for
   `.work` and `.me`. Confirm the proposed origin and preserve existing records.
2. Back up the current nginx configurations and website checkout. Record the
   deployed SHA and inspect tracked and untracked changes before updating.
   The December 10 live checkout originally contained an untracked book page;
   preserve such files before any pull or checkout.
3. Provision a valid origin certificate for `calitoy.work`, `www.calitoy.work`,
   `calitoy.me`, and `www.calitoy.me`. Install it as
   `/etc/ssl/calitoy/calitoy-work-me.crt` and its private key as
   `/etc/ssl/calitoy/calitoy-work-me.key`, readable only by the required server
   account. Keep the existing certificate for `josephcalitoy.com`.
4. Merge this migration branch and update the OVH checkout to the exact commit.
   Confirm the Cloudflare Pages deployment succeeds so the API's `.work` CORS
   header is also current. The lead store, email sender address, payment links,
   scheduling link, and FormSubmit destination stay on their existing services.
5. Install `calitoy-api.conf`, `calitoy-static.conf`, and
   `author-consulting-redirects.conf` under `/etc/nginx/snippets/`. Install the
   `.work` vhost under `sites-available` and enable it. Run `nginx -t` before a
   reload. Do not replace the existing author vhost yet.
6. Set the `.work` DNS records and verify valid public HTTPS, the consulting
   homepage, a research page/PDF, an article, the stylesheet and images, and
   read-only API responses. Do not create test leads or transact payments.
7. Once `.work` passes, enable `calitoy.me.conf`, set the `.me` DNS records, and
   verify its author homepage and book page. Both must retain `.com` canonicals.
8. Replace the old author vhost with the prepared `josephcalitoy.com.conf` and
   reload only after `nginx -t` passes. This activates the professional-content
   redirects. Verify the complete route table below and query preservation.
9. Update external brand-navigation links labelled CONSULTANT to
   `https://calitoy.work/`, and AUTHOR to `https://josephcalitoy.com/`. The known
   network source is `JoS727/xcalitoy-site`, including `calitoy-com/four-doors/`
   and `calitoy-agency/`. Redirect the old author subdomain to the matching
   author paths after checking its current production routing and backlinks.
10. Submit/check each site's sitemap and canonical URLs in Search Console.
    Retain useful old consulting redirects for at least a year; longer is useful
    for printed materials and old links.

## Expected routes

| Request | Expected result after activation |
| --- | --- |
| `https://josephcalitoy.com/` | 200, author homepage; canonical `.com/` |
| `https://calitoy.me/` | 200, same author homepage; canonical `.com/` |
| Either author host `/thatnewsiekid/` | 200, same book page; canonical `.com/thatnewsiekid/` |
| `https://calitoy.work/` | 200, consulting page; canonical `.work/` |
| Either author host `/consulting/` | 301 to `.work/`, retaining query and browser anchor |
| Either author host `/consulting/index.html` | 301 to `.work/`, retaining query |
| Either author host `/articles/...` | 301 to corresponding `.work/articles/...` |
| Either author host `/research/...` | 301 to corresponding `.work/research/...` |
| Either author host `/assets/research/...` | 301 to the corresponding research asset on `.work` |
| `.work/consulting/` | 301 to `.work/` |
| `.work/thatnewsiekid/` | 301 to `.com/thatnewsiekid/` |
| `.work/sitemap.xml` and `.work/robots.txt` | Consulting-specific sitemap and crawler policy |
| `.me/sitemap.xml` and `.me/robots.txt` | Author sitemap/policy naming the canonical `.com` URLs |
| `www` variants | 301 to the corresponding apex domain |
| An unknown route | 404, without returning an unrelated homepage |

The nginx templates use the existing shared checkout, so an author edit updates
both author hosts. No new server or duplicate author content store is needed.

## Ideas for the other domains

These are proposals, not newly launched products or approved feature builds.

| Domain | Recommended identity | First useful version | Later direction |
| --- | --- | --- | --- |
| `calitoy.app` | Calitoy Apps | A precise directory linking to available products, downloads, and accurately labelled work in progress | Product launcher/account entry with each product's permissions and data boundaries preserved |
| `calitoy.dev` | Calitoy Labs | Selected engineering case studies, working demos, and development notes that support the consulting offer | Public documentation, SDKs, APIs, and selected experiments |
| `calitoy.cc` | Calitoy Connect | Permanent branded links and QR destinations for books, music, merch, and campaigns, such as `/newsie`, `/music`, and `/love` | A managed short-link and release-link system whose destinations can change without reprinting artwork |
| `calitoy.us` | Us, by Calitoy | A page for a concrete community activity, collaborative art project, or Love Louder initiative | Artist collaborations, local events, and veteran creativity |

Keep `calitoy.com` as the parent-brand hub. Keep Tarosyn and Stamp as distinct
product identities. Stamp's proposed 3D artist spaces and fan graffiti game can
be discovered through `.app` and linked through `.cc` when those features work;
the domain plan does not assert that the game is finished.

Priority after the requested move: `.cc` for printed links, `.app` for the
product directory, `.dev` when useful technical material is ready, and `.us`
around an actual participation opportunity. Reuse existing hosting where
practical rather than create a separately maintained website for every name.

## Reference guidance

- [Google: specifying canonical URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google: URL changes and site migrations](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes)
