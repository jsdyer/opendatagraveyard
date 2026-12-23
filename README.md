# Open Data Graveyard

<!-- coolcode:guide -->
Search a removed listing and follow its original URL, archive search and related-current-release links. A catalogue deletion supplies a timestamp and identifier, but does not explain the removal or prove the underlying data was destroyed.
<!-- /coolcode:guide -->

A browser-based explorer of entries Canada removed from the Open Government Portal, part of [CoolCode](https://coolcode.ca/opendatagraveyard/). Search English and French titles, organizations, dates and record IDs. Filter the timeline by year or month. Each entry offers links to check its original URL, archived captures and related current releases.

The year chart counts matching entries across all years using the current terms, organization and month. Choose a bar to filter the records, choose it again to release the year, or use **Reset all** to remove all filters. Each count represents deletion log entries, including any repeat listings.

The source [Open Government Analytics](https://open.canada.ca/data/en/dataset/2916fad5-ebcc-4c86-b0f3-4f619b29f412) includes a bilingual [deletion CSV](https://open.canada.ca/data/dataset/2916fad5-ebcc-4c86-b0f3-4f619b29f412/resource/d22d2aca-155b-4978-b5c1-1d39837e1993/download/deleted.csv). It records the title, organization, ID and deletion timestamp. It does not provide removal reasons, guarantee an archived copy, or establish that the original data was destroyed. Links to look for related listings are research starting points.

Contains information licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada), published by the Treasury Board of Canada Secretariat.

## Build

```sh
python3 scripts/build.py
python3 -m http.server 8080 --directory dist
```

Use Python 3.10+ and a current browser. An already downloaded export can be used with `--input /path/to/deleted.csv`. A dedicated output directory can be set with `--output`.

GitHub Actions builds from the official source on a daily schedule and via **Run workflow**. It publishes the static output to Pages following a successful build. The site distinguishes the publisher's export date, the build date and the most recent recorded deletion. Browsing and filtering use a client-side worker with a compressed index.

<!-- schedule-reliability -->
## Schedule reliability

GitHub Actions schedules refreshes through [pages.yml](.github/workflows/pages.yml). GitHub can disable public schedules after 60 days of inactivity. The weekly [schedule guard](.github/workflows/schedule-guard.yml) asks GitHub to keep the listed workflows and the guard itself enabled. It can restore workflows disabled for inactivity, respects manual disables and never collects data.

The [CoolCode VPS watchdog](https://github.com/jsdyer/jsdyer.github.io/tree/main/services/refresh-watchdog) checks the central registry every five minutes. With GitHub App access, it can request an overdue run through GitHub Actions after a grace period. A dispatch alone does not confirm publication. Compare the [run history](https://github.com/jsdyer/opendatagraveyard/actions) with the [published freshness data](https://coolcode.ca/opendatagraveyard/data/manifest.json).
<!-- /schedule-reliability -->
