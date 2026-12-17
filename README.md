# lg-tv-blocklist-localized

The [LG TV blocklist](https://github.com/furkan-bayrak/lg-tv-blocklist) by furkan-bayrak, localized for regions
it doesn't list by name. Its exact-name formats (`domains`, `hosts`) only cover the `de.`, `us.`, `ca.`, `au.` and
`ae.` region hosts; a TV in another region asks `<cc>.lgeapi.com`, `<cc>.nextlgsdp.com` and so on, which they don't
block. See the upstream FAQ, [I'm not in Germany](https://github.com/furkan-bayrak/lg-tv-blocklist/blob/main/docs/faq.md#im-not-in-germany--do-the-lists-still-work-for-me).

A GitHub Action runs upstream's own `scripts/localize.py` every night and commits the result when it changed. Nothing
is edited by hand.

## Lists

| Region | Folder |
|---|---|
| `al` | [`lists/al/`](lists/al/) |

Each folder has the eight upstream lists (`strict-` and `safe-`, in `domains`, `hosts`, `adblock` and `dnsmasq`
format) plus `SHA256SUMS`. `lists/UPSTREAM_COMMIT` is the upstream commit they were built from.

Pi-hole, strict tier, exact names:

```
https://raw.githubusercontent.com/diskmanti/lg-tv-blocklist-localized/main/lists/al/strict-domains.txt
```

The localized entries are **not audited** for the region (upstream's warning, also in each file's header): check
your TV's query log after subscribing, and allow only the one host that breaks something.

## Add a region

Add its prefix to `REGIONS` in `.github/workflows/localize.yml` (take it from the TV's query log: LG doesn't always
use the ISO code, e.g. `uk.`), then run the workflow by hand (**Actions → localize → Run workflow**).

## License

The lists are upstream's work, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) by
furkan-bayrak ([source](https://github.com/furkan-bayrak/lg-tv-blocklist)); the localized copies here are changed
only by upstream's `localize.py` (region prefixes rewritten) and keep that license.
