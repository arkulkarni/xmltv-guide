# xmltv-guide

Automated **XMLTV** guide mirror for a small, hand-curated set of channels,
grabbed from [iptv-org/epg](https://github.com/iptv-org/epg)'s public guide
sites. It exists to give those channels a **better guide than the upstream IPTV
provider carries** (the provider's own EPG is partial and sometimes mis-mapped).

This is a serving mirror, not a hand-maintained guide: a GitHub Action runs the
grabber on a schedule and commits the result. The only file you edit by hand is
[`channels.xml`](channels.xml).

## Fetch it

- Guide (XMLTV):  `https://raw.githubusercontent.com/arkulkarni/xmltv-guide/main/guide.xml`
- Gzipped:        `https://raw.githubusercontent.com/arkulkarni/xmltv-guide/main/guide.xml.gz`

Public, tokenless, CDN-cached (~5 min). Refreshed twice a day.

## How it works

[`.github/workflows/grab.yml`](.github/workflows/grab.yml):

1. Checks out this repo and `iptv-org/epg` (the grabber, at upstream HEAD).
2. `npm ci`, then `npm run grab` against `channels.xml`, 3 days forward, with gzip.
3. Sanity-checks the output (fails rather than publishing an empty guide; warns
   on any channel that returned 0 programmes — usually a stale `site_id`).
4. Commits `guide.xml` / `guide.xml.gz` back to `main` if they changed.

Self-contained and public, so it uses the default `GITHUB_TOKEN` (no secrets)
and runs on free, unmetered public-repo Action minutes.

### Schedule

Twice daily: **13:00 UTC** (05:00 Seattle PST) to refresh the forward window,
and **00:00 UTC** (16:00 PST) to catch same-day listing corrections before
evening viewing. GitHub cron is UTC and ignores DST, so both land one hour later
in Seattle's summer (PDT) — a once-a-year drift.

## Adding a channel

Append a `<channel>` line to `channels.xml`:

```xml
<channel site="directv.com" lang="en" xmltv_id="YourId.us" site_id="SITE_ID">Display Name</channel>
```

- `site` must be a working grabber site in iptv-org/epg (e.g. `directv.com`,
  `tvpassport.com`; `tvtv.us` is currently broken upstream — avoid it).
- `site_id` is that site's own id for the channel (a UUID on directv.com, a
  `slug/number` on tvpassport.com). Find it in iptv-org's per-site
  `*.channels.xml` sample files.
- `xmltv_id` is the id you choose; it is what appears in `guide.xml` and what the
  consuming app joins against.

The next scheduled run (or a manual **Run workflow**) picks it up.

## Related

The consuming app ([`iptv-ultra`], private) joins these `xmltv_id`s onto its
canonical channels and prefers this guide over the provider's for the curated
set. `iptv-ultra` keeps its own copy of the channel list for that mapping; this
repo is the source of truth for the **grabber** config.

[`iptv-ultra`]: https://github.com/arkulkarni/iptv-ultra
