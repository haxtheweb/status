# HAX status

> Uptime checks for the HAX ecosystem's hosted services, run every 15 minutes by Upptime on GitHub Actions. If a HAX site or CDN fails for you but shows as up here, the problem is on your side (network, proxy, DNS or cache), not the service.

## When to use this

- Before reporting a HAX site or CDN as down: read summary.json. If it shows the service up, the failure is local (network, proxy, DNS or cache).
- To link the outage write-up when a service is down, instead of opening a new issue.
- To see how a service has performed over time (uptime and response time per check).

## What's checked

- cdn.hax.cloud: the primary HAX CDN, checked through its element registry (/cdn/wc-registry.json)
- cdn.webcomponents.psu.edu: the fallback CDN that build.js switches to, checked the same way
- haxtheweb.org, hax.cloud, browser.hax.cloud, learn.hax.cloud, lab.hax.cloud, webcomponents.hax.cloud, hax.psu.edu

## Machine-readable data

- [summary.json](https://raw.githubusercontent.com/haxtheweb/status/HEAD/history/summary.json): every check's current status, uptime and response time
- [Per-check data](https://github.com/haxtheweb/status/tree/HEAD/api): uptime and response-time JSON for each check
- [Status table](https://github.com/haxtheweb/status#readme): the same data as a plain HTML table on GitHub

## Outages

- [Outage issues](https://github.com/haxtheweb/status/issues): opened when a check fails and closed when it recovers; the write-up goes in the issue
- [HAX issue queue](https://github.com/haxtheweb/issues): everything else

## Pages

- [About](https://status.hax.cloud/about/)
- [Contact](https://status.hax.cloud/contact/)
- [Privacy](https://status.hax.cloud/privacy/)
- [Markdown version of this file](https://status.hax.cloud/llms.md)

## About HAX

- [haxtheweb.org](https://haxtheweb.org)
- [hax.cloud llms.txt](https://hax.cloud/llms.txt)
