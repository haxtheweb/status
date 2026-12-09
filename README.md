# HAX status

<!--start: description-->

Uptime checks for the hosted HAX services, run by [Upptime](https://upptime.js.org) on GitHub Actions every 15 minutes. Part of [haxtheweb/issues#3470](https://github.com/haxtheweb/issues/issues/3470) (Stewardship, hosted services).

- **What's checked:** the CDN magic script (`build.js`), the autoloader, the element registry and a real element file, plus hax.cloud and browser.hax.cloud. Each CDN check also looks for expected text in the file, so a CDN that answers with an empty or broken file counts as down.
- **When a check fails**, an issue opens in this repo and closes itself when the check passes again. Write the outage up in that issue.
- **To change what's checked**, edit [`.upptimerc.yml`](.upptimerc.yml). Don't edit `.github/workflows`: Upptime regenerates them.

<!--end: description-->

## Live status: <!--live status--> **Checks have not run yet**

<!--start: status pages-->
<!--end: status pages-->
