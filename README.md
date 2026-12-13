# Ridgeline county updates

This repository supplies data for the offline Rut screen in Ridgeline Hunt Planner. The app comes with a working dataset. An update adds to that dataset and remains available offline after installation.

## Channel v1

[Latest revision](v1/latest.json) points to a cumulative, signed JSON file named by revision, such as [revision 1](v1/1.json). The app verifies an ECDSA P-256 signature over the UTF-8 body before saving it. Only the numeric revision is used to construct the download path. Older files stay available for clients with a cached index.

The records contain public county FIPS codes, recurring calendar windows, source descriptions and limitations. Downloads are identical for every location. There are no individual stands, tracks, property files, or personal sightings here.

## Sources

Revision 1 adds South Carolina statewide guidance, October 18 through November 14, based on the [South Carolina DNR deer FAQ, question 12](https://dnr.sc.gov/wildlife/deer/faqsdeer.html). The [agency map](https://dnr.sc.gov/wildlife/deer/reproductionmap.html) shows local variation. This general window applies only where the app has no existing estimate. It is not a county survey or a prediction of sightings.

County identifiers follow the [U.S. Census Bureau](https://www.census.gov/geographies/reference-files/2025/geo/gazetteer-files.html). Agency attribution identifies the sources of the seasonal guidance. Ridgeline is an independent project.
