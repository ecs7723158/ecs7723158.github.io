# Domain check (read-only) — 2026-10-10 ~10:15 Asia/Taipei

Method: RDAP GET. HTTP 404 = no registration record (likely available; premium/reserved names can still be refused at checkout).
Control queries (known-registered names) returned 200 for every registry used, so 404s are meaningful.

| Domain | RDAP endpoint | HTTP | Result |
|---|---|---|---|
| oscarkate.dev | rdap.org → pubapi.registry.google | 404 | no record |
| oscarkate.com | rdap.verisign.com/com/v1 | 404 | no record |
| oscarkate.me | rdap.identitydigital.services (rdap.org has no .me bootstrap → 404 for google.me too) | 404 | no record |
| oscarlabs.dev | rdap.org | 200 | REGISTERED, expires 2027-02-28 |
| oscarlabs.io | rdap.identitydigital.services | 404 | no record |
| oscarlabs.com | rdap.verisign.com | 200 | REGISTERED, expires 2027-10-07 |
| oscar-kate.dev | rdap.org | 404 | no record |
| oscarkate.io | rdap.identitydigital.services | 404 | no record |
| oscarkate.tw | ccrdap.twnic.tw/tw | 404 | no record |
| oscarlabs.tw | ccrdap.twnic.tw/tw | 404 | no record |

Controls: google.com 200 (verisign), google.dev 200 (registry.google), google.io / google.me 200 (identitydigital), google.tw 200 (TWNIC).

Prices (USD/yr unless noted), fetched 2026-10-10:
- Cloudflare Registrar (at cost): official page https://domains.cloudflare.com/pricing is behind a bot challenge (not readable headless). Figures from mirror https://cfdomainpricing.com/ (updated 2026-10-09), corroborated by https://www.tldbee.com/registrars/cloudflare and https://domainoffer.net/tld/dev/cloudflare:
  .com 10.46/10.46 · .dev 8.20 first year (Birthday Week promo) / 12.20 renewal · .me 16.56/16.56 · .io 32.00 first / 50.00 renewal. Cloudflare does not sell .tw.
- Namecheap: .dev https://www.namecheap.com/domains/registration/gtld/dev/ → 10.98 first yr (sale, list 15.98), renewal 20.98.
  .me https://www.namecheap.com/domains/registration/cctld/me/ → 10.98 first yr (sale), renewal 23.98. Same page lists .io promo 34.98 (list 65.98); .io renewal and .com not confirmed.
- .tw: TWNIC cap NT$800/yr for generic .tw (https://www.twnic.tw/dnservice/policy/contents.php?id=4&lang=zh-tw).
  HiNet/中華電信: .tw NT$800 new/renew (https://www.cht.com.tw/home/enterprise/products-services/enterprise-value-added/business-app/165).
